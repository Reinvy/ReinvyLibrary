---
title: "Building Durable Workflows with NestJS and Temporal"
description: "A hands-on tutorial for running long-lived, failure-tolerant business processes with NestJS and Temporal: workflow and activity boundaries, deterministic workflow code, retry and compensation design, human approval via signals, dedicated workers, and time-skipping tests."
category: "backend"
technology: "nestjs"
difficulty: "advanced"
type: "tutorial"
locale: "en"
---

# Building Durable Workflows with NestJS and Temporal

## Summary

This tutorial adds durable execution to a NestJS backend by moving long-running processes out of request handlers and into Temporal workflows. You will wire the Temporal SDK into the NestJS module system, split orchestration from side effects across workflow and activity boundaries, design retries, timeouts, and compensation for an order fulfillment process, expose approval through signals and queries, run workers as their own NestJS process, and test the whole flow with a time-skipping test environment so a 24-hour approval timer completes in milliseconds.

## Target Audience

- Backend engineers who already build NestJS APIs with modules, DI, providers, and guards.
- Developers whose request handlers have grown retry loops, status columns, and cron cleanups for multi-step business processes.
- Platform engineers deciding between a job queue and a durable workflow engine for a new service.

## Prerequisites

- Working knowledge of NestJS (modules, dependency injection, controllers, lifecycle hooks).
- Solid TypeScript, including interfaces, generics, and decorators.
- Node.js 20 or newer and Docker for the local Temporal server.
- Familiarity with queues or background jobs (BullMQ, SQS, or similar) and with at-least-once delivery semantics.

## Learning Objectives

By the end of this tutorial, you will be able to:

- Explain why HTTP request scope and simple job queues cannot own a process that spans hours or human decisions.
- Choose where to draw the workflow/activity boundary so that orchestration stays deterministic and side effects stay retryable.
- Wire a Temporal client into NestJS with proper lifecycle management, and run a worker as a separate NestJS application context.
- Design retry policies, timeouts, heartbeats, and idempotent activities for external calls.
- Implement compensation (saga) logic inside a workflow instead of scattering it across services.
- Accept human approvals and expose progress with signals, queries, and workflow updates.
- Test workflows deterministically with a time-skipping test environment and verify activities with plain unit tests.

## Context and Motivation

A request handler is a terrible place to keep a business process alive. HTTP connections time out, load balancers recycle instances, and a deploy in the middle of the night drops in-flight work. The usual workaround is to persist a `status` column, add a retry loop, and schedule a cron job that hunts for stuck rows. That design works until the process has five steps, three external providers, a refund that must follow a failed payment, and an approval from an account manager that may arrive two days later. At that point the state machine lives in scattered `if` statements, and nobody can answer the question "what exactly happened to order 4812?" without reading the logs.

Temporal approaches the problem differently. Instead of persisting state transitions, you write ordinary sequential code, and the platform records the events that the code produces. When a process crashes, a worker replays those events against your code and continues exactly where it stopped. The workflow is the durable part; the side effects are isolated into activities that the platform retries on your behalf. NestJS and Temporal complement each other well: NestJS owns the API surface, configuration, validation, and dependency injection, while Temporal owns the long-running execution — as long as you respect the one rule that makes durability possible, which is that workflow code must be deterministic.

## Core Content

### Why a Request Handler Cannot Own a Long Process

Every HTTP request has a deadline. Gateways cut the connection at thirty or sixty seconds, clients retry, and a retry with a mutable database write produces a duplicate charge or a double shipment. The problem is not the deadline itself; it is that the request carries the *orchestration* of a process that outlives it.

The three standard workarounds each have a hole:

- **Status column plus cron sweeper** — the state machine becomes implicit in data. Every new transition adds a branch in the sweeper, and concurrent sweepers need advisory locks to avoid double work.
- **Job queue (BullMQ, SQS)** — solves deferral, not orchestration. A queue gives you a single retried unit of work; it does not tell you that step three failed after steps one and two succeeded, or how to undo them.
- **In-process saga service** — works until the process dies. Without a durable event log, a crashed in-flight saga is simply lost.

Durable execution engines such as Temporal keep the orchestration itself in a journal. The code you write is executed repeatedly, but the sequence of events that already happened is not; each new attempt reads the journal, replays the decisions, and then runs one more step. That is why a workflow can sleep for thirty days, wait for a human, or survive ten deploys without a single "recovery" code path.

### Workflows Versus Activities: The Split That Buys Durability

A Temporal application has two kinds of code:

