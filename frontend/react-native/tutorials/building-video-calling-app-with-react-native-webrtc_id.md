---
title: "Membangun Panggilan Video Real-Time di React Native dengan WebRTC"
description: "Bangun fitur panggilan video satu-lawan-satu siap produksi di React Native memakai react-native-webrtc, server signaling Node.js, fallback relay TURN, dan state machine panggilan yang tahan gangguan."
category: "frontend"
technology: "react-native"
difficulty: "advanced"
type: "tutorial"
locale: "id"
---

# Membangun Panggilan Video Real-Time di React Native dengan WebRTC

## Ringkasan

Tutorial ini memandu Anda membangun panggilan video satu-lawan-satu yang benar-benar berjalan di dalam aplikasi React Native. Anda akan menyiapkan penangkapan media native dengan `react-native-webrtc`, membangun server signaling WebSocket sederhana, melakukan negosiasi SDP offer/answer dengan ICE trickling, lalu membungkus semuanya dalam state machine panggilan yang tetap waras saat izin ditolak, jaringan berpindah, dan aplikasi masuk ke background. Hasil akhirnya adalah layar panggilan dengan pratinjau lokal, stream jarak jauh, tombol mute dan kamera, serta proses teardown yang benar-benar melepaskan kamera ketika panggilan berakhir.

## Target Audiens

- Pengembang React Native yang sudah merilis minimal satu aplikasi produksi dan nyaman dengan hooks, ref, serta konfigurasi build native.
- Engineer frontend dan mobile yang menambahkan komunikasi real-time ke produk yang sudah ada (layanan pelanggan, telehealth, bantuan jarak jauh, fitur sosial).
- Pengembang backend yang perlu memahami mengapa layanan signaling dibutuhkan dan jaminan apa yang harus diberikannya.

## Prasyarat

- Pengalaman React Native yang solid, termasuk instalasi dependency native di iOS dan Android.
- Pemahaman TypeScript dan JavaScript asinkron (promise, event emitter, cleanup di `useEffect`).
- Node.js 18 atau lebih baru untuk server signaling, ditambah layanan TURN lokal atau terkelola.
- Dua perangkat fisik untuk pengujian. Emulator mensimulasikan kamera dengan buruk dan satu emulator tidak dapat menghasilkan dua feed kamera independen.
- Pemahaman dasar tentang koneksi socket dan perbedaan HTTPS/WSS dengan HTTP biasa.

## Tujuan Pembelajaran

Setelah menyelesaikan tutorial ini, Anda akan dapat:

- Menjelaskan apa yang WebRTC berikan secara bawaan dan tanggung jawab mana yang tetap milik Anda.
- Mengonfigurasi izin kamera dan mikrofon iOS maupun Android dengan benar untuk pengalaman panggilan.
- Membangun server signaling minimal yang mengautentikasi keanggotaan room serta meneruskan offer, answer, dan kandidat ICE.
- Mengimplementasikan siklus hidup `RTCPeerConnection` di React Native yang menangani glare, ICE restart, dan fallback relay.
- Memodelkan status panggilan secara eksplisit agar UI tidak pernah menampilkan kombinasi stream dan tombol yang mustahil.
- Membersihkan media track dan peer connection secara deterministik sehingga indikator kamera benar-benar mati setelah panggilan selesai.

## Konteks dan Motivasi

Panggilan video terlihat seperti masalah yang sudah selesai sampai Anda membangunnya sendiri. Browser dan API mobile menangani enkripsi, jitter buffer, dan negosiasi codec, tetapi keduanya sengaja berhenti di batas jaringan: WebRTC tidak mengenal konsep "hubungi orang ini". Harus ada pihak yang mengantar session description ke peer yang tepat, mengotorisasi siapa yang boleh bergabung, dan menjaga percakapan tetap hidup ketika ponsel berpindah dari Wi-Fi ke seluler.

Celah itulah tempat sebagian besar implementasi gagal. Tim merilis demo di mana dua tab terhubung di satu laptop, lalu menemukan bahwa panggilan putus diam-diam di jaringan 4G, lampu kamera tetap menyala setelah menutup panggilan, atau panggilan masuk kedua melempar UI ke status yang tidak bisa dipulihkan. Di mobile tekanannya lebih tinggi daripada di web: sistem operasi dapat menangguhkan thread JavaScript Anda, mencabut audio focus untuk panggilan telepon, atau memutar perangkat di tengah negosiasi.

Tutorial ini memperlakukan panggilan sebagai sistem terdistribusi dengan protokol kecil namun nyata. Anda akan memiliki kontrak signaling, state machine, dan jalur teardown — tiga area yang membedakan demo dari fitur yang layak dipertemukan dengan pengguna berbayar.

## Konten Inti

### Apa yang Sebenarnya Disediakan WebRTC

