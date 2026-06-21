# order-triage — Claude Code Skill

> v1.0.0 · `e-commerce ` `fulfilment ` `stripe ` `lulu ` `sendgrid ` `cloudinary ` `operations`

## What it does

Diagnose and recover a stuck or failed e-commerce order end-to-end. Walks the full fulfilment chain: payment → asset generation → PDF → email → print job, surfacing the exact failure point and the right recovery action. Built for Once Upon Me (Stripe + Cloudinary + SendGrid + Lulu Direct) but the diagnostic pattern works for any fulfilment pipeline. Use when an order hasn't delivered, a customer email is missing, a print job was rejected, or you receive an admin alert.

## Install

```bash
curl -sL https://raw.githubusercontent.com/liliyustorm/order-triage/main/SKILL.md \
  > ~/.claude/skills/order-triage.md
```

Or copy the raw `SKILL.md` contents to `~/.claude/skills/order-triage.md`.

## Use

Once installed, invoke with:

```
/order-triage
```

Or describe what you want:

> "Run /order-triage"

See `SKILL.md` for the full prompt and context the skill loads.

## Homepage

https://www.onceuponmebooks.com
