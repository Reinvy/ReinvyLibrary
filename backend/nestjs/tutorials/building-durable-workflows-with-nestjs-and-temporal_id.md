---
title: "Membangun Workflow Durable dengan NestJS dan Temporal"
description: "Tutorial praktik untuk menjalankan proses bisnis berumur panjang dan tahan kegagalan dengan NestJS dan Temporal: batas workflow dan activity, kode workflow yang deterministik, desain retry dan kompensasi, persetujuan manusia lewat signal, worker terpisah, serta pengujian time-skipping."
category: "backend"
technology: "nestjs"
difficulty: "advanced"
type: "tutorial"
locale: "id"
---

# Membangun Workflow Durable dengan NestJS dan Temporal

## Ringkasan

Tutorial ini menambahkan durable execution ke backend NestJS dengan memindahkan proses berumur panjang dari request handler ke workflow Temporal. Anda akan menyambungkan SDK Temporal ke sistem modul NestJS, memisahkan orkestrasi dari efek samping melalui batas workflow dan activity, merancang retry, timeout, serta kompensasi untuk proses fulfillment pesanan, mengekspos persetujuan lewat signal dan query, menjalankan worker sebagai proses NestJS tersendiri, dan menguji seluruh alur dengan test environment yang melakukan time skipping sehingga timer persetujuan 24 jam selesai dalam hitungan milidetik.

## Target Audiens

- Backend engineer yang sudah membangun API NestJS dengan module, DI, provider, dan guard.
- Developer yang request handler-nya sudah dipenuhi loop retry, kolom status, dan cron pembersih untuk proses bisnis bertahap.
- Platform engineer yang sedang memilih antara job queue dan workflow engine durable untuk layanan baru.

## Prasyarat

- Pemahaman NestJS (module, dependency injection, controller, lifecycle hook).
- TypeScript yang kuat, termasuk interface, generic, dan decorator.
- Node.js 20 atau lebih baru serta Docker untuk server Temporal lokal.
- Familiar dengan queue atau background job (BullMQ, SQS, atau sejenisnya) dan semantik pengiriman at-least-once.

## Tujuan Pembelajaran

Setelah menyelesaikan tutorial ini, Anda akan dapat:

- Menjelaskan mengapa request scope HTTP dan job queue sederhana tidak bisa memiliki proses yang berlangsung berjam-jam atau menunggu keputusan manusia.
- Menentukan batas workflow dan activity sehingga orkestrasi tetap deterministik dan efek samping tetap bisa di-retry.
- Menyambungkan client Temporal ke NestJS dengan manajemen lifecycle yang benar, serta menjalankan worker sebagai application context NestJS terpisah.
- Merancang retry policy, timeout, heartbeat, dan activity idempoten untuk panggilan eksternal.
- Mengimplementasikan kompensasi (saga) di dalam workflow, bukan menebarnya ke seluruh service.
- Menerima persetujuan manusia dan mengekspos progres lewat signal, query, dan workflow update.
- Menguji workflow secara deterministik dengan test environment yang melakukan time skipping, dan menguji activity dengan unit test biasa.

## Konteks dan Motivasi

Request handler adalah tempat terburuk untuk menyimpan proses bisnis yang harus tetap hidup. Koneksi HTTP punya timeout, load balancer mendaur ulang instance, dan deploy tengah malam memutus pekerjaan yang sedang berjalan. Jalan pintas yang biasa dipakai adalah menyimpan kolom `status`, menambah loop retry, lalu menjadwalkan cron yang mencari baris macet. Desain itu bertahan sampai prosesnya punya lima langkah, tiga penyedia eksternal, refund yang harus menyusul pembayaran gagal, dan persetujuan account manager yang baru datang dua hari kemudian. Pada titik itu state machine-nya hidup di `if` yang tersebar, dan tidak ada yang bisa menjawab "apa yang sebenarnya terjadi pada pesanan 4812?" tanpa membaca log.

Temporal mengambil pendekatan berbeda. Alih-alih menyimpan transisi state, Anda menulis kode sekuensial biasa, dan platform mencatat event yang dihasilkan kode tersebut. Ketika prosesnya crash, worker memutar ulang event itu terhadap kode Anda dan melanjutkan tepat dari titik terakhir. Workflow adalah bagian yang durable; efek samping dipisahkan ke activity yang di-retry oleh platform. NestJS dan Temporal saling melengkapi: NestJS memegang permukaan API, konfigurasi, validasi, dan dependency injection, sementara Temporal memegang eksekusi panjang — asalkan Anda menghormati satu aturan yang membuat durabilitas mungkin, yaitu kode workflow harus deterministik.

## Konten Inti

### Mengapa Request Handler Tidak Bisa Memiliki Proses Panjang

Setiap request HTTP punya tenggat. Gateway memutus koneksi pada tiga puluh atau enam puluh detik, client melakukan retry, dan retry dengan write database yang mutable menghasilkan tagihan ganda atau pengiriman ganda. Masalahnya bukan pada tenggatnya, melainkan pada fakta bahwa request itulah yang membawa *orkestrasi* proses yang umurnya lebih panjang.

Tiga jalan pintas standar masing-masing punya lubang:

