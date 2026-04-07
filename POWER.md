---
name: "steppay"
displayName: "StepPay"
description: "Integration guide for StepPay payment/subscription platform. Covers customer management, product/price plan creation, order/payment processing, subscription management, webhook integration, and SDK integration using the StepPay API."
keywords: ["steppay", "payment", "subscription", "billing", "order", "checkout", "korea payments", "invoices", "nice", "toss", "kakao"]
author: "StepPay"
---

# StepPay Integration Guide

StepPay is a SaaS platform for unified management of payments, subscriptions, and invoices. This Power guides developers through integrating with the StepPay API.

# Onboarding

When a developer first activates this Power, verify they have:
- A StepPay portal account
- Secret-Token available (ask them to confirm, do not ask for the actual value)
- PG setup completed (if they plan to process payments)

Then ask what they want to build and guide them through product/price plan setup using `steering/product-setup-wizard.md`.

## Core Capabilities

- **Customer Management**: Create/read/update/delete customers, custom fields, dormancy handling
- **Products & Price Plans**: Product creation, 5 price plan types (one-time/flat/bundle/usage-based/unit-based)
- **Orders & Payments**: Order creation, Managed/Self payment integration, payment verification
- **Subscription Management**: Automatic subscription creation, status management, renewal, pause/cancel/resume
- **Webhooks**: Real-time event notifications, signature verification
- **SDK**: Subscription manager embed, payment SDK

## Authentication

All API requests require a `Secret-Token` header. The Secret-Token is automatically generated when you sign up on the StepPay portal.

**How to obtain your Secret-Token and Payment-Key:**
1. Go to https://portal.steppay.kr
2. Navigate to **Settings → Authentication Key Management** (설정 → 인증키 관리)
3. Copy the `Secret-Token` (available immediately) and `Payment-Key` (available after PG setup is complete)

```
Base URL: https://api.steppay.kr/api/v1
Headers:
  Secret-Token: {your-secret-token}
  Content-Type: application/json
```

Some endpoints use a different path prefix — notably payment-related endpoints use `/api/payment/` instead of `/api/v1/`. Always use the full path as documented for each endpoint rather than prepending the base URL blindly.

Payment integration additionally requires a `Payment-Key`, available after completing PG setup in the portal.

**Security**: Never expose the Secret-Token in frontend code. Use it only on the backend and never commit it to version control. Only the Payment-Key is safe for frontend use.

## Identifiers: ID vs Code vs UUID

StepPay entities have multiple identifiers. Understanding which to use where is critical:

- **id** (number): Numeric identifier, used in most management endpoints (update, delete, get details)
- **code** (string): Human-readable string prefixed by entity type (e.g., `customer_xxx`, `product_xxx`, `price_xxx`), used in order creation and some GET endpoints
- **uuid** (string): Universally unique identifier, available on some entities

When creating orders, you need **codes** (`productCode`, `priceCode`), not numeric IDs. When managing entities (update, delete), you typically need **numeric IDs**. Always store both `id` and `code` from creation responses.

Key identifier usage by endpoint:
- Customer CRUD: uses `{customer_id}` (numeric). Order creation accepts `customerId`, `customerCode`, or `customerUuid`.
- Product GET: uses `{product_code}` (string). Product update/delete: uses `{product_id}` (numeric).
- Price plan CRUD: uses `{price_id}` (numeric). Order creation requires `priceCode` (string).
- Order GET/cancel: uses `{order_id}` (numeric). Payment link: uses `{order_code}` (string).
- Subscription endpoints: uses `{subscription_id}` (numeric).

## Choosing an Integration Approach

### Managed Payment — Recommended Default

Uses StepPay's hosted payment page. Tax calculation, shipping fees, subscription creation, amount validation, and scheduling are all handled automatically. Prefer Managed payment unless there is a specific need for a custom payment UI.

### Self Payment

