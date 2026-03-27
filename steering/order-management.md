# Order Management

## Concept

StepPay orders have a 1:N relationship with order items. A single order can contain product items, shipping fees, discounts, taxes, and other line items.

## Order Types

- `ONE_TIME`: Charged once, no recurrence
- `RECURRING_INITIAL`: First order of a subscription
- `RECURRING`: Periodically recurring charge
- `PAYMENT_METHOD`: Order for changing the payment method
- `ADD_USAGE`: Additional charge for usage/seat-based billing

When a `RECURRING_INITIAL` order is paid, a subscription is automatically created.

## Order Item Types

- `SKU`: Smallest unit of a product
- `TAX`: Tax items (e.g., VAT)
- `FEE`: Setup fees, base fees, etc.
- `SHIPPING`: Shipping cost
- `DISCOUNT`: Discounts (billing discounts, first-payment discounts, etc.)

## Order Item Status

Initial status is `CREATED` (awaiting payment) → transitions to `PAID` on payment completion. Further state transitions exist for shipping, refunds, exchanges, etc.

## API

### Create Order

```
POST /api/v1/orders
```

At least one customer identifier is required:
- `customerId` (number)
- `customerCode` (string)
- `customerUuid` (string)

Each item requires `productCode` and `priceCode` (string codes, not numeric IDs).

```json
{
  "items": [
    {
      "productCode": "product_xxxxx",
      "priceCode": "price_xxxxx",
      "currency": "KRW",
      "minimumQuantity": 1
    }
  ],
  "customerId": 12345
}
```

Optional order-level fields:
- `purchaseDeadline` (string): Payment link expiration in ISO 8601 format
- `paymentGateway` (string): Lock the payment page to a specific PG provider (default: `UNKNOWN`)
- `region` (string): Sales country code (default: `KR`)
- `currency` (string): Payment currency (default: `KRW`)

Key response fields:
- `orderId` (number): Numeric order ID (used for order retrieval/cancellation API)
- `orderCode` (string): String order code (used for payment link URL)
- `idKey` (string): Unique key for payment verification (e.g., `1687155595516RTWz7FvxD98jr2ya`). Used with `/api/payment/receipt/{idKey}` to verify payment completion.
- `type`: Order type
- `items` (array): Order items (status: `CREATED`)

Store all three identifiers (`orderId`, `orderCode`, `idKey`) — each is needed for different subsequent API calls.

### List Orders

```
GET /api/v1/orders
```

### Get Order Details

```
GET /api/v1/orders/{order_id}
```

### Cancel Order

```
POST /api/v1/orders/{order_id}/cancel
```

**Important**: Canceling a `RECURRING_INITIAL` order also cancels all associated subscriptions. Refunding a `RECURRING` order keeps the subscription active — cancel the subscription separately if needed. See `steering/subscription-management.md` for subscription cancellation API.

## Payment Integration

After creating an order, use the `orderCode` to proceed with payment. See `steering/payment-management.md` for payment methods.

## Integration Pattern

```typescript
// 1. Create order and store all three identifiers
const order = await steppayService.createOrder(userId, planItem);
await organizationRepository.save({
  steppayOrderId: order.data.orderId,      // For order retrieval/cancellation
  steppayOrderCode: order.data.orderCode,  // For payment link URL
  steppayIdKey: order.data.idKey           // For payment verification
});

// 2. Generate payment link using orderCode (not orderId)
const paymentUrl = await getPaymentLink(order.data.orderCode, successUrl, errorUrl, cancelUrl);

// 3. After payment, verify using idKey
const receipt = await fetch(`https://api.steppay.kr/api/payment/receipt/${order.data.idKey}`, {
  headers: { 'Secret-Token': SECRET_TOKEN }
});
// paymentDate !== null means payment is confirmed

// 4. After payment completion, extract subscription info
const subscriptions = order.subscriptions.map(
  sub => new SubscriptionEntity(organization, sub.id)
);
```
