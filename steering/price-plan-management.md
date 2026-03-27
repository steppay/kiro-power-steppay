# Price Plan Management

## Concept

Price plans define the billing model for a product. Multiple price plans can be attached to a single product. A product without a price plan cannot be ordered.

## Price Plan Types

- `ONE_TIME`: One-time purchase (does not create a subscription)
- `FLAT`: Recurring subscription, flat rate (creates a subscription)
- `BUNDLE`: Bundle package subscription (creates a subscription)
- `USAGE_BASED`: Usage-based billing (creates a subscription)
- `UNIT_BASED`: Seat/unit-based billing (creates a subscription)

To create a subscription, an order containing a `FLAT`, `BUNDLE`, `USAGE_BASED`, or `UNIT_BASED` price plan must be paid.

## API

### Create Price Plan

```
POST /api/v1/products/{product_id}/prices
```

The `plan` object requires both `name` and `description`. Omitting `description` will return a validation error (`"plan.description": "required field."`).

Optional `plan` fields: `detailDescription`, `isHiddenFromShop` (default: false), `adminName`.

**One-time plan example:**
```json
{
  "plan": { "name": "Basic Plan", "description": "One-time purchase" },
  "type": "ONE_TIME",
  "price": 29900,
  "unit": "case",
  "basicServing": 1
}
```

**Subscription plan example (monthly flat rate):**
```json
{
  "plan": { "name": "Monthly Subscription", "description": "Monthly recurring plan" },
  "type": "FLAT",
  "price": 9900,
  "unit": "month",
  "recurring": {
    "interval": "MONTH",
    "intervalCount": 1
  }
}
```

`interval` values: `DAY`, `WEEK`, `MONTH`, `YEAR`. Combine with `intervalCount` for custom cycles (e.g., `"interval": "MONTH", "intervalCount": 3` for quarterly billing).

**Bundle plan example:**
```json
{
  "plan": { "name": "All-in-One Package", "description": "Bundle subscription" },
  "type": "BUNDLE",
  "price": 49900,
  "onetimeBundlePrice": 5000,
  "recurring": {
    "interval": "MONTH",
    "intervalCount": 1
  }
}
```

Key response fields:
- `id` (number): Price plan ID
- `code` (string): Plan code
- `type`: Plan type
- `enabledFirstSalePrice` (boolean): Whether first-payment discount is enabled
- `recurring`: Subscription cycle info
- `bundlePrices`: Bundle sub-items
- `onetimeBundlePrice`: Bundle first-payment additional amount

### List Price Plans

```
GET /api/v1/products/{product_id}/prices
```

### Get Price Plan Details

```
GET /api/v1/products/{product_id}/prices/{price_id}
```

### Update Price Plan

```
PUT /api/v1/products/{product_id}/prices/{price_id}
```

### Delete Price Plan

```
DELETE /api/v1/products/{product_id}/prices/{price_id}
```

## Additional Price Plan Features

- First-payment discount
- Setup fees / onboarding fees / installation fees
- Subscription expiry and automatic termination
- Postpaid billing option

## Usage-Based Pricing (USAGE_BASED)

Usage is tracked via records (actual usage) and quotas (maximum allowance).

### Report Usage

```
POST /api/v1/usages
```

### Query Usage Settlement

```
GET /api/v1/subscriptions/{subscriptionId}/calculate
```

### Billing Templates

**Tiered flat rate**: Fixed amount charged per usage tier (e.g., 0–100 units = 10,000 KRW, 101–500 units = 30,000 KRW)

**Tiered per-unit rate**: Per-unit price varies by tier (e.g., 0–100 units = 100 KRW/unit, 101–500 units = 80 KRW/unit)

## Unit-Based Pricing (UNIT_BASED)

Characteristics of unit/seat-based billing:
- **Persistence**: Once recorded, values persist until explicitly removed
- **Area calculation**: Usage units are calculated as the area under the time × seats graph
- **No reset**: Accumulated totals are not reset on subscription renewal

### Prepaid vs Postpaid

- **Prepaid**: Billed based on quota (allocated amount) at the start of each subscription cycle.
- **Postpaid**: Billed based on records (actual usage) at the end of each subscription cycle.
