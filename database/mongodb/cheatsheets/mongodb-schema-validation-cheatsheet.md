---
title: "MongoDB Schema Validation Cheatsheet"
description: "Quick reference for enforcing document shape in MongoDB: $jsonSchema validators, validationLevel and validationAction semantics, collMod updates, auditing existing documents, and staged warn-to-error rollouts."
category: "database"
technology: "mongodb"
difficulty: "advanced"
type: "cheatsheet"
locale: "en"
---

# MongoDB Schema Validation Cheatsheet

Schema validation moves part of your data contract from the application layer into the server. A collection validator is a query-filter document evaluated on every write, and the server returns `DocumentValidationFailure` (error code 121) when a document breaks the rules. This sheet covers the `$jsonSchema` keyword set, the two knobs that control when and how validation fires (`validationLevel` and `validationAction`), and the operational patterns for introducing validation to a collection that already holds data.

## Quick Reference Table

| Action | Command / Code | Description |
|--------|----------------|-------------|
| Create collection with validator | `db.createCollection("orders", { validator: S })` | Attaches validator `S` at creation time |
| Add validator to existing collection | `db.runCommand({ collMod: "orders", validator: S })` | Works on collections that already hold documents |
| Read the current validator | `db.getCollectionInfos({ name: "orders" })[0].options.validator` | Returns the validator document or `undefined` |
| Enable warn-only mode | `{ validationAction: "warn" }` in `collMod` | Writes succeed, violations are logged only |
| Enforce rejection | `{ validationAction: "error" }` in `collMod` | Default action; violating writes fail |
| Validate every write | `{ validationLevel: "strict" }` | Default level; inserts and all updates are checked |
| Skip already-invalid documents | `{ validationLevel: "moderate" }` | Updates to invalid documents are not re-checked |
| Turn validation off | `db.runCommand({ collMod: "orders", validationLevel: "off" })` | Validator document is kept but not evaluated |
| Remove the validator | `db.runCommand({ collMod: "orders", validator: {} })` | Empty validator matches everything |
| Audit violating documents | `db.orders.find({ $nor: [{ $jsonSchema: S }] })` | Runs the schema as a query filter |
| Count violations before enforcing | `db.orders.countDocuments({ $nor: [{ $jsonSchema: S }] })` | Size of the cleanup job ahead of you |
| Write one document past validation | `db.orders.insertOne(doc, { bypassDocumentValidation: true })` | Requires `bypassDocumentValidation` privilege |
| List all validators in a database | `db.getCollectionInfos({ type: "collection" })` | Filter results on `options.validator` |
| Identify the error in application logs | `error.code === 121` | `DocumentValidationFailure` |

## Common Commands

### Creating a Collection with a Validator

`createCollection` is the only way to attach a validator before the first write lands in a brand-new collection. Note that `jsonSchema` validates the top-level document, so every nested object needs its own `required` array — a `required` list on the parent does not protect fields inside `lines`.

```javascript
db.createCollection("orders", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      title: "Order contract",
      required: ["orderId", "customerId", "status", "total", "createdAt"],
      additionalProperties: false,
      properties: {
        _id: { bsonType: "objectId" },
        orderId: { bsonType: "string", minLength: 8, maxLength: 32 },
        customerId: { bsonType: "objectId" },
        status: { enum: ["pending", "paid", "shipped", "cancelled"] },
        total: { bsonType: "decimal", minimum: 0 },
        currency: { bsonType: "string", pattern: "^[A-Z]{3}$" },
        lines: {
          bsonType: "array",
          minItems: 1,
          items: {
            bsonType: "object",
            required: ["sku", "qty", "unitPrice"],
            additionalProperties: false,
            properties: {
              sku: { bsonType: "string", minLength: 1 },
              qty: { bsonType: "int", minimum: 1, maximum: 999 },
              unitPrice: { bsonType: "decimal", minimum: 0 }
            }
          }
        },
        createdAt: { bsonType: "date" }
      }
    }
  },
  validationLevel: "strict",
  validationAction: "error"
});
```

`additionalProperties: false` is the strictest useful setting, but it also means any field added later by a deployment must ship with a matching validator update first. Drop it if you want forwards-compatible writes.

### Adding a Validator to an Existing Collection

`collMod` is a database command — run it in the database that owns the collection. Changing the validator never rewrites existing documents: they are only checked the next time each one is written.

```javascript
const validator = {
  $jsonSchema: {
    bsonType: "object",
    required: ["email", "tier"],
    properties: {
      email: { bsonType: "string", pattern: "^[^@]+@[^@]+\\.[a-z]{2,}$" },
      tier: { enum: ["free", "pro", "enterprise"] }
    }
  }
};

const result = db.runCommand({
  collMod: "customers",
  validator,
  validationLevel: "moderate",
  validationAction: "warn"
});

print(result.ok === 1 ? "validator attached" : "collMod failed: " + tojson(result));
```