- **Workflow** — the orchestration: sequencing, branching, timers, waiting for signals. It must be deterministic because it is replayed from history.
- **Activity** — a single unit of side effect: charge a card, call a courier API, write to a database, send an email. Activities are not replayed; they are retried independently and may run more than once.

The rule of thumb is to put a decision in the workflow and an interaction in an activity. An activity should be big enough to be meaningful ("authorize a payment") and small enough to be retryable ("charge once", not "fulfil the order"). Anything that talks to the outside world — HTTP, SQL, file system, clocks, random numbers — belongs in an activity, and every activity that mutates external state must be idempotent, because the platform will retry it and at-least-once is the delivery guarantee.

Keep the orchestration readable. A workflow that is a list of steps with explicit error handling is the point of the whole exercise; if the workflow starts calling repository methods or building SQL, the boundary has been crossed.

### Wiring the SDK into NestJS Modules

Temporal's TypeScript SDK ships a client, a worker, and a workflow-side library that must be bundled separately from the rest of the application. In a NestJS codebase the clean layout is:

- `src/temporal/` — the client connection and a thin service provider that owns its lifecycle.
- `src/workflows/` — workflow functions and the shared signal/query definitions. This folder must not import NestJS, database drivers, or Node built-ins, because workflow code runs inside a restricted sandbox.
- `src/activities/` — injectable NestJS providers that implement the activity functions and delegate to your real services.
- `src/contracts/` — plain TypeScript interfaces for inputs and outputs, imported by both sides with type-only imports.

NestJS lifecycle hooks fit nicely: open the gRPC connection in `onModuleInit`, close it in `onModuleDestroy`. A connection held in a singleton provider is reused across requests, which is exactly what you want, since each connection is a gRPC channel and establishing one per request is wasteful.

The worker is deliberately *not* part of the HTTP process. Running it inside the API container means a rolling deploy kills in-flight activities, and it couples worker scaling to API scaling. A dedicated NestJS application context (`NestFactory.createApplicationContext`) starts the DI container without an HTTP server and lets the same providers — database, HTTP clients, configuration — be reused by the worker.

### Determinism Rules the Workflow Sandbox Enforces

Workflow code runs in a JavaScript VM without Node APIs. No `fs`, no `net`, no `process.env`, no `crypto.randomBytes`, and no real timers. On replay, the platform re-executes your function from the beginning, feeding recorded results back; if the code takes a different branch than it did originally, the replay fails with a nondeterminism error.

The rules that follow from this:

- Read the current time from workflow APIs (`sleep`, or a timestamp passed in as input or returned from an activity), never from `Date.now()` or `new Date()`.
- Get randomness from the sandbox-safe `uuid4()` helper, or better, generate IDs inside an activity and return them.
- Do not mutate module-level state or read environment variables at module load. Anything that varies must arrive as input.
- Keep signals, queries, and timers declared with their typed helpers (`defineSignal`, `defineQuery`, `condition`, `sleep`) rather than raw primitives.
- When changing workflow logic in production, guard the change with the versioning helpers (`patched`, `deprecatePatch`) so already-running executions can replay the old branch while new ones take the new path.

One more pragmatic rule: workflow files should only import other workflow files, contract interfaces, and `@temporalio/workflow` / `@temporalio/common`. The SDK bundles them with webpack before running, and a stray NestJS import turns into a confusing bundling error.

### Retries, Timeouts, and Idempotent Side Effects

Temporal's retry policy is expressed per activity proxy and covers the common knobs: initial interval, backoff coefficient, maximum interval, maximum attempts, and a list of non-retryable error types. Two timeouts matter most:

- `startToCloseTimeout` — how long a single attempt may run. Keep it tight; a hung activity holds a worker slot.
- `heartbeatTimeout` — how long the platform waits between heartbeats before assuming the attempt died and retrying elsewhere.

Long activities should call `Context.current().heartbeat(details)` in their loop, so that a crashed worker is detected quickly and the progress details show up in the UI. Cancellation also arrives through the activity context: check `Context.current().cancelled` between chunks of work and abort cleanly.

Retries are only safe when the side effect is idempotent. The two reliable techniques are a business idempotency key (many payment providers accept one and return the original result on a repeat) and a unique constraint in your own database, for example a `payments(order_id, idempotency_key)` table where a duplicate insert returns the existing row instead of charging again. Throw `ApplicationFailure.nonRetryable(...)` for errors that will never succeed — a declined card, an invalid address, a 422 from a provider — so the workflow can handle them immediately instead of burning retries for an hour.

### Compensation Instead of Rollback

