---
title: "Membangun Antarmuka Chat AI Streaming dengan SvelteKit"
description: "Bangun chat AI streaming siap produksi di SvelteKit: sediakan endpoint Server-Sent Events dari +server.ts, normalisasi delta provider menjadi satu protokol, konsumsi stream dengan runes Svelte 5, batalkan generasi yang berjalan, simpan percakapan secara durabel, dan kendalikan biaya token."
category: "frontend"
technology: "svelte"
difficulty: "advanced"
type: "tutorial"
locale: "id"
---

# Membangun Antarmuka Chat AI Streaming dengan SvelteKit

## Ringkasan

Tutorial ini membangun fitur chat AI streaming di dalam aplikasi SvelteKit. Anda akan menyediakan endpoint Server-Sent Events dari `+server.ts` yang mem-proxy model bahasa, menormalisasi delta bertahap dari provider menjadi protokol kecil yang stabil, membaca stream tersebut di browser dengan runes Svelte 5, lalu melengkapi pembatalan, pemulihan error, penyimpanan durabel, dan batas token per pengguna. Hasil akhirnya adalah antarmuka chat yang menampilkan token pertama dalam hitungan ratusan milidetik, berhenti menghasilkan begitu pengguna berpindah halaman, dan tidak pernah kehilangan pesan yang sudah terlihat di layar.

## Target Audiens

- Engineer frontend dan fullstack yang sudah mengirim setidaknya satu aplikasi SvelteKit dan nyaman dengan `+server.ts`, `+page.server.ts`, hooks, serta sistem adapter.
- Developer tingkat lanjut yang menambahkan fitur LLM ke produk yang sudah berjalan, di mana latensi, biaya, dan keandalan sudah menjadi masalah nyata.
- Engineer yang berlatar backend dan ingin memahami mengapa endpoint chat tidak bisa dibangun seperti API JSON biasa.

## Prasyarat

- SvelteKit 2 dengan Svelte 5 dan TypeScript aktif, serta Node.js 20 atau lebih baru.
- Pemahaman kerja tentang HTTP streaming, `fetch`, `ReadableStream`, dan `AbortController`.
- Akun pada provider chat completion yang mendukung streaming (contoh memakai API yang kompatibel OpenAI, tetapi lapisan normalisasinya tidak terikat provider).
- Tujuan penyimpanan: Postgres, SQLite, atau penyimpanan apa pun yang bisa menambahkan pesan secara berurutan.

## Tujuan Pembelajaran

Pada akhir tutorial ini, Anda akan mampu:

- Menjelaskan mengapa streaming memisahkan waktu token pertama dari total waktu generasi, dan primitif SvelteKit mana yang dipaksa oleh pemisahan itu.
- Mengimplementasikan endpoint `+server.ts` yang mengembalikan `text/event-stream` tanpa menahan seluruh respons di buffer.
- Menormalisasi format delta dari berbagai provider menjadi satu protokol event yang bisa diandalkan oleh UI.
- Mengonsumsi stream bertahap di browser dengan penanganan batas chunk yang benar dan state rune Svelte 5.
- Membatalkan generasi yang sedang berjalan sehingga klien berhenti merender dan server berhenti membayar token.
- Menyimpan percakapan tepat satu kali, tanpa penggandaan penulisan dan tanpa menampilkan pesan yang belum tersimpan.
- Menegakkan kuota token per pengguna dengan cara yang tetap benar saat ada beberapa instance server.

## Konteks dan Motivasi

Endpoint chat tanpa streaming terlihat aman: klien mengirim prompt, server menunggu completion penuh, lalu browser menerima satu objek JSON. Masalahnya ada pada distribusi latensi. Jawaban 700 token butuh sekitar delapan sampai lima belas detik, dan pada request yang memblokir pengguna menatap spinner selama seluruh durasi itu. Performa yang dirasakan didominasi oleh waktu token pertama, bukan total waktu, sehingga desain blocking membuang perbaikan termurah yang tersedia.

