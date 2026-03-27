# Subscription Management

## Concept

A subscription represents a customer's agreement to recurring payments. In StepPay, subscriptions are not created directly via API — they are automatically created when a `RECURRING_INITIAL` order is paid.

Price plan types that create subscriptions: `FLAT`, `BUNDLE`, `USAGE_BASED`, `UNIT_BASED`

## Subscription Status

- `ACTIVE`: Active, service accessible
- `UNPAID`: Suspended due to scheduled payment failure (recoverable — automatic retry)
- `PENDING_CANCEL`: Cancellation pending (recoverable)
- `CANCELED`: Permanently canceled (not recoverable)
- `PENDING_PAUSE`: Pause pending (recoverable)
- `PAUSE`: Paused (recoverable)
- `EXPIRED`: Expired (not recoverable)

## Billing Mode

### Prepaid Subscription
- No additional charges on expiry/cancellation
- Renewal count starts at 1

### Postpaid Subscription
- A final RECURRING order is created before cancellation/expiry
- Renewal count starts at 0

## API

### List Subscriptions

```
GET /api/v1/subscriptions
```

### Get Subscription Details

```
GET /api/v1/subscriptions/{subscription_id}
```

### Pause Subscription

```
POST /api/v1/subscriptions/{subscription_id}/pause
```

### Resume Subscription

```
POST /api/v1/subscriptions/{subscription_id}/resume
```

### Cancel Subscription

```
POST /api/v1/subscriptions/{subscription_id}/cancel
```

### Renew Subscription

```
POST /api/v1/subscriptions/{subscription_id}/renew
```

### Change Billing Date

```
PUT /api/v1/subscriptions/{subscription_id}/billing-date
```

### Change Payment Method

Changing the payment method requires issuing a new billing key:

1. Create a `PAYMENT_METHOD` type order
2. Generate a payment link and redirect the customer
3. Customer enters new payment information
4. Subscription payment method updates automatically

### Change Subscription Interval

```
PUT /api/v1/subscriptions/{subscription_id}/interval
```

### Subscription Item Management

```
POST   /api/v1/subscriptions/{subscription_id}/items      # Add item
PUT    /api/v1/subscriptions/{subscription_id}/items/{id}  # Update item
DELETE /api/v1/subscriptions/{subscription_id}/items/{id}  # Remove item
PUT    /api/v1/subscriptions/{subscription_id}/items/{id}/replace  # Replace item
```

## Renewal Failure Recovery

An automatic recovery process runs when a payment fails. Retries occur at **1, 3, 5, 10, and 14 days** after the initial failure. On successful recovery, the subscription returns to `ACTIVE` status.

## Integration Pattern

```typescript
// After order creation and payment → subscription auto-created
// Retrieve subscription IDs from order query
const order = await getOrder(orderId);
const subscriptions = order.subscriptions.map(
  sub => new SubscriptionEntity(organization, sub.id)
);

// Sync subscription status changes via webhooks
// Always verify signature first — see steering/webhook.md for implementation
@Post('/webhook')
async handleWebhook(@Req() req: RawBodyRequest<Request>) {
  const rawBody = req.rawBody.toString();
  verifySignature(rawBody, req.headers['steppay-signature'], webhookSecret);

  const payload = JSON.parse(rawBody);
  await organizationService.handleWebhookEvent(payload);
}
```

## Order Cancellation and Subscription Relationship

See `steering/order-management.md` for details on how order cancellation and refunds affect subscriptions.
