# Modul-Subscription-Core

> Pure business logic for subscription management. Zero infrastructure dependencies.

## What is this?

This package contains the **core business logic** of a subscription management system, extracted into pure TypeScript functions with **no dependencies on:**

- ❌ Any ORM or database
- ❌ Any cloud provider (Cloudflare Workers, AWS Lambda, etc.)
- ❌ Any payment gateway (Xendit, Stripe, etc.)
- ❌ Any frontend framework
- ❌ Any external service

## What's Included

| Module | What it does | File |
|--------|-------------|------|
| **types** | Domain models (Subscription, Plan, Order, etc.) | `src/types.ts` |
| **state-machine** | Valid status transitions, lifecycle rules | `src/state-machine.ts` |
| **billing** | Period calculations, trial dates, renewal detection | `src/billing.ts` |
| **pricing** | Proration, discounts, tax, currency formatting | `src/pricing.ts` |
| **idempotency** | Key generation for duplicate prevention | `src/idempotency.ts` |
| **validation** | Plan/order/subscription validation rules | `src/validation.ts` |

## Installation

```bash
npm install modul-subscription-core
# or
yarn add modul-subscription-core
# or
pnpm add modul-subscription-core
```

## Usage Examples

### 1. Check if a subscription can be cancelled

```typescript
import { canCancelSubscription } from "modul-subscription-core";

const canCancel = canCancelSubscription("active", false);
// → true

const canCancel2 = canCancelSubscription("active", true);
// → false (already scheduled for cancellation)
```

### 2. Calculate the next billing period

```typescript
import { calculateBillingPeriod } from "modul-subscription-core";

const period = calculateBillingPeriod({
  billingCycle: "monthly",
  startDate: new Date("2026-01-15"),
});

// period.end = Date("2026-02-15")
// period.durationDays = 31
```

### 3. Validate a plan before saving

```typescript
import { validatePlan } from "modul-subscription-core";

const result = validatePlan({
  id: "plan-123",
  name: "Pro Monthly",
  price: 99000,
  currency: "IDR",
  billingCycle: "monthly",
  trialDays: 14,
  isActive: true,
  createdAt: "2026-01-01T00:00:00Z",
  updatedAt: "2026-01-01T00:00:00Z",
});

if (!result.isValid) {
  console.error(result.errors); // ["Plan price cannot be negative"]
}
```

### 4. Check state transition validity

```typescript
import { assertValidTransition } from "modul-subscription-core";

// This will throw with a descriptive error:
assertValidTransition("cancelled", "past_due");
// ❌ Error: Invalid subscription transition: "cancelled" → "past_due".
//    Valid next statuses from "cancelled" are: active
```

### 5. Generate a deterministic renewal key

```typescript
import { buildRenewalIdempotencyKey } from "modul-subscription-core";

const key = await buildRenewalIdempotencyKey(
  "user-123",
  "sub-456",
  "2026-04-01T00:00:00Z"
);
// → "renewal:3f9a2b1c4d5e6f70"
// Calling again with same args = same key (prevents double-charging)
```

### 6. Format amounts for display

```typescript
import { formatAmount } from "modul-subscription-core";

formatAmount(99000, "IDR"); // → "Rp 99.000"
formatAmount(9900, "USD");  // → "$99.00"
formatAmount(100, "JPY");   // → "¥100"
```

## How to Integrate

This library is pure business logic. Your infrastructure layer (workers, API routes, etc.) should:

1. **Validate** the business operation using this library
2. **Execute** the infrastructure operation (DB, API calls, queues)
3. **Record** the result

```typescript
// Example: subscription activation in a worker
import { assertValidTransition } from "modul-subscription-core";

// 1. Validate the transition
assertValidTransition(oldStatus, "active");

// 2. Your worker handles the infrastructure (DB, queues, API calls)
await db.update(subscriptions).set({ status: "active" }).where(eq(subscriptions.id, id));
```

## Package Structure

```
Modul-Subscription-Core/
├── package.json          # Zero runtime dependencies!
├── tsconfig.json
├── .gitignore
└── src/
    ├── index.ts          # Public API exports
    ├── types.ts          # Domain models
    ├── state-machine.ts   # Status transitions
    ├── billing.ts         # Date calculations
    ├── pricing.ts         # Money math
    ├── idempotency.ts     # Key generation
    └── validation.ts      # Input validation
```

## Dependencies

**Runtime:** None 🎉

**Dev:** `typescript` (for type checking only)

## Why Extract This?

By putting all "what should happen" rules in one place, your infrastructure code just calls these functions:

- **Another Cloudflare Workers project** — import directly
- **An AWS Lambda project** — bundle with esbuild
- **A Node.js Express API** — use directly
- **A Next.js app** — use in API routes
- **Any JavaScript/TypeScript environment** — it just works

## License

MIT

---

_Maintained as a standalone subscription-core module._