Running with `validationLevel: "moderate"` and `validationAction: "warn"` first is the safe introduction path. You get observable violations in the server log without rejecting live traffic, which is the only way to size the cleanup job before enforcement becomes mandatory.

### Switching Validation Level

`strict` validates every insert and every update. `moderate` still validates inserts, but only re-validates updates that touch documents which are currently valid — a legacy document that already violates the schema can be patched without being brought into compliance in the same operation. That makes `moderate` the right level while a cleanup migration is in flight.

```javascript
// Observe violations for a period, then tighten one step at a time.
db.runCommand({ collMod: "customers", validationLevel: "moderate", validationAction: "warn" });

// After the cleanup job reports zero violations, flip the action first.
db.runCommand({ collMod: "customers", validationAction: "error" });

// Only then move to strict, which also blocks updates to legacy documents.
db.runCommand({ collMod: "customers", validationLevel: "strict" });
```

### Reading and Diffing the Active Validator

`getCollectionInfos` is cheap and works on any collection, including ones you did not create. Diff it against the validator in your source control to catch drift introduced by a manual `collMod` in production.

```javascript
const options = db.getCollectionInfos({ name: "customers" })[0].options;

if (!options.validator || Object.keys(options.validator).length === 0) {
  print("no validator attached");
} else {
  printjson({
    level: options.validationLevel || "strict",
    action: options.validationAction || "error",
    validator: options.validator
  });
}
```

### Auditing Documents That Violate the Schema

`jsonSchema` doubles as a query operator, so the exact same document can be used to find offenders. `$nor` inverts the match, giving you the set of documents the validator would reject right now.

```javascript
const schema = { $jsonSchema: { required: ["email", "tier"] } };

const broken = db.customers.countDocuments({ $nor: [schema] });
print(`documents that would fail validation: ${broken}`);

// Page through them in _id order so a backfill script can resume safely.
db.customers
  .find({ $nor: [schema] }, { _id: 1 })
  .sort({ _id: 1 })
  .limit(500)
  .forEach((doc) => print(doc._id));
```

This query does not use an index unless the schema conditions are indexable, so run the count during a low-traffic window on large collections and interrupt it with `db.currentOp()` and `db.killOp()` if it starts competing with production reads.

### Disabling and Removing a Validator

`validationLevel: "off"` disables evaluation while keeping the validator document, which is useful when you need to run a bulk migration that temporarily writes out-of-contract documents. Passing an empty validator removes the rules outright — the collection then accepts any shape.

```javascript
// Temporary bypass for a bulk migration.
db.runCommand({ collMod: "customers", validationLevel: "off" });

// ... run the migration, then restore the level you had before.
db.runCommand({ collMod: "customers", validationLevel: "strict" });

// Permanent removal.
db.runCommand({ collMod: "customers", validator: {} });
```

Restoring the level after a migration is not automatic. Script the disable and re-enable in the same migration run so an interrupted job cannot leave a production collection unprotected indefinitely.

### Bypassing Validation for a Single Write

`bypassDocumentValidation` is a per-operation option available on `insert`, `update`, `findAndModify`, and aggregation stages that write (`$out`, `$merge`). It requires the `bypassDocumentValidation` action on the collection's database, so grant it to a dedicated migration role rather than to the application user.

```javascript
db.orders.insertOne(
  { orderId: "legacy-0001", total: NumberDecimal("0") },
  { bypassDocumentValidation: true }
);
```

Because the option is per-operation, a bypass never becomes a permanent hole — the next ordinary write from the same connection is validated again.

### Listing Validators Across a Database

```javascript
db.getCollectionInfos({ type: "collection" })
  .filter((info) => info.options && info.options.validator
    && Object.keys(info.options.validator).length > 0)
  .forEach((info) => print(`${info.name} -> ${info.options.validationAction || "error"}`));
```

Running this after a release is a fast way to confirm that every collection meant to be protected actually is. Collections missing from the output are silently accepting arbitrary documents.

## Code Snippets

### BSON Type Keywords

The `bsonType` keyword accepts a single type name or an array of names. Numeric types are distinct at the BSON level, so a field written as `int` fails a `long` rule and vice versa — this is the most common surprise when validating existing collections populated by different drivers.

```text
object      Embedded document                  string      UTF-8 string
array       Array of values                    bool        Boolean
objectId    ObjectId                           date        BSON date
int         32-bit signed integer              long        64-bit signed integer
double      IEEE-754 double                    decimal     128-bit decimal
number      Any numeric type (union)           null        Null value
regex       BSON regular expression            binData     Binary data
timestamp   BSON timestamp                     minKey      Minimum key sentinel
maxKey      Maximum key sentinel
```

