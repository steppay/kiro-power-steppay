# Product Management

## Concept

A StepPay product represents a sellable item combined with price plans. Products and price plans have a 1:N relationship — **a product without a price plan cannot be ordered**.

After creating a product via API, you must create a price plan separately.

## Product Types

- `BOX`: Physical delivery product (books, electronics, subscription boxes)
- `SOFTWARE`: SaaS, digital product (online services, digital content)
- `INVOICE`: Instant product created from the invoice page
- `BUNDLE`: Multiple products sold as a package
- `DRAFT`: Pending approval in mall-in-mall (awaiting parent merchant approval)

## Product Status

- `SALE`: On sale (visible to customers, orderable)
- `OUT_OF_STOCK`: Sold out
- `UNSOLD`: Unpublished (not displayed in the store)
- `WAITING_APPROVAL`: Pending approval

## API

### Create Product

```
POST /api/v1/products
```

```json
{
  "type": "SOFTWARE",
  "status": "SALE",
  "name": "Premium Plan",
  "useCombination": true,
  "enabledDemo": false
}
```

With free trial enabled:
```json
{
  "type": "SOFTWARE",
  "status": "SALE",
  "name": "Premium Plan",
  "enabledDemo": true,
  "demoPeriod": 14,
  "demoPeriodUnit": "DAY"
}
```

Key response fields:
- `id` (number): Product ID
- `code` (string): Product code (prefixed with `product_`)
- `type`, `status`, `name`: Basic info
- `prices` (array): Associated price plans
- `optionGroups`, `optionCombinations`: Option info
- `quantity` (number|null): Inventory (null = unlimited)

### List Products

```
GET /api/v1/products
```

### Get Product Details

Uses the string **code** (e.g., `product_xxx`), not the numeric ID:

```
GET /api/v1/products/{product_code}
```

### Update Product

Uses the numeric **ID** (not the code):

```
PUT /api/v1/products/{product_id}
```

### Delete Product

```
DELETE /api/v1/products/{product_id}
```

### Change Product Publish Status

```
PUT /api/v1/products/{product_id}/status
```

## Product Options

Combination-type options are supported. Multiple options can be combined to create product variants. Each option can have independent pricing and inventory management.

## Inventory Management

- One-time purchases: Deducted by order quantity
- Subscription products: Deducted on first order and each renewal
- Independent management per option
- Set `quantity: null` for unlimited stock