Streaming memperbaiki persepsi itu sekaligus menciptakan lima masalah teknis baru. Respons menjadi tak terbatas durasinya, sehingga load balancer, batas platform serverless, dan timeout browser mulai relevan. Payload berhenti menjadi satu nilai yang bisa diserialisasi, yang menyingkirkan fungsi `load` dan helper `json()` di SvelteKit. Chunk datang pada batas sembarang, sehingga parsing naif menghilangkan atau menggandakan karakter. Pengguna menutup tab di tengah generasi, dan setiap generasi yatim adalah uang yang dibelanjakan untuk output yang tidak dibaca siapa pun. Dan pesan harus disimpan tepat sekali, meskipun klien menerimanya dalam dua puluh bagian.

SvelteKit adalah host yang baik untuk pekerjaan ini karena bagian-bagiannya eksplisit: endpoint `+server.ts` memiliki panggilan upstream, `hooks.server.ts` memiliki identitas, dan lapisan komponen hanya mengenal aliran event. Tutorial ini menjaga ketiga tanggung jawab itu terpisah agar mengganti provider, menambah tool, atau berpindah target deployment tidak memaksa penulisan ulang UI.

## Konten Inti

### Mengapa streaming mengubah arsitektur

Mulailah dengan menamai bentuk request yang sebenarnya. Completion streaming adalah respons berumur panjang yang body-nya dihasilkan bertahap, dan itu bentuk yang berbeda dari apa pun yang dirancang untuk `load`. Fungsi `load` di SvelteKit mengembalikan nilai yang diserialisasi untuk hidrasi; fungsi itu tidak bisa menyerahkan `ReadableStream` hidup ke browser. Batasan tunggal itulah yang mendorong chat ke `+server.ts`, tempat Anda mengembalikan `Response` mentah dan memegang kendali penuh atas body.

Batasan kedua adalah buffering. Jika ada satu lapisan antara handler dan pengguna yang mengumpulkan body, streaming diam-diam merosot menjadi desain blocking dengan langkah tambahan. Lapisan yang biasanya menentukan adalah adapter platform, reverse proxy, dan kode Anda sendiri. `adapter-node` melakukan streaming secara default; beberapa platform serverless hanya melakukan streaming bila respons dikembalikan langsung alih-alih melalui framework pembungkus; dan nginx membutuhkan `proxy_buffering off` untuk route chat. Verifikasi streaming di tingkat jaringan memakai `curl -N` sebelum menelusuri UI, karena respons yang ter-buffer terlihat identik dengan parser yang rusak dari dalam browser.

Batasan ketiga adalah stream tidak punya status code yang bisa diubah belakangan. Anda berkomitmen pada `200 OK` begitu byte pertama keluar, sehingga setiap kegagalan setelah titik itu harus dikodekan sebagai event di dalam stream, bukan sebagai error HTTP. Rancang protokol dengan kesadaran itu sejak awal.

### Memilih transport

Tiga transport umum dipakai untuk chat, dan masing-masing memudahkan hal yang berbeda.

| Transport | Paling cocok untuk | Biaya |
|-----------|--------------------|-------|
| Server-Sent Events | Aliran token satu arah lewat HTTP biasa | Framing hanya teks, tanpa biner, perlu auth manual saat reconnect |
| Stream body fetch | Sama seperti SSE dengan framing khusus | Anda mengimplementasikan framing, parsing, dan heartbeat sendiri |
| WebSocket | Tool dua arah, suara, ruang multi-pengguna | Butuh adapter berumur panjang dan auth pada upgrade |

Server-Sent Events menang untuk chat karena browser menyambung ulang otomatis, framing-nya mudah di-parse, dan endpoint tetap berupa POST biasa yang sudah tercakup cookie sesi serta perlindungan CSRF Anda. Contoh di sini memakai framing SSE di atas body respons POST, bukan API `EventSource`, karena `EventSource` tidak bisa mengirim body request atau header khusus. Anda mendapatkan format wire SSE dengan keleluasaan `fetch`.