WebRTC adalah kumpulan API browser dan platform ditambah sekumpulan protokol jaringan. Model mental yang berguna: WebRTC memberi Anda empat hal dan meminta Anda menyediakan hal kelima.

- **Penangkapan dan pemrosesan media**: akses ke kamera dan mikrofon, dengan echo cancellation, noise suppression, dan automatic gain control yang diterapkan platform.
- **Transport aman**: DTLS untuk pertukaran kunci dan SRTP untuk media terenkripsi, bersifat wajib bukan opsional. Media selalu terenkripsi.
- **Pengiriman adaptif**: congestion control, jitter buffering, serta simulcast atau scalable video coding tergantung konfigurasi pengirim.
- **Traversal NAT**: ICE mengumpulkan kandidat alamat dan menyelidikinya untuk menemukan jalur yang bekerja antar dua peer, memakai STUN untuk menemukan alamat publik dan TURN untuk relay ketika jalur langsung gagal.

Hal kelima, yang harus Anda bangun, adalah **signaling**: kanal out-of-band yang memberi tahu masing-masing sisi session description dan kandidat jaringan lawan, serta syarat kapan panggilan boleh ada.

Kesalahpahaman umum adalah panggilan WebRTC memerlukan media server. Untuk satu-lawan-satu biasanya tidak. Media mengalir langsung antar peer, dan server Anda hanya mempertemukan keduanya. Anda tetap butuh relay TURN karena sekitar satu dari lima pasangan jaringan di dunia nyata tidak dapat terhubung langsung, tetapi relay itu hanya meneruskan paket terenkripsi yang tidak bisa dibacanya dan jauh lebih murah daripada infrastruktur transcoding.

### Kontrak Signaling yang Harus Anda Rancang

Karena signaling tidak distandarkan, setiap implementasi menciptakan protokol kecil sendiri. Rancanglah dengan sengaja, karena state machine klien adalah cerminan dari protokol itu.

Kontrak yang layak untuk panggilan satu-lawan-satu memiliki lima fase:

1. **Presence**: pemanggil menanyakan apakah calon penerima sedang online dan menganggur. Server menjawab dengan kapabilitas atau sinyal sibuk.
2. **Invite**: pemanggil mengirim undangan berisi offer. Server mengotorisasi pasangan tersebut dan meneruskannya. Penerima kini memiliki UI panggilan masuk untuk ditindaklanjuti.
3. **Negosiasi**: penerima menerima, membuat answer, dan kedua sisi melakukan trickle kandidat ICE saat dikumpulkan. Setiap kandidat adalah pesan kecil, sehingga negosiasi selesai dalam satu atau dua detik pada jaringan bagus.
4. **Sesi aktif**: hanya lalu lintas renegosiasi dan sinyal siklus hidup (hold, perubahan status mute jika ditampilkan, perubahan jaringan) yang melewati server. Media tidak pernah lewat situ.
5. **Terminasi**: salah satu sisi mengirim hangup. Server menyiarkannya, membatalkan room, dan kedua klien melakukan teardown.

Dua detail kontraktual mudah terlewat dan mahal untuk ditambahkan belakangan. Pertama, server sebaiknya memberi identitas sesi yang meningkat monoton per panggilan sehingga pesan terlambat dari panggilan sebelumnya tidak mengotori panggilan baru. Kedua, undangan harus punya masa berlaku, karena offer yang tak terjawab dan tiba empat puluh detik kemudian menciptakan panggilan yang tidak bisa diterima secara bermakna — kredensial ICE pemanggil sudah basi.

Putuskan juga sejak awal apakah server atau pemanggil yang memilih siapa yang menawarkan. Menetapkan tepat satu pihak sebagai offerer per sesi menghilangkan kasus glare ketika kedua sisi mengirim offer bersamaan dan kedua koneksi runtuh. Aturan sederhana — pemanggil menawarkan, penerima menjawab, dan renegosiasi selalu dimulai pemanggil — cukup untuk satu-lawan-satu dan sangat menyederhanakan state machine.

### Arsitektur Menyeluruh

Diagram di bawah menunjukkan empat komponen dan lalu lintas mana yang melewati batas mana. Hanya jalur signaling yang menyentuh backend Anda; media memakai jalur peer dengan fallback ke relay.

```text
+----------------+         wss (signaling)         +---------------------+
|  Aplikasi      | <-----------------------------> |  Layanan signaling  |
|  pemanggil     |                                 |  Node.js + ws       |
+-------+--------+                                 +----------+----------+
        |                                                     |
        |  jalur media peer (SRTP, terenkripsi)               |
        |                                                     |
        |            +---------------------------+            |
        +----------> |  Jalur langsung (host/srflx) | <--------+
        |            +---------------------------+            |
        |                                                     |
        |            +---------------------------+            |
        +----------> |  Relay TURN (fallback)   | <-----------+
                     +---------------------------+      (aplikasi penerima)
```

