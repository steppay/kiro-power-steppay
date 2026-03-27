# Payment Management

## Payment Methods Overview

StepPay offers two payment integration approaches. The core difference is **how much StepPay automates for you**.

- **Managed**: StepPay hosts the payment page and automatically handles tax calculation, shipping fees, subscription creation, amount validation, and recurring payment scheduling. The developer only needs to redirect the customer to a payment link.
- **Self**: The developer builds their own payment UI using the Payment SDK. Tax, subscription lifecycle, and recurring scheduling must be implemented by the developer. StepPay only processes the payment itself.

### When to Choose Which

**Choose Managed when:**
- You want the fastest path to production — redirect to a payment link and you are done
- You need recurring subscriptions without building your own scheduler
- You do not need to customize the payment page appearance
- You want automatic tax calculation, shipping fee handling, and amount validation

**Choose Self when:**
- Your product requires a fully custom checkout experience embedded in your own UI
- You already have a scheduler infrastructure (e.g., cron, message queue) for recurring billing
- You need fine-grained control over the payment flow (e.g., pre-payment logic, custom validation steps)

If you are unsure, start with Managed. You can always migrate to Self later if customization needs arise. The reverse migration (Self → Managed) is also possible but requires removing your custom scheduler and payment UI code.

## Prerequisites

- Secret-Token confirmed (see authentication guide)
- Payment-Key confirmed
- PG setup completed in portal (Settings > Payment Settings > PG Integration Management)

## Managed Payment

### Initial Payment: Payment Link

This endpoint requires the `Secret-Token` header, so it must be called from your backend — not from the browser directly. Your backend calls the API, extracts the redirect URL from the `Location` header, and passes it to the frontend.

```
GET /api/v1/orders/{order_code}/pay?successUrl={url}&errorUrl={url}&cancelUrl={url}
Header: Secret-Token: {your-secret-token}
```

- `successUrl`: Redirect URL on payment success
- `errorUrl`: Redirect URL on payment failure
- `cancelUrl`: Redirect URL on payment cancellation

Response: 302 redirect — the `Location` header contains the actual StepPay payment page URL.

**Backend implementation example (Node.js):**
```javascript
app.get('/api/payment-link/:orderCode', async (req, res) => {
  const response = await fetch(
    `https://api.steppay.kr/api/v1/orders/${req.params.orderCode}/pay?successUrl=${SUCCESS_URL}&errorUrl=${ERROR_URL}&cancelUrl=${CANCEL_URL}`,
    {
      headers: { 'Secret-Token': process.env.STEPPAY_SECRET_TOKEN },
      redirect: 'manual'  // Do not follow redirect — extract the Location URL
    }
  );
  const paymentUrl = response.headers.get('location');
  res.json({ paymentUrl });
});
```

Success callback: `https://your-site.com?order_code={code}&status=success`

### Initial Payment: Checkout Integration (3 options)

Once the frontend receives `paymentUrl` from the backend:

**Redirection:**
```javascript
window.location.href = paymentUrl;
```

**Popup:**
```javascript
window.open(paymentUrl, "_blank", "noopener");
```

**Iframe:**
```javascript
document.querySelector("#payment-iframe").src = paymentUrl;
```

### Payment Verification

Always verify payment completion on the backend. Note: this endpoint uses `/api/payment/`, not the `/api/v1/` base URL.

```
GET https://api.steppay.kr/api/payment/receipt/{idKey}
Header: Secret-Token: {your-secret-token}
```

If `paymentDate` is not null, the payment is confirmed.

### Recurring Payment (Subscription Renewal)

In Managed mode, renewals are handled automatically. Results are delivered via webhooks. After receiving a webhook, re-verify by calling the order retrieval API.

## Self Payment

### Step 1: Import SDK

```html
<script src="https://cdn.steppay.kr/js/steppay-0.7.1.js"></script>
```

Note: The SDK version (0.7.1) may change. Check the StepPay portal or documentation for the latest version.

### Step 2: Request Payment

The `paymentKey` (Payment-Key) is safe to use in frontend code — it is distinct from Secret-Token.

```javascript
Steppay.requestPay({
  paymentKey: "your-payment-key",  // Payment-Key from portal (safe for frontend)
  paymentGateway: "KAKAO",         // PG provider
  paymentMethod: "CARD",            // Payment method
  partner: {
    partnerOrderId: "ORDER-001",
    partnerUserId: "USER-001"
  },
  product: {
    itemName: "Premium Plan",
    amount: 9900,
    quantity: 1,
    currency: "KRW"
  },
  customer: {
    userName: "John Doe",
    phone: "010-1234-5678",
    email: "john@example.com"
  }
})
.success(function(response) {
  // Verify on backend using idKey
  fetch('/api/verify-payment', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ idKey: response.idKey })
  }).catch(function(err) {
    console.error("Verification request failed:", err);
  });
})
.error(function(response) {
  console.error("Payment failed:", response);
})
.cancel(function(response) {
  console.log("Payment cancelled");
});
```

### Step 3: Payment Verification

Verify on the backend with Secret-Token. Note: this endpoint uses `/api/payment/`, not `/api/v1/`.

```
GET https://api.steppay.kr/api/payment/receipt/{idKey}
Header: Secret-Token: {your-secret-token}
```

### Billing Payment (Subscription Renewal)

For recurring payments in Self mode, call directly via an external scheduler. Note: this endpoint uses `/api/payment/`, not `/api/v1/`.

```
POST https://api.steppay.kr/api/payment/billing
Header: Secret-Token: {your-secret-token}
```

### Refund Processing

Note: the refund endpoint uses a different path prefix (`/api/internal/`) and a different header name (`Secret-Key` instead of `Secret-Token`), but the value is the same Secret-Token. This is a naming inconsistency in the API — use your Secret-Token as the value.

```
POST https://api.steppay.kr/api/internal/payment/cancel
Header: Secret-Key: {your-secret-token}
Body: { "idKey": "...", "requestPrice": 9900 }
```

## Supported PG Providers

9 PG providers are supported including KakaoPay, NICEpay, Danal, Toss Payments, and KG Inicis. Available payment methods (card, billing, bank transfer, virtual account, etc.) vary by provider.
