# XORA Enterprise Studio — Security & Operations Release
Date: 1 December 2026

## Deployed URLs
- Public corporate site: https://xora-corporate.vercel.app/
- Cloud-backed Enterprise Studio: https://xora-enterprise-studio.vercel.app/
- Advanced Operations Desk: https://xora-enterprise-studio.vercel.app/operations.html
- Supabase project reference: rzwsgevwcjknvfrpmfms

## Scope of working features
- Green Vehicle & Finance Web: buyer requirements, dealer offers, matched opportunities, due-dated follow-ups
- Legendary Creatives: project records, client milestones, status and due dates
- Momo's Delicious Treats: products, stock received, stock issued to sellers, round sales, unsold returns, round closing, approved distributor profiles, commission payouts (recording only), low-stock alerts, stock requests, month-end/child-grant-period *manual* tagging and location performance
- XORA: corporate and venture records, activity reporting, security audit and JSON backup
- WhatsApp reply guide: copy-and-send templates; not an automated WhatsApp integration

## Security measures applied
- Vercel Firewall enabled on Enterprise Studio. Static-origin write methods denied, /.env probes denied.
- Client HTML has Content Security Policy, HSTS, Referrer-Policy, X-Frame-Options, and Permissions-Policy headers configured.
- Dedicated Supabase project with per-owner Row-Level Security on operating tables.
- No service-role keys in the browser code. Public frontend uses the publishable key.
- Stock and sales state changes run through authenticated, locking PostgreSQL functions.
- Stock cannot fall below zero through the operational functions.
- Seller sales and commission payout checks are transactional.
- Closed sales rounds and allocated round identity protected from casual modification.
- Seller payouts cannot be updated/deleted by authenticated accounts.
- Database-generated enterprise audit entries cannot be forged, edited, or deleted directly by signed-in app users.
- Linked milestones and GVFW matches are validated against their correct business record types.
- Customer contact capture requires a consent acknowledgment.

## Verification
- Supabase security advisor returned no findings as of this release.
- Anonymous users cannot select the operational tables checked.
- Row-Level Security isolation tested with two temporary identities; other user's rows were not visible.
- Successful stock receive -> issue -> round sale -> return -> close transaction.
- Successful payout and audit event transaction.
- Negative cases: issuing more than warehouse stock and closing unreconciled rounds were rejected.
- Temporary database test transactions rolled back.
- Operations Desk login screen verified through public browser fetch after hotfix.
- Vercel production deployment reports READY.

## Known blockers to a complete commercial launch
1. No real Supabase user accounts registered yet at verification. Founder must create and confirm account.
2. Complete end-to-end browser tests with a real signed-in account remain pending.
3. Seller and staff are managed by owner; company-wide shared employee roles and invitations are not yet wired into Enterprise Studio.
4. Business integrations for WhatsApp sending, online payments, lender approvals, dealer inventory, and automated payout execution are not connected.
5. Current Vercel team is on Hobby, which is for personal non-commercial use; choose a commercial-use-compatible host or plan before conducting commercial operations.
6. Source code is in Vercel deployments but is not yet backed up to a dedicated private GitHub repository. This document is not source-code backup.
7. Formal security penetration test, operational privacy review and recovery drill are still required.

## Release identification
- App: xora-enterprise-studio (Vercel project prj_83XUrz8j4PentbkhxNxgoqC9VsL9)
- Advanced operations frontend deployment: dpl_3FeU5QeXbAkcsMhpgS1HgcJkSyxC
- Database: XORA Supabase, eu-west-1

## Data protection
Never commit customer contacts, employee identities, passwords, private tokens, database dumps or transaction data to a public repository. Backups exported from the app contain personal data and must be encrypted and stored privately.