Tiga konsekuensi praktis mengikuti bentuk itu:

- Layanan signaling cukup stateless untuk diskalakan horizontal, tetapi ia butuh penyimpanan bersama untuk keanggotaan room jika Anda menjalankan lebih dari satu instans.
- Server TURN adalah satu-satunya komponen yang melihat bandwidth berkelanjutan. Ukur kapasitasnya untuk porsi panggilan yang tidak bisa terhubung langsung, bukan untuk semua panggilan.
- Aplikasi Anda harus bisa hidup sebentar dengan socket signaling yang mati, karena panggilan yang sudah dinegosiasikan tetap berjalan meski WebSocket putus. Perlakukan socket sebagai control plane, bukan jalur media.

### Penangkapan Media dan Gerbang Izin

Masalah kualitas panggilan sering kali adalah masalah penangkapan. Putuskan constraint sebelum pengguna menekan tombol panggil, bukan setelah frame hitam pertama muncul.

- Minta `audio: true` dengan flag pemrosesan eksplisit agar platform mempertahankan echo cancellation. Mematikannya untuk "meningkatkan fidelitas" biasanya menghasilkan panggilan tak terpakai saat speaker aktif.
- Minta video pada resolusi yang wajar untuk layar ponsel. `1280x720` pada 30 fps sudah berlebih untuk satu-lawan-satu; `640x480` pada 24 fps di Android kelas bawah sering menjadi default yang lebih baik.
- Minta `facingMode: "user"` secara eksplisit dan simpan status toggle, karena sebagian perangkat Android memakai kamera belakang sebagai default.
- Minta izin lewat API platform sebelum menyentuh `getUserMedia`. Di iOS prompt kamera bersifat asinkron dan memblokir; di Android 13 ke atas izin runtime terpisah dari deklarasi manifest.

Penolakan izin adalah status kelas satu, bukan toast error. Jika mikrofon ditolak, Anda masih bisa menawarkan panggilan receive-only. Jika kamera ditolak, Anda bisa lanjut audio saja. Kodekan penurunan kualitas itu di state machine alih-alih melempar pengguna kembali ke layar utama.

### ICE, STUN, dan Mengapa TURN Tetap Dibutuhkan

ICE mengumpulkan kandidat alamat dalam tiga rasa. Kandidat host adalah IP lokal. Kandidat server-reflexive adalah alamat publik yang dipelajari dari server STUN. Kandidat relay adalah alamat pada server TURN yang meneruskan paket atas nama Anda.

Pemeriksaan konektivitas kemudian menyelidiki pasangan kandidat sesuai prioritas, dan pasangan pertama yang berhasil menang. Dalam praktiknya:

- Dua perangkat pada jaringan Wi-Fi yang sama terhubung lewat kandidat host tanpa bantuan eksternal.
- Ponsel di jaringan seluler dan laptop di rumah biasanya terhubung lewat kandidat server-reflexive, asalkan setidaknya satu sisi tidak berada di belakang symmetric NAT.
- Symmetric NAT, carrier-grade NAT, dan firewall korporat yang ketat memblokir jalur langsung. Panggilan semacam itu membutuhkan kandidat relay.

Konfigurasikan setidaknya dua server STUN dan setidaknya satu server TURN dengan transport UDP dan TCP. Transport TCP penting pada jaringan yang memblokir UDP sepenuhnya, yang umum di hotel dan sebagian jaringan perusahaan. Kredensial TURN yang dikirim layanan signaling saat setup panggilan lebih baik daripada kredensial statis yang tertanam di aplikasi, karena kredensial statis akan berakhir di bundle yang bisa didekompilasi dan disalahgunakan.

Perhatikan waktu pengumpulan. Pada jaringan buruk, menunggu semua kandidat dapat menambah beberapa detik sebelum frame pertama. Lebih baik melakukan trickle kandidat saat tiba dan membiarkan koneksi berhasil pada pasangan pertama yang bekerja, daripada memblokir sampai `icegatheringstate === "complete"`.

### State Machine untuk Sesi Panggilan

Layar yang dikendalikan flag boolean menghasilkan status mustahil: `isCalling && isConnected && hasRemoteStream` bernilai benar semua pada saat yang sama, dengan tombol hangup yang tidak melakukan apa pun. Gantilah flag itu dengan mesin status eksplisit.

Status di bawah mencakup kasus yang berguna tanpa mengarang kasus fiktif. Setiap transisi dipicu oleh pesan signaling, event ICE, atau aksi pengguna.

```text
idle
  | mulai panggilan / undangan masuk
  v
permission_pending
  | diizinkan                      | ditolak
  v                                v
connecting                      failed
  | ice connected                  | ice gagal / timeout
  v                                v
connected  <--- reconnecting ---  failed
  | hangup / hangup dari lawan
  v
ended  ---> idle
```