- **Kolom status plus cron penyapu** — state machine menjadi implisit di dalam data. Setiap transisi baru menambah cabang di penyapu, dan penyapu yang berjalan bersamaan butuh advisory lock agar tidak bekerja dua kali.
- **Job queue (BullMQ, SQS)** — menyelesaikan penundaan, bukan orkestrasi. Queue memberi satu unit kerja yang di-retry; ia tidak tahu bahwa langkah tiga gagal setelah langkah satu dan dua berhasil, dan tidak tahu cara membatalkannya.
- **Service saga in-process** — berjalan sampai prosesnya mati. Tanpa event log yang durable, saga yang crash di tengah jalan hilang begitu saja.

Engine durable execution seperti Temporal menyimpan orkestrasi itu sendiri dalam jurnal. Kode Anda dijalankan berulang, tetapi urutan event yang sudah terjadi tidak; setiap percobaan baru membaca jurnal, memutar ulang keputusan, lalu menjalankan satu langkah lagi. Itulah sebabnya workflow bisa tidur tiga puluh hari, menunggu manusia, atau melewati sepuluh deploy tanpa satu pun jalur kode "recovery".

### Workflow Versus Activity: Pemisahan yang Membeli Durabilitas

Aplikasi Temporal punya dua jenis kode:

- **Workflow** — orkestrasi: urutan, percabangan, timer, menunggu signal. Kode ini harus deterministik karena diputar ulang dari history.
- **Activity** — satu unit efek samping: menagih kartu, memanggil API kurir, menulis ke database, mengirim email. Activity tidak diputar ulang; ia di-retry secara mandiri dan bisa berjalan lebih dari sekali.

Aturan praktisnya: keputusan ada di workflow, interaksi ada di activity. Sebuah activity sebaiknya cukup besar agar bermakna ("otorisasi pembayaran") dan cukup kecil agar bisa di-retry ("tagih sekali", bukan "penuhi pesanan"). Apa pun yang berbicara dengan dunia luar — HTTP, SQL, file system, jam, angka acak — masuk ke activity, dan setiap activity yang mengubah state eksternal wajib idempoten, karena platform akan me-retry-nya dan jaminan pengirimannya adalah at-least-once.

Jaga orkestrasinya tetap terbaca. Workflow yang berupa daftar langkah dengan penanganan error eksplisit adalah inti dari seluruh latihan ini; kalau workflow mulai memanggil method repository atau menyusun SQL, batasnya sudah terlewati.

### Menyambungkan SDK ke Modul NestJS

SDK TypeScript Temporal menyediakan client, worker, dan library sisi workflow yang harus di-bundle terpisah dari aplikasi utama. Pada codebase NestJS, tata letak yang bersih adalah:

- `src/temporal/` — koneksi client dan service provider tipis yang memiliki lifecycle-nya.
- `src/workflows/` — fungsi workflow serta definisi signal dan query bersama. Folder ini tidak boleh mengimpor NestJS, driver database, atau built-in Node, karena kode workflow berjalan di sandbox yang dibatasi.
- `src/activities/` — provider NestJS yang bisa di-inject, mengimplementasikan fungsi activity dan mendelegasikan ke service asli Anda.
- `src/contracts/` — interface TypeScript biasa untuk input dan output, diimpor kedua sisi dengan type-only import.

Lifecycle hook NestJS cocok dipakai: buka koneksi gRPC di `onModuleInit`, tutup di `onModuleDestroy`. Koneksi yang dipegang singleton provider dipakai ulang antar request, dan itu memang yang Anda mau, karena setiap koneksi adalah channel gRPC dan membuatnya per request hanya membuang resource.

Worker sengaja *tidak* menjadi bagian proses HTTP. Menjalankannya di dalam container API berarti deploy rolling mematikan activity yang sedang jalan, dan penskalaan worker jadi terikat pada penskalaan API. Application context NestJS tersendiri (`NestFactory.createApplicationContext`) menyalakan container DI tanpa HTTP server dan memungkinkan provider yang sama — database, HTTP client, konfigurasi — dipakai ulang oleh worker.

### Aturan Determinisme yang Dipaksakan Sandbox Workflow

Kode workflow berjalan di VM JavaScript tanpa API Node. Tidak ada `fs`, tidak ada `net`, tidak ada `process.env`, tidak ada `crypto.randomBytes`, dan tidak ada timer sungguhan. Saat replay, platform menjalankan ulang fungsi Anda dari awal sambil memberikan hasil yang sudah tercatat; jika kode mengambil cabang berbeda dari yang dulu, replay gagal dengan error nondeterminism.

Aturan yang mengikuti dari hal ini:

- Baca waktu saat ini dari API workflow (`sleep`, atau timestamp yang dikirim sebagai input atau dikembalikan activity), jangan dari `Date.now()` atau `new Date()`.
- Ambil nilai acak dari helper `uuid4()` yang aman di sandbox, atau lebih baik, buat ID di dalam activity lalu kembalikan.
- Jangan memutasi state tingkat modul atau membaca environment variable saat modul dimuat. Apa pun yang bervariasi harus datang sebagai input.
- Deklarasikan signal, query, dan timer dengan helper bertipe (`defineSignal`, `defineQuery`, `condition`, `sleep`), bukan primitif mentah.
- Saat mengubah logika workflow di produksi, lindungi perubahan dengan helper versioning (`patched`, `deprecatePatch`) agar eksekusi yang sudah berjalan bisa memutar ulang cabang lama sementara eksekusi baru memakai jalur baru.

