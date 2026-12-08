---
title: "NestJS API Versioning and Backward Compatibility Guide"
description: "A practical guide to running several API versions inside one NestJS deployment — versioning schemes, versioned DTOs, deprecation signalling, per-version OpenAPI documents, and a controlled retirement process for old contracts."
category: "backend"
technology: "nestjs"
difficulty: "advanced"
type: "guide"
locale: "en"
---

# NestJS API Versioning and Backward Compatibility Guide

## Introduction

Sooner or later a client you cannot modify will send a payload your API no longer wants to accept. A mobile app that shipped nine months ago is still on version 4.2.0, a partner integration was frozen at contract signing, and an internal batch job is owned by a team that has not touched it since last year. The moment you need a breaking change, you discover that "the API" is not one contract — it is a set of contracts negotiated at different times with different clients.

NestJS gives you routing-level support for this through `app.enableVersioning()`, with four strategies: URI path (`/v2/invoices`), request header (`X-API-Version: 2`), media type (`Accept: application/vnd.acme.v2+json`), and a custom resolver. That mechanism is necessary but not sufficient. Versioning solves *where the router sends a request*; backward compatibility solves *whether the old request still behaves the same way*. A team that versions its URLs but silently changes what `POST /v1/invoices` does has versioning without compatibility, which is the worst of both worlds: two code paths and no safety.

This guide treats the two concerns separately and then connects them. It covers choosing a scheme, keeping the shared domain model intact while contracts diverge, signalling deprecation before removal, publishing documentation per version, measuring which clients still depend on a version, and retiring it without breaking anyone who was paying attention.

The examples assume NestJS 10+ with the Express adapter, `class-validator` and `class-transformer`, and `@nestjs/swagger` for documentation.

```text
Lifecycle of a version:

  announce  →  build in parallel  →  deprecate (headers + telemetry)
            →  freeze (security fixes only)  →  sunset (410 Gone)  →  remove code

Most teams skip the middle three steps and go straight from "build" to "remove".
```

## Best Practices

### 1. Choose one versioning scheme and apply it to the whole API

Mixing schemes is worse than picking the second-best one. If half the API versions by path and half by header, every gateway rule, cache key, log parser, and SDK generator needs two implementations. URI versioning is the right default: it is visible in logs and browser devtools, it is trivially routable at the CDN and ingress layer, and it is easy to document. Header and media-type versioning are defensible when the API is strictly machine-to-machine and you want a single canonical URL, but they hide the version from most tooling.

Whichever you pick, configure it once in `main.ts` and never enable a second strategy later. Routing is infrastructure, and infrastructure should be boring.

### 2. Version at the controller boundary, never inside the service layer

Services, repositories, and domain entities must not know what version a request came from. The moment a service takes a `version` argument, every business rule acquires a branch, and those branches multiply until nobody can reason about the domain.

The controller is the translation boundary: it accepts a version-specific DTO, maps it into a version-neutral domain command, and maps the domain result back into a version-specific response. Two controllers for two versions is fine — they can share the same service. One service with `if (version === 1)` sprinkled through it is not.

### 3. Keep an unversioned surface for infrastructure endpoints

Health probes, readiness checks, metrics, and the root metadata document should not be versioned. Kubernetes does not know about your API contract, and pointing a liveness probe at `/v2/health` means that the day you delete v2, your pods start getting killed for reasons unrelated to their own health.

Mark these controllers `version: VERSION_NEUTRAL` so they answer on every path whether the client asks for a version or not. Keep the set small and deliberate: health, readiness, version discovery, and possibly an auth token endpoint used by every client generation.

### 4. Treat each version's DTOs as an independent contract

Reusing one DTO across two versions is the single most common way a breaking change leaks backwards. Someone adds a required field, marks a field as removed, or tightens a validator — and suddenly the v1 contract changed even though no v2 file was touched.

Give each version its own DTO class in its own folder. Duplication between them is a feature: it makes the divergence explicit and reviewable. When v1 and v2 DTOs are genuinely identical, they will still drift eventually, and a shared class turns that drift into an incident instead of a diff.

### 5. Translate between contract and domain in a mapping layer

Keep exactly one representation of each concept in the domain, and let the version adapters translate. This is what makes multi-version support affordable: the number of API versions grows linearly while the business logic stays constant.

A mapping function or a dedicated `InvoicePresenter` per version is enough. Avoid framework magic that serializes entities directly — `class-transformer`'s `@Expose()` and `@Exclude()` applied to an entity couples your persistence model to your public contract, and the coupling survives every refactor.

### 6. Deprecate loudly and remove quietly, with data

Deprecation is a communication problem, not a code problem. Clients only migrate when they are told, repeatedly, and when migration is easier than staying. Three signals work together:

- Response headers on every deprecated-version response: `Deprecation: true`, `Sunset: <HTTP date>`, and a `Link` header pointing at the successor documentation.
- A changelog entry with the sunset date, published when the version enters deprecation — not when it is removed.
- Telemetry that tells you exactly which consumers still call the version, so the last call before sunset is a conversation rather than a surprise.

Announce the sunset date when you announce the version's successor. A deprecation with no date is a request; a deprecation with a date is a plan.

### 7. Serve all supported versions from one deployment

Branch-per-version and environment-per-version both fail the same way: the old branch stops receiving security fixes and dependency updates, and after six months it is running an unpatched framework. NestJS versioning exists so that one binary can answer on several contracts.

Use feature flags or configuration for behaviour that differs by version, not separate deployment pipelines. If a version truly needs different infrastructure — a different database schema, a different queue — that is usually a sign the "version" is actually a separate product.