Dua aturan membuat mesin ini layak repot. Pertama, setiap status punya himpunan input legal yang jelas; apa pun di luar itu dicatat dan diabaikan, yang justru merupakan perilaku yang Anda inginkan ketika kandidat ICE terlambat tiba setelah hangup. Kedua, `ended` bersifat terminal untuk identitas sesi tertentu, sehingga UI tidak dapat menghidupkan kembali panggilan mati ketika pesan basi masuk.

Jaga mesin tetap murni: fungsi reducer dari `(state, event)` ke `state`, dengan efek samping dilakukan di luarnya. Itu membuat tabel transisi dapat diuji unit tanpa perangkat, satu-satunya cara realistis menguji perilaku panggilan di CI.

### Siklus Hidup, Gangguan, dan Perubahan Jaringan

Panggilan mobile terganggu terus-menerus, dan setiap gangguan punya respons yang berbeda.

- **Aplikasi ke background**: iOS menangguhkan JavaScript tak lama setelah background. Panggilan yang harus bertahan perlu CallKit (atau connection service di Android) plus push notification untuk membangunkan aplikasi. Kehilangan panggilan secara diam lebih baik daripada crash, jadi jeda pratinjau dan biarkan sesi audio berlanjut jika platform mengizinkan.
- **Gangguan oleh panggilan telepon atau asisten suara**: sesi audio dinonaktifkan. Dengarkan event session interruption, tampilkan status jeda, dan lanjutkan penangkapan saat gangguan berakhir.
- **Perubahan jaringan**: dengarkan transisi konektivitas. Ketika jalur berubah, ICE restart adalah pemulihan termurah. Mulai pengumpulan ulang, kirim offer baru, dan pertahankan peer connection yang sama.
- **Kembali ke foreground setelah penangguhan**: verifikasi peer connection masih dalam status `connected`. Jika tidak, coba satu siklus penyambungan ulang dengan ICE restart sebelum menyatakan gagal.

Timeout tidak opsional. Pemanggil yang menawarkan lalu tidak mendengar apa pun sebaiknya menyerah setelah sekitar tiga puluh detik. Penerima dengan panggilan masuk tak terjawab sebaiknya berhenti berdering pada jadwal yang sama. Tanpa timer eksplisit Anda mewarisi apa pun yang dilakukan sistem operasi, yang biasanya membiarkan UI dalam status berdering tanpa batas.

### Skala Melampaui Satu-Lawan-Satu dengan SFU

Mesh peer-to-peer yang dijelaskan di sini berhenti berguna pada dua peserta. Dengan empat peserta, mesh memerlukan enam stream unggahan, yang tidak bisa ditanggung radio ponsel.

Ketika butuh panggilan grup, sisipkan Selective Forwarding Unit. Setiap klien lalu memelihara satu peer connection ke SFU, dan SFU meneruskan stream terpilih tanpa encoding ulang. Kontrak signaling Anda hampir tidak berubah: server menjadi penanggung jawab melacak siapa yang ada di room dan memberi tahu setiap klien track mana yang harus dilanggan. Perubahan di klien adalah Anda melakukan renegosiasi dengan SFU alih-alih dengan satu peer.

Migrasi lebih mudah jika Anda mempertahankan dua properti sejak hari pertama: state machine memperlakukan media jarak jauh sebagai himpunan track alih-alih satu stream, dan pesan signaling dialamatkan ke sesi alih-alih ke orang.

## Contoh Kode

### Setup Proyek dan Dependency Native

Library ini membawa kode native, sehingga rebuild diperlukan setelah instalasi. Pengguna Expo membutuhkan development build; Expo Go tidak dapat memuat modul native sembarang.

```bash
npm install react-native-webrtc
npx pod-install
```

Pastikan modul native teresolusi sebelum menulis kode panggilan. Satu baris pengecekan di entry point aplikasi menghemat satu jam debugging objek yang undefined tanpa pesan.

```typescript
import { mediaDevices } from 'react-native-webrtc';

export async function assertWebRTCReady(): Promise<boolean> {
  if (!mediaDevices || typeof mediaDevices.getUserMedia !== 'function') {
    console.warn('Modul native WebRTC tidak tersedia. Lakukan rebuild aplikasi.');
    return false;
  }
  const devices = await mediaDevices.enumerateDevices();
  return devices.some((device) => device.kind === 'videoinput');
}
```

### Konfigurasi Izin iOS dan Android

iOS mewajibkan usage description, jika tidak panggilan gagal pada prompt izin tanpa pesan berguna. Tambahkan kedua key, dan buat teksnya cukup spesifik agar lolos review.

```xml
<key>NSCameraUsageDescription</key>
<string>Akses kamera diperlukan untuk panggilan video.</string>
<key>NSMicrophoneUsageDescription</key>
<string>Akses mikrofon diperlukan untuk panggilan suara dan video.</string>
```