Satu aturan praktis lagi: file workflow sebaiknya hanya mengimpor file workflow lain, interface kontrak, serta `@temporalio/workflow` dan `@temporalio/common`. SDK membundel file itu dengan webpack sebelum menjalankannya, dan satu impor NestJS yang nyasar berubah menjadi error bundling yang membingungkan.

### Retry, Timeout, dan Efek Samping Idempoten

Retry policy Temporal diekspresikan per proxy activity dan mencakup knob yang biasa dipakai: interval awal, koefisien backoff, interval maksimum, jumlah percobaan maksimum, dan daftar tipe error yang tidak boleh di-retry. Dua timeout yang paling penting:

- `startToCloseTimeout` — berapa lama satu percobaan boleh berjalan. Jaga ketat; activity yang menggantung menahan slot worker.
- `heartbeatTimeout` — berapa lama platform menunggu di antara heartbeat sebelum menganggap percobaan mati dan me-retry di tempat lain.

Activity panjang sebaiknya memanggil `Context.current().heartbeat(details)` di dalam loop-nya, agar worker yang crash terdeteksi cepat dan detail progresnya muncul di UI. Pembatalan juga datang lewat konteks activity: periksa `Context.current().cancelled` di antara potongan pekerjaan dan berhenti dengan rapi.

Retry hanya aman bila efek sampingnya idempoten. Dua teknik yang andal adalah idempotency key bisnis (banyak penyedia pembayaran menerimanya dan mengembalikan hasil pertama saat dipanggil ulang) serta unique constraint di database Anda sendiri, misalnya tabel `payments(order_id, idempotency_key)` di mana insert duplikat mengembalikan baris yang sudah ada alih-alih menagih dua kali. Lempar `ApplicationFailure.nonRetryable(...)` untuk error yang tidak akan pernah berhasil — kartu ditolak, alamat tidak valid, 422 dari penyedia — supaya workflow bisa menanganinya segera daripada menghabiskan retry selama satu jam.

### Kompensasi, Bukan Rollback

Sistem terdistribusi tidak punya transaksi, yang ada operasi pembatalan. Ketika langkah keempat gagal setelah langkah satu sampai tiga berhasil, workflow harus mengirim aksi kompensasi dalam urutan terbalik: refund pembayaran, lepas reservasi stok, tandai lead sebagai batal.

Rancang kompensasi dengan kehati-hatian yang sama seperti jalur maju:

- **Catat apa yang benar-benar terjadi.** Satu boolean atau ID per langkah yang selesai, agar kompensasi tidak mencoba membatalkan langkah yang sudah gagal sebelum berbuat apa-apa.
- **Kompensasi juga activity.** Ia bisa gagal dan harus di-retry; bungkus setiap panggilan kompensasi sehingga satu kegagalan tidak melewati sisanya.
- **Kegagalan kompensasi butuh operator.** Jika refund terus gagal setelah budget retry habis, tandai workflow sebagai butuh perhatian, kirim alert, dan biarkan manusia menyelesaikannya. Kompensasi best-effort yang diam adalah cara uang menghilang.
- **Jangan berkompensasi di dalam activity.** Activity yang mereservasi stok lalu, saat error, mencoba me-refund pembayaran sudah menduplikasi logika orkestrasi dan kehilangan riwayat kegagalannya sendiri.

Kompensasi bukan rollback sejati, dan mengatakan itu di dokumen desain mencegah ekspektasi keliru: email yang sudah terkirim tidak bisa ditarik kembali, jadi urutkan langkah maju berdasarkan reversibilitas — reservasi dan otorisasi dulu sebelum mengirim barang dan memberi notifikasi.

### Human-in-the-Loop dengan Signal, Query, dan Update

Signal adalah pesan asinkron ke workflow yang sedang berjalan. Workflow mendaftarkan handler dengan `setHandler(signalDefinition, handler)`, dan client mana pun yang punya workflow ID bisa mengirim `handle.signal(...)`. Handler harus sinkron dan tanpa efek samping — ia hanya memutasi state lokal — lalu workflow terbangun dari penantian `condition()`.

Query membaca state workflow tanpa menambah history. Handler `defineQuery` mengembalikan snapshot (status saat ini, siapa yang menyetujui, langkah mana yang sedang jalan), sehingga endpoint status menjadi sepele dan — berbeda dari kolom status di database — selalu konsisten dengan posisi workflow sebenarnya.

Update adalah padanan query untuk sisi tulis: ia menjalankan handler dengan validasi dan mengembalikan hasil ke pemanggil, sehingga API bisa menjawab "diterima" atau "ditolak" alih-alih menembakkan signal ke ruang hampa. Gunakan signal bila fire-and-forget cukup, dan update atau pengecekan query bila pemanggil butuh jawaban.

Dua detail praktis: `condition(predicate, timeout)` mengembalikan `false` saat timeout bukan melempar exception, jadi selalu periksa nilai kembaliannya; dan penantian tanpa timeout di dalam workflow bisa membiarkan eksekusi terbuka selama retention policy mengizinkan — itu wajar untuk persetujuan, tetapi harus jadi keputusan produk yang eksplisit.

