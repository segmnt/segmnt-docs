---
title: Plans and payment
description: "Compare the plans, pay monthly by card, and change or cancel your plan."
icon: "credit-card"
---

You can pay monthly for **Starter**, **Pro** or **Agency** with mada, Visa or
Mastercard. You pay in SAR. The Free plan is the default and needs no payment.

This page shows how to buy, change and cancel a plan. It takes about 5 minutes.

## Plans and prices

| | Free | Starter | Pro | Agency |
| --- | --- | --- | --- | --- |
| Price (SAR / month) | 0 | 59 | 499 | 1,799 |
| Stored video | 2 hours | 25 hours | 100 hours | 400 hours |
| New uploads per month | 2 hours | 5 hours | 15 hours | 30 hours |
| Watched minutes per month | 2,000 | 20,000 | 250,000 | 1,000,000 |
| Verified domains | 1 | 1 | 10 | 50 |
| Projects | 1 | 1 | 3 | 25 |
| Longest video | 1 hour | 4 hours | 8 hours | 12 hours |
| Highest quality | 720p | 1080p | 4K | 4K |
| Your own logo and colours on the player | No | No | Yes | Yes |

1440p and 4K are for videos up to 2 hours. See
[Video quality](/how-it-works/video-quality). There is no annual plan.

Starter, Pro and Agency can upload past their included upload hours as pay as
you go, up to 3 times those hours. For the price of an extra upload hour, see
[Pricing](https://segmnt.cloud/pricing). The automatic charge is
**Coming soon**.

## Buy a plan

You need the account owner or a member with the billing role.

1. Sign in to the dashboard and open **Plan & usage**.
2. Under **Choose a plan**, select **Choose Starter**, **Choose Pro** or
   **Choose Agency**.
3. Select **Continue to payment**.
4. Pay on the secure payment page.

Your plan renews every month.

## Change or cancel your plan

Open **Plan & usage** and find **Your subscription**.

- **Change plan:** select **Change plan**. The new plan starts on your next
  billing date. You are not charged on the day you change.
- **Cancel:** select **Cancel subscription**. Your plan stays active until the
  end of the paid period and does not renew. Then your account moves to Free.
- **Resume:** before the period ends, select **Resume subscription**.

<Warning>
  Videos on an account are deleted 30 days after its paid plan stops. See
  [Keeping and deleting videos](/how-it-works/keeping-and-deleting-videos).
</Warning>

## Read the price list with the API

`GET /v1/public/prices` needs no key and no sign-in.

```bash
curl "https://api.segmnt.cloud/v1/public/prices?currency=SAR"
```

```json
{
  "data": [
    { "id": "starter", "name": "Starter", "price": { "amount": 5900, "currency": "SAR", "interval": "month" } },
    { "id": "pro", "name": "Pro", "price": { "amount": 49900, "currency": "SAR", "interval": "month" } },
    { "id": "agency", "name": "Agency", "price": { "amount": 179900, "currency": "SAR", "interval": "month" } }
  ],
  "baseCurrency": "SAR",
  "currency": "SAR",
  "chargedCurrency": "SAR",
  "detectedCountry": null,
  "rate": 1,
  "rateUpdatedAt": null
}
```

- `price.amount` is in the smallest unit of the currency. For SAR that is
  halalas: `5900` is 59 SAR.
- Add `?currency=USD` (or `EUR`, `GBP`, `AED`, `BHD`, `KWD`, `OMR`, `QAR`) to see
  prices in another currency. This is for display only. You always pay in SAR.
- Without `currency`, the answer follows the visitor's country.

The other billing calls under `/v1/billing` use your dashboard session. An API
key cannot call them.

## Coming soon

- **Automatic charge for extra usage.** Usage above your plan is not charged
  automatically today.

## Where to go next

- [Usage and plan limits](/usage-and-limits) — what your plan allows today.
- [Free plan limits](/how-it-works/free-plan-limits) — what the Free plan includes.
- [Pilot](/how-it-works/pilot) — how a pilot account starts.
