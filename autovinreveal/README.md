# AutoVINReveal

**Live site:** [autovinreveal.com](https://www.autovinreveal.com) · Founder & sole developer, 2025–present

A vehicle history report platform I designed, built, deployed and run on my own. A customer enters a VIN, pays, and gets a full vehicle history report back in seconds.

**1,500+ active users · ~$40K in processed customer transactions**

The source code is private because this is a live business. This page explains what I built and how it works.

| Free VIN decoder (one of the tool pages) | Subscription plans for dealers |
|---|---|
| ![Free VIN decoder page](images/decoder.jpg) | ![Membership plans page](images/membership.jpg) |

---

## What I built

**Payments.** Stripe Checkout for single reports, report bundles and monthly subscription tiers, plus PayPal and cryptocurrency. Webhooks are signature-verified and processed idempotently with transaction-state tracking, so a retried or duplicated webhook can't double-charge a customer or issue a second paid report.

**Auth and data.** Supabase (Postgres) with Google OAuth, protected routes and separate customer and admin roles. The schema covers users, orders, transactions, reports and service state, with row-level security enforcing access in the database. Guest checkout lets customers buy without an account and come back to their report later.

**Report pipeline.** A commercial vehicle-data provider plus NHTSA's VIN decoder, with health checks, timeouts and fallback when the provider is slow or down. A report cache cuts repeat calls to the provider, and reports can be downloaded as PDFs.

**Reliability.** A watchdog emails me when reports start failing and again when they recover, so outages get caught before customers notice.

**AI customer support.** A Claude-powered assistant that can look up the signed-in customer's orders and re-send a purchased report after confirming a paid order that matches their email and VIN. It accepts screenshots, and I can take over the conversation.

**Security.** Helmet, CORS, per-route rate limiting, a client IP check that can't be spoofed, and a strict split between what the browser is trusted with and what stays on the server.

**Growth.** About 20 SEO landing pages (per-make VIN decoders, a car payment calculator, free lookup tools), a referral program that gives credits when a referred user buys, Google Ads conversion tracking, and a Manifest V3 Chrome extension that spots VINs on listing sites and links to a report.

**Infrastructure.** Node.js and Express on a Linux VPS, run as systemd services behind Caddy, with scripted and GitHub Actions deployments and health checks.

## Stack

Node.js · Express · Supabase (Postgres, Auth, RLS) · Stripe · PayPal · Tailwind · vanilla JS · Nodemailer · Claude API · Chrome Extensions MV3 · Linux · systemd · Caddy · GitHub Actions

---

Built and maintained by [Oyeniyi Oyetunji](https://github.com/niyi-lab). Happy to walk through the code in an interview.
