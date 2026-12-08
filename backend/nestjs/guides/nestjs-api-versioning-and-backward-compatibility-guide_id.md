---
title: "Panduan Versioning API dan Kompatibilitas Mundur NestJS"
description: "Panduan praktis menjalankan beberapa versi API dalam satu deployment NestJS — skema versioning, DTO per versi, penandaan deprecation, dokumen OpenAPI per versi, dan proses penghentian kontrak lama secara terkendali."
category: "backend"
technology: "nestjs"
difficulty: "advanced"
type: "guide"
locale: "id"
---

# Panduan Versioning API dan Kompatibilitas Mundur NestJS

## Pendahuluan

Cepat atau lambat akan ada klien yang tidak bisa Anda ubah mengirim payload yang sudah tidak ingin diterima API Anda. Aplikasi mobile yang dirilis sembilan bulan lalu masih berjalan di versi 4.2.0, integrasi partner sudah dibekukan sejak kontrak ditandatangani, dan job batch internal dimiliki tim yang belum menyentuhnya sejak tahun lalu. Begitu Anda butuh perubahan yang breaking, Anda menyadari bahwa "API" bukan satu kontrak — ia adalah kumpulan kontrak yang disepakati pada waktu berbeda dengan klien berbeda.

NestJS menyediakan dukungan di level routing melalui `app.enableVersioning()`, dengan empat strategi: path URI (`/v2/invoices`), header request (`X-API-Version: 2`), media type (`Accept: application/vnd.acme.v2+json`), dan resolver kustom. Mekanisme itu perlu tetapi tidak cukup. Versioning menyelesaikan *ke mana router mengirim request*; kompatibilitas mundur menyelesaikan *apakah request lama masih berperilaku sama*. Tim yang mem-versioning URL-nya tetapi diam-diam mengubah perilaku `POST /v1/invoices` memiliki versioning tanpa kompatibilitas — kombinasi terburuk: dua jalur kode dan tanpa rasa aman.

Panduan ini memisahkan kedua hal tersebut lalu menghubungkannya kembali. Isinya mencakup pemilihan skema, menjaga model domain tetap satu sementara kontrak bercabang, memberi sinyal deprecation sebelum penghapusan, menerbitkan dokumentasi per versi, mengukur klien mana yang masih bergantung pada suatu versi, dan menghentikannya tanpa merusak siapa pun yang memperhatikan.

Contoh kode mengasumsikan NestJS 10+ dengan adapter Express, `class-validator` dan `class-transformer`, serta `@nestjs/swagger` untuk dokumentasi.

```text
Siklus hidup sebuah versi:

  umumkan  →  bangun paralel  →  deprecate (header + telemetri)
           →  freeze (hanya perbaikan keamanan)  →  sunset (410 Gone)  →  hapus kode

Sebagian besar tim melewati tiga langkah tengah dan langsung dari "bangun" ke "hapus".
```

## Praktik Terbaik

### 1. Pilih satu skema versioning dan terapkan ke seluruh API

Mencampur skema lebih buruk daripada memilih opsi peringkat kedua. Jika separuh API memakai path dan separuh memakai header, setiap aturan gateway, cache key, parser log, dan generator SDK butuh dua implementasi. Versioning URI adalah default yang tepat: terlihat di log dan devtools browser, mudah dirutekan di lapisan CDN dan ingress, serta mudah didokumentasikan. Versioning berbasis header dan media type bisa dibenarkan bila API sepenuhnya machine-to-machine dan Anda ingin satu URL kanonik, tetapi versinya tersembunyi dari sebagian besar tooling.

Apa pun pilihannya, konfigurasikan sekali di `main.ts` dan jangan pernah mengaktifkan strategi kedua di kemudian hari. Routing adalah infrastruktur, dan infrastruktur seharusnya membosankan.

### 2. Lakukan versioning di batas controller, tidak pernah di dalam service

Service, repository, dan entity domain tidak boleh mengetahui versi request. Begitu sebuah service menerima argumen `version`, setiap aturan bisnis memperoleh percabangan, dan percabangan itu berlipat sampai tidak ada yang bisa menalar domainnya.