### Timer, Scheduler, dan Loop Tanpa Batas

`await sleep('30 days')` di dalam workflow adalah timer durable: worker tidak menahan thread atau koneksi, dan timer bertahan melewati restart karena tersimpan di event history. Ini menggantikan pola "buat cron job per pengguna" sepenuhnya.

Untuk proses berulang ada dua bentuk. **Schedule** dibuat sekali lewat client (`client.schedule.create`) dengan ekspresi cron dan workflow yang akan dijalankan; ia menangani run yang tumpang tindih serta pause/resume. Workflow yang berulang tanpa henti sebaiknya memakai `continueAsNew` di akhir tiap iterasi untuk mereset ukuran history, dengan parameter iterasi berikutnya sebagai input baru. Workflow yang history-nya tumbuh tanpa batas pada akhirnya menabrak limit event di server, dan `continueAsNew` adalah jalan keluar yang terdokumentasi.

Workflow ID butuh perhatian yang sama seperti primary key database. Memakai ID deterministik dari entitas bisnis (`order-fulfillment-4812`) membuat start workflow menjadi idempoten saat dipadukan dengan conflict policy, dan membuat workflow bisa dijangkau service lain tanpa menyimpan run ID.

### Worker Terpisah dan Graceful Shutdown

Worker melakukan polling ke task queue dan mengeksekusi workflow task maupun activity task. Atur konkurensi dengan `maxConcurrentActivityTaskExecutions` dan `maxConcurrentWorkflowTaskExecutions`, dan ingat bahwa activity bersifat I/O-bound: batas atas yang berguna bergantung pada connection pool sama besarnya dengan CPU.

Urutan shutdown penting. Panggil `worker.shutdown()` lebih dulu — ia berhenti polling dan membiarkan activity yang sedang jalan selesai — lalu tutup koneksi Temporal, terakhir application context NestJS agar pool database ikut kosong. Jika proses dibunuh sebelum shutdown selesai, itu masih dapat diterima: platform mengirim ulang pekerjaan yang belum selesai, dan itulah sebabnya activity wajib idempoten.

Worker juga sebaiknya diverifikasi bersama kode yang dijalankannya. Deploy worker dengan logika workflow berubah sementara worker lama masih polling task queue yang sama bisa memicu error replay di worker lama; worker versioning Temporal menyelesaikannya dengan merutekan eksekusi baru ke build ID. Tim yang lebih sederhana menghindari masalah ini dengan menguras worker lama dan memakai guard `patched` selama transisi.

### Menguji Workflow Durable

Test environment dari `@temporalio/testing` menjalankan server Temporal lokal dengan time skipping. Timer dan timeout `condition` selesai seketika saat workflow idle, sehingga tes yang menguji jendela persetujuan tujuh hari selesai dalam milidetik. Anda membuat environment sekali per test suite, membuat worker dengan bundle workflow dan objek activity stub, lalu mengemudikan workflow melalui API client sungguhan: mulai, kirim signal, tunggu hasil.

Uji pada dua level:

- **Activity** adalah provider NestJS biasa. Unit test dengan repository dan HTTP client yang di-mock, termasuk cabang idempotensi (panggilan kedua dengan key sama mengembalikan hasil pertama).
- **Workflow** diuji terhadap activity stub dengan Jest mock. Pastikan urutan dan jalur kompensasi: ketika pembayaran gagal, apakah stok dilepas, dan apakah pengiriman tidak pernah dibuat?

Jaga tes workflow tetap fokus pada keputusan orkestrasi, bukan detail internal. Kalau tes workflow butuh database, kemungkinan batasnya salah tempat.

### Mengoperasikan Cluster di Produksi

Menjalankan Temporal sungguhan berarti beberapa keputusan operasional:

- **Namespace dan retention** — berapa lama history workflow yang selesai disimpan. Retention pendek menjaga penyimpanan kecil; nilai audit dari history menuntut angka yang dipilih dengan sadar.
- **Backlog task queue** — metrik schedule-to-start latency adalah sinyal paling awal bahwa worker kurang; pasang alert sebelum pengguna merasakan timeout.
- **Visibility** — search attribute kustom (tenant, order ID, status) membuat eksekusi bisa dicari, dan atribut itu harus diisi saat workflow dimulai.
- **Siapa pemilik database** — server self-hosted menyimpan ke PostgreSQL, MySQL, atau Cassandra, sedangkan Temporal Cloud menghilangkan tanggung jawab itu dengan harga per aksi. Bagaimanapun, konfigurasi namespace dan retention tetap milik Anda.

## Contoh Kode

### Struktur Proyek

```text
backend/
  src/
    app.module.ts
    orders/
      orders.controller.ts
      orders.module.ts
      orders.service.ts
    temporal/
      temporal.module.ts
      temporal-client.service.ts
    contracts/
      order.contracts.ts
    workflows/
      index.ts
      order-fulfillment.workflow.ts
    activities/
      order.activities.ts
    main.ts
    worker.ts
  test/
    order-fulfillment.workflow.spec.ts
```

### Memasang Dependensi dan Menjalankan Server Lokal

