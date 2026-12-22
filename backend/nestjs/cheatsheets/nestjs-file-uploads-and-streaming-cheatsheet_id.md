---
title: "Cheatsheet Upload File dan Streaming NestJS"
description: "Referensi cepat untuk menangani upload dan download file di NestJS: FileInterceptor dan storage engine Multer, batas ukuran dan tipe, fileFilter, validator ParseFilePipe, pemeriksaan magic number, upload langsung dengan presigned URL S3, respons StreamableFile, range request HTTP, dan pembersihan file yang ditolak."
category: "backend"
technology: "nestjs"
difficulty: "advanced"
type: "cheatsheet"
locale: "id"
---

# Cheatsheet Upload File dan Streaming NestJS

## Tabel Referensi Cepat

| Aksi | Perintah / Pola | Deskripsi |
|------|-----------------|-----------|
| Memasang tipe Multer | `npm install -D @types/multer` | Tipe untuk `Express.Multer.File`; runtime-nya sudah ada di `@nestjs/platform-express` |
| Mengurai satu part file | `@UseInterceptors(FileInterceptor('avatar'))` | Membaca satu part multipart bernama `avatar` |
| Membaca part yang sudah diurai | `@UploadedFile() file: Express.Multer.File` | Mengakses ukuran, mimetype, buffer, atau path di handler |
| Mengurai beberapa part, satu field | `@UseInterceptors(FilesInterceptor('photos', 8))` | Argumen kedua membatasi jumlah part yang diterima |
| Mengurai beberapa field bernama | `@UseInterceptors(FileFieldsInterceptor([...]))` | Daftar field yang diizinkan dengan `maxCount` per field |
| Menerima nama field apa saja | `@UseInterceptors(AnyFilesInterceptor())` | Mengurai semuanya sehingga validasi lebih sulit; hindari bila bisa |
| Menolak part file sama sekali | `@UseInterceptors(NoFilesInterceptor())` | Mengembalikan 400 saat ada part file yang masuk |
| Menyimpan upload di memori | `storage: memoryStorage()` | Byte masuk ke `file.buffer`; hanya untuk file kecil |
| Menulis upload ke disk | `storage: diskStorage({ destination, filename })` | Byte masuk ke `file.path`; nama file dibuat sendiri |
| Membatasi ukuran file | `limits: { fileSize: 5000000 }` | Pelanggaran muncul sebagai 413 Payload Too Large |
| Membatasi part dan field | `limits: { files: 5, fields: 20, fieldSize: 1024 }` | Mencegah banjir form-data sebelum parsing selesai |
| Membagi batasan ke semua rute | `MulterModule.register({ limits })` | Atau `registerAsync` untuk membaca batas dari konfigurasi |
| Menolak tipe sebelum disimpan | `fileFilter: (req, file, cb) => cb(null, ok)` | Gerbang termurah; berjalan sebelum file ditulis |
| Validasi setelah parsing | `new ParseFilePipe({ validators: [...] })` | Melempar 400 dengan pesan validator yang gagal |
| Validator ukuran | `new MaxFileSizeValidator({ maxSize: 2000000 })` | Batas atas dalam byte |
| Validator tipe | `new FileTypeValidator({ fileType: 'image/png' })` | Menerima regexp juga; secara bawaan memeriksa magic number |
| Part file opsional | `new ParseFilePipe({ fileIsRequired: false })` | Membuat handler menerima form kosong |
| Menyiarkan file kembali | `return new StreamableFile(createReadStream(path))` | Mengatur header dan menyalurkan stream sebagai body respons |
| Mengatur header respons | `new StreamableFile(stream, { type, disposition, length })` | Mengontrol Content-Type, Content-Disposition, Content-Length |
| Mendukung download yang dilanjutkan | `res.status(206)` plus `Content-Range` | Dibangun sendiri dari header `Range` pada request |
| Membuat presigned URL | `getSignedUrl(s3, new PutObjectCommand({...}), options)` | Klien melakukan PUT ke bucket, API tidak pernah memegang byte-nya |

## Perintah Umum

### Memasang Dependensi Upload

```bash
# Tipe Multer untuk Express.Multer.File
npm install -D @types/multer

# Pemeriksaan magic number dari isi file
npm install file-type

# Upload langsung ke bucket dengan presigned URL
npm install @aws-sdk/client-s3 @aws-sdk/s3-request-presigner
```

