---
title: "In-App Purchases and Subscriptions with StoreKit 2"
description: "An advanced tutorial on building a production purchase layer with StoreKit 2 — product loading, purchase outcomes, transaction verification, entitlement derivation, subscription renewal states, refunds, and server-side notifications."
category: "mobile"
technology: "swift"
difficulty: "advanced"
type: "tutorial"
locale: "en"
---

# In-App Purchases and Subscriptions with StoreKit 2

## Summary

This tutorial builds a complete, production-shaped purchase layer for an iOS app using StoreKit 2. You will model products in App Store Connect, load them with `Product.products(for:)`, run purchases that handle all four outcomes (success, pending, cancelled, error), derive entitlements exclusively from verified transactions, keep a transaction listener alive for the entire app lifetime, report auto-renewable subscription state including grace period and billing retry, and forward signed transactions to a backend that consumes App Store Server Notifications V2.

The final result is a `StoreManager` you can drop into a real app: it knows what the user has paid for, survives relaunches, refuses unverified payloads, delivers consumables exactly once, and degrades gracefully when the network is unavailable. The code targets iOS 17 for the observation model but the StoreKit 2 APIs themselves work back to iOS 15.

## Target Audience

- iOS developers who already ship apps and now need to charge for them, whether with a one-time unlock, a subscription, or consumable credits.
- Expected developer level: Advanced — you should be comfortable with Swift concurrency, `@Observable` state, and reading Apple framework documentation without a hand-holding wrapper.

## Prerequisites

- Xcode 15 or newer, with an iOS 17 simulator and a physical device for sandbox testing.
- A paid Apple Developer Program membership, because in-app purchase products, sandbox testers, and server notifications all require a real App Store Connect team.
- At least one product configured in App Store Connect, or a local StoreKit configuration file for offline development.
- Working knowledge of `async/await`, `Task`, and structured concurrency cancellation.
- Basic familiarity with `@Observable` (or `ObservableObject` if you are back-deploying) and SwiftUI view composition.
- An HTTPS backend you control, for the server-side verification section. A local server tunnelled through a proxy is acceptable for development.

## Learning Objectives

By the end of this tutorial, you will be able to:

- Explain why StoreKit 2 exists, what changed from the receipt-based flow, and what it still does not solve.
- Define consumable, non-consumable, and auto-renewable products and load them safely at runtime.
- Handle all four purchase outcomes, including Ask to Buy pending transactions, without granting access prematurely.
- Derive entitlements from `Transaction.currentEntitlements` instead of from a purchase call's return value.
- Keep `Transaction.updates` running for the whole app lifetime and explain what breaks when you do not.
- Interpret subscription renewal state, grace period, and billing retry, and surface them accurately in the UI.
- Verify signed transactions on a server and react to App Store Server Notifications V2 without double-granting entitlements.
- Test the whole flow with a StoreKit configuration file and `SKTestSession` before touching sandbox.

## Context and Motivation

Monetization is the part of an iOS app where a small bug costs real money in both directions. Grant access to someone who never paid and you have given away your product; refuse access to someone who did pay and you have generated a support ticket, a one-star review, and possibly a refund request.

The first generation of in-app purchase code made this hard. You received an opaque base64 receipt blob, shipped it to your server, and called a verification endpoint that Apple has since deprecated. Every launch required a network round trip before you could decide whether the user was a subscriber, and offline launches either failed closed (angry paying users) or failed open (free product). Consumables were worse, because the only durable record of a purchase was a receipt you had to parse.

StoreKit 2 changes the shape of the problem. Transactions are discrete objects signed by Apple, verifiable on device with Apple's public key, and available as an asynchronous stream that continues from where the user left off. Entitlement checks become local and instant, while the server keeps a parallel signed copy for authority and reconciliation.

What StoreKit 2 does *not* change is the trust boundary. The device tells you what the App Store believes; it does not tell you what your business rules allow. High-value digital goods, cross-device entitlements, fraud review, and account-level bans still belong on your server. This tutorial teaches both halves and, critically, where the line sits between them.