Android memerlukan deklarasi manifest plus permintaan runtime. Manifest mencakup permukaan saat instalasi; permintaan runtime adalah yang benar-benar dilihat pengguna.

```xml
<uses-permission android:name="android.permission.CAMERA" />
<uses-permission android:name="android.permission.RECORD_AUDIO" />
<uses-permission android:name="android.permission.MODIFY_AUDIO_SETTINGS" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

Minta lewat API platform dan bercabang berdasarkan izin parsial. Fungsi di bawah mengembalikan objek kapabilitas alih-alih boolean, karena panggilan audio saja adalah bentuk degradasi yang sah.

```typescript
import { PermissionsAndroid, Platform } from 'react-native';

type Capabilities = { canSendAudio: boolean; canSendVideo: boolean };

export async function requestCallCapabilities(): Promise<Capabilities> {
  if (Platform.OS === 'ios') {
    const { mediaDevices } = require('react-native-webrtc');
    const stream = await mediaDevices.getUserMedia({ audio: true, video: true });
    const hasVideo = stream.getVideoTracks().length > 0;
    stream.getTracks().forEach((track: { stop: () => void }) => track.stop());
    return { canSendAudio: true, canSendVideo: hasVideo };
  }

  const result = await PermissionsAndroid.requestMultiple([
    PermissionsAndroid.PERMISSIONS.CAMERA,
    PermissionsAndroid.PERMISSIONS.RECORD_AUDIO,
  ]);

  return {
    canSendAudio: result[PermissionsAndroid.PERMISSIONS.RECORD_AUDIO] === 'granted',
    canSendVideo: result[PermissionsAndroid.PERMISSIONS.CAMERA] === 'granted',
  };
}
```

### Server Signaling dengan Keanggotaan Room

Server di bawah melakukan tiga hal: mengautentikasi socket, memastikan paling banyak dua peserta masuk ke satu panggilan, dan meneruskan payload buram di dalam panggilan itu. Ia sengaja tidak mem-parsing SDP; memperlakukan session description sebagai blob buram menjaga server tetap kecil dan menghindari keterikatan pada perubahan codec.

```typescript
import { WebSocketServer, WebSocket } from 'ws';
import { randomUUID } from 'node:crypto';

type Client = { socket: WebSocket; userId: string; callId?: string };

const clients = new Map<string, Client>();
const calls = new Map<string, Set<string>>();

export function startSignalingServer(port: number) {
  const wss = new WebSocketServer({ port });

  wss.on('connection', (socket, request) => {
    const userId = new URL(request.url ?? '/', 'http://localhost').searchParams.get('user');
    if (!userId) {
      socket.close(4401, 'missing user');
      return;
    }

    clients.set(userId, { socket, userId });

    socket.on('message', (raw) => {
      let message: { type: string; callId?: string; to?: string; payload?: unknown };
      try {
        message = JSON.parse(raw.toString());
      } catch {
        socket.send(JSON.stringify({ type: 'error', reason: 'malformed' }));
        return;
      }

      const client = clients.get(userId);
      if (!client) return;

      if (message.type === 'call:invite') {
        if (!message.callId || !message.to) return;
        const members = calls.get(message.callId) ?? new Set<string>();
        if (members.size >= 2) {
          socket.send(JSON.stringify({ type: 'call:busy', callId: message.callId }));
          return;
        }
        members.add(userId);
        members.add(message.to);
        calls.set(message.callId, members);
        client.callId = message.callId;
        relay(message.to, { ...message, from: userId, callId: message.callId });
        return;
      }

      if (message.type === 'call:signal') {
        const members = message.callId ? calls.get(message.callId) : undefined;
        if (!members || !members.has(userId)) {
          socket.send(JSON.stringify({ type: 'error', reason: 'not a member' }));
          return;
        }
        const target = message.to ?? [...members].find((member) => member !== userId);
        if (target) relay(target, { ...message, from: userId });
        return;
      }

      if (message.type === 'call:hangup' && message.callId) {
        const members = calls.get(message.callId);
        members?.forEach((member) => {
          relay(member, { type: 'call:hangup', callId: message.callId, from: userId });
          clients.get(member)!.callId = undefined;
        });
        calls.delete(message.callId);
      }
    });

    socket.on('close', () => {
      clients.delete(userId);
      const callId = calls.size ? [...calls.entries()].find(([, set]) => set.has(userId))?.[0] : undefined;
      if (callId) {
        calls.get(callId)?.forEach((member) => {
          if (member !== userId) {
            relay(member, { type: 'call:hangup', callId, reason: 'peer_disconnected' });
            clients.get(member)!.callId = undefined;
          }
        });
        calls.delete(callId);
      }
    });
  });

  function relay(to: string, message: Record<string, unknown>) {
    const target = clients.get(to);
    if (target && target.socket.readyState === WebSocket.OPEN) {
      target.socket.send(JSON.stringify(message));
    }
  }
}
```

Properti penting di sini adalah otorisasi sebelum relay, batas keanggotaan yang keras, dan handler close yang mengubah socket putus menjadi hangup bersih bagi peserta lain. Di produksi, tambahkan verifikasi token saat handshake dan heartbeat ping, karena jaringan mobile meninggalkan socket setengah terbuka.

### Modul Call Manager

Modul ini memiliki peer connection, stream lokal, dan socket signaling. Ia mengekspos permukaan kecil: mulai, jawab, toggle mute, toggle kamera, hangup. Semua yang dipancarkannya adalah event yang dapat dikonsumsi reducer UI.

```typescript
import {
  RTCPeerConnection,
  RTCIceCandidate,
  RTCSessionDescription,
  mediaDevices,
  MediaStream,
} from 'react-native-webrtc';