### Menguji Endpoint Upload dengan curl

```bash
# Satu part file bernama avatar plus satu field teks
curl -i -F "avatar=@./photo.png" -F "title=hello" http://localhost:3000/users/me/avatar

# Beberapa part dengan nama field yang sama
curl -i -F "photos=@./a.jpg" -F "photos=@./b.jpg" http://localhost:3000/products/1/photos

# Mengirim body kebesaran untuk menguji jalur 413
dd if=/dev/zero of=/tmp/big.bin bs=1M count=20 2>/dev/null
curl -i -F "avatar=@/tmp/big.bin" http://localhost:3000/users/me/avatar

# Mengirim file teks sebagai gambar untuk menguji validator tipe
curl -i -F "avatar=@./notes.txt;type=image/png" http://localhost:3000/users/me/avatar
```

### Memeriksa Respons Stream dan Dukungan Range

```bash
# HEAD memperlihatkan Content-Length dan Accept-Ranges sebelum body dikirim
curl -I http://localhost:3000/files/9f2c.pdf

# Meminta satu kilobyte pertama: harus 206 dengan header Content-Range
curl -i -r 0-1023 http://localhost:3000/files/9f2c.pdf

# Meminta melewati akhir file: harus 416
curl -i -r 999999999- http://localhost:3000/files/9f2c.pdf
```

### Memeriksa File yang Tersimpan

```bash
# Pastikan nama yang dihasilkan dan ukuran nyatanya di disk
ls -lh uploads/

# Bandingkan tipe yang diklaim klien dengan isi byte sebenarnya
file --mime-type uploads/9f2c.png
```

### Membiarkan Proxy Menyiarkan Body Besar

```nginx
# nginx di depan instance NestJS
server {
  client_max_body_size 10m;      # tolak body kebesaran sebelum dibaca Node
  proxy_request_buffering off;   # siarkan request alih-alih menampungnya di disk
  proxy_read_timeout 300s;       # transfer panjang butuh read timeout lebih lama
}
```

## Potongan Kode

### Batasan Multer Global

```typescript
// src/app.module.ts
import { Module } from '@nestjs/common';
import { MulterModule } from '@nestjs/platform-express';
import { memoryStorage } from 'multer';

@Module({
  imports: [
    MulterModule.register({
      storage: memoryStorage(), // ganti ke diskStorage per rute untuk file besar
      limits: {
        fileSize: 5 * 1024 * 1024, // 5 MB per file
        files: 5,
        fields: 20,
        fieldSize: 1024,
      },
    }),
  ],
})
export class AppModule {}
```

```typescript
// src/app.module.ts — baca batas dari konfigurasi alih-alih menuliskannya langsung
import { Module } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import { MulterModule } from '@nestjs/platform-express';

@Module({
  imports: [
    MulterModule.registerAsync({
      inject: [ConfigService],
      useFactory: (config: ConfigService) => ({
        limits: { fileSize: config.getOrThrow<number>('UPLOAD_MAX_BYTES') },
      }),
    }),
  ],
})
export class AppModule {}
```

### Upload Satu File yang Disimpan di Memori

```typescript
// src/users/users.controller.ts
import {
  Controller,
  FileTypeValidator,
  MaxFileSizeValidator,
  ParseFilePipe,
  Post,
  UploadedFile,
  UseInterceptors,
} from '@nestjs/common';
import { FileInterceptor } from '@nestjs/platform-express';
import { AvatarService } from './avatar.service';

@Controller('users/me')
export class UsersController {
  constructor(private readonly avatars: AvatarService) {}

  @Post('avatar')
  @UseInterceptors(FileInterceptor('avatar'))
  async uploadAvatar(
    @UploadedFile(
      new ParseFilePipe({
        fileIsRequired: true,
        validators: [
          new MaxFileSizeValidator({ maxSize: 2_000_000 }),
          new FileTypeValidator({ fileType: /^image\/(png|jpe?g|webp)$/ }),
        ],
      }),
    )
    file: Express.Multer.File,
  ) {
    // memoryStorage menaruh byte di file.buffer, jadi tidak ada yang menyentuh disk
    return this.avatars.store(file.buffer, file.mimetype);
  }
}
```

