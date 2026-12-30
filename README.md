# Autumn

Autumn is a real-time billing engine for usage-based pricing, credits and entitlements. This plugin connects Claude to your Autumn account, so it can look into billing questions, set up deals and invoices, and report on revenue and usage. It asks before it changes any billing or pricing.

It also adds skills for setting up your pricing and adding billing to your app.

## Install

In Claude Code:

```
/plugin install autumn --marketplace useautumn/skills
```

## What's in it

- **Autumn connector** (`https://mcp.useautumn.com/connect`). You sign in with your Autumn account and pick Sandbox or Production. Claude can read customers, plans, usage and invoices. Every billing or pricing change, like a plan switch or a refund, shows you the exact change first and only goes through once you approve it.
- **autumn-setup** installs the `atmn` CLI, turns your pricing into `autumn.config.ts` and pushes it to a sandbox.
- **autumn-catalog** models your pricing as plans, credits and add-ons.
- **autumn-integrate** adds checkout, feature gating and usage tracking to your app's backend.
- **autumn-concepts** explains how plans, trials, seats and balances behave.

## What it runs and sends

The connector sends your requests to Autumn's API (`api.useautumn.com`) through `mcp.useautumn.com`, signed in as you. The skills can ask Claude to run the `atmn` CLI, which `npx`, `bunx`, `pnpm` or `yarn` download from npm, and to call `api.useautumn.com`. There are no hooks or local servers, so nothing runs unless Claude runs it in your session.

## Links

- Docs: https://docs.useautumn.com
- Privacy policy: https://useautumn.com/privacy
- Support: support@useautumn.com
