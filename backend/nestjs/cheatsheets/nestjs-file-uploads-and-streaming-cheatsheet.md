---
title: "NestJS File Uploads and Streaming Cheatsheet"
description: "A quick reference for handling file uploads and downloads in NestJS: FileInterceptor and Multer storage engines, size and type limits, fileFilter, ParseFilePipe validators, magic-number checks, S3 presigned uploads, StreamableFile responses, HTTP range requests, and cleanup of rejected files."
category: "backend"
technology: "nestjs"
difficulty: "advanced"
type: "cheatsheet"
locale: "en"
---

# NestJS File Uploads and Streaming Cheatsheet

## Quick Reference Table

| Action | Command / Pattern | Description |
|--------|-------------------|-------------|
| Install Multer typings | `npm install -D @types/multer` | Types for `Express.Multer.File`; the runtime comes with `@nestjs/platform-express` |
| Parse one file part | `@UseInterceptors(FileInterceptor('avatar'))` | Reads a single multipart part named `avatar` |
| Read the parsed part | `@UploadedFile() file: Express.Multer.File` | Access size, mimetype, buffer or path in the handler |
| Parse several parts, one field | `@UseInterceptors(FilesInterceptor('photos', 8))` | Second argument caps how many parts are accepted |
| Parse several named fields | `@UseInterceptors(FileFieldsInterceptor([...]))` | Field allowlist with a `maxCount` per field |
| Accept any field name | `@UseInterceptors(AnyFilesInterceptor())` | Parses everything, so validation gets harder; avoid when possible |
| Reject file parts entirely | `@UseInterceptors(NoFilesInterceptor())` | Fails with 400 when a file part arrives |
| Keep the upload in memory | `storage: memoryStorage()` | Bytes land in `file.buffer`; only for small files |
| Write the upload to disk | `storage: diskStorage({ destination, filename })` | Bytes land at `file.path`; generate the name yourself |
| Cap the file size | `limits: { fileSize: 5000000 }` | Overflow surfaces as 413 Payload Too Large |
| Cap parts and fields | `limits: { files: 5, fields: 20, fieldSize: 1024 }` | Stops form-data floods before parsing finishes |
| Share defaults across routes | `MulterModule.register({ limits })` | Or `registerAsync` to read limits from config |
| Reject a type before storage | `fileFilter: (req, file, cb) => cb(null, ok)` | Cheapest gate; runs before the file is written |
| Validate after parsing | `new ParseFilePipe({ validators: [...] })` | Throws 400 with the failing validator's message |
| Size validator | `new MaxFileSizeValidator({ maxSize: 2000000 })` | Byte ceiling |
| Type validator | `new FileTypeValidator({ fileType: 'image/png' })` | Also accepts a regexp; checks magic numbers by default |
| Optional file part | `new ParseFilePipe({ fileIsRequired: false })` | Lets the handler accept an empty form |
| Stream a file back | `return new StreamableFile(createReadStream(path))` | Sets headers and pipes the stream as the response body |
| Set response headers | `new StreamableFile(stream, { type, disposition, length })` | Controls Content-Type, Content-Disposition, Content-Length |
| Support resumable downloads | `res.status(206)` plus `Content-Range` | Build it from the `Range` request header yourself |
| Presign a direct upload | `getSignedUrl(s3, new PutObjectCommand({...}), options)` | Client PUTs to the bucket, the API never handles the bytes |

## Common Commands

### Installing Upload Dependencies

```bash
# Multer types for Express.Multer.File
npm install -D @types/multer

# Content sniffing for magic-number checks
npm install file-type

# Direct-to-bucket uploads with presigned URLs
npm install @aws-sdk/client-s3 @aws-sdk/s3-request-presigner
```

### Exercising an Upload Endpoint with curl