### Mendefinisikan satu protokol wire

Provider berbeda pendapat soal segala hal. API yang kompatibel OpenAI mengirim `choices[0].delta.content`; Anthropic mengirim `content_block_delta` dengan `delta.text`; sebagian gateway mengirim teks mentah tanpa envelope. Normalisasi di batas server agar klien tidak perlu tahu provider mana yang Anda pakai hari ini.

Empat event cukup untuk chat yang lengkap: `delta` untuk teks baru, `usage` untuk hitungan token, `error` untuk kegagalan yang bisa dipulihkan, dan `done` untuk penyelesaian beserta id pesan yang tersimpan. Apa pun yang perlu dirender UI — termasuk alasan selesai — ikut sebagai field pada keempat event itu. Jaga nama event tetap pendek dan stabil; nama itu menjadi kontrak API begitu ada klien yang bergantung padanya.

### Membaca stream di browser

Bagian klien punya tepat satu bagian yang sulit: batas chunk. Satu pembacaan jaringan bisa memotong satu event di mana saja, termasuk di tengah karakter UTF-8 multi-byte atau di antara dua newline yang menutup event. Dua pertahanan menangani keduanya. Decode dengan `TextDecoder` dalam mode streaming agar karakter parsial ditahan alih-alih dipancarkan sebagai karakter pengganti, dan simpan buffer string yang hanya dipecah pada pemisah event berupa dua newline, sementara fragmen di ujung tetap di buffer untuk pembacaan berikutnya.

Dengan Svelte 5, state chat adalah array `$state` berisi pesan. Proxy mendalam berarti Anda bisa menambahkan ke string `content` pesan terakhir di tempatnya dan UI ikut berubah, tetapi mengganti seluruh array pada setiap token memicu render ulang seluruh daftar. Untuk jawaban panjang, kelompokkan pembaruan menjadi satu per animation frame; itulah bedanya antara teks yang mulus dan teks tersendat yang menjatuhkan frame saat pengguna menggulir.

### Pembatalan, backpressure, dan kegagalan parsial

Ketika klien terputus, SvelteKit membatalkan `request.signal`. Jika handler Anda mengabaikan sinyal itu, provider upstream terus menghasilkan dan Anda terus membayar. Perbaikannya adalah meneruskan sinyal ke panggilan provider dan membatalkan reader upstream di blok `finally` agar pembersihan terjadi baik pada sukses, error, maupun saat terputus.

Backpressure menjadi penting begitu jawaban memanjang. Ada dua tempat yang menumpuk state tanpa batas: buffer string satu pesan, dan daftar pesan. Batasi riwayat yang dikembalikan fungsi load, dan pertimbangkan memotong jawaban yang dirender di balik tombol "tampilkan lebih" setelah beberapa ribu token.

Kegagalan parsial butuh state yang eksplisit bagi pengguna. Jika koneksi terputus setelah empat ratus token, UI yang jujur mempertahankan jawaban parsial, menandainya terputus, dan menawarkan percobaan ulang yang menyertakan teks parsial sebagai konteks. Membuang diam-diam teks yang sudah terlihat adalah pilihan terburuk, karena pengguna sudah membacanya.

### Menyimpan tanpa penggandaan penulisan

Pendekatan naif menulis ke database pada setiap token, yang mengubah jawaban 700 token menjadi 700 penulisan per pesan. Ekstrem sebaliknya — menyimpan hanya setelah stream ditutup — berisiko menghasilkan pesan yang dilihat pengguna tetapi tidak pernah tersimpan bila proses mati di tengah stream.

Jalan tengah yang dipakai di bawah adalah penyimpanan saat selesai dengan checkpoint berkala: kumpulkan token di memori, tulis sekali ketika generasi selesai, dan untuk jawaban yang bisa melewati satu menit, lakukan checkpoint konten parsial setiap beberapa ribu token. Pancarkan event `done` hanya setelah penulisan berhasil, sehingga klien yang menerima `done` bisa mengandalkan pesan itu memang ada. Simpan prompt pengguna sebelum mulai streaming, karena penulisan itu murah dan menjamin transkrip yang bisa dipulihkan bahkan jika generasi gagal seketika.