```bash
npm install @temporalio/client @temporalio/worker @temporalio/workflow \
  @temporalio/activity @temporalio/common

# Dependensi dev untuk test environment dengan time skipping
npm install -D @temporalio/testing

# Server lokal dengan web UI di http://localhost:8233
docker run --rm -p 7233:7233 -p 8233:8233 \
  temporalio/auto-setup:1.25

# Atau, jika CLI sudah terpasang:
temporal server start-dev
```

### Mendeklarasikan Kontrak Workflow

```typescript
// src/contracts/order.contracts.ts
export interface OrderItem {
  sku: string;
  quantity: number;
}

export interface OrderInput {
  orderId: string;
  customerId: string;
  items: OrderItem[];
  amountCents: number;
  currency: string;
}

export type OrderStatus =
  | 'awaiting_approval'
  | 'reserving'
  | 'charging'
  | 'shipping'
  | 'fulfilled'
  | 'timed_out'
  | 'compensating'
  | 'compensated'
  | 'cancelled';

export interface FulfillmentResult {
  orderId: string;
  outcome: 'fulfilled' | 'cancelled' | 'expired';
  shipmentId?: string;
}

export interface OrderActivities {
  reserveInventory(input: { orderId: string; items: OrderItem[] }): Promise<{ reservationId: string }>;
  releaseInventory(input: { reservationId: string }): Promise<void>;
  chargePayment(input: {
    orderId: string;
    amountCents: number;
    currency: string;
    idempotencyKey: string;
  }): Promise<{ paymentId: string }>;
  refundPayment(input: { orderId: string; paymentId: string; idempotencyKey: string }): Promise<void>;
  createShipment(input: { orderId: string; reservationId: string }): Promise<{ shipmentId: string }>;
  notifyOperator(input: { orderId: string; reason: string }): Promise<void>;
}
```

### Service Client Temporal untuk NestJS

```typescript
// src/temporal/temporal-client.service.ts
import { Injectable, Logger, OnModuleDestroy, OnModuleInit } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import { Client, Connection } from '@temporalio/client';

@Injectable()
export class TemporalClientService implements OnModuleInit, OnModuleDestroy {
  private readonly logger = new Logger(TemporalClientService.name);
  private connection?: Connection;
  private temporalClient?: Client;

  constructor(private readonly config: ConfigService) {}

  async onModuleInit(): Promise<void> {
    this.connection = await Connection.connect({
      address: this.config.getOrThrow<string>('TEMPORAL_ADDRESS'),
    });
    this.temporalClient = new Client({
      connection: this.connection,
      namespace: this.config.get<string>('TEMPORAL_NAMESPACE', 'default'),
    });
    this.logger.log('Temporal client connected');
  }

  get client(): Client {
    if (!this.temporalClient) {
      throw new Error('TemporalClientService accessed before onModuleInit completed');
    }
    return this.temporalClient;
  }

  async onModuleDestroy(): Promise<void> {
    await this.connection?.close();
    this.logger.log('Temporal connection closed');
  }
}
```

```typescript
// src/temporal/temporal.module.ts
import { Global, Module } from '@nestjs/common';
import { TemporalClientService } from './temporal-client.service';

@Global()
@Module({
  providers: [TemporalClientService],
  exports: [TemporalClientService],
})
export class TemporalModule {}
```

### Workflow Fulfillment Pesanan