Use only when a custom payment UI is absolutely required. Requires an external scheduler for recurring payments, which significantly increases implementation complexity.

## Common Workflows

### 1. One-time Payment

```
Create Customer → Create Product (ONE_TIME price plan) → Create Order → Payment Link/SDK → Verify Payment
```

```bash
# 1) Create customer
curl -X POST https://api.steppay.kr/api/v1/customers \
  -H "Secret-Token: {token}" -H "Content-Type: application/json" \
  -d '{"name": "John Doe", "email": "john@example.com"}'

# 2) Create product
curl -X POST https://api.steppay.kr/api/v1/products \
  -H "Secret-Token: {token}" -H "Content-Type: application/json" \
  -d '{"type": "SOFTWARE", "status": "SALE", "name": "Premium Plan"}'

# 3) Create price plan (product_id from product creation response)
curl -X POST https://api.steppay.kr/api/v1/products/{product_id}/prices \
  -H "Secret-Token: {token}" -H "Content-Type: application/json" \
  -d '{"plan": {"name": "Basic", "description": "One-time purchase"}, "type": "ONE_TIME", "price": 29900, "unit": "case"}'

# 4) Create order
curl -X POST https://api.steppay.kr/api/v1/orders \
  -H "Secret-Token: {token}" -H "Content-Type: application/json" \
  -d '{"items": [{"currency": "KRW", "productCode": "product_xxx", "priceCode": "price_xxx"}], "customerId": 12345}'

# 5) Get payment URL from backend (Secret-Token header required — cannot call from browser directly)
# Your backend calls this API and extracts the redirect Location URL, then passes it to the frontend.
curl -v -X GET "https://api.steppay.kr/api/v1/orders/{orderCode}/pay?successUrl=...&errorUrl=...&cancelUrl=..." \
  -H "Secret-Token: {token}"
# Response: 302 redirect — extract the Location header value and redirect the user's browser to it.
```

### 2. Subscription Payment

```
Create Customer → Create Product (FLAT price plan + recurring) → Create Order → Payment → Subscription Auto-created → Sync Status via Webhooks
```

Do not create subscriptions directly via API. Subscriptions are automatically created when a `RECURRING_INITIAL` order containing a `FLAT`, `BUNDLE`, `USAGE_BASED`, or `UNIT_BASED` price plan is paid.

```bash
# 1) Create customer (same as one-time)

# 2) Create product (same as one-time)

# 3) Create FLAT price plan — the "recurring" object is required for subscription plans
curl -X POST https://api.steppay.kr/api/v1/products/{product_id}/prices \
  -H "Secret-Token: {token}" -H "Content-Type: application/json" \
  -d '{"plan": {"name": "Monthly", "description": "Monthly subscription"}, "type": "FLAT", "price": 9900, "unit": "month", "recurring": {"interval": "MONTH", "intervalCount": 1}}'

# 4) Create order (same as one-time)

# 5) Get payment URL from backend, redirect user (same as one-time)
# After payment, a subscription is automatically created.
```

```typescript
// After order creation and payment completion, retrieve subscription info
const order = await getOrder(orderId);
const subscriptionIds = order.subscriptions.map(sub => sub.id);

// Sync subscription status changes via webhooks
// Important: receive raw body for signature verification, then parse for business logic
app.post('/webhook/steppay', express.raw({ type: 'application/json' }), (req, res) => {
  const rawBody = req.body.toString();
  const signature = req.headers['steppay-signature'];

  if (!verifyWebhook(rawBody, signature, process.env.STEPPAY_WEBHOOK_SECRET)) {
    return res.sendStatus(403);
  }

  const payload = JSON.parse(rawBody);
  // Webhook payload structure varies by event — always check the actual schema
  // via https://docs.steppay.kr/llms.txt for the specific event you are handling.
  handleWebhookEvent(payload);
  res.sendStatus(200);
});
```

### 3. Payment Verification

