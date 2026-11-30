# XORA — Enterprise Studio Launch Record

**Release target:** 1 December 2026 (South Africa)  
**Owner:** XORA operating ecosystem  
**Status:** Public site deployed; four-brand studio functional in tested demo mode; cloud login and commercial go-live pending verification.

## Public URLs
- Corporate website: https://xora-corporate.vercel.app/
- Business portfolio: https://xora-corporate.vercel.app/businesses.html
- Enterprise Studio: https://xora-enterprise-studio.vercel.app/
- Corporate administration: https://xora-platform-five.vercel.app/

## Operating examples

| Business | Business workflow |
|---|---|
| XORA | Corporate and venture oversight, action tracker and reporting |
| Green Vehicle & Finance Web | Buyer enquiry, vehicle sourcing, dealer matching, quote and follow-up |
| Legendary Creatives | Client brief, quote, project stages, approval and delivery |
| Momo's Delicious Treats | Orders, distribution, sales entries, distributor commissions and reconciliation |

**Important:** These are working business examples. Their legal entity relationships must be confirmed before any subsidiary representation.

## Architecture
- Front-end: static HTML, CSS, JavaScript currently deployed to Vercel.
- Cloud: dedicated XORA Supabase PostgreSQL project.
- Cloud records: `xora_enterprise_records`, with owner-user row-level security.
- Activity events: `xora_enterprise_events`. Events are operational logs, not immutable audit evidence.
- Demo: browser-local storage and JSON export.
- Auth: Supabase email/password; redirect URL must be configured for the Studio domain.
- NO service-role secret keys belong in public client files.

## Verified tests (30 November 2026)
- Studio renders on desktop.
- Example record loader populates 5 clearly labeled records.
- GVFW existing sample edit modal opens and cancels without saving.
- Momo's sample shows R750 gross and R225 commission at 30%.
- Public XORA site and business portfolio render without login.
- Security adviser returned no findings and enterprise RLS was enabled.

## Outstanding before commercial launch
1. Complete confirmed founder account sign-in and a real record create/read/update/delete test on the cloud.
2. Check business contact information, domain name, policies and privacy compliance.
3. Implement documented consent, validation and spam protection on any public lead forms before collecting personal data.
4. Add payments only after secure processor integration and reconciliation.
5. Test actual dealer inventory, financing partner permissions, warranty referrals and insurance workflows.
6. Add staff role control to each business rather than exposing customer records via shared credentials.
7. Configure scheduled backups/export and disaster-recovery drill.
8. Save full source code in a new **private** GitHub repository, connect to a commercial-use-compatible host and enable automatic deployment.
9. Ensure all distributor arrangements comply with labour laws; do not employ children under 15.

## Hosting caveat
Vercel Hobby is limited to personal/noncommercial use under its terms. The current URLs serve as test/preview deployments, not a confirmed compliant commercial hosting arrangement. A commercial launch should select a suitable hosting plan or migrate to a free host that permits commercial use, subject to quotas.

## Code ownership and backup
This is a **public release record only**. It does NOT include the private XORA database, customer data, sensitive secrets, or the complete application source. The full source remains on its Vercel deployments until moved into a dedicated private source repository.
