# Webhooks

## Concept

Webhooks deliver real-time notifications via HTTP POST requests to a pre-configured URL when specific events occur. Use V2 (V1 is deprecated).

## Webhook Events

### Order
- `order.created`: New order created
- `order.updated`: Order information changed
- `order.payment_completed`: Order payment completed

### Subscription
- `subscription.created`: New subscription created
- `subscription.updated`: Subscription information changed
- `subscription.payment_due_notification`: Upcoming payment notification
- `subscription.usage.added`: Usage added

### Invoice
- `invoice.created`: Invoice created
- `invoice.updated`: Invoice changed
- `invoice.deleted`: Invoice deleted

### Payment
- `payment.completed`: Payment succeeded
- `payment.failed`: Payment failed
- `payment.canceled`: Payment canceled
- `payment.standby`: Payment pending

### Customer
- `customer.created`: Customer created
- `customer.updated`: Customer information changed
- `customer.deleted`: Customer deleted

### Product
- `product.created`: Product created
- `product.updated`: Product updated
- `product.deleted`: Product deleted
- `product.price.created`: Price plan created
- `product.price.updated`: Price plan updated
- `product.price.deleted`: Price plan deleted

## Signature Verification

Verify the authenticity of incoming webhooks using the `Steppay-Signature` header.

### Header Format

```
Steppay-Signature: timestamp=1706002316,key=BMFfPB/HjnZeJrwA4wC1csUDzkINZsaExF99X3/Q9phE=
```

### Verification Steps

1. Extract `timestamp` and `key` from the header
2. Combine as `"{timestamp}.{requestBody}"`
3. Encrypt with HmacSHA256 using the verification key from the portal
4. Base64 encode the result
5. Compare with the `key` value from the header

The verification key can be found at Portal > Settings > Payment Settings > Webhook Settings.

### JavaScript Implementation

```javascript
const crypto = require('crypto');

function verifyWebhookSignature(payload, signature, secretKey) {
  const [timestampPart, keyPart] = signature.split(',');
  const timestamp = timestampPart.replace('timestamp=', '');
  const receivedKey = keyPart.replace('key=', '');

  const message = `${timestamp}.${payload}`;
  const expectedKey = crypto
    .createHmac('sha256', secretKey)
    .update(message)
    .digest('base64');

  return expectedKey === receivedKey;
}
```

### Kotlin Implementation

```kotlin
fun verifySignature(payload: String, signature: String, secretKey: String): Boolean {
    val (timestampPart, keyPart) = signature.split(",")
    val timestamp = timestampPart.removePrefix("timestamp=")
    val receivedKey = keyPart.removePrefix("key=")

    val message = "$timestamp.$payload"
    val mac = Mac.getInstance("HmacSHA256")
    mac.init(SecretKeySpec(secretKey.toByteArray(), "HmacSHA256"))
    val expectedKey = Base64.getEncoder().encodeToString(mac.doFinal(message.toByteArray()))

    return expectedKey == receivedKey
}
```

**Important**: Always receive the payload as a raw `String`. Do not convert it to a class object first — serialization/deserialization may alter the original content and cause signature verification to fail.

**Replay attack prevention**: The examples above verify the signature but do not validate the timestamp. To prevent replay attacks, also check that the `timestamp` is recent (e.g., reject if older than 5 minutes):

```javascript
const MAX_AGE_SECONDS = 300; // 5 minutes
const now = Math.floor(Date.now() / 1000);
if (now - parseInt(timestamp) > MAX_AGE_SECONDS) {
  throw new Error('Webhook timestamp too old — possible replay attack');
}
```

**Webhook verification key**: The key used for HmacSHA256 verification is a separate credential from `Secret-Token`. Obtain it from Portal > Settings > Payment Settings > Webhook Settings > verification key field.

**Payload structure**: Webhook V2 payloads follow this envelope:

```json
{
  "timestamp": 1688697915,
  "version": "v1",
  "event": "subscription.updated",
  "data": { ... }
}
```

- `timestamp` (Long): Unix timestamp
- `version` (String): API version
- `event` (String): Event type (e.g., `order.created`, `payment.completed`)
- `data` (Object): Event-specific payload — schema varies by event type

Refer to the official documentation for the exact `data` schema of each event — fetch `https://docs.steppay.kr/llms.txt` to find the webhook schema page.

**Event ordering**: Webhook events are not guaranteed to be delivered in order. Design your system to handle events independently rather than relying on sequential delivery.

**Idempotency**: The same event may be delivered more than once (e.g., due to network retries or infrastructure issues). Design your webhook handler to be idempotent — processing the same event twice should not produce side effects like duplicate charges or duplicate database records. A common approach is to track processed events by a unique key (e.g., combination of `event` type + entity ID + `timestamp`) and skip events you have already handled:

```javascript
app.post('/webhook/steppay', async (req, res) => {
  // ... signature verification omitted for brevity ...

  const payload = JSON.parse(rawBody);
  const eventKey = `${payload.event}:${payload.data.id}:${payload.timestamp}`;

  const alreadyProcessed = await eventStore.exists(eventKey);
  if (alreadyProcessed) {
    return res.sendStatus(200); // Acknowledge but skip
  }

  await handleWebhookEvent(payload);
  await eventStore.save(eventKey);
  res.sendStatus(200);
});
```

## Webhook Configuration

Configure the receiving URL and events at Portal > Settings > Payment Settings > Webhook Settings. Use [webhook.site](https://webhook.site) to inspect incoming payloads during development before wiring up your production endpoint.