### Kuota token dan kendali biaya

Otorisasi harus diperiksa sebelum stream dibuka, karena `200 OK` tidak bisa ditarik kembali. Token bucket per pengguna di memori proses bekerja untuk satu instance Node dan langsung rusak begitu Anda melakukan scaling horisontal, jadi letakkan penghitungnya di Redis atau database dan kunci berdasarkan identitas pengguna. Baca pemakaian sebenarnya dari blok usage terakhir provider, bukan menaksir dari jumlah karakter; taksiran itu meleset cukup jauh untuk berdampak pada skala besar. Tegakkan batas keras yang membatalkan generasi di tengah stream saat kuota habis, dan tampilkan itu sebagai event `error` dengan kode khusus agar UI bisa menampilkan ajakan upgrade alih-alih kegagalan generik.

## Contoh Kode

Tipe protokol yang dipakai bersama oleh server dan klien:

```typescript
// src/lib/chat/types.ts
export type ChatRole = 'user' | 'assistant';

export interface ChatMessage {
  id: string;
  role: ChatRole;
  content: string;
  status: 'complete' | 'streaming' | 'interrupted';
}

export type ServerEvent =
  | { type: 'delta'; text: string }
  | { type: 'usage'; promptTokens: number; completionTokens: number }
  | { type: 'error'; code: 'rate_limited' | 'upstream_failed' | 'budget_exhausted'; message: string }
  | { type: 'done'; messageId: string; finishReason: string };
```

Adapter provider yang menyembunyikan bentuk delta khas vendor di balik satu async iterator:

```typescript
// src/lib/server/chat/provider.ts
export interface CompletionChunk {
  text?: string;
  usage?: { promptTokens: number; completionTokens: number };
}

export async function* streamCompletion(
  messages: { role: 'user' | 'assistant'; content: string }[],
  signal: AbortSignal
): AsyncGenerator<CompletionChunk> {
  const response = await fetch('https://api.example-llm.com/v1/chat/completions', {
    method: 'POST',
    signal,
    headers: {
      'content-type': 'application/json',
      authorization: `Bearer ${process.env.LLM_API_KEY ?? ''}`
    },
    body: JSON.stringify({ model: 'chat-pro', messages, stream: true })
  });

  if (!response.ok || !response.body) {
    throw new Error(`Upstream gagal dengan status ${response.status}`);
  }

  const reader = response.body.getReader();
  const decoder = new TextDecoder();
  let buffer = '';

  try {
    while (true) {
      const { done, value } = await reader.read();
      if (done) break;
      buffer += decoder.decode(value, { stream: true });

      const frames = buffer.split('\n\n');
      buffer = frames.pop() ?? '';

      for (const frame of frames) {
        const line = frame.split('\n').find((entry) => entry.startsWith('data: '));
        if (!line) continue;
        const payload = line.slice(6).trim();
        if (payload === '[DONE]') return;

        const parsed = JSON.parse(payload);
        const text = parsed.choices?.[0]?.delta?.content;
        if (typeof text === 'string' && text.length > 0) {
          yield { text };
        }
        if (parsed.usage) {
          yield {
            usage: {
              promptTokens: parsed.usage.prompt_tokens,
              completionTokens: parsed.usage.completion_tokens
            }
          };
        }
      }
    }
  } finally {
    // Berjalan saat selesai, saat error, dan saat klien terputus.
    await reader.cancel().catch(() => undefined);
  }
}
```

Endpoint streaming. Perhatikan sinyal abort, flush per event, dan fakta bahwa `done` baru dipancarkan setelah penyimpanan berhasil:

