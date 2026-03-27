# Product & Price Plan Setup Wizard

This is an interactive workflow. When a developer needs to create or modify products and price plans — whether during initial setup, adding a new tier, or changing their billing model — follow this process.

## When to use this

- Developer says "I want to set up my products" or "help me create a price plan"
- Developer says "add a new plan" or "I need a usage-based tier"
- Developer describes what they are building and you need to translate it into StepPay API calls
- Developer wants to change an existing plan (e.g., switch from one-time to subscription)
- Onboarding: first time setting up StepPay

## Step 1: Ask what they need

Gather enough information to determine the product type and price plan configuration. Ask these questions — skip any that are already answered from context:

1. **What are you selling?**
   - Physical product (shipped) → `BOX`
   - SaaS / digital service → `SOFTWARE`
   - Multiple products as one package → `BUNDLE`
   - This determines the product `type`.

2. **How should customers be charged?**
   - One-time purchase → `ONE_TIME` price plan
   - Recurring subscription (fixed amount) → `FLAT` price plan
   - Based on API calls / storage / usage → `USAGE_BASED` price plan
   - Based on number of seats / accounts → `UNIT_BASED` price plan
   - Bundle of products as subscription → `BUNDLE` price plan

3. **If recurring — what billing cycle?** (`interval`: `DAY`, `WEEK`, `MONTH`, `YEAR`)
   - Daily → `{ "interval": "DAY", "intervalCount": 1 }`
   - Weekly → `{ "interval": "WEEK", "intervalCount": 1 }`
   - Monthly → `{ "interval": "MONTH", "intervalCount": 1 }`
   - Quarterly → `{ "interval": "MONTH", "intervalCount": 3 }`
   - Yearly → `{ "interval": "YEAR", "intervalCount": 1 }`
   - Custom → combine any `interval` with `intervalCount`

4. **Price?** Amount in the smallest currency unit. For KRW, this is whole numbers (e.g., 9900 = 9,900 KRW).

5. **Free trial?** If yes, how many days?

6. **First-payment discount?** If yes, what discounted price for the first billing cycle?

7. **Prepaid or postpaid?** (for usage/unit-based only)
   - Prepaid: charge at the start of each cycle based on allocated quota
   - Postpaid: charge at the end of each cycle based on actual usage

## Step 2: Generate the API calls

Based on the answers, generate the product creation and price plan creation API calls. Always create the product first, then the price plan using the `product_id` from the response.

**Template — adapt based on answers:**

```bash
# 1. Create product
curl -X POST https://api.steppay.kr/api/v1/products \
  -H "Secret-Token: {token}" -H "Content-Type: application/json" \
  -d '{
    "type": "{SOFTWARE|BOX|BUNDLE}",
    "status": "SALE",
    "name": "{product name}"
  }'
# → Save the "id" and "code" from the response

# 2. Create price plan
curl -X POST https://api.steppay.kr/api/v1/products/{product_id}/prices \
  -H "Secret-Token: {token}" -H "Content-Type: application/json" \
  -d '{
    "plan": { "name": "{plan name}", "description": "{plan description}" },
    "type": "{ONE_TIME|FLAT|BUNDLE|USAGE_BASED|UNIT_BASED}",
    "price": {amount},
    "unit": "{unit}"
  }'
# → Save the "id" and "code" from the response (priceCode needed for order creation)
```

**Add these fields as needed:**
- Free trial: add `"enabledDemo": true, "demoPeriod": 14, "demoPeriodUnit": "DAY"` to the product
- Recurring: add `"recurring": { "interval": "MONTH", "intervalCount": 1 }` to the price plan
- First-payment discount: add `"enabledFirstSalePrice": true, "firstSalePrice": {discounted_amount}` to the price plan
- Bundle first-payment extra: add `"onetimeBundlePrice": {extra_amount}` to the price plan

## Step 3: Confirm and suggest next steps

After generating the code:

1. Remind them to **store both `id` and `code`** from each response — `id` for management APIs, `code` for order creation.
2. If this is a subscription product, explain that the subscription will be created automatically when a customer pays for an order containing this price plan.
3. Suggest the next logical step:
   - Need to test? → Create a test customer and order
   - Need payment integration? → See `steering/payment-management.md`
   - Need webhooks? → See `steering/webhook.md`
   - Adding another plan to the same product? → Run the price plan creation again with the same `product_id`

## Adding a plan to an existing product

If the developer already has a product and just wants to add a new price plan:
- Ask for the existing `product_id`
- Skip the product creation step
- Go straight to price plan creation

## Changing a plan

StepPay price plans can be updated via `PUT /api/v1/products/{product_id}/prices/{price_id}`. However, changing a plan that has active subscriptions may affect existing subscribers. Ask the developer whether they want to:
- **Update in place** (affects existing subscribers) — use the update API
- **Create a new plan** (existing subscribers keep the old plan, new subscribers get the new one) — create a second price plan on the same product

See `steering/price-plan-management.md` for the update API details.