export type CallEvent =
  | { type: 'connected' }
  | { type: 'remote-stream'; stream: MediaStream }
  | { type: 'failed'; reason: string }
  | { type: 'ended' };

const ICE_SERVERS = [
  { urls: 'stun:stun.l.google.com:19302' },
  { urls: 'stun:stun1.l.google.com:19302' },
  { urls: 'turn:turn.example.com:3478?transport=udp', username: 'temp', credential: 'temp' },
  { urls: 'turn:turn.example.com:3478?transport=tcp', username: 'temp', credential: 'temp' },
];

export class CallManager {
  private peer?: RTCPeerConnection;
  private localStream?: MediaStream;
  private socket?: WebSocket;
  private pendingCandidates: RTCIceCandidate[] = [];

  constructor(private readonly emit: (event: CallEvent) => void) {}

  async prepareMedia(withVideo: boolean): Promise<MediaStream> {
    this.localStream = await mediaDevices.getUserMedia({
      audio: { echoCancellation: true, noiseSuppression: true, autoGainControl: true },
      video: withVideo ? { width: 1280, height: 720, frameRate: 30, facingMode: 'user' } : false,
    });
    return this.localStream;
  }

  private createPeer(socket: WebSocket, callId: string): RTCPeerConnection {
    const peer = new RTCPeerConnection({ iceServers: ICE_SERVERS, iceCandidatePoolSize: 2 });

    peer.onicecandidate = (event) => {
      if (event.candidate) {
        socket.send(
          JSON.stringify({
            type: 'call:signal',
            callId,
            payload: { kind: 'candidate', candidate: event.candidate.toJSON() },
          }),
        );
      }
    };

    peer.onconnectionstatechange = () => {
      if (peer.connectionState === 'connected') this.emit({ type: 'connected' });
      if (peer.connectionState === 'failed') this.emit({ type: 'failed', reason: 'ice_failed' });
      if (peer.connectionState === 'closed') this.emit({ type: 'ended' });
    };

    peer.ontrack = (event) => {
      const stream = event.streams[0] ?? new MediaStream([event.track]);
      this.emit({ type: 'remote-stream', stream });
    };

    this.localStream?.getTracks().forEach((track) => peer.addTrack(track, this.localStream!));
    this.peer = peer;
    return peer;
  }
}
```

Dua detail pada potongan itu menanggung sebagian besar keandalan. Pemasangan track terjadi sebelum offer dibuat, sehingga session description mengiklankan arah media yang benar. Dan kandidat diproyeksikan dengan `toJSON()` sebelum serialisasi, karena objek kandidat mentah memuat handle native yang tidak bertahan melewati putaran JSON.

Negosiasi itu sendiri adalah fungsi pendek, tetapi pemisahan offerer/answerer harus dipatuhi.

```typescript
export async function placeCall(
  manager: CallManager,
  socket: WebSocket,
  calleeId: string,
): Promise<string> {
  const callId = `${Date.now()}-${Math.random().toString(36).slice(2, 8)}`;
  const peer = (manager as unknown as { createPeer: Function }).createPeer(socket, callId);
  const offer = await peer.createOffer({});
  await peer.setLocalDescription(offer);
  socket.send(
    JSON.stringify({
      type: 'call:invite',
      callId,
      to: calleeId,
      payload: { kind: 'offer', sdp: offer.sdp, type: offer.type },
    }),
  );
  return callId;
}