```typescript
// src/routes/api/chat/+server.ts
import type { RequestHandler } from './$types';
import { streamCompletion } from '$lib/server/chat/provider';
import { appendMessage, createConversation, consumeTokenBudget } from '$lib/server/chat/store';

const encoder = new TextEncoder();

function frame(event: string, data: unknown): Uint8Array {
  return encoder.encode(`event: ${event}\ndata: ${JSON.stringify(data)}\n\n`);
}

export const POST: RequestHandler = async ({ request, locals }) => {
  if (!locals.user) {
    return new Response('Unauthorized', { status: 401 });
  }

  const { conversationId, prompt } = await request.json();
  if (typeof prompt !== 'string' || prompt.trim().length === 0) {
    return new Response('Prompt wajib diisi', { status: 400 });
  }

  if (!(await consumeTokenBudget(locals.user.id, 1))) {
    return new Response('Terlalu banyak permintaan', { status: 429 });
  }

  const conversation = conversationId ?? (await createConversation(locals.user.id));
  const history = await appendMessage(conversation, 'user', prompt);

  const body = new ReadableStream<Uint8Array>({
    async start(controller) {
      let content = '';
      let finishReason = 'stop';

      try {
        for await (const chunk of streamCompletion(history, request.signal)) {
          if (chunk.text) {
            content += chunk.text;
            controller.enqueue(frame('delta', { text: chunk.text }));
          }
          if (chunk.usage) {
            controller.enqueue(frame('usage', chunk.usage));
            await consumeTokenBudget(locals.user.id, chunk.usage.completionTokens);
          }
        }

        // Simpan sebelum mengumumkan selesai, agar `done` berarti durabel.
        const stored = await appendMessage(conversation, 'assistant', content);
        controller.enqueue(frame('done', { messageId: stored.id, finishReason }));
      } catch (error) {
        if (request.signal.aborted) {
          // Klien pergi; berhenti membelanjakan token tetapi simpan yang sudah jadi.
          await appendMessage(conversation, 'assistant', content).catch(() => undefined);
          return;
        }
        finishReason = 'error';
        controller.enqueue(
          frame('error', {
            code: 'upstream_failed',
            message: 'Model tidak dapat menyelesaikan respons ini.'
          })
        );
      } finally {
        controller.close();
      }
    }
  });

  return new Response(body, {
    headers: {
      'content-type': 'text/event-stream',
      'cache-control': 'no-cache, no-transform',
      connection: 'keep-alive',
      // Menonaktifkan buffering di nginx dan beberapa CDN.
      'x-accel-buffering': 'no'
    }
  });
};
```

Reader di klien. Penanganan batas chunk adalah bagian yang layak dibaca dua kali:

```typescript
// src/lib/chat/stream-client.ts
import type { ServerEvent } from './types';

export async function readChatStream(
  conversationId: string | null,
  prompt: string,
  handlers: {
    onEvent: (event: ServerEvent) => void;
    onFatalError: (error: Error) => void;
  },
  signal: AbortSignal
): Promise<void> {
  let response: Response;
  try {
    response = await fetch('/api/chat', {
      method: 'POST',
      signal,
      headers: { 'content-type': 'application/json' },
      body: JSON.stringify({ conversationId, prompt })
    });
  } catch (error) {
    if (signal.aborted) return;
    handlers.onFatalError(error instanceof Error ? error : new Error('Error jaringan'));
    return;
  }

  if (!response.ok || !response.body) {
    handlers.onFatalError(new Error(`Permintaan gagal: ${response.status}`));
    return;
  }

  const reader = response.body.getReader();
  const decoder = new TextDecoder();
  let buffer = '';

  try {
    while (true) {
      const { done, value } = await reader.read();
      if (done) break;

      // stream: true menahan karakter multi-byte yang belum lengkap.
      buffer += decoder.decode(value, { stream: true });
      const frames = buffer.split('\n\n');
      buffer = frames.pop() ?? '';

      for (const raw of frames) {
        const lines = raw.split('\n');
        const eventLine = lines.find((line) => line.startsWith('event: '));
        const dataLine = lines.find((line) => line.startsWith('data: '));
        if (!eventLine || !dataLine) continue;

        try {
          handlers.onEvent(JSON.parse(dataLine.slice(6)) as ServerEvent);
        } catch {
          // Abaikan frame rusak, jangan hentikan seluruh stream.
        }
      }
    }
  } finally {
    await reader.cancel().catch(() => undefined);
  }
}
```