```typescript
// src/workflows/order-fulfillment.workflow.ts
import { ApplicationFailure } from '@temporalio/common';
import {
  condition,
  defineQuery,
  defineSignal,
  proxyActivities,
  setHandler,
  workflowInfo,
} from '@temporalio/workflow';
import type {
  FulfillmentResult,
  OrderActivities,
  OrderInput,
  OrderStatus,
} from '../contracts/order.contracts';

export const approveOrderSignal = defineSignal<[string]>('approveOrder');
export const cancelOrderSignal = defineSignal<[string]>('cancelOrder');
export const orderStatusQuery = defineQuery<OrderStatus>('orderStatus');

interface WorkflowState {
  status: OrderStatus;
  approvedBy?: string;
  reservationId?: string;
  paymentId?: string;
  shipmentId?: string;
}

export async function orderFulfillmentWorkflow(
  input: OrderInput,
): Promise<FulfillmentResult> {
  const {
    reserveInventory,
    releaseInventory,
    chargePayment,
    refundPayment,
    createShipment,
    notifyOperator,
  } = proxyActivities<OrderActivities>({
    startToCloseTimeout: '2 minutes',
    heartbeatTimeout: '30 seconds',
    retry: {
      initialInterval: '1s',
      backoffCoefficient: 2,
      maximumInterval: '1 minute',
      maximumAttempts: 5,
      nonRetryableErrorTypes: ['InvalidOrderError'],
    },
  });

  const state: WorkflowState = { status: 'awaiting_approval' };

  setHandler(approveOrderSignal, (approver: string) => {
    state.approvedBy = approver;
  });
  setHandler(cancelOrderSignal, (reason: string) => {
    state.status = 'cancelled';
    state.approvedBy = state.approvedBy ?? `cancelled: ${reason}`;
  });
  setHandler(orderStatusQuery, () => state.status);

  // Tunggu keputusan operator, tapi jangan selamanya.
  const decided = await condition(
    () => state.status === 'cancelled' || state.approvedBy !== undefined,
    '24 hours',
  );

  if (state.status === 'cancelled') {
    return { orderId: input.orderId, outcome: 'cancelled' };
  }

  if (!decided) {
    state.status = 'timed_out';
    await notifyOperator({
      orderId: input.orderId,
      reason: 'Approval window expired without a decision',
    });
    return { orderId: input.orderId, outcome: 'expired' };
  }

  state.status = 'reserving';
  const reservation = await reserveInventory({
    orderId: input.orderId,
    items: input.items,
  });
  state.reservationId = reservation.reservationId;

  try {
    state.status = 'charging';
    const payment = await chargePayment({
      orderId: input.orderId,
      amountCents: input.amountCents,
      currency: input.currency,
      idempotencyKey: `charge:${input.orderId}`,
    });
    state.paymentId = payment.paymentId;

    state.status = 'shipping';
    const shipment = await createShipment({
      orderId: input.orderId,
      reservationId: reservation.reservationId,
    });
    state.shipmentId = shipment.shipmentId;
    state.status = 'fulfilled';

    return {
      orderId: input.orderId,
      outcome: 'fulfilled',
      shipmentId: shipment.shipmentId,
    };
  } catch (error) {
    state.status = 'compensating';

    // Batalkan hanya yang benar-benar terjadi, dari yang terbaru, dan jangan
    // biarkan satu kompensasi yang gagal melewati sisanya.
    if (state.paymentId) {
      await refundPayment({
        orderId: input.orderId,
        paymentId: state.paymentId,
        idempotencyKey: `refund:${input.orderId}`,
      }).catch(() => undefined);
    }

    if (state.reservationId) {
      await releaseInventory({ reservationId: state.reservationId }).catch(() => undefined);
    }

    state.status = 'compensated';
    await notifyOperator({
      orderId: input.orderId,
      reason: `Fulfillment failed at ${workflowInfo().workflowId}: ${(error as Error).message}`,
    });

    throw ApplicationFailure.nonRetryable(
      `Order ${input.orderId} failed after compensation`,
      'FulfillmentFailed',
    );
  }
}
```

```typescript
// src/workflows/index.ts
export * from './order-fulfillment.workflow';
```

### Provider Activity dengan Heartbeat dan Idempotensi

```typescript
// src/activities/order.activities.ts
import { Injectable, Logger } from '@nestjs/common';
import { Context } from '@temporalio/activity';
import { ApplicationFailure } from '@temporalio/common';
import type { OrderActivities } from '../contracts/order.contracts';
import { InventoryService } from '../orders/inventory.service';
import { PaymentsClient } from '../orders/payments.client';
import { ShippingClient } from '../orders/shipping.client';

@Injectable()
export class OrderActivitiesService implements OrderActivities {
  private readonly logger = new Logger(OrderActivitiesService.name);

  constructor(
    private readonly inventory: InventoryService,
    private readonly payments: PaymentsClient,
    private readonly shipping: ShippingClient,
  ) {}

  async reserveInventory(input: { orderId: string; items: { sku: string; quantity: number }[] }) {
    const ctx = Context.current();
    const reservationId = await this.inventory.reserve(input.orderId, input.items, {
      onProgress: (sku: string) => ctx.heartbeat({ sku }),
    });
    return { reservationId };
  }

  async releaseInventory(input: { reservationId: string }): Promise<void> {
    // Idempoten di sisi inventory: melepas dua kali tidak berefek.
    await this.inventory.release(input.reservationId);
  }

  async chargePayment(input: {
    orderId: string;
    amountCents: number;
    currency: string;
    idempotencyKey: string;
  }): Promise<{ paymentId: string }> {
    const existing = await this.payments.findByIdempotencyKey(input.idempotencyKey);
    if (existing) {
      return { paymentId: existing.paymentId };
    }

    try {
      const charge = await this.payments.authorize({
        amountCents: input.amountCents,
        currency: input.currency,
        idempotencyKey: input.idempotencyKey,
      });
      return { paymentId: charge.paymentId };
    } catch (error) {
      if ((error as { httpStatus?: number }).httpStatus === 422) {
        throw ApplicationFailure.nonRetryable(
          `Payment rejected for order ${input.orderId}`,
          'PaymentRejected',
        );
      }
      throw error;
    }
  }

  async refundPayment(input: {
    orderId: string;
    paymentId: string;
    idempotencyKey: string;
  }): Promise<void> {
    await this.payments.refund({
      paymentId: input.paymentId,
      idempotencyKey: input.idempotencyKey,
    });
  }

  async createShipment(input: { orderId: string; reservationId: string }) {
    const shipment = await this.shipping.create({
      orderId: input.orderId,
      reservationId: input.reservationId,
    });
    return { shipmentId: shipment.shipmentId };
  }

  async notifyOperator(input: { orderId: string; reason: string }): Promise<void> {
    this.logger.warn(`Operator attention required for ${input.orderId}: ${input.reason}`);
  }
}
```

### Bootstrap Proses Worker