export async function acceptCall(
  peer: RTCPeerConnection,
  socket: WebSocket,
  callId: string,
  offerSdp: string,
): Promise<void> {
  await peer.setRemoteDescription(new RTCSessionDescription({ type: 'offer', sdp: offerSdp }));
  const answer = await peer.createAnswer({});
  await peer.setLocalDescription(answer);
  socket.send(
    JSON.stringify({
      type: 'call:signal',
      callId,
      payload: { kind: 'answer', sdp: answer.sdp, type: answer.type },
    }),
  );
}
```

Kandidat yang tiba sebelum remote description di-set akan melempar error jika langsung diterapkan. Buffer dulu dan kosongkan setelah `setRemoteDescription` selesai; ini penyebab paling umum panggilan yang berhasil di jaringan cepat namun gagal di jaringan lambat.

```typescript
export async function flushCandidates(
  peer: RTCPeerConnection,
  queue: RTCIceCandidate[],
): Promise<void> {
  for (const candidate of queue.splice(0)) {
    try {
      await peer.addIceCandidate(candidate);
    } catch (error) {
      console.warn('Kandidat ICE basi diabaikan', error);
    }
  }
}
```

### Layar Panggilan

Layar dirender murni dari status. Tidak ada komponen yang memutuskan apakah stream ada; ia menerima stream atau tidak.

```typescript
import React, { useEffect, useReducer, useRef } from 'react';
import { View, Text, Pressable, StyleSheet } from 'react-native';
import { RTCView, MediaStream } from 'react-native-webrtc';

type State =
  | { phase: 'idle' }
  | { phase: 'permission' }
  | { phase: 'connecting' }
  | { phase: 'connected'; remote: MediaStream }
  | { phase: 'failed'; reason: string }
  | { phase: 'ended' };

type Action =
  | { type: 'permission' }
  | { type: 'connecting' }
  | { type: 'connected'; remote: MediaStream }
  | { type: 'failed'; reason: string }
  | { type: 'ended' };

function reducer(state: State, action: Action): State {
  if (state.phase === 'ended') return state;
  switch (action.type) {
    case 'permission':
      return state.phase === 'idle' ? { phase: 'permission' } : state;
    case 'connecting':
      return state.phase === 'permission' ? { phase: 'connecting' } : state;
    case 'connected':
      return state.phase === 'connecting' || state.phase === 'failed'
        ? { phase: 'connected', remote: action.remote }
        : state;
    case 'failed':
      return { phase: 'failed', reason: action.reason };
    case 'ended':
      return { phase: 'ended' };
    default:
      return state;
  }
}

export function CallScreen({ local, hangup }: { local: MediaStream; hangup: () => void }) {
  const [state, dispatch] = useReducer(reducer, { phase: 'idle' });
  const localStream = useRef(local);

  useEffect(() => {
    if (localStream.current && state.phase === 'idle') dispatch({ type: 'permission' });
  }, [state.phase]);

  const status = {
    idle: 'Menyiapkan kamera',
    permission: 'Meminta izin',
    connecting: 'Menyambungkan',
    connected: 'Dalam panggilan',
    failed: `Panggilan gagal: ${'reason' in state ? state.reason : ''}`,
    ended: 'Panggilan berakhir',
  }[state.phase];

  return (
    <View style={styles.root}>
      {state.phase === 'connected' ? (
        <RTCView streamURL={state.remote.toURL()} style={styles.remote} objectFit="cover" />
      ) : (
        <View style={styles.placeholder}>
          <Text style={styles.status}>{status}</Text>
        </View>
      )}
      <RTCView
        streamURL={localStream.current.toURL()}
        style={styles.local}
        objectFit="cover"
        mirror
        zOrder={1}
      />
      <Pressable style={styles.hangup} onPress={hangup} accessibilityLabel="Akhiri panggilan">
        <Text style={styles.hangupText}>Akhiri</Text>
      </Pressable>
    </View>
  );
}