Always verify payment completion on the backend. Relying solely on frontend callbacks exposes your system to tampering risks. The `idKey` is returned in the order creation response — store it when creating the order.

```
GET https://api.steppay.kr/api/payment/receipt/{idKey}
Header: Secret-Token: {your-secret-token}
```

Note: this endpoint uses `/api/payment/`, not the `/api/v1/` base URL.

If `paymentDate` in the response is not null, the payment is confirmed.

### 4. Webhook Reception and Verification

Always verify the authenticity of incoming webhooks using the `Steppay-Signature` header.

```javascript
const crypto = require('crypto');

function verifyWebhook(payload, signature, secretKey) {
  const [ts, key] = signature.split(',');
  const timestamp = ts.replace('timestamp=', '');
  const receivedKey = key.replace('key=', '');
  const expected = crypto
    .createHmac('sha256', secretKey)
    .update(`${timestamp}.${payload}`)
    .digest('base64');
  return expected === receivedKey;
}
```

**Important**: Always receive the webhook payload as a raw string. If you parse it into an object and re-serialize it, the original content may change and signature verification will fail.

## Guidelines and Best Practices

Follow the guidelines in `steering/best-practices.md` when designing your integration.

Key principles:
- Use Managed payment by default. Choose Self payment only when a custom payment UI is strictly required.
- Products without a price plan cannot be ordered. Always create a price plan separately after creating a product.
- Do not create subscriptions directly. They are automatically created when a subscription-type price plan order is paid.
- Always verify payment completion on the backend. Never rely solely on frontend callbacks.
- Canceling a `RECURRING_INITIAL` order also cancels all associated subscriptions. Refunding a `RECURRING` order keeps the subscription active — cancel it separately if needed.
- Use Secret-Token only on the backend. Never include it in frontend code.
- Receive webhook payloads as raw strings. Re-serializing parsed objects will break signature verification.

## Troubleshooting

- **Product not found when creating order**: Price plan has not been created. Create a price plan for the product before placing an order.
- **Subscription not created**: Using a ONE_TIME price plan. Only FLAT/BUNDLE/USAGE_BASED/UNIT_BASED plans create subscriptions.
- **Payment verification failed**: Missing or incorrect idKey. Use the idKey from the payment completion callback to call the receipt API.
- **Webhook signature verification failed**: Payload was modified. Receive as raw string and do not re-serialize after parsing.
- **Payment link returns 404**: Incorrect orderCode. Check the orderCode from the order creation response — do not confuse it with orderId.
- **Secret-Token authentication failed**: Invalid or expired token. Re-check the token in the portal and verify PG setup is complete.
- **Subscription renewal failed**: Expired payment method or insufficient balance. Wait for automatic recovery (retries at 1/3/5/10/14 days) or prompt the customer to update their payment method.

## Steering Files

Refer to the appropriate file based on the task:

- **Creating or changing products/plans** (interactive) → `steering/product-setup-wizard.md`
- Integration design principles, security, operations → `steering/best-practices.md`
- Customer CRUD, custom fields, dormancy → `steering/customer-management.md`
- Product types/status, options, inventory → `steering/product-management.md`
- Price plan creation, usage/unit-based pricing → `steering/price-plan-management.md`
- Order creation/retrieval/cancellation, order items → `steering/order-management.md`
- Payment integration (Managed/Self), payment links, verification → `steering/payment-management.md`
- Subscription status management, renewal, pause/cancel/resume → `steering/subscription-management.md`
- Webhook events, payloads, signature verification → `steering/webhook.md`
- Subscription manager SDK, payment SDK → `steering/sdk.md`