Distributed systems do not have transactions, they have undo operations. When step four fails after steps one through three succeeded, the workflow must issue compensating actions in reverse order: refund the payment, release the inventory reservation, mark the lead as abandoned.

Design compensation with the same care as the forward path:

- **Track what actually happened.** A boolean or an ID per completed step, so compensation never tries to undo a step that failed before doing anything.
- **Compensation is also an activity.** It can fail and must be retried; wrap each compensating call so one failure does not skip the remaining ones.
- **Compensation failures need an operator.** If a refund keeps failing after its retry budget, mark the workflow as needing attention, emit an alert, and let a human resolve it. Silent best-effort compensation is how money goes missing.
- **Do not compensate inside an activity.** An activity that reserves inventory and, on error, tries to refund the payment has just duplicated orchestration logic and lost its own failure history.

Compensation is not a true rollback, and saying so in the design document prevents false expectations: an email already sent cannot be unsent, so forward steps should be ordered by reversibility — reserve and authorize before you ship and notify.

### Human-in-the-Loop with Signals, Queries, and Updates

Signals are asynchronous messages into a running workflow. The workflow registers a handler with `setHandler(signalDefinition, handler)`, and any client with the workflow ID can send `handle.signal(...)`. The handler must be synchronous and side-effect free — it only mutates local state — and the workflow then wakes from a `condition()` wait.

Queries read workflow state without appending to history. A `defineQuery` handler returns a snapshot (current status, who approved, which step is running), which makes a status endpoint trivial and, unlike a database status column, always consistent with the workflow's actual position.

Updates are the write-side equivalent of a query: they run a handler with validation and return a result to the caller, so the API can tell the caller "accepted" or "rejected" instead of firing a signal into the void. Use a signal when fire-and-forget is fine and an update or a query check when the caller needs an answer.

Two practical details: `condition(predicate, timeout)` resolves to `false` on timeout rather than throwing, so always check the return value; and a wait with no timeout inside a workflow can keep an execution open for as long as the retention policy allows, which is fine for approvals but should be an explicit product decision.

### Timers, Schedules, and Unbounded Loops

`await sleep('30 days')` inside a workflow is a durable timer: the worker is not holding a thread or a connection, and the timer survives restarts because it is stored in the event history. That replaces the "create a cron job per user" pattern entirely.

For repeating processes, there are two shapes. A **Schedule** is created once through the client (`client.schedule.create`) with a cron expression and a workflow to start; it handles overlapping runs and pause/resume. A workflow that loops forever should use `continueAsNew` at the end of each iteration to reset its history size, passing the next iteration's parameters as the new input. Workflows that accumulate unlimited history eventually hit the server's event limit, and `continueAsNew` is the documented escape hatch.

Workflow IDs deserve the same attention as database keys. Using a deterministic ID derived from the business entity (`order-fulfillment-4812`) makes starting a workflow idempotent when combined with a conflict policy, and makes the workflow reachable from other services without storing a run ID.

### Dedicated Workers and Graceful Shutdown

The worker polls a task queue and executes both workflow tasks and activity tasks. Configure concurrency with `maxConcurrentActivityTaskExecutions` and `maxConcurrentWorkflowTaskExecutions`, and remember that activities are I/O-bound: the useful ceiling depends on your connection pool as much as on CPU.

Shutdown order matters. Call `worker.shutdown()` first — it stops polling and lets in-flight activities finish — then close the Temporal connection and finally the NestJS application context so database pools drain. If the process is killed before shutdown completes, that is acceptable: the platform re-delivers the unfinished work, which is exactly why activities must be idempotent.

Workers should also be versioned with the code they run. Deploying a worker with changed workflow logic while an old worker is still polling the same task queue can cause replay errors on the old worker; Temporal's worker versioning solves this by routing new executions to build IDs. Simpler teams avoid the problem by draining old workers and using `patched` guards during the transition.

### Testing Durable Workflows

The test environment from `@temporalio/testing` runs a local Temporal server with time skipping. Timers and `condition` timeouts resolve instantly when the workflow is idle, so a test that exercises a seven-day approval window finishes in milliseconds. You create the environment once per test suite, create a worker with your workflows bundle and a stub activities object, and then drive the workflow through the real client API: start it, send signals, and await the result.

Test at two levels:

- **Activities** are ordinary NestJS providers. Unit test them with mocked repositories and HTTP clients, including the idempotency branch (second call with the same key returns the first result).
- **Workflows** are tested against stub activities with Jest mocks. Assert the sequencing and the compensation path: when payment fails, was the inventory released, and was the shipment never created?