### Disk Storage dengan Nama File yang Dihasilkan

```typescript
// src/uploads/avatar-upload.interceptor.ts
import { randomUUID } from 'node:crypto';
import { join } from 'node:path';
import { diskStorage } from 'multer';
import { FileInterceptor } from '@nestjs/platform-express';

const EXTENSION_BY_TYPE = new Map([
  ['image/png', '.png'],
  ['image/jpeg', '.jpg'],
  ['image/webp', '.webp'],
]);

export const avatarUpload = FileInterceptor('avatar', {
  storage: diskStorage({
    destination: join(process.cwd(), 'uploads'),
    filename: (_req, file, callback) => {
      // file.originalname dikendalikan penyerang: jangan masukkan ke path
      const extension = EXTENSION_BY_TYPE.get(file.mimetype) ?? '.bin';
      callback(null, `${randomUUID()}${extension}`);
    },
  }),
  limits: { fileSize: 2_000_000, files: 1 },
});
```

### Banyak File dan Banyak Field

```typescript
// src/products/products.controller.ts
import {
  Controller,
  Param,
  Post,
  UploadedFiles,
  UseInterceptors,
} from '@nestjs/common';
import {
  FileFieldsInterceptor,
  FilesInterceptor,
} from '@nestjs/platform-express';

type OnboardingFiles = {
  avatar?: Express.Multer.File[];
  documents?: Express.Multer.File[];
};

@Controller('products')
export class ProductsController {
  constructor(private readonly products: ProductsService) {}

  @Post(':id/photos')
  @UseInterceptors(FilesInterceptor('photos', 8, { limits: { fileSize: 5_000_000 } }))
  addPhotos(
    @Param('id') id: string,
    @UploadedFiles() photos: Express.Multer.File[],
  ) {
    return this.products.addPhotos(id, photos);
  }

  @Post(':id/onboarding')
  @UseInterceptors(
    FileFieldsInterceptor(
      [
        { name: 'avatar', maxCount: 1 },
        { name: 'documents', maxCount: 5 },
      ],
      { limits: { fileSize: 5_000_000 } },
    ),
  )
  onboard(@Param('id') id: string, @UploadedFiles() files: OnboardingFiles) {
    return this.products.onboard(id, files);
  }
}
```

### Menolak Tipe Lebih Awal dengan fileFilter

```typescript
// src/uploads/image-upload.interceptor.ts
import { BadRequestException } from '@nestjs/common';
import { FileInterceptor } from '@nestjs/platform-express';

const ALLOWED_TYPES = new Set(['image/png', 'image/jpeg', 'image/webp']);

export const imageUpload = FileInterceptor('image', {
  limits: { fileSize: 2_000_000, files: 1 },
  fileFilter: (_req, file, callback) => {
    if (!ALLOWED_TYPES.has(file.mimetype)) {
      // Menolak di sini berarti byte-nya tidak pernah ditulis ke storage
      callback(
        new BadRequestException('Hanya gambar PNG, JPEG, atau WebP yang diterima.'),
        false,
      );
      return;
    }
    callback(null, true);
  },
});
```

### Memastikan Isi File dengan Pemeriksaan Magic Number

```typescript
// src/uploads/sniff-image.ts
import { BadRequestException } from '@nestjs/common';
import { fileTypeFromBuffer } from 'file-type';

const SNIFFED_TYPES = new Set(['image/png', 'image/jpeg', 'image/webp']);

export async function assertImageBuffer(file: Express.Multer.File): Promise<void> {
  // FileTypeValidator milik ParseFilePipe biasanya cukup, tetapi pemeriksaan
  // kedua setelah langkah re-encode menangkap type confusion antartahap pipeline
  const detected = await fileTypeFromBuffer(file.buffer);
  if (!detected || !SNIFFED_TYPES.has(detected.mime)) {
    throw new BadRequestException('Isi file tidak cocok dengan tipe gambar yang diizinkan.');
  }
}
```

```typescript
// src/users/users.controller.ts — jalankan pemeriksaan di dalam handler
@Post('avatar')
@UseInterceptors(FileInterceptor('avatar', { storage: memoryStorage() }))
async uploadAvatar(@UploadedFile() file: Express.Multer.File) {
  await assertImageBuffer(file); // diskStorage tidak punya buffer: baca byte pertamanya saja
  return this.avatars.store(file.buffer, file.mimetype);
}
```