```typescript
// src/worker.module.ts
import { Module } from '@nestjs/common';
import { ConfigModule } from '@nestjs/config';
import { OrderActivitiesService } from './activities/order.activities';
import { InventoryService } from './orders/inventory.service';
import { PaymentsClient } from './orders/payments.client';
import { ShippingClient } from './orders/shipping.client';

@Module({
  imports: [ConfigModule.forRoot({ isGlobal: true })],
  providers: [OrderActivitiesService, InventoryService, PaymentsClient, ShippingClient],
})
export class WorkerModule {}
```

```typescript
// src/worker.ts
import 'reflect-metadata';
import { NestFactory } from '@nestjs/core';
import { ConfigService } from '@nestjs/config';
import { NativeConnection, Worker } from '@temporalio/worker';
import { OrderActivitiesService } from './activities/order.activities';
import { WorkerModule } from './worker.module';

async function bootstrap(): Promise<void> {
  const app = await NestFactory.createApplicationContext(WorkerModule);
  const config = app.get(ConfigService);

  const connection = await NativeConnection.connect({
    address: config.getOrThrow<string>('TEMPORAL_ADDRESS'),
  });

  const worker = await Worker.create({
    connection,
    namespace: config.get<string>('TEMPORAL_NAMESPACE', 'default'),
    taskQueue: 'orders',
    workflowsPath: require.resolve('./workflows'),
    activities: app.get(OrderActivitiesService),
    maxConcurrentActivityTaskExecutions: 20,
    maxConcurrentWorkflowTaskExecutions: 10,
  });

  let shuttingDown = false;
  const shutdown = async (signal: string): Promise<void> => {
    if (shuttingDown) {
      return;
    }
    shuttingDown = true;
    console.log(`Received ${signal}, draining worker`);
    await worker.shutdown();
    await connection.close();
    await app.close();
  };

  process.once('SIGTERM', () => void shutdown('SIGTERM'));
  process.once('SIGINT', () => void shutdown('SIGINT'));

  await worker.run();
}

bootstrap().catch((error) => {
  console.error('Worker failed to start', error);
  process.exit(1);
});
```

### Memulai Workflow dan Mengirim Signal dari Controller

```typescript
// src/orders/orders.controller.ts
import { BadRequestException, Body, Controller, Param, Post } from '@nestjs/common';
import {
  approveOrderSignal,
  orderFulfillmentWorkflow,
  orderStatusQuery,
} from '../workflows';
import { TemporalClientService } from '../temporal/temporal-client.service';

@Controller('orders')
export class OrdersController {
  constructor(private readonly temporal: TemporalClientService) {}

  @Post(':orderId/fulfill')
  async fulfill(@Param('orderId') orderId: string, @Body() body: FulfillDto) {
    const handle = await this.temporal.client.workflow.start(orderFulfillmentWorkflow, {
      taskQueue: 'orders',
      workflowId: `order-fulfillment-${orderId}`,
      // Memulai pesanan yang sama dua kali mengembalikan eksekusi yang sudah ada.
      workflowIdConflictPolicy: 'USE_EXISTING',
      workflowExecutionTimeout: '7 days',
      args: [{ orderId, ...body }],
    });

    return { workflowId: handle.workflowId };
  }

  @Post(':orderId/approve')
  async approve(@Param('orderId') orderId: string, @Body() body: ApproveDto) {
    const handle = this.temporal.client.workflow.getHandle(`order-fulfillment-${orderId}`);

    let status: string;
    try {
      status = await handle.query(orderStatusQuery);
    } catch (error) {
      throw new BadRequestException(`No running workflow for order ${orderId}`);
    }

    if (status !== 'awaiting_approval') {
      throw new BadRequestException(`Order ${orderId} is already ${status}`);
    }

    await handle.signal(approveOrderSignal, body.approver);
    return { orderId, status: 'approved' };
  }
}
```

### Tes Workflow dengan Time Skipping