Keep the workflow tests focused on orchestration decisions rather than internals. If a workflow test needs a database, the boundary is probably in the wrong place.

### Operating the Cluster in Production

Running Temporal for real means a few operational decisions:

- **Namespace and retention** — how long finished workflow histories are kept. Short retention keeps the store small; the audit value of histories argues for a deliberate number.
- **Task queue backlog** — the schedule-to-start latency metric is the earliest signal that workers are undersized; alert on it before users see timeouts.
- **Visibility** — custom search attributes (tenant, order ID, status) make it possible to find executions, and those attributes must be set when the workflow starts.
- **Who owns the database** — the self-hosted server persists to PostgreSQL, MySQL, or Cassandra, and Temporal Cloud removes that responsibility at the cost of per-action pricing. Either way, namespace and retention configuration is on you.

## Code Examples

### Project Layout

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

### Installing Dependencies and Starting a Local Server

```bash
npm install @temporalio/client @temporalio/worker @temporalio/workflow \
  @temporalio/activity @temporalio/common

# Dev dependencies for the time-skipping test environment
npm install -D @temporalio/testing

# Local server with a web UI on http://localhost:8233
docker run --rm -p 7233:7233 -p 8233:8233 \
  temporalio/auto-setup:1.25

# Or, with the CLI installed:
temporal server start-dev
```

### Declaring the Workflow Contract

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

### Temporal Client Service for NestJS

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

### Order Fulfillment Workflow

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

  // Wait for an operator decision, but never forever.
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

    // Undo only what actually happened, newest first, and never let one
    // failed compensation skip the rest.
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

### Activity Providers with Heartbeats and Idempotency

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
    // Idempotent on the inventory side: releasing twice is a no-op.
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

### Worker Process Bootstrap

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

### Starting Workflows and Sending Signals from Controllers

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
      // Starting the same order twice returns the existing execution.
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

### Time-Skipping Workflow Test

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

  it('compensates the reservation when shipment creation fails', async () => {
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

  it('expires when nobody approves inside the approval window', async () => {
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

      // Time skipping turns the 24-hour approval timer into an instant result.
      await expect(handle.result()).resolves.toMatchObject({ outcome: 'expired' });
    });

    expect(activities.reserveInventory).not.toHaveBeenCalled();
  });
});
```

## Key Insights

- **Determinism is the contract, not a style guideline.** Any clock read, random value, or global mutation inside a workflow shows up later as a replay failure in production, often during a deploy. If it can vary between runs, move it into an activity and return the result.
- **Idempotency is the price of retries.** Temporal retries until your policy says stop, so every mutating activity needs a business key or a unique constraint. A payment provider without an idempotency key is a design smell, not a detail.
- **Keep the workflow readable.** The workflow should read like a runbook: wait for approval, reserve, charge, ship, and undo in reverse on failure. Repository calls and SQL belong in activities.
- **Check `condition` return values.** `condition(predicate, timeout)` resolves `false` on timeout; ignoring that value turns a deliberate approval deadline into a mystery "why is this order stuck" ticket.
- **Run workers outside the API process.** A dedicated application context survives API deploys, scales independently, and lets you drain work instead of dropping it.
- **Compensation is not rollback.** Order your forward steps by reversibility, and make compensation failures loud — a compensation that quietly gave up is a financial discrepancy waiting to be found.
- **Use deterministic workflow IDs.** `order-fulfillment-4812` with a conflict policy makes start-as-idempotent free and gives every service a stable handle for signals and queries.
- **Do not reach for a workflow engine for a single retried job.** A queue is cheaper when there is one step and no orchestration. Reach for Temporal when the process has multiple dependent steps, human waits, or compensation.

## Next Steps

- Read the NestJS background jobs guide to compare queue semantics with durable execution, especially for fire-and-forget work.
- Study the NestJS observability and logging guide to export worker metrics and correlate workflow IDs with request traces.
- Extend the order workflow with a child workflow per shipment and a Schedule for daily reconciliation.
- Explore the NestJS microservices guide for the inter-service side of the same system, using the workflow as the saga coordinator.

## Conclusion

Long-running processes stop being fragile when the orchestration itself is durable. By keeping workflow code deterministic and pushing every side effect into injectable activities, a NestJS service gains crash recovery, retries, human approval over days, and traceable compensation without inventing a state machine. The pieces fit naturally into the framework: a module owns the client connection, the worker runs its own application context, controllers start workflows and forward signals, and the test environment compresses a day of waiting into a millisecond. Start with one process — order fulfillment, onboarding, or a refund flow — and let the event history answer the question that logs never could.
