# StepPay Integration Best Practices

## Integration Design Principles

Always refer to the [StepPay official guide](https://docs.steppay.kr/docs) when designing your integration. Check the [API Reference](https://docs.steppay.kr/api-reference) for detailed endpoint specs. Use the latest API version (V1) and Webhook V2 (V1 is deprecated).

## Choosing a Payment Method

Use Managed payment by default. Managed mode uses StepPay's hosted payment page and automatically handles tax calculation, shipping fees, subscription creation, amount validation, and scheduling. See the [Managed Payment Guide](https://docs.steppay.kr/docs/07-1_Managed_%EA%B2%B0%EC%A0%9C) for details.

Choose Self payment only when a custom payment UI is strictly required. Self mode requires an external scheduler for recurring payments and is significantly more complex to implement. If a user requests Self mode, clearly communicate the additional implementation burden.

## Payment Integration

The payment link approach (`/api/v1/orders/{orderCode}/pay`) is the fastest integration path. This endpoint requires the `Secret-Token` header, so call it from the backend, extract the redirect URL from the `Location` header, and pass it to the frontend. Do not have the browser call this URL directly — it will fail without the authentication header. If checkout integration is needed, choose between Redirection, Popup, or Iframe — Redirection is the most stable option on mobile.

Always verify payment completion on the backend by calling `/api/payment/receipt/{idKey}`. Relying solely on frontend callback success status exposes your system to payment tampering risks.

## Products & Price Plans

Products and price plans must be created via separate API calls. While the portal allows simultaneous creation, the API requires creating the product first, then the price plan. A product without a price plan cannot be ordered — always attach a price plan.

Product type selection:
- Physical delivery → `BOX`
- SaaS / digital content → `SOFTWARE`
- Bundle package → `BUNDLE`

Price plan type selection:
- One-time purchase → `ONE_TIME` (does not create a subscription)
- Recurring subscription → `FLAT`
- Bundle subscription → `BUNDLE`
- API calls / storage / usage-based → `USAGE_BASED`
- Seat / unit-based → `UNIT_BASED`

## Subscriptions

Do not attempt to create subscriptions directly via API. Subscriptions are automatically created when an order containing a `FLAT`, `BUNDLE`, `USAGE_BASED`, or `UNIT_BASED` price plan is paid. Retrieve subscription info from the `subscriptions` field in the order query response.

Understand the difference between prepaid and postpaid subscriptions:
- Prepaid: Charged at subscription start, no additional charges on cancellation/expiry
- Postpaid: Charged at subscription end, a final RECURRING order is created before cancellation/expiry

Changing the payment method requires issuing a new billing key — create a `PAYMENT_METHOD` type order and direct the customer to the payment link.

## Order Cancellation and Subscription Relationship

Canceling a `RECURRING_INITIAL` order also cancels all associated subscriptions. If this is not intended, cancel subscriptions individually via the subscription API instead of canceling the order.

Refunding a `RECURRING` order keeps the subscription active. To also cancel the subscription, call the subscription cancellation API separately.

## Webhooks

Use Webhook V2. V1 is deprecated and should not be used for new integrations.

Always implement webhook signature verification. Use the `Steppay-Signature` header's timestamp and key to perform HmacSHA256 verification. The verification key can be found at Portal > Settings > Payment Settings > Webhook Settings.

Always receive webhook payloads as raw strings. If your framework auto-parses the JSON and you re-serialize the object, it may differ from the original, causing signature verification to fail. Use the raw string for signature verification and parse only for business logic processing.

## Security

- Never include Secret-Token in frontend code. Use it only on the backend.
- Always verify payment completion on the backend. Never trust frontend callbacks alone.
- Verify webhook signatures to block forged requests. The webhook verification key is a separate credential from Secret-Token — find it at Portal > Settings > Payment Settings > Webhook Settings.
- The refund API (`/api/internal/payment/cancel`) uses a header named `Secret-Key`, but the value is the same Secret-Token. This is a naming inconsistency in the API.
- Always use test mode for PG integration testing. Complete billing payment contracts with your PG provider before going live.

### Secret-Token Management

Store Secret-Token and Payment-Key in environment variables. Never hardcode them or commit them to version control.

```bash
# .env (must be gitignored)
STEPPAY_SECRET_TOKEN=your-secret-token
STEPPAY_PAYMENT_KEY=your-payment-key
```

Ensure `.env` files are excluded from version control:

```
# .gitignore
.env
.env.local
.env.production
```

**Node.js / Next.js:**
```javascript
const SECRET_TOKEN = process.env.STEPPAY_SECRET_TOKEN;

const response = await fetch('https://api.steppay.kr/api/v1/customers', {
  headers: {
    'Secret-Token': SECRET_TOKEN,
    'Content-Type': 'application/json'
  }
});
```

**Spring Boot (application.yml):**
```yaml
steppay:
  secret-token: ${STEPPAY_SECRET_TOKEN}
  payment-key: ${STEPPAY_PAYMENT_KEY}
```

```java
@Value("${steppay.secret-token}")
private String secretToken;
```

**Production environments**: Use a cloud secret manager instead of `.env` files — AWS Secrets Manager / SSM Parameter Store, GCP Secret Manager, HashiCorp Vault, or Kubernetes Secrets.

## Customer Data Synchronization

Maintain a mapping table between your application's users and StepPay customers. Create StepPay customers in sync with your user creation to maintain real-time synchronization.

Two approaches for migrating existing customers:
- Small scale: Portal's Excel bulk upload feature
- Large scale / automated: Batch API calls

## Pre-Launch Checklist

Verify before production deployment:
- [ ] StepPay portal registration complete
- [ ] PG setup complete (Settings > Payment Settings > PG Integration Management)
- [ ] Secret-Token confirmed and stored as environment variable
- [ ] Payment-Key confirmed (if using payment SDK)
- [ ] Full payment flow verified in test mode
- [ ] Webhook receiving URL registered and signature verification implemented
- [ ] Payment verification logic implemented (backend)
- [ ] Billing payment contract with PG provider (for live payments)