```typescript
// test/order-fulfillment.workflow.spec.ts
import { TestWorkflowEnvironment } from '@temporalio/testing';
import { Worker } from '@temporalio/worker';
import { orderFulfillmentWorkflow, approveOrderSignal } from '../src/workflows';

describe('orderFulfillmentWorkflow', () => {
  let env: TestWorkflowEnvironment;

  beforeAll(async () => {
    env = await TestWorkflowEnvironment.createLocal();
  });

  afterAll(async () => {
    await env.teardown();
  });

  function stubActivities(overrides: Record<string, jest.Mock> = {}) {
    return {
      reserveInventory: jest.fn().mockResolvedValue({ reservationId: 'res-1' }),
      releaseInventory: jest.fn().mockResolvedValue(undefined),
      chargePayment: jest.fn().mockResolvedValue({ paymentId: 'pay-1' }),
      refundPayment: jest.fn().mockResolvedValue(undefined),
      createShipment: jest.fn().mockResolvedValue({ shipmentId: 'ship-1' }),
      notifyOperator: jest.fn().mockResolvedValue(undefined),
      ...overrides,
    };
  }

  it('mengompensasi reservasi saat pembuatan pengiriman gagal', async () => {
    const activities = stubActivities({
      createShipment: jest.fn().mockRejectedValue(new Error('carrier unavailable')),
    });

    const worker = await Worker.create({
      connection: env.nativeConnection,
      taskQueue: 'test-orders',
      workflowsPath: require.resolve('../src/workflows'),
      activities,
    });

    await worker.runUntil(async () => {
      const handle = await env.client.workflow.start(orderFulfillmentWorkflow, {
        taskQueue: 'test-orders',
        workflowId: 'order-test-compensation',
        args: [
          {
            orderId: '4812',
            customerId: 'cus-9',
            items: [{ sku: 'SKU-1', quantity: 2 }],
            amountCents: 4999,
            currency: 'USD',
          },
        ],
      });

      await handle.signal(approveOrderSignal, 'ops@example.com');

      await expect(handle.result()).rejects.toThrow(/failed after compensation/);
    });

    expect(activities.refundPayment).toHaveBeenCalledTimes(1);
    expect(activities.releaseInventory).toHaveBeenCalledWith({ reservationId: 'res-1' });
    expect(activities.notifyOperator).toHaveBeenCalled();
  });

  it('kedaluwarsa saat tidak ada yang menyetujui dalam jendela persetujuan', async () => {
    const activities = stubActivities();
    const worker = await Worker.create({
      connection: env.nativeConnection,
      taskQueue: 'test-orders-timeout',
      workflowsPath: require.resolve('../src/workflows'),
      activities,
    });

    await worker.runUntil(async () => {
      const handle = await env.client.workflow.start(orderFulfillmentWorkflow, {
        taskQueue: 'test-orders-timeout',
        workflowId: 'order-test-expiry',
        args: [
          {
            orderId: '4813',
            customerId: 'cus-9',
            items: [],
            amountCents: 100,
            currency: 'USD',
          },
        ],
      });

      // Time skipping mengubah timer persetujuan 24 jam menjadi hasil instan.
      await expect(handle.result()).resolves.toMatchObject({ outcome: 'expired' });
    });

    expect(activities.reserveInventory).not.toHaveBeenCalled();
  });
});
```

## Insight Penting

- **Determinisme adalah kontrak, bukan panduan gaya.** Pembacaan jam, nilai acak, atau mutasi global di dalam workflow akan muncul kemudian sebagai kegagalan replay di produksi, sering tepat saat deploy. Kalau nilainya bisa berbeda antar eksekusi, pindahkan ke activity dan kembalikan hasilnya.
- **Idempotensi adalah harga dari retry.** Temporal me-retry sampai policy Anda berhenti, jadi setiap activity yang memutasi state butuh business key atau unique constraint. Penyedia pembayaran tanpa idempotency key adalah bau desain, bukan detail.
- **Jaga workflow tetap terbaca.** Workflow seharusnya terbaca seperti runbook: tunggu persetujuan, reservasi, tagih, kirim, dan batalkan terbalik saat gagal. Panggilan repository dan SQL masuk ke activity.
- **Periksa nilai kembalian `condition`.** `condition(predicate, timeout)` mengembalikan `false` saat timeout; mengabaikan nilai itu mengubah tenggat persetujuan yang disengaja menjadi tiket "kenapa pesanan ini macet".
- **Jalankan worker di luar proses API.** Application context tersendiri selamat dari deploy API, bisa diskalakan mandiri, dan memungkinkan Anda menguras pekerjaan alih-alih menjatuhkannya.
- **Kompensasi bukan rollback.** Urutkan langkah maju berdasarkan reversibilitas, dan buat kegagalan kompensasi berisik — kompensasi yang diam-diam menyerah adalah selisih keuangan yang menunggu ditemukan.
- **Pakai workflow ID yang deterministik.** `order-fulfillment-4812` dengan conflict policy membuat start idempoten secara gratis dan memberi setiap service handle stabil untuk signal dan query.
- **Jangan pakai workflow engine untuk satu job yang di-retry.** Queue lebih murah bila hanya ada satu langkah tanpa orkestrasi. Pilih Temporal ketika prosesnya punya beberapa langkah saling bergantung, penantian manusia, atau kompensasi.

## Langkah Berikutnya

- Baca panduan background job NestJS untuk membandingkan semantik queue dengan durable execution, terutama untuk pekerjaan fire-and-forget.
- Pelajari panduan observability dan logging NestJS untuk mengekspor metrik worker dan mengorelasikan workflow ID dengan trace request.
- Kembangkan workflow pesanan dengan child workflow per pengiriman dan Schedule untuk rekonsiliasi harian.
- Telusuri panduan microservices NestJS untuk sisi antar-service pada sistem yang sama, dengan workflow sebagai koordinator saga.

## Kesimpulan

Proses berumur panjang berhenti menjadi rapuh ketika orkestrasinya sendiri durable. Dengan menjaga kode workflow tetap deterministik dan mendorong setiap efek samping ke activity yang bisa di-inject, service NestJS memperoleh pemulihan setelah crash, retry, persetujuan manusia selama berhari-hari, dan kompensasi yang bisa ditelusuri — tanpa mengarang state machine sendiri. Semua komponennya masuk alami ke framework: sebuah module memiliki koneksi client, worker berjalan di application context sendiri, controller memulai workflow dan meneruskan signal, dan test environment memampatkan satu hari penantian menjadi satu milidetik. Mulailah dari satu proses — fulfillment pesanan, onboarding, atau alur refund — dan biarkan event history menjawab pertanyaan yang tidak pernah bisa dijawab log.