```bash
# One file part named avatar plus a text field
curl -i -F "avatar=@./photo.png" -F "title=hello" http://localhost:3000/users/me/avatar

# Several parts under the same field name
curl -i -F "photos=@./a.jpg" -F "photos=@./b.jpg" http://localhost:3000/products/1/photos

# Send an oversized body to exercise the 413 path
dd if=/dev/zero of=/tmp/big.bin bs=1M count=20 2>/dev/null
curl -i -F "avatar=@/tmp/big.bin" http://localhost:3000/users/me/avatar

# Send a text file as an image to exercise the type validators
curl -i -F "avatar=@./notes.txt;type=image/png" http://localhost:3000/users/me/avatar
```

### Checking Streamed Responses and Range Support

```bash
# HEAD shows Content-Length and Accept-Ranges before any body is sent
curl -I http://localhost:3000/files/9f2c.pdf

# Ask for the first kilobyte: expect 206 and a Content-Range header
curl -i -r 0-1023 http://localhost:3000/files/9f2c.pdf

# Ask past the end of the file: expect 416
curl -i -r 999999999- http://localhost:3000/files/9f2c.pdf
```

### Inspecting Stored Uploads

```bash
# Confirm the generated name and the real size on disk
ls -lh uploads/

# Compare the client-declared type with what the bytes actually are
file --mime-type uploads/9f2c.png
```

### Letting a Proxy Stream Large Bodies

```nginx
# nginx in front of the NestJS instance
server {
  client_max_body_size 10m;      # reject oversized bodies before Node reads them
  proxy_request_buffering off;   # stream the request instead of spooling it to disk
  proxy_read_timeout 300s;       # long transfers need a longer read timeout
}
```

## Code Snippets

### Global Multer Defaults

```typescript
// src/app.module.ts
import { Module } from '@nestjs/common';
import { MulterModule } from '@nestjs/platform-express';
import { memoryStorage } from 'multer';

@Module({
  imports: [
    MulterModule.register({
      storage: memoryStorage(), // switch to diskStorage per route for big files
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
// src/app.module.ts — read the limits from configuration instead of hard-coding them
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

### Single File Upload Held in Memory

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
    // memoryStorage puts the bytes in file.buffer, so nothing touches the disk
    return this.avatars.store(file.buffer, file.mimetype);
  }
}
```

### Disk Storage with Generated Filenames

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
      // file.originalname is attacker-controlled: never put it in a path
      const extension = EXTENSION_BY_TYPE.get(file.mimetype) ?? '.bin';
      callback(null, `${randomUUID()}${extension}`);
    },
  }),
  limits: { fileSize: 2_000_000, files: 1 },
});
```

### Multiple Files and Multiple Fields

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

### Rejecting Types Early with fileFilter

```typescript
// src/uploads/image-upload.interceptor.ts
import { BadRequestException } from '@nestjs/common';
import { FileInterceptor } from '@nestjs/platform-express';

const ALLOWED_TYPES = new Set(['image/png', 'image/jpeg', 'image/webp']);

export const imageUpload = FileInterceptor('image', {
  limits: { fileSize: 2_000_000, files: 1 },
  fileFilter: (_req, file, callback) => {
    if (!ALLOWED_TYPES.has(file.mimetype)) {
      // Rejecting here means the bytes are never written to storage
      callback(
        new BadRequestException('Only PNG, JPEG, or WebP images are accepted.'),
        false,
      );
      return;
    }
    callback(null, true);
  },
});
```

### Confirming the Contents with a Magic-Number Sniff

```typescript
// src/uploads/sniff-image.ts
import { BadRequestException } from '@nestjs/common';
import { fileTypeFromBuffer } from 'file-type';

const SNIFFED_TYPES = new Set(['image/png', 'image/jpeg', 'image/webp']);

export async function assertImageBuffer(file: Express.Multer.File): Promise<void> {
  // ParseFilePipe's FileTypeValidator is usually enough, but a second sniff
  // after any re-encode step catches type confusion between pipeline stages
  const detected = await fileTypeFromBuffer(file.buffer);
  if (!detected || !SNIFFED_TYPES.has(detected.mime)) {
    throw new BadRequestException('File contents do not match an allowed image type.');
  }
}
```

```typescript
// src/users/users.controller.ts — run the sniff inside the handler
@Post('avatar')
@UseInterceptors(FileInterceptor('avatar', { storage: memoryStorage() }))
async uploadAvatar(@UploadedFile() file: Express.Multer.File) {
  await assertImageBuffer(file); // diskStorage has no buffer: read the first bytes instead
  return this.avatars.store(file.buffer, file.mimetype);
}
```

### Storing an Uploaded Buffer in Object Storage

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

### Presigned Direct Uploads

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
      ContentType: dto.contentType, // signed, so the client cannot change the type
    });
    // Short expiry: an unused URL is a write grant to your bucket
    const url = await getSignedUrl(this.s3, command, { expiresIn: 300 });
    return { url, key };
  }
}
```

