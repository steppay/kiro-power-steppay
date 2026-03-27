# Customer Management

## Concept

In StepPay, a "customer" refers to the entity that actually performs payments. The end user and the billing entity may differ, so map your application's users to StepPay customers appropriately.

Customer data includes: contact info, address, order history, subscription history, marketing consent, and custom fields.

## Account Status

- `NORMAL`: Active status
- `DORMANT`: Dormant status (triggered automatically after 12 months of inactivity with no active subscriptions)

Dormancy process: notification sent at 11 months of inactivity → automatic transition and notification at 12 months.

## API

### Create Customer

```
POST /api/v1/customers
```

Required fields: `name`, `email`, `username` (if `username` is omitted, `email` is used as username).

```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "username": "johndoe"
}
```

Optional fields: `phone`, `shipping`, `marketingEmail`, `marketingSms`, `marketingKakao`, `attributes`

Key response fields:
- `id` (number): Customer ID
- `code` (string): Customer code (e.g., `customer_75zcznodv`)
- `marketingSms`, `marketingEmail`, `marketingKakao` (boolean): Marketing consent flags
- `createdAt` (string): Creation timestamp

### Create with Custom Fields

Custom fields use key-value format, where values are passed as JSON strings:

```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "attributes": {
    "company": "\"StepPay\"",
    "plan_type": "\"enterprise\""
  }
}
```

### Custom Field Types

- `TEXT`: Free text
- `EMAIL`: Email address
- `PASSWORD`: Encrypted password
- `PHONE`: Phone number
- `CHECKBOX`: Checkbox
- `DROPDOWN`: Dropdown list
- `CALENDAR`: Date picker
- `NUMBER`: Number
- `COMMENT`: Information message

### List Customers

```
GET /api/v1/customers
```

### Get Customer Details

```
GET /api/v1/customers/{customer_id}
```

### Update Customer

```
PUT /api/v1/customers/{customer_id}
```

### Delete Customer

```
DELETE /api/v1/customers/{customer_id}
```

## Migrating Existing Customers

- **Excel bulk upload**: Portal > Customer Management > All Customers > Bulk Upload
- **API batch calls**: Repeatedly call POST /api/v1/customers

## Integration Tips

- Maintain a mapping table between your application's user IDs and StepPay customer IDs
- Sync customer creation in real-time when users are created in your system
- Use custom fields to store application-specific data in StepPay