## Core Content

### The StoreKit 2 Mental Model

StoreKit 2 is built around four primitives, and almost every bug in a purchase layer comes from confusing them:

| Primitive | What it represents | How you obtain it |
|-----------|--------------------|-------------------|
| `Product` | A catalog entry configured in App Store Connect | `Product.products(for:)` |
| `Transaction` | One signed record of a purchase, renewal, or refund | Purchase result, `Transaction.updates`, or `Transaction.currentEntitlements` |
| `VerificationResult` | A wrapper that says whether Apple's signature checked out | Every API that returns a transaction or product |
| `Product.SubscriptionInfo` | The renewal contract attached to a subscription product | `product.subscription` |

A `Product` is not a purchase. A purchase call is not an entitlement. A transaction is the only durable fact, and a *verified* transaction is the only fact you may act on. Keep those four sentences in mind and the rest of the API becomes predictable.

The second mental shift is that StoreKit is an event source, not a request-response client. Purchases can complete while your app is in the background, subscriptions renew at 3 a.m., refunds land weeks later, and a child's Ask to Buy approval can arrive hours after the request. Every one of those events arrives through `Transaction.updates`, which is why the listener in this tutorial is started at app launch rather than when a paywall opens.

### App Store Connect as the Source of Product Truth

Product identifiers live in App Store Connect, not in your binary. Your code references strings; the store resolves them into `Product` objects containing localized price, display name, and subscription metadata. That indirection is useful (you can change prices without an app update) and dangerous (a typo'd identifier returns nothing at runtime, on a screen where the user expects a buy button).

Three rules keep this manageable:

- Keep identifiers in one place, derived from an enum rather than scattered string literals.
- Treat an empty product list as a first-class UI state, not as an error to log and forget. Products fail to load for reasons entirely outside your code: the product is missing, not approved, or the device is offline.
- Never hardcode a price string. `product.displayPrice` is formatted for the user's storefront; a hardcoded "$4.99" is wrong in most of the world.

Auto-renewable subscriptions add a subscription group. Products in the same group are mutually exclusive, which is how the App Store handles upgrades and downgrades: purchasing a higher tier ends the lower one at the right moment, and StoreKit reports that transition through `Transaction.isUpgraded` and the renewal info rather than as two independent entitlements.

### Loading Products and the VerificationResult Contract

`Product.products(for:)` returns only the identifiers the store could resolve. It does not throw for an unknown identifier; the missing product simply does not appear in the array. That behavior is deliberate and it means you must reconcile the result against what you asked for.

Products arrive as `VerificationResult<Product>`. The wrapper exists because StoreKit trusts nothing it did not sign, including catalog metadata. An unverified product still carries data, but that data is attacker-controlled in the threat model the API is designed for, and using it to render a price is how a jailbroken device ends up showing a one-cent subscription.

In practice you verify products exactly like transactions: unwrap, and on failure drop the product and record a diagnostic. A dropped product produces a visibly incomplete paywall, which is a far better failure mode than a misleading one.

### The Purchase Flow and Its Four Outcomes

`product.purchase(options:)` returns a `Product.PurchaseResult` with three cases plus a future-proof default:

- `.success(VerificationResult<Transaction>)` — the purchase went through. Verify the transaction, apply the entitlement, then call `finish()`.
- `.pending` — the purchase is deferred, usually Ask to Buy. Do not grant anything. The real transaction will arrive through `Transaction.updates` later, possibly on a different launch. Show a message that explains approval is pending.
- `.userCancelled` — the user backed out. Grant nothing and show nothing alarming.
- The `@unknown default` case — a future StoreKit version added an outcome. Treat it as "no entitlement" and log it, so a future OS does not crash your app.

The ordering inside the success branch matters and it is easy to get backwards. You verify, you grant, and *then* you finish. Calling `finish()` before persisting the entitlement means a crash in between leaves the transaction marked complete with nothing delivered, and the only recovery path is asking the user to restore — which will not help, because StoreKit considers it done. Finishing last makes the operation at-least-once, and idempotent delivery on your side makes that safe.

`finish()` exists because StoreKit keeps unfinished transactions in a queue and replays them through `Transaction.updates` until you acknowledge them. That queue is your crash recovery, and abandoning it turns into a paywall loop where the user is charged and never unlocked.

### Entitlements Come From Transactions, Not From Purchase Calls

The most common architectural mistake is treating the purchase result as the entitlement. That works on the happy path and fails everywhere else: a reinstall, a device swap, a renewal, a refund, or two launches on either side of a sandbox reset.

The correct source is `Transaction.currentEntitlements`, an async sequence that yields one verified transaction per active entitlement — non-consumables owned, subscriptions currently in a paid or grace period. Iterating it at launch and after every purchase gives you a set that is correct regardless of how the user arrived there.

Two filters are easy to forget. A transaction can be present in `currentEntitlements` and still not grant access if it was refunded (`revocationDate != nil`) or if its `expirationDate` is already in the past. Additionally, an upgraded subscription leaves the old transaction in the stream with `isUpgraded == true`; skipping upgrades avoids granting two tiers at once during a proration window.

Because `currentEntitlements` is a stream, not a snapshot, you must decide whether to take one pass or listen continuously. One pass at launch plus a re-read after each transaction update is enough for most apps and keeps state transitions easy to reason about; a long-lived listener is also valid but must be handled with the same care as the transaction listener.

`Transaction.all` is the complementary API: the full purchase history, including consumables. Use it for reconciliation and account recovery, not for entitlement checks — it grows without bound and includes long-expired items.

### Listening to Transaction.updates for the Whole App Lifetime

`Transaction.updates` delivers everything the App Store did to this Apple ID that your app has not acknowledged: purchases that completed out of process, renewals, refunds, revocations, and pending purchases that were finally approved. If this listener is not running, those events sit in a queue until the next launch that does run it. If it is running but scoped to a view, they arrive only while that view exists — which is how users end up "losing" a renewal that started perfectly.

Start it at the root of the app, before the first screen renders, and keep the task alive for the process lifetime. In SwiftUI the clean way is a task attached to the app or root scene, storing the `Task` handle so you can cancel it deliberately in tests and previews.

Every event must be verified, applied, and finished. The one exception is a transaction you cannot handle at all, such as a product identifier you do not recognize from a removed SKU: log it, do not finish it, and let it surface to the next app version that can process it. Finishing something you did not understand is how entitlements silently disappear.

There is a subtle ordering requirement: if the event stream starts *after* your first entitlement read, an event can land between the two and be applied twice. Applying is idempotent in the design below, so the consequence is a duplicated log line rather than a duplicated charge, but it is worth knowing why the pattern tolerates the overlap instead of pretending it does not exist.

### Auto-Renewable Subscriptions: Status, Grace Period, Billing Retry

A subscription has a lifecycle that a boolean cannot represent. `product.subscription?.status` returns the status array for the subscription group, and its `state` is the value your UI should actually be driven by:

- `.subscribed` — paid and active. Grant access.
- `.inGracePeriod` — the renewal charge failed but Apple is giving the user a short window to fix payment. Grant access with a soft warning banner.
- `.inBillingRetryPeriod` — Apple is retrying the charge. Grant or restrict based on your policy, but tell the user; silently cutting them off mid-cycle feels like a bug.
- `.expired` — no longer paid. Revoke.
- `.revoked` — refunded, or revoked by Family Sharing controls. Revoke.

The renewal info attached to each status carries `willAutoRenew`, which is the flag behind "your subscription will expire" messaging. A user who turned off auto-renew is still a subscriber; they are simply not going to renew, and treating that as churn prematurely confuses billing.

Status is an async property, so it can throw. Store the last known good value and keep serving it rather than collapsing to "no subscription" when the network drops — a transient failure that revokes a paying user's access is exactly the support ticket you cannot afford.

### Consumables, Refunds, Revocation, and Upgrades

Consumables deserve their own paragraph because they break the entitlement model. A consumable transaction is finished the moment it is delivered, so `currentEntitlements` will never contain it. You are responsible for the ledger: persist the transaction identifier, compare against the set of identifiers you have already applied, and only then credit the user.

`Transaction.updates` includes refund notifications for consumables too, in the form of a transaction with a `revocationDate`. You cannot claw back 100 credits reliably, but you can flag the account, which is what a fraud policy actually does.

For non-consumables and subscriptions, revocation is straightforward: recompute entitlements from `currentEntitlements` and the revoked item drops out. For upgrades, check `isUpgraded` and `ownershipType` — a Family Sharing member's entitlement is real but is not a purchase by that user, and a server that records it as a sale will overcount revenue and mishandle refunds.

### Server-Side Truth: Signed Transactions and Notifications V2

On-device verification proves Apple signed the payload. It does not prove the payload you are looking at is the whole story, and it cannot defend your backend against a modified client. The server needs its own copy, obtained from two sources:

- The client forwards `verification.jwsRepresentation` after a purchase, and your server re-verifies the signature chain with Apple's root certificates before recording anything.
- Apple sends App Store Server Notifications V2 to an HTTPS endpoint you register, covering renewals, expirations, refunds, and billing failures that happen while your app is not running.

Both payloads are JWS, both are verified against a certificate chain rooted at Apple, and both must be treated as unauthenticated input until that chain checks out. Never trust `transactionId` from a request body: verify first, then read.

The notifications you cannot ignore are `SUBSCRIBED`, `DID_RENEW`, `EXPIRED`, `DID_FAIL_TO_RENEW`, `GRACE_PERIOD_EXPIRED`, `REFUND`, `REVOKE`, and `PRICE_INCREASE`. Map each to a state machine over your own subscription record keyed by `originalTransactionId` — not `transactionId`, which changes on every renewal and will create a new subscription row each month if you get this wrong.

`appAccountToken` is the bridge between an App Store transaction and your user account. Set it at purchase time to a UUID that already identifies the user in your system, and the value arrives in every subsequent transaction and notification. Without it you are matching on nothing but time and product, which is how two accounts end up sharing one subscription.

Finally, handle retries and out-of-order delivery. Apple retries failed notification deliveries for days, so your handler must be idempotent on `notificationUUID`, and it must tolerate receiving `EXPIRED` before the `DID_RENEW` that preceded it. Store the event, compare timestamps from the signed payload, and only move the state forward.

### Testing Matrix: Configuration File, Sandbox, TestFlight, Production

Four environments behave differently, and the differences cause most "works on my machine" purchase bugs:

- A `.storekit` configuration file provides instant, offline, deterministic products with no App Store Connect round trip. Renewals can be accelerated to seconds. Use it for UI work and unit tests.
- `SKTestSession` (the `StoreKitTest` framework) drives that configuration programmatically in tests: clear transactions, force a failed purchase, simulate a renewal, or expire a subscription on demand.
- Sandbox uses real App Store infrastructure with sandbox testers, real latency, and real edge cases — Ask to Buy, interrupted purchases, and account switching. Sandbox renewals run on compressed schedules (five minutes for a one-month subscription is the classic surprise).
- TestFlight and production share behavior but differ in the `environment` field inside the signed payload, which your server must read rather than assume.

A test plan that only covers the configuration file will miss every timing bug; a test plan that only covers sandbox is not repeatable. Use the file for logic and the sandbox for reality.

## Code Examples

### Product Catalog and Shared Identifiers

One enum owns every identifier, so a typo becomes a compile-time failure instead of a missing paywall row.

```swift
import StoreKit

enum StoreProduct: String, CaseIterable, Identifiable {
    case proMonthly = "com.example.app.pro.monthly"
    case proYearly = "com.example.app.pro.yearly"
    case credits10 = "com.example.app.credits.10"

    var id: String { rawValue }

    var grantsPro: Bool {
        switch self {
        case .proMonthly, .proYearly: return true
        case .credits10: return false
        }
    }

    var isConsumable: Bool { self == .credits10 }
}
```

### StoreManager: One Source of Purchase State

The manager owns products, entitlements, and subscription status. It is `@MainActor` because every UI read must be consistent, and `@Observable` so SwiftUI re-renders without manual object plumbing.

```swift
import StoreKit
import Observation

@Observable
@MainActor
final class StoreManager {
    private(set) var products: [StoreProduct: Product] = [:]
    private(set) var proUnlocked = false
    private(set) var subscriptionState: Product.SubscriptionInfo.RenewalState?
    private(set) var willAutoRenew = true
    private(set) var isLoadingProducts = false
    private(set) var lastErrorMessage: String?

    private let accountToken: UUID
    private var updatesTask: Task<Void, Never>?

    init(accountToken: UUID) {
        self.accountToken = accountToken
    }

    func start() async {
        beginObservingTransactions()
        await loadProducts()
        await refreshEntitlements()
    }

    func loadProducts() async {
        isLoadingProducts = true
        defer { isLoadingProducts = false }

        do {
            let requested = Set(StoreProduct.allCases.map(\.rawValue))
            let loaded = try await Product.products(for: requested)

            var resolved: [StoreProduct: Product] = [:]
            for result in loaded {
                guard case .verified(let product) = result,
                      let known = StoreProduct(rawValue: product.id) else { continue }
                resolved[known] = product
            }
            products = resolved

            let missing = requested.subtracting(resolved.keys.map(\.rawValue))
            if !missing.isEmpty {
                lastErrorMessage = "Unavailable products: \(missing.sorted().joined(separator: ", "))"
            }
        } catch {
            lastErrorMessage = "Could not load the store: \(error.localizedDescription)"
        }
    }

    private func beginObservingTransactions() {
        updatesTask?.cancel()
        updatesTask = Task { [weak self] in
            for await update in Transaction.updates {
                guard let self else { return }
                guard let transaction = await self.verified(update) else { continue }
                if await self.claim(transaction) {
                    await transaction.finish()
                }
            }
        }
    }

    private func verified<T>(_ result: VerificationResult<T>) async -> T? {
        switch result {
        case .verified(let value):
            return value
        case .unverified(_, let error):
            lastErrorMessage = "Signature verification failed: \(error.localizedDescription)"
            return nil
        }
    }
}
```

Note the shape of the listener: it never throws, it re-checks verification for every event, and it only finishes transactions it actually applied. A failure to apply therefore leaves the transaction queued for the next launch instead of losing it.

### Deriving Entitlements From currentEntitlements

This is the function that decides whether a user is a paying customer. Everything else is bookkeeping around it.

```swift
extension StoreManager {
    func refreshEntitlements() async {
        var unlocked = false

        for await result in Transaction.currentEntitlements {
            guard let transaction = await verified(result),
                  transaction.revocationDate == nil,
                  transaction.isUpgraded == false,
                  let product = StoreProduct(rawValue: transaction.productID),
                  product.grantsPro else { continue }

            if let expiration = transaction.expirationDate, expiration <= .now {
                continue
            }
            unlocked = true
        }

        proUnlocked = unlocked
    }

    func apply(_ transaction: Transaction) async {
        await refreshEntitlements()
        await refreshSubscriptionState()
    }

    func claim(_ transaction: Transaction) async -> Bool {
        guard let product = StoreProduct(rawValue: transaction.productID) else {
            return false
        }

        if product.isConsumable {
            _ = await deliverCreditsIfNeeded(transaction)
            return true
        }

        await apply(transaction)
        return true
    }
}
```

The `claim` helper above routes consumables through the credit ledger and everything else through an entitlement refresh; it returns `false` only for a product identifier the current build does not know, which leaves that transaction queued instead of discarding it.

### Purchasing with All Four Outcomes

```swift
extension StoreManager {
    @discardableResult
    func purchase(_ product: Product) async -> PurchaseOutcome {
        do {
            let result = try await product.purchase(options: [
                .appAccountToken(accountToken)
            ])

            switch result {
            case .success(let verification):
                guard let transaction = await verified(verification) else {
                    return .failed("The purchase could not be verified.")
                }
                await apply(transaction)
                await transaction.finish()
                return .purchased

            case .pending:
                return .pendingApproval

            case .userCancelled:
                return .cancelled

            @unknown default:
                return .failed("Unrecognized purchase result.")
            }
        } catch {
            return .failed(error.localizedDescription)
        }
    }
}

enum PurchaseOutcome: Equatable {
    case purchased
    case pendingApproval
    case cancelled
    case failed(String)
}
```

Returning an enum instead of a `Bool` forces the UI to say something useful for `.pendingApproval`, which is the state users most often misinterpret as failure.

### Subscription Status, Grace Period, and Renewal Intent

```swift
extension StoreManager {
    func refreshSubscriptionState() async {
        let subscription = products.values.compactMap(\.subscription).first
        guard let subscription,
              let statuses = try? await subscription.status,
              let current = statuses.first else { return }

        subscriptionState = current.state
        willAutoRenew = current.state == .subscribed
    }

    var accessLevel: AccessLevel {
        switch subscriptionState {
        case .subscribed:
            return proUnlocked ? .full : .none
        case .inGracePeriod:
            return proUnlocked ? .fullWithWarning("Update your payment method to keep access.") : .none
        case .inBillingRetryPeriod:
            return proUnlocked ? .fullWithWarning("Payment failed. We are retrying.") : .none
        case .expired, .revoked:
            return .none
        default:
            return proUnlocked ? .full : .none
        }
    }
}

enum AccessLevel: Equatable {
    case full
    case fullWithWarning(String)
    case none
}
```

Because the status call can throw, the code returns early and keeps the previous value. Preserving the last known state is the difference between a flaky network and a revoked subscription.

### Paywall View and Restore

```swift
import SwiftUI

struct PaywallView: View {
    @Environment(StoreManager.self) private var store
    @State private var message: String?
    @State private var isPurchasing = false

    var body: some View {
        VStack(spacing: 20) {
            Text("Unlock Pro")
                .font(.largeTitle.bold())

            if store.isLoadingProducts {
                ProgressView("Loading plans...")
            } else {
                ForEach(StoreProduct.allCases) { item in
                    if let product = store.products[item] {
                        Button {
                            Task { await buy(product) }
                        } label: {
                            HStack {
                                Text(product.displayName)
                                Spacer()
                                Text(product.displayPrice)
                            }
                        }
                        .buttonStyle(.borderedProminent)
                        .disabled(isPurchasing)
                    }
                }
            }

            Button("Restore Purchases") {
                Task {
                    try? await AppStore.sync()
                    await store.refreshEntitlements()
                }
            }

            if let message {
                Text(message)
                    .font(.footnote)
                    .foregroundStyle(.secondary)
            }
        }
        .padding()
    }

    private func buy(_ product: Product) async {
        isPurchasing = true
        defer { isPurchasing = false }

        switch await store.purchase(product) {
        case .purchased:
            message = nil
        case .pendingApproval:
            message = "Waiting for approval. Access unlocks automatically once approved."
        case .cancelled:
            message = nil
        case .failed(let reason):
            message = "Purchase failed: \(reason)"
        }
    }
}
```

`AppStore.sync()` is the restore path. It is not a purchase and it may prompt for App Store credentials, so it belongs behind an explicit user action rather than on launch.

### Consumable Credits with Idempotent Delivery

```swift
extension StoreManager {
    private var deliveredKey: String { "deliveredTransactionIDs" }

    private var deliveredIDs: Set<UInt64> {
        get {
            let stored = UserDefaults.standard.array(forKey: deliveredKey) as? [NSNumber] ?? []
            return Set(stored.map(\.uint64Value))
        }
        set {
            UserDefaults.standard.set(newValue.map { NSNumber(value: $0) }, forKey: deliveredKey)
        }
    }

    func deliverCreditsIfNeeded(_ transaction: Transaction) async -> Bool {
        guard transaction.revocationDate == nil else { return false }

        var delivered = deliveredIDs
        guard !delivered.contains(transaction.id) else { return false }

        CreditLedger.shared.credit(transaction.quantity * 10, reason: "purchase")
        delivered.insert(transaction.id)
        deliveredIDs = delivered
        return true
    }

    func reconcileConsumables() async {
        for await result in Transaction.all {
            guard let transaction = await verified(result),
                  let product = StoreProduct(rawValue: transaction.productID),
                  product.isConsumable else { continue }
            _ = await deliverCreditsIfNeeded(transaction)
            await transaction.finish()
        }
    }
}
```

In a real app the ledger is a database or a server call, not `UserDefaults`, and the identifier check belongs in the same transaction as the credit. The pattern is what matters: persist the identifier and the effect together, so a retry cannot credit twice.

### Server Handler for App Store Server Notifications V2

The server re-verifies the signature chain and then moves a state machine keyed by `originalTransactionId`. This sketch uses Apple's server library and is deliberately thin on storage details.

```typescript
import express from "express";
import {
  SignedDataVerifier,
  Environment,
  type ResponseBodyV2DecodedPayload,
} from "@apple/app-store-server-library";

const app = express();
app.use(express.json({ limit: "512kb" }));

const verifier = new SignedDataVerifier(
  appleRootCAs,
  true,
  Environment.PRODUCTION,
  "com.example.app",
  1234567890
);

app.post("/apple/notifications", async (req, res) => {
  const { signedPayload } = req.body as { signedPayload?: string };
  if (!signedPayload) return res.status(400).send("missing payload");

  let notification: ResponseBodyV2DecodedPayload;
  try {
    notification = await verifier.verifyAndDecodeNotification(signedPayload);
  } catch (error) {
    console.error("signature verification failed", error);
    return res.status(401).send("invalid signature");
  }

  if (await alreadyProcessed(notification.notificationUUID)) {
    return res.sendStatus(200);
  }

  if (notification.notificationType === "REFUND" || notification.notificationType === "REVOKE") {
    await revokeEntitlement(notification.data?.signedTransactionInfo!);
  } else if (notification.notificationType === "EXPIRED") {
    await expireSubscription(notification.data?.signedTransactionInfo!);
  }

  await markProcessed(notification.notificationUUID);
  return res.sendStatus(200);
});
```

Two details carry the weight here. The dedupe on `notificationUUID` is what makes Apple's retry schedule safe, and the parameterized environment must match the payload's `environment` field — a production verifier pointed at sandbox traffic rejects legitimate events.

### Test Harness with SKTestSession

```swift
import XCTest
import StoreKitTest
@testable import ExampleApp

final class StoreManagerTests: XCTestCase {
    private var session: SKTestSession!

    override func setUpWithError() throws {
        session = try SKTestSession(configurationFileNamed: "Store")
        session.resetToDefaultState()
        session.clearTransactions()
        session.disableDialogs = true
        session.askToBuyEnabled = false
    }

    func testPurchaseUnlocksPro() async throws {
        let manager = StoreManager(accountToken: UUID())
        await manager.loadProducts()

        let product = try XCTUnwrap(manager.products[.proMonthly])
        let outcome = await manager.purchase(product)

        XCTAssertEqual(outcome, .purchased)
        XCTAssertTrue(manager.proUnlocked)
    }

    func testAskToBuyStaysPending() async throws {
        session.askToBuyEnabled = true

        let manager = StoreManager(accountToken: UUID())
        await manager.loadProducts()

        let product = try XCTUnwrap(manager.products[.proMonthly])
        let outcome = await manager.purchase(product)

        XCTAssertEqual(outcome, .pendingApproval)
        XCTAssertFalse(manager.proUnlocked)
    }

    func testExpiryRevokesAccess() async throws {
        session.clearTransactions()
        try session.expireSubscription(productIdentifier: StoreProduct.proMonthly.rawValue)

        let manager = StoreManager(accountToken: UUID())
        await manager.refreshEntitlements()

        XCTAssertFalse(manager.proUnlocked)
    }
}
```

These three tests cover the failure modes that matter most: a clean purchase, a deferred purchase that must not grant access, and an expiry that must revoke it. Add a refund test with `session.refundTransaction(identifier:)` once the consumable ledger exists, because refund handling is where idempotency bugs hide.

## Key Insights

- **The purchase result is an event, not a state.** Read entitlements from `Transaction.currentEntitlements` and treat `purchase(options:)` as a way to trigger an event. Every reinstall, device swap, and renewal will prove this to you.
- **Finish transactions last.** Verify, persist, grant, then `finish()`. The queue of unfinished transactions is your crash recovery; finishing early throws it away.
- **Start the listener at launch, not at the paywall.** Renewals, refunds, and approved Ask to Buy purchases happen when no paywall is on screen. A view-scoped listener loses them.
- **`.pending` is not a failure.** Ask to Buy is a supported flow with its own UX. Granting access on `.pending` is a fraud vector; reporting it as an error is a support ticket.
- **Preserve last-known status when the status call throws.** Collapsing to "not subscribed" on a transient network error revokes access from paying users.
- **Key server state on `originalTransactionId`, not `transactionId`.** The latter changes on every renewal and quietly multiplies your subscription rows.
- **Pass `appAccountToken` on every purchase.** It is the only reliable link between an App Store transaction and your user record, and it is present in all subsequent notifications.
- **Verify on both sides.** On-device verification protects your UI; server-side chain verification with Apple's roots protects your ledger and your revenue reporting.
- **Sandbox timing lies.** Renewals compressed to minutes and instant refunds will not reproduce production behavior; test the state machine with `SKTestSession`, not by waiting.
- **Consumables need a ledger, not an entitlement.** Persist the transaction identifier together with the credit, or a retry will grant twice.

## Next Steps

- Extend the manager with promotional offers and win-back offers for lapsed subscribers, which use the same transaction lifecycle but a different purchase option.
- Add server-driven paywall configuration so product order, copy, and eligibility rules can change without an app release.
- Study the `advanced-swiftui-syllabus` for the app architecture patterns that keep a purchase layer testable as the feature surface grows.
- Combine this with the `swift-background-tasks-tutorial` to refresh subscription state and drain unfinished transactions during background app refresh.
- Read the `swift-ios-security-data-protection-guide` before storing any entitlement or transaction identifier outside the app sandbox.

## Conclusion

StoreKit 2 turns in-app purchases from a receipt-parsing exercise into an event stream of signed transactions, and that shift is what makes a correct purchase layer possible. The architecture in this tutorial is small on purpose: a product catalog, a manager that owns verified state, one long-lived listener, an entitlement function that filters revocations, expirations, and upgrades, and a server that verifies the same payloads independently.

The details that decide whether it works in production are unglamorous. Finish transactions after granting, not before. Start the listener at launch. Preserve status when a network call fails. Dedupe notifications. Key everything on the original transaction identifier. Handle grace period and billing retry as distinct states rather than as "not paid yet."

Get those right and the paywall becomes boring, which is exactly what a paywall should be: the user pays, the feature unlocks, and no one has to think about it again.