```typescript
// src/uploads/uploads.controller.ts — enforce a size ceiling with a POST policy
import { createPresignedPost } from '@aws-sdk/s3-presigned-post';

@Post('presign-form')
async presignForm(@Body() dto: PresignDto) {
  const { url, fields } = await createPresignedPost(this.s3, {
    Bucket: process.env.UPLOAD_BUCKET,
    Key: `uploads/${randomUUID()}`,
    Conditions: [
      ['content-length-range', 0, 5_242_880], // the policy rejects anything larger
      ['eq', '$Content-Type', dto.contentType],
    ],
    Expires: 300,
  });
  return { url, fields };
}
```

### Streaming a Download with StreamableFile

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
    // Map the public name onto a stored key instead of trusting the parameter
    const { path, size, type, downloadName } = this.files.resolve(name);
    return new StreamableFile(createReadStream(path), {
      type,
      disposition: `attachment; filename="${downloadName}"`,
      length: size, // without it the response falls back to chunked encoding
    });
  }
}
```

### Serving Range Requests for Video and Audio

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

### Cleaning Up Uploads Rejected After Parsing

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
    // The handler owns the temp file from here on, whether it succeeds or not
    await rm(file.path, { force: true });
  }
}
```

```text
Cleanup checklist for rejected uploads
- Validation pipes run AFTER Multer, so a 400 file is already on disk when the
  request is rejected: sweep ./tmp on a schedule or prefer memoryStorage.
- A crashed or timed-out request never reaches the handler's finally block,
  which is the same reason the scheduled sweep is the real safety net.
- fileFilter rejections are the exception: the bytes are never stored.
```

### Parsing Text Fields That Arrive as Strings

```typescript
// src/products/dto/create-product.dto.ts
import { Type } from 'class-transformer';
import { IsInt, IsString, Length, Min } from 'class-validator';

export class CreateProductDto {
  @IsString()
  @Length(2, 80)
  name: string;

  @Type(() => Number) // every multipart field arrives as a string
  @IsInt()
  @Min(0)
  priceCents: number;
}
```

```typescript
// src/products/products.controller.ts — ValidationPipe({ transform: true }) makes @Type() effective
@Post()
@UseInterceptors(FileInterceptor('image'))
create(@Body() dto: CreateProductDto, @UploadedFile() image: Express.Multer.File) {
  return this.products.create(dto, image);
}
```

### Asserting an Upload in an e2e Test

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
      contentType: 'image/png', // the declared type does not fool the magic-number check
    })
    .expect(400);
});
```

### Upload and Streaming Gotchas

```text
- Multer parses the whole request before any pipe runs, so a rejected upload
  has already been written to disk.
- limits.fileSize only fires while Multer is reading; put the same ceiling in
  the proxy so oversized bodies never reach Node.
- file.originalname, file.mimetype and the part filename all come from the
  client. Generate the stored name and never build a path from them.
- FileTypeValidator reads only the start of the file. Files that are valid
  images and valid HTML at once exist: send nosniff and a Content-Disposition
  that does not render inline.
- memoryStorage holds the entire file per concurrent request: a 10 MB limit
  times 100 parallel uploads is a 1 GB spike.
- StreamableFile needs length for a Content-Length header; without it the
  response uses chunked encoding and progress bars break.
- @Res() opts the handler out of Nest's response pipeline: end the response
  yourself or use @Res({ passthrough: true }).
- Multipart text fields are strings; coerce numbers with @Type() and enable
  transform on the global ValidationPipe.
```