Controller adalah batas penerjemahan: ia menerima DTO spesifik versi, memetakannya ke command domain yang netral versi, lalu memetakan hasil domain kembali ke response spesifik versi. Dua controller untuk dua versi tidak masalah — keduanya boleh memakai service yang sama. Satu service dengan `if (version === 1)` berserakan di dalamnya tidak boleh.

### 3. Pertahankan permukaan tanpa versi untuk endpoint infrastruktur

Health probe, readiness check, metrik, dan dokumen metadata root tidak boleh diberi versi. Kubernetes tidak tahu-menahu soal kontrak API Anda, dan mengarahkan liveness probe ke `/v2/health` berarti pada hari Anda menghapus v2, pod Anda mulai dimatikan karena alasan yang tidak berkaitan dengan kesehatannya sendiri.

Tandai controller ini dengan `version: VERSION_NEUTRAL` sehingga ia menjawab di semua path, baik klien meminta versi maupun tidak. Jaga himpunan ini kecil dan disengaja: health, readiness, penemuan versi, dan mungkin endpoint token autentikasi yang dipakai semua generasi klien.

### 4. Perlakukan DTO setiap versi sebagai kontrak yang independen

Memakai ulang satu DTO di dua versi adalah cara paling umum sebuah breaking change bocor ke belakang. Seseorang menambah field wajib, menandai field terhapus, atau memperketat validasi — dan tiba-tiba kontrak v1 berubah padahal tidak ada file v2 yang disentuh.

Beri setiap versi kelas DTO sendiri di folder sendiri. Duplikasi di antara keduanya adalah fitur: ia membuat perbedaan eksplisit dan mudah di-review. Ketika DTO v1 dan v2 benar-benar identik, keduanya tetap akan menyimpang, dan kelas bersama mengubah penyimpangan itu menjadi insiden alih-alih sebuah diff.

### 5. Terjemahkan antara kontrak dan domain di lapisan pemetaan

Pertahankan tepat satu representasi untuk setiap konsep di domain, dan biarkan adapter versi yang menerjemahkan. Inilah yang membuat dukungan multi-versi terjangkau: jumlah versi API tumbuh linear sementara logika bisnis tetap konstan.

Satu fungsi pemetaan atau `InvoicePresenter` khusus per versi sudah cukup. Hindari keajaiban framework yang menyerialisasi entity secara langsung — `@Expose()` dan `@Exclude()` dari `class-transformer` yang dipasang pada entity akan mengikat model persistensi Anda ke kontrak publik, dan ikatan itu bertahan melewati setiap refactor.

### 6. Deprecate dengan lantang, hapus dengan tenang, berbasis data

Deprecation adalah masalah komunikasi, bukan masalah kode. Klien hanya bermigrasi ketika mereka diberi tahu, berulang kali, dan ketika migrasi lebih mudah daripada bertahan. Tiga sinyal bekerja bersama:

- Header response pada setiap response versi yang deprecated: `Deprecation: true`, `Sunset: <tanggal HTTP>`, dan header `Link` yang menunjuk ke dokumentasi penerus.
- Entri changelog dengan tanggal sunset, diterbitkan saat versi masuk deprecation — bukan saat dihapus.
- Telemetri yang memberi tahu tepatnya konsumen mana yang masih memanggil versi tersebut, sehingga panggilan terakhir sebelum sunset merupakan percakapan, bukan kejutan.

Umumkan tanggal sunset saat Anda mengumumkan penerus versi. Deprecation tanpa tanggal hanyalah permintaan; deprecation dengan tanggal adalah rencana.

### 7. Layani semua versi yang didukung dari satu deployment

Branch-per-versi dan environment-per-versi gagal dengan cara yang sama: branch lama berhenti menerima perbaikan keamanan dan pembaruan dependensi, dan setelah enam bulan ia menjalankan framework yang tidak di-patch. Versioning NestJS ada supaya satu binary bisa menjawab beberapa kontrak.

Gunakan feature flag atau konfigurasi untuk perilaku yang berbeda antar versi, bukan pipeline deployment terpisah. Jika suatu versi benar-benar butuh infrastruktur berbeda — skema database berbeda, queue berbeda — itu biasanya tanda bahwa "versi" tersebut sebenarnya produk terpisah.

### 8. Hasilkan dokumen OpenAPI per versi, bukan per aplikasi

