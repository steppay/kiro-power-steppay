# SDK Integration Guide

## Subscription Manager SDK

The Subscription Manager SDK provides an embeddable UI that lets customers manage their subscriptions directly — including status changes, billing date modifications, product option adjustments, and payment method updates.

### Integration Steps

#### Step 1: Issue Session (Backend)

```
GET /api/v1/session/{customerId}
Header: Secret-Token: {your-secret-token}
```

Session validity: 5 minutes. The customer must be registered in StepPay.

#### Step 2: Get Embed Code

Find the `storeUuid` at Portal > Settings > Subscription Manager > SDK section.

#### Step 3: Frontend Rendering

```html
<script defer src="https://cdn.steppay.kr/production-loader.js"></script>

<div id="step-shop-embed" data-type="subscription">
  <script type="application/json">
    {
      "storeUuid": "${YOUR_STORE_UUID}",
      "session": "${SESSION_KEY}"
    }
  </script>
</div>
```

### Implementation Flow

1. Verify customer authentication on your backend
2. Call StepPay session API to issue a session key
3. Pass the session key to the frontend
4. Load the SDK and render the subscription manager UI on the frontend

## Payment SDK

The Payment SDK is JavaScript-based and handles payment iframe rendering and result processing.

### Installation

```html
<script src="https://cdn.steppay.kr/js/steppay-0.7.1.js"></script>
```

### Request Payment

```javascript
Steppay.requestPay({
  paymentKey: "your-payment-key",
  paymentGateway: "KAKAO",
  paymentMethod: "CARD",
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
    body: JSON.stringify({ idKey: response.idKey })
  });
})
.error(function(response) {
  alert("Payment failed: " + response.message);
})
.cancel(function(response) {
  alert("Payment was cancelled.");
});
```

### Required Parameters

- `paymentKey`: Payment-Key (found in the portal — safe for frontend use)
- `paymentGateway`: PG provider (e.g., `KAKAO`, `NICE`, `TOSS`)
- `paymentMethod`: Payment method (e.g., `CARD`, `BANK_TRANSFER`, `VIRTUAL_ACCOUNT`)
- `partner.partnerOrderId`: Your application's order ID
- `partner.partnerUserId`: Your application's customer ID
- `product.itemName`: Product name
- `product.amount`: Payment amount
- `product.quantity`: Quantity
- `product.currency`: Currency code (fixed: `'KRW'`)
- `customer.userName`: Customer name
- `customer.phone`: Customer phone number
- `customer.email`: Customer email

### Payment Verification (Backend)

```
GET /api/payment/receipt/{idKey}
Header: Secret-Token: {your-secret-token}
```

If `paymentDate` is not null, the payment is confirmed. Always verify on the backend to prevent payment tampering.
