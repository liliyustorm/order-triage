---
name: order-triage
version: 1.0.0
description: >
  Diagnose and recover a stuck or failed e-commerce order end-to-end.
  Walks the full fulfilment chain: payment → asset generation → PDF →
  email → print job, surfacing the exact failure point and the right
  recovery action. Built for Once Upon Me (Stripe + Cloudinary + SendGrid
  + Lulu Direct) but the diagnostic pattern works for any fulfilment
  pipeline. Use when an order hasn't delivered, a customer email is
  missing, a print job was rejected, or you receive an admin alert.
author: onceuponmebooks
homepage: https://www.onceuponmebooks.com
tags: [e-commerce, fulfilment, stripe, lulu, sendgrid, cloudinary, operations]
---

# Order Triage

Diagnose why a Once Upon Me order failed to fulfil and recover it. Covers every failure mode in the pipeline: Stripe, illustrations, PDF, email, and Lulu print.

## Step 0 — Gather what you know

You need at least one of:
- **orderId** — the internal order ref (UUID in Stripe metadata, also used as Cloudinary folder path)
- **Stripe session ID** — starts with `cs_live_...`; found in the success URL or Stripe dashboard

If the user gives a customer email but no orderId, search Stripe for the session via dashboard or API before continuing.

## Step 1 — Check order status

Hit the status endpoint to get a quick snapshot:

```bash
curl https://onceuponme-api-production.up.railway.app/order/status/<SESSION_ID>
```

Read the response:
- `pdfReady: true` → PDF exists in Cloudinary. If customer didn't get it, the email failed — go to Step 4.
- `fulfilmentFailed: true` → a failed-order record exists; recovery link already in the admin alert email.
- `pdfReady: false` + `fulfilmentFailed: false` → fulfilment may still be running (check 5 min after purchase) OR illustrations failed silently.

## Step 2 — Check illustrations in Cloudinary

Count illustrations in the order's Cloudinary folder:
- Expected: `onceuponme/illustrations/<orderId>/page-1.jpg` … `page-13.jpg` (13 files)
- If count < 13, fulfilment will fail at the PDF step (guard: generates when count < pageCount, reuses via dedup)
- If count is 1–3: customer used the Redraw button before purchasing; fulfilment should generate the remaining pages

Check via Cloudinary console → Media Library → `onceuponme/illustrations/<orderId>/` OR use the list endpoint:
```bash
curl https://onceuponme-api-production.up.railway.app/upload/photos/<orderId>
```

## Step 3 — Check PDF in Cloudinary

PDF path: `onceuponme/pdfs/<orderId>.pdf`  
Cover PDF path: `onceuponme/covers/<orderId>-cover.pdf`

Check via Cloudinary console. If the interior PDF exists but the cover is missing, the Lulu print job will fail (the cover PDF is required separately from the interior).

## Step 4 — Check email delivery

Search SendGrid Activity Feed for the customer's email address. Look for:
- Subject: "Your Once Upon Me storybook is ready!"
- Delivered / Opened / Bounced / Spam blocked?

If delivered but customer didn't receive it: check spam. If bounced: typo in email address at checkout — recover manually (send via SendGrid or resend via admin reprocess after updating).

## Step 5 — Check Lulu print job (physical orders only)

Physical orders (printed/hardcover) create a Lulu print job. Common failure states:

| State | Meaning | Fix |
|-------|---------|-----|
| `UNPAID` | Lulu account has no payment method / no auto-pay | Add card + enable recurring pay at lulu.com → Production → Account |
| `REJECTED` | Bad PDF (wrong cover dimensions, missing bleed) | Re-generate cover PDF via admin reprocess |
| `IN_PRODUCTION` | Normal — takes 3-5 business days | No action |
| `SHIPPED` | Done — check tracking | No action |

To check Lulu job status directly, look for the `luluJobId` in the Stripe metadata (visible in Stripe Dashboard → Payment → Metadata tab) or Railway logs around the time of the webhook. Then:
```bash
# Requires Lulu bearer token — use /lulu/auth-test first to confirm auth
curl https://onceuponme-api-production.up.railway.app/lulu/auth-test
```

## Step 6 — Admin reprocess (recovery)

The admin alert email contains a one-click recovery link. Or call it directly:

```bash
curl "https://onceuponme-api-production.up.railway.app/admin/reprocess/<orderId>?key=<ADMIN_KEY>"
```

**What reprocess does:** regenerates illustrations (reuses existing via dedup) → rebuilds PDF → re-emails the customer. It does NOT create a new Stripe charge. It DOES re-send the customer email — don't use it for Lulu-only failures (tell the customer their PDF is delivered, then create the Lulu job manually).

**When NOT to use reprocess:**
- Lulu print job failed but PDF + email already delivered → create the Lulu job manually instead; reprocess would re-email the customer unnecessarily
- Email bounced due to typo → fix the address first or send manually from SendGrid

## Step 7 — Check Railway logs (when cause is unclear)

```bash
# Look for the orderId in Railway logs around the time of the webhook
# Filter in Railway dashboard: Deploy → View Logs → search orderId
```

Log prefixes to look for:
- `📸` — photo upload
- `🎨` — illustration generation
- `📄` — PDF generation
- `📧` — email sent
- `📦` — Lulu print job created
- `🚨` — admin alert fired (means something failed)
- `❌` — error

## Common root causes and fixes

| Symptom | Root cause | Fix |
|---------|-----------|-----|
| No illustrations | OpenAI key expired / quota | Check OpenAI billing, rotate key in Railway env |
| PDF missing | Cloudinary secret stale | Rotate `CLOUDINARY_API_KEY` + `CLOUDINARY_API_SECRET` in Railway |
| Email not received | SendGrid key expired | Check SendGrid dashboard, rotate key |
| Lulu UNPAID | No payment method on Lulu account | Add card + enable recurring charge at lulu.com |
| Lulu REJECTED | Wrong cover dimensions | Fixed — cover dimensions come from `/cover-dimensions/` API; use reprocess |
| Missing shipping address | Old Stripe SDK field | Fixed — reads `collected_information.shipping_details`; if still null, check Stripe SDK version |
| Illustration partial (1-3 files) | Customer used Redraw before purchase | Normal — reprocess generates remaining 10 pages, reuses the 3 via dedup |

## Guardrails

- Never trigger reprocess for a Lulu-only failure — it re-emails the customer.
- Rotating API keys requires updating Railway env AND redeploying (Railway auto-redeploys on env change).
- ADMIN_KEY is set in Railway (not in local `.env`) — always use the Railway-sourced URL for the recovery link.
- Physical orders: PDF + email are delivered first; Lulu failure is a secondary alert. Customer has their PDF either way.