Satu dokumen gabungan yang mencantumkan `/v1/invoices` dan `/v2/invoices` sebagai path tak berhubungan secara teknis akurat dan praktis tidak berguna: generator SDK menghasilkan dua klien tanpa relasi, dan pembaca tidak bisa tahu field mana yang di-rename.

Terbitkan dokumen per versi di route masing-masing (`/docs/v1`, `/docs/v2`) plus satu indeks kecil yang menautkan keduanya dan menyebutkan status dukungan setiap versi. Konsumen yang berintegrasi hari ini seharusnya mendarat di dokumen versi terkini tanpa harus menalar soal path.

### 9. Uji matriks versi di CI, bukan hanya versi terkini

Bug kompatibilitas adalah regresi pada kontrak *lama*, jadi pengujian terhadap versi baru secara konstruksi tidak bisa menangkapnya. Setiap versi yang didukung butuh smoke suite yang memastikan kontrak publiknya: status code, nama field, tipe field, dan envelope error.

Jalankan suite untuk semua versi yang didukung pada setiap pull request yang menyentuh permukaan API. Ketika sebuah versi masuk deprecation, suite-nya menyempit ke kontrak yang didokumentasikan; ketika masuk freeze, ia hanya berjalan di branch rilis.

### 10. Rencanakan tanggal penghentian saat versi dirilis

Versi tanpa rencana penghentian akan menjadi permanen, dan versi permanen adalah cara sebuah API menumpuk tujuh endpoint paralel untuk satu konsep. Saat Anda me-merge PR yang memperkenalkan v2, deskripsi PR yang sama seharusnya menyatakan jendela sunset yang dituju untuk v1.

Penghentian adalah urutan langkah, bukan saklar: freeze (hanya perbaikan keamanan), lalu kembalikan `410 Gone` dengan tautan ke penerus selagi kode masih ada, lalu hapus kode setelah masa tenggang. Fase `410` inilah yang memisahkan penghentian profesional dari outage yang ditemukan klien pukul tiga pagi.

## Langkah Implementasi

### Langkah 1: Aktifkan versioning URI global dengan default yang aman

Aktifkan versioning sekali, di file bootstrap, sebelum route apa pun terdaftar. Menetapkan `defaultVersion` berarti route tanpa versi yang sudah ada tetap bekerja selama Anda memigrasikan controller, alih-alih mengembalikan 404 begitu versioning diaktifkan.

```typescript
// src/main.ts
import { NestFactory } from '@nestjs/core';
import { ValidationPipe, VersioningType } from '@nestjs/common';
import { AppModule } from './app.module';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  app.enableVersioning({
    type: VersioningType.URI,
    defaultVersion: '1',
    prefix: 'v',
  });

  app.useGlobalPipes(
    new ValidationPipe({
      whitelist: true,
      forbidNonWhitelisted: true,
      transform: true,
    }),
  );

  await app.listen(3000);
}

bootstrap();
```

Dengan konfigurasi ini, controller yang dideklarasikan `version: '2'` menjawab di `/v2/...`, dan apa pun tanpa versi eksplisit menjawab di `/v1/...`. Pastikan prefix-nya sesuai log sebelum menulis lebih banyak controller — `prefix: 'v'` adalah default, tetapi prefix kustom diam-diam mengubah setiap URL yang didokumentasikan.

### Langkah 2: Deklarasikan versi di level controller dan route

Tetapkan versi pada controller ketika seluruh resource berpindah bersama, yang merupakan kasus umum. Gunakan `@Version()` di level route hanya untuk endpoint yang benar-benar bercabang lebih awal daripada sisa resource.

```typescript
// src/invoices/v1/invoices.controller.ts
import { Controller, Get, Param, Query } from '@nestjs/common';
import { InvoicesService } from '../invoices.service';
import { InvoiceQueryV1Dto } from './dto/invoice-query.v1.dto';
import { InvoiceV1Presenter } from './invoice.v1.presenter';

@Controller({ path: 'invoices', version: '1' })
export class InvoicesV1Controller {
  constructor(
    private readonly invoices: InvoicesService,
    private readonly presenter: InvoiceV1Presenter,
  ) {}

  @Get()
  async list(@Query() query: InvoiceQueryV1Dto) {
    const page = await this.invoices.list(query.toDomainFilter());
    return page.items.map((invoice) => this.presenter.toJson(invoice));
  }

  @Get(':id')
  async findOne(@Param('id') id: string) {
    return this.presenter.toJson(await this.invoices.getById(id));
  }
}
```