### Menyimpan Buffer Upload ke Object Storage

```typescript
// src/uploads/uploads.service.ts
import { Injectable } from '@nestjs/common';
import { PutObjectCommand, S3Client } from '@aws-sdk/client-s3';

@Injectable()
export class UploadsService {
  private readonly s3 = new S3Client({ region: process.env.AWS_REGION });

  async store(key: string, body: Buffer, contentType: string): Promise<string> {
    await this.s3.send(
      new PutObjectCommand({
        Bucket: process.env.UPLOAD_BUCKET,
        Key: key,
        Body: body,
        ContentType: contentType,
        ServerSideEncryption: 'AES256',
      }),
    );
    return key;
  }
}
```

### Upload Langsung dengan Presigned URL

```typescript
// src/uploads/uploads.controller.ts
import { randomUUID } from 'node:crypto';
import { Body, Controller, Post } from '@nestjs/common';
import { PutObjectCommand, S3Client } from '@aws-sdk/client-s3';
import { getSignedUrl } from '@aws-sdk/s3-request-presigner';
import { PresignDto } from './dto/presign.dto';

@Controller('uploads')
export class UploadsController {
  private readonly s3 = new S3Client({ region: process.env.AWS_REGION });

  @Post('presign')
  async presign(@Body() dto: PresignDto) {
    const key = `uploads/${randomUUID()}`;
    const command = new PutObjectCommand({
      Bucket: process.env.UPLOAD_BUCKET,
      Key: key,
      ContentType: dto.contentType, // ikut ditandatangani, jadi klien tidak bisa mengganti tipe
    });
    // Kedaluwarsa pendek: URL yang tidak terpakai adalah izin tulis ke bucket Anda
    const url = await getSignedUrl(this.s3, command, { expiresIn: 300 });
    return { url, key };
  }
}
```

```typescript
// src/uploads/uploads.controller.ts — batasi ukuran dengan POST policy
import { createPresignedPost } from '@aws-sdk/s3-presigned-post';

@Post('presign-form')
async presignForm(@Body() dto: PresignDto) {
  const { url, fields } = await createPresignedPost(this.s3, {
    Bucket: process.env.UPLOAD_BUCKET,
    Key: `uploads/${randomUUID()}`,
    Conditions: [
      ['content-length-range', 0, 5_242_880], // policy menolak apa pun yang lebih besar
      ['eq', '$Content-Type', dto.contentType],
    ],
    Expires: 300,
  });
  return { url, fields };
}
```

### Menyiarkan Download dengan StreamableFile

```typescript
// src/files/files.controller.ts
import { createReadStream, statSync } from 'node:fs';
import { Controller, Get, Header, Param, StreamableFile } from '@nestjs/common';
import { FilesService } from './files.service';

@Controller('files')
export class FilesController {
  constructor(private readonly files: FilesService) {}

  @Get(':name')
  @Header('X-Content-Type-Options', 'nosniff')
  download(@Param('name') name: string): StreamableFile {
    // Petakan nama publik ke kunci tersimpan alih-alih memercayai parameter
    const { path, size, type, downloadName } = this.files.resolve(name);
    return new StreamableFile(createReadStream(path), {
      type,
      disposition: `attachment; filename="${downloadName}"`,
      length: size, // tanpa ini respons jatuh ke chunked encoding
    });
  }
}
```

### Melayani Range Request untuk Video dan Audio

```typescript
// src/media/media.controller.ts
import { createReadStream } from 'node:fs';
import {
  Controller,
  Get,
  Headers,
  Param,
  Res,
} from '@nestjs/common';
import type { Response } from 'express';
import { MediaService } from './media.service';

@Controller('media')
export class MediaController {
  constructor(private readonly media: MediaService) {}

  @Get(':id/stream')
  async stream(
    @Param('id') id: string,
    @Headers('range') range: string | undefined,
    @Res() res: Response,
  ) {
    const { path, size, type } = await this.media.locate(id);
    res.setHeader('Accept-Ranges', 'bytes');
    res.setHeader('Content-Type', type);

    if (!range) {
      res.setHeader('Content-Length', size);
      createReadStream(path).pipe(res);
      return;
    }

    const [startRaw, endRaw] = range.replace('bytes=', '').split('-');
    const start = Number(startRaw) || 0;
    const end = endRaw ? Number(endRaw) : size - 1;

    if (start > end || end >= size) {
      res.status(416).setHeader('Content-Range', `bytes */${size}`);
      res.end();
      return;
    }

    res.status(206);
    res.setHeader('Content-Range', `bytes ${start}-${end}/${size}`);
    res.setHeader('Content-Length', end - start + 1);
    createReadStream(path, { start, end }).pipe(res);
  }
}
```