Prefer `number` over `int` or `double` when the field may be written by different drivers — the Node.js driver stores whole numbers as `double` or `int` depending on magnitude, and a strict `int` rule will reject perfectly reasonable writes.

### Scalar Constraints: Pattern, Length, Range, Enum

```javascript
const profileSchema = {
  $jsonSchema: {
    bsonType: "object",
    required: ["username", "age", "country"],
    properties: {
      username: { bsonType: "string", minLength: 3, maxLength: 24, pattern: "^[a-z0-9_]+$" },
      age: { bsonType: "int", minimum: 13, exclusiveMaximum: 120 },
      country: { bsonType: "string", pattern: "^[A-Z]{2}$" },
      newsletter: { bsonType: "bool" },
      score: { bsonType: "double", minimum: 0, maximum: 1, multipleOf: 0.01 }
    }
  }
};
```

`pattern` uses ECMAScript regular expression syntax and is unanchored unless you add `^` and `$`. `enum` needs no `bsonType` alongside it, but adding one prevents accidental type coercion from making a numeric value match a string enum entry.

### Nested Objects and Arrays

```javascript
const shippingSchema = {
  $jsonSchema: {
    bsonType: "object",
    required: ["address"],
    properties: {
      address: {
        bsonType: "object",
        required: ["street", "city", "country"],
        additionalProperties: false,
        properties: {
          street: { bsonType: "string" },
          city: { bsonType: "string" },
          country: { bsonType: "string", pattern: "^[A-Z]{2}$" },
          postcode: { bsonType: "string" }
        }
      },
      tags: {
        bsonType: "array",
        maxItems: 12,
        uniqueItems: true,
        items: { bsonType: "string", minLength: 1 }
      }
    }
  }
};
```

`items` applies one schema to every element when given as an object, or positional schemas when given as an array. `uniqueItems: true` compares whole values, so it will not catch duplicate keys inside element objects — enforce that in the application.

### Logical Composition with `$and`, `$or`, `$not`, `$nor`

Top-level `$jsonSchema` cannot be combined with other operators in the same object. Wrap mixed conditions in `$and`, and model polymorphism with `$or`.

```javascript
const paymentSchema = {
  $and: [
    { $jsonSchema: { required: ["method", "amount"] } },
    {
      $or: [
        { $jsonSchema: { properties: { method: { enum: ["card"] }, cardLast4: { bsonType: "string" } } } },
        { $jsonSchema: { properties: { method: { enum: ["bank"] }, iban: { bsonType: "string" } } } }
      ]
    },
    { $nor: [{ $jsonSchema: { properties: { amount: { maximum: 0 } } } }] }
  ]
};
```

Each `$jsonSchema` branch is an independent assertion, which makes `$or` behave as a discriminated union on the `method` field. Keep the discriminator in its own `required` list so a document cannot skip every branch by omitting the field.

### Staged Rollout: Warn, Fix, Enforce

The safe sequence for a collection with years of history uses the same validator at three intensities. Each step is a single `collMod`, so a rollback is one command away.

```javascript
const validator = { $jsonSchema: { required: ["email", "tier"] } };

// Step 1 — observe. Nothing is rejected; violations appear in the server log.
db.runCommand({ collMod: "customers", validator, validationLevel: "moderate", validationAction: "warn" });

// Step 2 — measure. Should trend to zero as the backfill script runs.
print("violations remaining: " + db.customers.countDocuments({ $nor: [validator] }));

// Step 3 — enforce. Do this only when Step 2 reports zero.
db.runCommand({ collMod: "customers", validator, validationLevel: "moderate", validationAction: "error" });

// Step 4 — tighten. Blocks updates to legacy documents as well.
db.runCommand({ collMod: "customers", validationLevel: "strict" });
```

Step 3 with `moderate` is deliberately different from Step 4 with `strict`: the former lets a partially-migrated document be updated without a full rewrite, the latter refuses until it complies. Skipping `moderate` means the first write to any legacy document fails, which surfaces as a spike of error 121 in the application rather than as a controlled migration.

### Handling Validation Failures in the Node.js Driver

```javascript
import { MongoServerError } from "mongodb";

async function insertOrder(collection, order) {
  try {
    await collection.insertOne(order);
  } catch (error) {
    if (error instanceof MongoServerError && error.code === 121) {
      // errInfo holds the failing keyword and path, which is what you want in logs.
      const details = error.errInfo && error.errInfo.details;
      console.error("order rejected by validator", JSON.stringify(details));
      throw new Error("Order does not match the collection contract");
    }
    throw error;
  }
}
```

`errInfo.details` names the keyword that failed (`required`, `bsonType`, `pattern`) and the instance path, so log it verbatim instead of inventing your own message. The server does not tell you every violation at once — it reports the first failure — so a partially-correct document may need several iterations to fix.