Komponen menyambungkan reader ke state rune Svelte 5, mengelompokkan render per animation frame, dan menyediakan tombol berhenti:

```svelte
<!-- src/lib/components/Chat.svelte -->
<script lang="ts">
  import { readChatStream } from '$lib/chat/stream-client';
  import type { ChatMessage } from '$lib/chat/types';

  let { conversationId = null, initial = [] }: {
    conversationId?: string | null;
    initial?: ChatMessage[];
  } = $props();

  let messages = $state<ChatMessage[]>(initial);
  let prompt = $state('');
  let busy = $state(false);
  let controller: AbortController | null = null;
  let pendingText = '';
  let scheduled = false;

  function flush() {
    scheduled = false;
    const last = messages.at(-1);
    if (!last || last.role !== 'assistant') return;
    last.content += pendingText;
    pendingText = '';
  }

  function appendToken(text: string) {
    pendingText += text;
    if (!scheduled) {
      scheduled = true;
      requestAnimationFrame(flush);
    }
  }

  async function send() {
    const text = prompt.trim();
    if (!text || busy) return;

    prompt = '';
    busy = true;
    controller = new AbortController();

    messages.push({ id: crypto.randomUUID(), role: 'user', content: text, status: 'complete' });
    messages.push({ id: crypto.randomUUID(), role: 'assistant', content: '', status: 'streaming' });

    try {
      await readChatStream(
        conversationId,
        text,
        {
          onEvent(event) {
            if (event.type === 'delta') appendToken(event.text);
            if (event.type === 'done') {
              flush();
              const last = messages.at(-1);
              if (last) {
                last.id = event.messageId;
                last.status = 'complete';
              }
            }
            if (event.type === 'error') {
              flush();
              const last = messages.at(-1);
              if (last) last.status = 'interrupted';
            }
          },
          onFatalError(error) {
            flush();
            const last = messages.at(-1);
            if (last && last.content.length === 0) messages.pop();
            console.error(error);
          }
        },
        controller.signal
      );
    } finally {
      busy = false;
      controller = null;
    }
  }

  function stop() {
    controller?.abort();
  }
</script>

<form
  onsubmit={(event) => {
    event.preventDefault();
    send();
  }}
>
  <textarea bind:value={prompt} rows="3" disabled={busy}></textarea>
  <button type="submit" disabled={busy || prompt.trim().length === 0}>Kirim</button>
  {#if busy}
    <button type="button" onclick={stop}>Berhenti</button>
  {/if}
</form>

<ul>
  {#each messages as message (message.id)}
    <li class={message.status}>
      <strong>{message.role}</strong>
      <p>{message.content}</p>
      {#if message.status === 'interrupted'}
        <span>Respons terputus.</span>
      {/if}
    </li>
  {/each}
</ul>
```

Memuat riwayat yang dibatasi di fungsi load server pada halaman:

```typescript
// src/routes/chat/+page.server.ts
import { listMessages } from '$lib/server/chat/store';
import type { PageServerLoad } from './$types';

export const load: PageServerLoad = async ({ locals, url }) => {
  if (!locals.user) {
    return { messages: [], conversationId: null };
  }

  const conversationId = url.searchParams.get('c');
  if (!conversationId) {
    return { messages: [], conversationId: null };
  }

  // Batasi riwayat agar payload halaman dan konteks model tetap terkendali.
  const messages = await listMessages(conversationId, locals.user.id, 40);
  return { messages, conversationId };
};
```