### 8. Generate OpenAPI documents per version, not per application

One combined document that lists `/v1/invoices` and `/v2/invoices` as unrelated paths is technically accurate and practically useless: SDK generators produce two clients with no relationship, and readers cannot tell which fields were renamed.

Publish a document per version under its own route (`/docs/v1`, `/docs/v2`) plus one small index that links them and states the support status of each. Consumers integrating today should land on the current version's document without having to reason about paths.

### 9. Test the version matrix in CI, not just the current version

Compatibility bugs are regressions in the *old* contract, so tests against the new version cannot catch them by construction. Every supported version needs a smoke suite that asserts its public contract: status codes, field names, field types, and error envelopes.

Run the suite for all supported versions on every pull request that touches the API surface. When a version enters deprecation, its suite narrows to the documented contract; when it enters freeze, it runs on release branches only.

### 10. Plan the retirement date when you ship the version

A version with no retirement plan becomes permanent, and permanent versions are how an API accumulates seven parallel endpoints for one concept. When you merge the PR that introduces v2, the same PR description should state the intended sunset window for v1.

Retirement is a sequence, not a switch: freeze (security fixes only), then return `410 Gone` with a link to the successor while the code still exists, then delete the code after the grace period. The `410` phase is what separates a professional retirement from an outage that a client discovers at 3 a.m.

## Implementation Steps

### Step 1: Turn on global URI versioning with a safe default

Enable versioning once, in the bootstrap file, before any route is registered. Setting `defaultVersion` means existing unversioned routes keep working while you migrate controllers, instead of returning 404 the moment versioning is enabled.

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

With this configuration a controller declared as `version: '2'` answers on `/v2/...`, and anything with no explicit version answers on `/v1/...`. Confirm the prefix in the logs before writing more controllers — `prefix: 'v'` is the default, but a custom prefix silently changes every documented URL.

### Step 2: Declare versions at controller and route level

Set the version on the controller when the entire resource moves together, which is the common case. Use route-level `@Version()` only for the endpoints that genuinely diverge earlier than the rest of the resource.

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

Both controllers inject the same `InvoicesService`. The difference between the versions lives entirely in the DTO and the presenter — which is exactly the boundary that should carry it.

### Step 3: Split DTOs per version while keeping one domain model

Each version gets its own request DTO with its own validation rules. The domain filter object is version-neutral, so the service never sees version-specific shapes.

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

v2 replaces `page` with a cursor and accepts multiple statuses. Neither change touches `InvoiceService.list()`, and v1's single-status, offset-paged behaviour is preserved byte for byte.

### Step 4: Keep the neutral endpoints reachable from every version

Register operational controllers as `VERSION_NEUTRAL`. They answer at both `/health` and `/v1/health`, so probes never need to know the current API version.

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

Keep this set deliberately small. Health, readiness, and a version-discovery document are usually enough; anything a client calls for business reasons belongs to a version.

### Step 5: Add deprecation and sunset headers with middleware

Read the version from the request path and attach the standard headers to every response from a deprecated version. Doing it in middleware guarantees coverage — a controller added later cannot forget it.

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

Now verify the headers on a real request rather than assuming the middleware ran:

```bash
curl -sI http://localhost:3000/v1/invoices | grep -Ei "deprecation|sunset|link"
```

### Step 6: Document each version separately

Generate one OpenAPI document and split it by path prefix, so each version gets a reader-facing page and a URL that SDK generators can consume independently.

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

Call it after `enableVersioning()`:

```typescript
// src/main.ts (continued)
setupVersionedDocs(app, ['v1', 'v2']);
```

Each document now contains only its own endpoints. Add a short index page that lists both with their support status, so a new integrator starts on v2 without reading a changelog.

### Step 7: Measure real version usage before removing anything

Count requests per version, per consumer, and per route. Guessing which clients remain on v1 is how a sunset turns into an incident.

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

Query the metric by version and consumer before each step of the retirement sequence. A version with zero requests for thirty consecutive days is a safe candidate; a version with one caller at 2% of traffic is a conversation with a specific team.

### Step 8: Cover the version matrix in CI

Run the contract suite once per supported version. Parameterise the base URL so one suite covers all of them instead of maintaining parallel test folders.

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

The v1 branch of that assertion is the contract test that protects the old clients: it fails the moment someone "tidies up" the response envelope.

### Step 9: Retire a version in a controlled sequence

Move through the phases in order, and let data — not a calendar reminder — decide when each phase can advance.

```text
Phase 1  Deprecate   response headers + changelog entry + sunset date published
Phase 2  Freeze      no feature work; security and correctness fixes only
Phase 3  410 Gone    return 410 with a Link to the successor, code still deployed
Phase 4  Keep alive  30 days of 410 exposure with telemetry on who is still calling
Phase 5  Remove      delete controllers, DTOs, presenters, and the contract suite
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

Attach the guard at the controller level during Phase 3, keep it deployed for the grace period, and only then delete the code. When the guard has produced no non-monitoring traffic for the full window, removing the version is a code review, not a risk decision.

## Conclusion

Versioning is the easy half: one call to `enableVersioning()` and the router does the work. Compatibility is the half that requires discipline — per-version DTOs, a translation layer at the controller boundary, deprecation headers applied by middleware rather than by memory, documentation split per version, and telemetry that names the clients still on the old contract.

The teams that do this well share one habit: they budget for the end of a version on the day it ships. A version with a published sunset date, a frozen feature scope, and a measured retirement window costs a fraction of the version that lives forever because nobody could prove it was safe to remove.