const styles = StyleSheet.create({
  root: { flex: 1, backgroundColor: '#0F172A' },
  remote: { flex: 1 },
  placeholder: { flex: 1, alignItems: 'center', justifyContent: 'center' },
  status: { color: '#E2E8F0', fontSize: 16 },
  local: { position: 'absolute', top: 48, right: 16, width: 120, height: 160, borderRadius: 12 },
  hangup: { position: 'absolute', bottom: 40, alignSelf: 'center', backgroundColor: '#DC2626', paddingHorizontal: 28, paddingVertical: 14, borderRadius: 999 },
  hangupText: { color: '#FFFFFF', fontWeight: '600' },
});
```

Biarkan reducer menerima `connected` dari `failed` dengan sengaja: panggilan yang gagal ICE pada satu jalur sering berhasil setelah ICE restart, dan memaksa UI kembali ke `idle` membuang sesi yang sebenarnya masih bisa diselamatkan. Sifat terminal hanya ada pada `ended`.

### Teardown dan Pembersihan Sumber Daya

Pembersihan adalah tempat indikator kamera tersangkut. Setiap track harus dihentikan, peer connection ditutup, dan referensi dibersihkan, dalam urutan itu, tepat sekali.

```typescript
export function terminateCall(
  peer: RTCPeerConnection | undefined,
  localStream: MediaStream | undefined,
  socket: WebSocket | undefined,
  callId: string | undefined,
): void {
  localStream?.getTracks().forEach((track) => {
    track.stop();
    track.enabled = false;
  });

  if (peer) {
    peer.getSenders().forEach((sender) => {
      if (sender.track) sender.track.stop();
    });
    peer.onicecandidate = null;
    peer.ontrack = null;
    peer.onconnectionstatechange = null;
    peer.close();
  }

  if (socket && socket.readyState === WebSocket.OPEN && callId) {
    socket.send(JSON.stringify({ type: 'call:hangup', callId }));
  }
}
```

Panggil dari tiga tempat dan tidak dari tempat lain: handler hangup, pesan hangup dari lawan, dan efek unmount layar. Memanggilnya dua kali tidak berbahaya karena penghentian track bersifat idempoten dan iterasi sender pada peer connection yang tertutup menghasilkan himpunan kosong, tetapi memanggilnya nol kali membiarkan mikrofon hidup, yang langsung disadari pengguna.

## Insight Penting

- **Signaling adalah protokol Anda, jadi tuliskan spesifikasinya.** Dokumen singkat berisi tipe pesan, aturan offerer, identitas sesi, dan masa berlaku undangan mencegah sebagian besar bug kelas fitur ini. Menganggapnya detail implementasi membuat tiap klien tumbuh dengan interpretasi yang sedikit berbeda.
- **Buffer kandidat ICE sampai remote description ada.** Menerapkan kandidat terlalu dini melempar error di Android dan gagal diam-diam di iOS, dan gejalanya — panggilan hanya gagal di jaringan lambat — mudah salah didiagnosis sebagai masalah server.
- **Konfigurasikan TURN dengan UDP dan TCP sejak hari pertama.** Tanpa kandidat relay, sebagian panggilan produksi tidak pernah tersambung, dan kegagalannya tidak terlihat saat Anda menguji di jaringan kantor sendiri.
- **Modelkan status panggilan sebagai mesin, bukan boolean.** Flag berlipat menjadi kombinasi mustahil dan membuat logika hangup bergantung pada urutan render. Reducer yang mengabaikan transisi ilegal lebih aman sekaligus bisa diuji tanpa perangkat.
- **Socket setengah terbuka normal di mobile.** Tambahkan heartbeat dan perlakukan socket close sebagai hangup implisit, jika tidak peserta lain menunggu pada panggilan senyap tanpa batas.
- **Selalu hentikan media track saat teardown.** Menutup peer connection tidak melepaskan kamera di semua platform. Enumerasi track stream lokal dan hentikan satu per satu secara eksplisit.
- **Jangan menaruh kredensial TURN berumur panjang di bundle aplikasi.** Biarkan layanan signaling menerbitkan kredensial berumur pendek saat setup panggilan agar build yang bocor tidak dipakai pihak ketiga sebagai relay gratis.
- **Uji pada dua perangkat nyata di dua jaringan berbeda.** Emulator dan satu jaringan Wi-Fi hanya menguji jalur termudah dalam seluruh matriks kandidat dan akan menyembunyikan semua bug relay, firewall, dan siklus hidup yang sebenarnya Anda rilis.

## Langkah Berikutnya

- Tambahkan push notification dan CallKit atau connection service Android agar panggilan dapat berdering dan bertahan di background.
- Tambahkan kebijakan ICE restart yang bereaksi pada event perubahan jaringan alih-alih menunggu koneksi gagal.
- Perkenalkan SFU (Mediasoup, Janus, atau LiveKit) ketika panggilan grup menjadi kebutuhan, dengan tetap mempertahankan kontrak signaling dan state machine.
- Tambahkan screen sharing dengan menambahkan video track dari sumber tangkapan dan melakukan renegosiasi pada peer connection yang sama.
- Rujuk cheat sheet keamanan React Native untuk certificate pinning dan penyimpanan token sesi yang aman, serta silabus platform engineering untuk menstrukturkan kode ini sebagai modul yang dapat dipakai ulang lintas aplikasi.

## Kesimpulan

Anda kini memiliki jalur panggilan satu-lawan-satu yang lengkap: penangkapan native yang dijaga izin yang benar, layanan signaling yang mengotorisasi dan meneruskan tanpa menyentuh media, peer connection dengan ICE trickling dan fallback relay, state machine eksplisit yang menjadi sumber render UI, serta rutinitas teardown yang benar-benar melepaskan perangkat keras.

Sisa pekerjaannya bersifat operasional, bukan konseptual. Instrumentasikan alasan kegagalan koneksi, pantau penggunaan relay sebagai sinyal biaya dan kualitas, dan uji matriks kandidat secara sengaja. Tim yang memperlakukan panggilan video sebagai fitur yang diukur — bukan demo yang dinyatakan selesai — adalah tim yang panggilannya tersambung pada percobaan pertama ketika pengguna berada di Wi-Fi hotel dengan ponsel yang baru saja menerima panggilan telepon.