The following topics are not covered in detail by steering files but are available in the official documentation. Fetch the relevant page from `https://docs.steppay.kr/llms.txt` when needed:
- Iframe integration (StepCover recovery screens) → [Iframe Guide](https://docs.steppay.kr/docs/10-1_Iframe.md)
- Social login setup (Kakao, Naver) → [Customer Guide](https://docs.steppay.kr/docs/02_고객.md)
- Invoice API (create/read/update/delete invoices) → [Invoice API Reference](https://docs.steppay.kr/api-reference/청구서-api/)
- Vendor API (sub-vendor management) → [Vendor API Reference](https://docs.steppay.kr/api-reference/벤더-api/)
- Shipping information → [Shipping API](https://docs.steppay.kr/api-reference/주문-api/배송-정보-조회.md)
- Cover API (payment recovery) → [Cover API Reference](https://docs.steppay.kr/api-reference/커버-api/)

## Detailed API Specs

The steering files cover common workflows and key fields but not full request/response schemas. The bundled OpenAPI spec at `steering/openapi.json` contains the complete schema for every endpoint.

**Do not read the entire file** — it is ~570KB. Instead, use `jq` to extract only the endpoint or schema you need:

```bash
# List all endpoints matching a keyword (e.g., "order")
jq '.paths | to_entries[] | select(.key | contains("order")) | {path: .key, methods: (.value | keys)}' steering/openapi.json

# Get the request body schema ref for a specific endpoint
jq '.paths["/api/v1/orders"].post.requestBody.content["application/json"].schema' steering/openapi.json

# Resolve a DTO schema to see all fields, types, and required markers
jq '.components.schemas.OrderCreateV1DTO' steering/openapi.json

# Get response status codes for an endpoint
jq '.paths["/api/v1/customers"].post.responses | to_entries | map({status: .key, description: .value.description})' steering/openapi.json
```

If `jq` is not available, fetch the specific API reference page from the documentation:
1. Fetch `https://docs.steppay.kr/llms.txt` to get the full document index
2. Find the relevant API reference URL (e.g., `고객-api/고객-생성.md` for customer creation)
3. Fetch that page to get the complete request/response schema

## Tips

1. **Surface clear error messages**: Handle API errors gracefully and display meaningful error messages to end users rather than exposing raw API responses.
2. **Deduplicate webhook deliveries**: Use the idempotency key provided in webhook payloads to detect and ignore duplicate deliveries. Always check whether an event has already been processed before executing business logic.
3. **Keep secrets out of version control**: Never commit `Secret-Token` or `Payment-Key` to your repository. Use environment variables or a secrets manager instead.
4. **Consult openapi.json for unclear API specs**: When a field, endpoint, or request/response schema is ambiguous, query `steering/openapi.json` with `jq` for the authoritative definition.
5. **Usage-based pricing policies**:
   - **Usage (metered)**
     - **Prepaid**: The customer purchases a usage quota upfront. Usage can be incremented or decremented within that quota (via usage records). On renewal, the quota carries over but the consumed usage resets to zero.
     - **Postpaid**: No quota limit by default (unlimited unless explicitly configured). Usage is billed at each renewal cycle based on recorded consumption. Usage records reset on renewal.
   - **Per-seat (account count)**
     - Regardless of prepaid or postpaid, the customer is charged based on the number of active seats (via usage records). The only difference is timing: prepaid charges before the billing period, postpaid charges after.
6. **Ask the user when requirements are unclear**: If a requirement is ambiguous or under-specified, ask the user for clarification rather than making assumptions.

## Official Documentation

- [Guide Documentation](https://docs.steppay.kr/docs) — Full integration walkthrough
- [API Reference](https://docs.steppay.kr/api-reference) — Detailed endpoint specs
- [OpenAPI Spec](https://docs.steppay.kr/steppay_v1.json) — Machine-readable API definition
- [Full Document Index](https://docs.steppay.kr/llms.txt) — Complete document listing for LLMs

Use the portal's PG integration management test mode first during testing. Complete billing payment contracts with your PG provider before going live.

## License and support

This power integrates with StepPay (Apache-2.0).
- [Privacy Policy](https://steppay.kr/privacy-policy)
- [Support](contact@steppay.kr)