```typescript
// src/invoices/v2/invoices.controller.ts
import { Controller, Get } from '@nestjs/common';
import { InvoicesService } from '../invoices.service';
import { InvoiceV2Presenter } from './invoice.v2.presenter';

@Controller({ path: 'invoices', version: '2' })
export class InvoicesV2Controller {
  constructor(
    private readonly invoices: InvoicesService,
    private readonly presenter: InvoiceV2Presenter,
  ) {}

  @Get()
  async list() {
    const page = await this.invoices.list({ status: 'open' });
    return {
      data: page.items.map((invoice) => this.presenter.toJson(invoice)),
      meta: { cursor: page.nextCursor, hasMore: page.hasMore },
    };
  }
}
```

Kedua controller menyuntikkan `InvoicesService` yang sama. Perbedaan antar versi sepenuhnya berada di DTO dan presenter — persis batas yang seharusnya memikulnya.

### Langkah 3: Pisahkan DTO per versi sambil mempertahankan satu model domain

Setiap versi mendapat DTO request sendiri dengan aturan validasinya sendiri. Objek filter domain bersifat netral versi, sehingga service tidak pernah melihat bentuk spesifik versi.

```typescript
// src/invoices/v1/dto/invoice-query.v1.dto.ts
import { IsIn, IsOptional, IsString } from 'class-validator';
import { InvoiceFilter } from '../../invoice.filter';

export class InvoiceQueryV1Dto {
  @IsOptional()
  @IsIn(['draft', 'open', 'paid', 'void'])
  status?: 'draft' | 'open' | 'paid' | 'void';

  @IsOptional()
  @IsString()
  page?: string;

  toDomainFilter(): InvoiceFilter {
    return {
      statuses: this.status ? [this.status] : [],
      cursor: this.page,
      limit: 25,
    };
  }
}
```

```typescript
// src/invoices/v2/dto/invoice-query.v2.dto.ts
import { IsArray, IsIn, IsOptional, IsString } from 'class-validator';
import { InvoiceFilter } from '../../invoice.filter';

export class InvoiceQueryV2Dto {
  @IsOptional()
  @IsArray()
  @IsIn(['draft', 'open', 'paid', 'void'], { each: true })
  status?: Array<'draft' | 'open' | 'paid' | 'void'>;

  @IsOptional()
  @IsString()
  cursor?: string;

  toDomainFilter(): InvoiceFilter {
    return {
      statuses: this.status ?? [],
      cursor: this.cursor,
      limit: 50,
    };
  }
}
```

v2 mengganti `page` dengan cursor dan menerima beberapa status sekaligus. Tidak ada dari perubahan itu yang menyentuh `InvoiceService.list()`, dan perilaku v1 dengan status tunggal serta paging offset tetap terjaga persis seperti sebelumnya.

### Langkah 4: Pastikan endpoint netral terjangkau dari semua versi

Daftarkan controller operasional sebagai `VERSION_NEUTRAL`. Mereka menjawab di `/health` maupun `/v1/health`, sehingga probe tidak perlu tahu versi API yang sedang berlaku.

```typescript
// src/health/health.controller.ts
import { Controller, Get, VERSION_NEUTRAL } from '@nestjs/common';

@Controller({ path: 'health', version: VERSION_NEUTRAL })
export class HealthController {
  @Get()
  check() {
    return { status: 'ok', version: process.env.API_VERSION ?? 'development' };
  }
}
```

Jaga himpunan ini benar-benar kecil. Health, readiness, dan dokumen penemuan versi biasanya cukup; apa pun yang dipanggil klien untuk alasan bisnis termasuk ke dalam sebuah versi.

### Langkah 5: Tambahkan header deprecation dan sunset lewat middleware

Baca versi dari path request dan pasang header standar pada setiap response dari versi yang deprecated. Melakukannya di middleware menjamin cakupan — controller yang ditambahkan kemudian tidak bisa lupa.