### Membersihkan Upload yang Ditolak Setelah Parsing

```typescript
// src/imports/imports.controller.ts
import { rm } from 'node:fs/promises';
import { BadRequestException } from '@nestjs/common';

@Post('import')
@UseInterceptors(FileInterceptor('file', { storage: diskStorage({ destination: './tmp' }) }))
async importFile(@UploadedFile() file: Express.Multer.File) {
  try {
    return await this.importer.run(file.path);
  } finally {
    // Mulai titik ini handler memiliki file sementara, entah berhasil atau gagal
    await rm(file.path, { force: true });
  }
}
```

```text
Checklist pembersihan untuk upload yang ditolak
- Pipe validasi berjalan SETELAH Multer, jadi file yang ditolak dengan 400 sudah
  ada di disk saat request ditolak: sapu ./tmp secara terjadwal atau pilih
  memoryStorage.
- Request yang crash atau timeout tidak pernah mencapai blok finally, sehingga
  penyapuan terjadwal memang jaring pengaman sebenarnya.
- Penolakan oleh fileFilter adalah pengecualian: byte-nya tidak pernah disimpan.
```

### Mengurai Field Teks yang Datang sebagai String

```typescript
// src/products/dto/create-product.dto.ts
import { Type } from 'class-transformer';
import { IsInt, IsString, Length, Min } from 'class-validator';

export class CreateProductDto {
  @IsString()
  @Length(2, 80)
  name: string;

  @Type(() => Number) // semua field multipart datang sebagai string
  @IsInt()
  @Min(0)
  priceCents: number;
}
```

```typescript
// src/products/products.controller.ts — ValidationPipe({ transform: true }) membuat @Type() berlaku
@Post()
@UseInterceptors(FileInterceptor('image'))
create(@Body() dto: CreateProductDto, @UploadedFile() image: Express.Multer.File) {
  return this.products.create(dto, image);
}
```

### Menguji Upload di e2e Test

```typescript
// test/uploads.e2e-spec.ts
import { readFileSync } from 'node:fs';
import { INestApplication } from '@nestjs/common';
import request from 'supertest';

const pngFixture = readFileSync(__dirname + '/fixtures/avatar.png');

it('rejects a text file disguised as an image', async () => {
  const app: INestApplication = await setupApp();
  await request(app.getHttpServer())
    .post('/users/me/avatar')
    .attach('avatar', Buffer.from('not an image'), {
      filename: 'notes.png',
      contentType: 'image/png', // tipe yang diklaim tidak mengelabui magic number
    })
    .expect(400);
});
```

### Jebakan Upload dan Streaming

```text
- Multer mengurai seluruh request sebelum pipe berjalan, jadi upload yang
  ditolak sudah ditulis ke disk.
- limits.fileSize hanya aktif saat Multer membaca; pasang batas yang sama di
  proxy agar body kebesaran tidak pernah mencapai Node.
- file.originalname, file.mimetype, dan nama part semuanya berasal dari klien.
  Buat nama tersimpan sendiri dan jangan pernah menyusun path darinya.
- FileTypeValidator hanya membaca awal file. File yang sekaligus gambar valid
  dan HTML valid itu ada: kirim nosniff dan Content-Disposition yang tidak
  dirender inline.
- memoryStorage menahan seluruh file per request bersamaan: batas 10 MB dikali
  100 upload paralel adalah lonjakan 1 GB.
- StreamableFile butuh length untuk header Content-Length; tanpanya respons
  memakai chunked encoding dan progress bar download jadi kacau.
- @Res() mengeluarkan handler dari pipeline respons Nest: akhiri respons sendiri
  atau pakai @Res({ passthrough: true }).
- Field teks multipart berupa string; ubah angka dengan @Type() dan aktifkan
  transform pada ValidationPipe global.
```