Reverse proxy membutuhkan satu direktif untuk route ini, dan melupakannya adalah penyebab paling umum dari "streaming jalan di lokal tetapi tidak di produksi":

```nginx
location /api/chat {
    proxy_pass http://app:3000;
    proxy_http_version 1.1;
    proxy_buffering off;
    proxy_read_timeout 300s;
    proxy_set_header Connection '';
}
```

## Insight Penting

- **Waktu token pertama adalah metrik yang dirasakan pengguna.** Streaming tidak membuat generasi lebih cepat; ia membuat penantian terbaca. Optimalkan jalur pra-stream — auth, cek kuota, penyimpanan prompt — karena semua yang terjadi sebelum byte pertama adalah latensi murni.
- **Kembalikan `Response` dengan `ReadableStream`, jangan `json()`.** Helper `json()` di SvelteKit menyerialkan secara eager, yang menahan seluruh jawaban di buffer dan diam-diam mengembalikan Anda ke desain blocking.
- **Stream tidak bisa mengubah status code.** Validasi auth, bentuk payload, dan rate limit sebelum byte pertama; setelah itu setiap kegagalan harus berupa event dengan kode khusus.
- **`done` harus berarti durabel.** Pancarkan hanya setelah pesan asisten tertulis, sehingga klien bisa memperlakukan penerimaannya sebagai sinyal commit dan melewati fetch ulang.
- **Terputus adalah peristiwa biaya.** Teruskan `request.signal` ke fetch upstream dan batalkan reader di `finally`; tanpa itu, tab yang ditutup terus membakar token sampai generasi selesai.
- **Decode dengan `stream: true` dan pecah pada `\n\n`.** Dua bug yang menghasilkan teks rusak — karakter multi-byte terpotong dan event hilang di batas chunk — keduanya berasal dari melewatkan ini.
- **Kelompokkan render klien per animation frame.** Memperbarui teks reaktif pada setiap token memaksa satu render per token; untuk model cepat itu lebih berat daripada responsnya sendiri.
- **Jangan pernah menyimpan per token.** Kumpulkan dan tulis sekali, dengan checkpoint berkala hanya untuk output yang sangat panjang. Penulisan per token mengalikan beban database dengan jumlah token.
- **Letakkan penghitung kuota di tempat yang terlihat semua instance.** Map di dalam proses menegakkan batas dengan benar sampai replica kedua hidup, lalu diam-diam mengizinkan trafik dua kali lipat.

## Langkah Berikutnya

- Tambahkan tool calling: perluas protokol wire dengan event `tool_call` dan render aktivitas tool secara inline selama jawaban mengalir.
- Baca panduan autentikasi dan otorisasi SvelteKit untuk mengganti pemeriksaan `locals.user` yang disederhanakan dengan validasi sesi nyata dan kuota per tenant.
- Pelajari panduan optimasi performa SvelteKit untuk halaman sekitarnya: prerender shell, pemecahan bundle chat, dan cache aset statis.
- Pindahkan penyimpanan ke belakang queue jika provider Anda mendukung webhook pasca-generasi, agar stream tidak pernah menunggu database Anda.
- Tambahkan evaluasi terstruktur: simpan prompt, output, dan umpan balik pengguna sehingga Anda bisa mengukur apakah perubahan model benar-benar membantu.

## Kesimpulan

Anda sudah membangun endpoint chat streaming yang berperilaku benar pada tiga kondisi yang merusak implementasi naif: model lambat, pengguna tidak sabar, dan server yang restart di tengah percakapan. Handler `+server.ts` memiliki panggilan upstream dan mengubah delta khas provider menjadi empat event stabil; reader di klien menangani batas chunk dan pembatalan; dan penyimpanan terjadi sekali, sebelum event penyelesaian, sehingga apa yang dilihat pengguna adalah apa yang dipegang database. Struktur yang sama meluas ke tool call, retrieval multi-turn, dan suara tanpa mengubah transport, dan itulah hasil nyata dari menjaga protokol tetap kecil.