```typescript
// src/versioning/version-deprecation.middleware.ts
import { Injectable, NestMiddleware } from '@nestjs/common';
import { NextFunction, Request, Response } from 'express';

const SUNSET_DATES: Record<string, string> = {
  '1': 'Wed, 31 Dec 2026 23:59:59 GMT',
};

@Injectable()
export class VersionDeprecationMiddleware implements NestMiddleware {
  use(req: Request, res: Response, next: NextFunction) {
    const match = /^\/v(\d+)(?:\/|$)/.exec(req.originalUrl);
    const version = match?.[1];
    const sunset = version ? SUNSET_DATES[version] : undefined;

    if (sunset) {
      res.setHeader('Deprecation', 'true');
      res.setHeader('Sunset', sunset);
      res.setHeader('Link', '</docs/v2>; rel="successor-version"');
    }

    next();
  }
}
```

```typescript
// src/app.module.ts
import { MiddlewareConsumer, Module, NestModule } from '@nestjs/common';
import { VersionDeprecationMiddleware } from './versioning/version-deprecation.middleware';

@Module({
  providers: [VersionDeprecationMiddleware],
})
export class AppModule implements NestModule {
  configure(consumer: MiddlewareConsumer) {
    consumer.apply(VersionDeprecationMiddleware).forRoutes('*');
  }
}
```

Sekarang verifikasi headernya pada request nyata alih-alih mengasumsikan middleware berjalan:

```bash
curl -sI http://localhost:3000/v1/invoices | grep -Ei "deprecation|sunset|link"
```

### Langkah 6: Dokumentasikan setiap versi secara terpisah

Hasilkan satu dokumen OpenAPI lalu pisahkan berdasarkan prefix path, sehingga setiap versi mendapat halaman untuk pembaca dan URL yang bisa dikonsumsi generator SDK secara independen.

```typescript
// src/docs/openapi.ts
import { INestApplication } from '@nestjs/common';
import { DocumentBuilder, OpenApiObject, SwaggerModule } from '@nestjs/swagger';

export function setupVersionedDocs(app: INestApplication, versions: string[]) {
  const config = new DocumentBuilder()
    .setTitle('Invoices API')
    .setVersion('2.0.0')
    .addBearerAuth()
    .build();

  const document = SwaggerModule.createDocument(app, config);

  for (const version of versions) {
    const prefix = `/${version}/`;
    const paths = Object.fromEntries(
      Object.entries(document.paths).filter(([path]) => path.startsWith(prefix)),
    );

    const scoped: OpenApiObject = { ...document, paths };
    SwaggerModule.setup(`docs/${version}`, app, scoped, {
      jsonDocumentUrl: `docs/${version}/openapi.json`,
    });
  }
}
```

Panggil setelah `enableVersioning()`:

```typescript
// src/main.ts (lanjutan)
setupVersionedDocs(app, ['v1', 'v2']);
```

Setiap dokumen kini hanya memuat endpoint-nya sendiri. Tambahkan halaman indeks singkat yang mencantumkan keduanya beserta status dukungannya, supaya integrator baru langsung mulai di v2 tanpa membaca changelog.

### Langkah 7: Ukur penggunaan versi nyata sebelum menghapus apa pun

Hitung request per versi, per konsumen, dan per route. Menebak klien mana yang masih memakai v1 adalah cara sebuah sunset berubah menjadi insiden.

```typescript
// src/versioning/version-usage.middleware.ts
import { Injectable, NestMiddleware } from '@nestjs/common';
import { NextFunction, Request, Response } from 'express';
import { MetricsService } from '../metrics/metrics.service';

@Injectable()
export class VersionUsageMiddleware implements NestMiddleware {
  constructor(private readonly metrics: MetricsService) {}

  use(req: Request, res: Response, next: NextFunction) {
    const version = /^\/v(\d+)(?:\/|$)/.exec(req.originalUrl)?.[1] ?? 'unversioned';
    const consumer = (req.header('x-client-id') ?? 'unknown').slice(0, 64);

    res.on('finish', () => {
      this.metrics.increment('api_requests_total', {
        version,
        consumer,
        status: String(res.statusCode),
      });
    });

    next();
  }
}
```

Kueri metrik tersebut per versi dan per konsumen sebelum setiap langkah urutan penghentian. Versi dengan nol request selama tiga puluh hari berturut-turut adalah kandidat aman; versi dengan satu pemanggil sebesar 2% trafik adalah percakapan dengan tim tertentu.

### Langkah 8: Cakup matriks versi di CI

Jalankan contract suite sekali per versi yang didukung. Parameterkan base URL supaya satu suite mencakup semuanya alih-alih memelihara folder tes paralel.

```typescript
// test/contract.e2e-spec.ts
import { INestApplication } from '@nestjs/common';
import { Test } from '@nestjs/testing';
import request from 'supertest';
import { AppModule } from '../src/app.module';

const VERSION = process.env.API_VERSION ?? 'v2';

describe(`invoices contract (${VERSION})`, () => {
  let app: INestApplication;

  beforeAll(async () => {
    const moduleRef = await Test.createTestingModule({ imports: [AppModule] }).compile();
    app = moduleRef.createNestApplication();
    await app.init();
  });

  afterAll(async () => {
    await app.close();
  });

  it('lists invoices with the documented envelope', async () => {
    const response = await request(app.getHttpServer())
      .get(`/${VERSION}/invoices`)
      .expect(200);

    if (VERSION === 'v1') {
      expect(Array.isArray(response.body)).toBe(true);
    } else {
      expect(response.body).toHaveProperty('data');
      expect(response.body).toHaveProperty('meta.hasMore');
    }
  });
});
```

```bash
for version in v1 v2; do
  API_VERSION="$version" npm run test:e2e -- --runInBand
done
```

Cabang v1 pada asersi itu adalah contract test yang melindungi klien lama: ia gagal begitu ada orang "merapikan" envelope response.

### Langkah 9: Hentikan sebuah versi melalui urutan terkendali

Lewati fase-fase secara berurutan, dan biarkan data — bukan pengingat kalender — yang memutuskan kapan setiap fase boleh maju.

```text
Fase 1  Deprecate   header response + entri changelog + tanggal sunset diterbitkan
Fase 2  Freeze      tanpa pekerjaan fitur; hanya perbaikan keamanan dan kebenaran
Fase 3  410 Gone    kembalikan 410 dengan Link ke penerus, kode masih ter-deploy
Fase 4  Keep alive  30 hari paparan 410 dengan telemetri siapa yang masih memanggil
Fase 5  Remove      hapus controller, DTO, presenter, dan contract suite
```

```typescript
// src/invoices/v1/invoices-v1-retired.guard.ts
import { CanActivate, ExecutionContext, GoneException, Injectable } from '@nestjs/common';

@Injectable()
export class RetiredVersionGuard implements CanActivate {
  canActivate(context: ExecutionContext): boolean {
    const response = context.switchToHttp().getResponse();
    response.setHeader('Link', '</docs/v2>; rel="successor-version"');
    throw new GoneException('API v1 was retired on 2026-12-31. Migrate to /v2.');
  }
}
```

Pasang guard itu di level controller selama Fase 3, biarkan ter-deploy sepanjang masa tenggang, dan baru setelah itu hapus kodenya. Ketika guard tersebut tidak lagi menghasilkan trafik non-monitoring sepanjang jendela penuh, menghapus versi menjadi sebuah code review, bukan keputusan berisiko.

## Kesimpulan

Versioning adalah separuh yang mudah: satu pemanggilan `enableVersioning()` dan router mengerjakan sisanya. Kompatibilitas adalah separuh yang menuntut disiplin — DTO per versi, lapisan penerjemahan di batas controller, header deprecation yang dipasang oleh middleware alih-alih oleh ingatan, dokumentasi yang dipisah per versi, dan telemetri yang menyebut nama klien yang masih memakai kontrak lama.

Tim yang melakukannya dengan baik berbagi satu kebiasaan: mereka menganggarkan akhir sebuah versi pada hari versi itu dirilis. Versi dengan tanggal sunset yang diumumkan, cakupan fitur yang dibekukan, dan jendela penghentian yang terukur jauh lebih murah daripada versi yang hidup selamanya karena tidak ada yang bisa membuktikan bahwa ia aman untuk dihapus.
