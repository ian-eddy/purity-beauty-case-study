# Purity Beauty: an international Shopify storefront for a skincare brand

## Executive summary

- **Purpose:** an e-commerce storefront for another business owner's skincare brand, designed for a Kenya-first launch with room for further markets, with Shopify as the commerce back end.
- **Status:** Pre-launch. Customer payments are not yet live; the site runs only on private staging.
- **Stack:** Next.js 16 · React 19 · TypeScript (strict) · Tailwind CSS v4 · Shopify Storefront API · shared provider-neutral commerce package · Vitest · GitHub Actions · Vercel (private staging).
- **Verified accomplishments:**
  - A provider-neutral commerce package (product and cart contracts plus a Shopify adapter), with this storefront as its design driver.
  - Security and dependency remediation: a Next.js upgrade fixed two critical remote-code-execution advisories and one high-severity denial-of-service advisory, and CI gained a dependency audit gate.
  - 163 automated tests passing on the latest local commit (15 November 2026).
  - Private staging and fail-closed pre-launch validation: a policy-page build gate and search indexing that stays off until explicitly enabled in production.
- **My responsibilities:** translating the business owner's commercial requirements into technical requirements, acceptance criteria, security policy, staging decisions, validation and sole approval.
- **Method:** human-directed, AI-assisted software engineering. Claude Code did most of the implementation in the November 2026 work, and separate AI review agents ran functional and security reviews of each round; I directed and approved the work.

```mermaid
flowchart LR
    B[Shopper] --> APP[Next.js storefront]
    APP --> PKG[Provider-neutral commerce package]
    PKG --> SH[Shopify Storefront API]
    APP -->|checkout| HC[Shopify hosted checkout]
```

## 1. Overview

Purity Beauty is a skincare storefront built with Next.js, React and TypeScript, with Shopify as the commerce back end. The site shows live product data, runs a cookie-backed cart and hands customers off to Shopify's hosted checkout, so payment data is handled by Shopify rather than by the custom app. It was designed for a Kenya-first launch with the US as a second market.

Status: Pre-launch. Customer payments are not yet live. Development is paused ahead of launch decisions.

## 2. Business problem and objectives

The business owner needed an online store for a small skincare range, with room to sell in more than one country. My job was to turn those commercial requirements (markets and currency, product and ingredient information, launch readiness) into technical requirements and acceptance criteria. The objectives were:

- Present each product clearly, including full ingredient information supplied by the owner.
- Keep payment handling out of the custom code by using Shopify's hosted checkout.
- Keep the site out of public view until it is ready: no search indexing and no unfinished policy pages.
- Keep the commerce integration reusable across other storefronts in the same codebase.

## 3. My role

I directed the work and was its sole approver: I set the requirements, the acceptance criteria and the security policies, decided what moved to staging, ran validation and the test checkouts, and handled the business integrations and credentials. This case study focuses on the November 2026 work; the original July–August 2026 build is described only at a high level.

## 4. Technology stack

| Layer | Technology | Status |
|---|---|---|
| Framework | Next.js 16 (App Router), React 19 | Built, not launched |
| Language | TypeScript (strict) | Built, not launched |
| Styling | Tailwind CSS v4 | Built, not launched |
| Commerce | Shopify Storefront API, server-side only, through a shared provider-neutral commerce package | Built, not launched |
| Checkout | Shopify hosted checkout | Integrated and tested; customer payments not yet live |
| Testing | Vitest | 163 tests, LOCAL commit |
| Monorepo | Turborepo / npm workspaces | Shared codebase |
| CI | GitHub Actions | On the staging branch (pull request open, not merged) |
| Hosting | Vercel (private staging) | Staging only |

## 5. Architecture

```mermaid
flowchart LR
    Browser["Shopper's browser"] --> App["Next.js storefront (server components + server actions)"]
    App --> Pkg["Shared commerce package (product + cart contracts)"]
    Pkg --> Adapter["Shopify adapter"]
    Adapter --> Shopify["Shopify Storefront API"]
    App -- "redirect at checkout" --> Checkout["Shopify hosted checkout"]
    Browser -. "httpOnly cart cookie" .- App
```

```mermaid
flowchart TD
    Build["Production build"] --> Policy{"Policy pages complete?"}
    Policy -- "no" --> Fail["Build refused"]
    Policy -- "yes" --> Index{"Indexing explicitly allowed AND production?"}
    Index -- "no" --> NoIndex["noindex, nofollow + empty sitemap"]
    Index -- "yes" --> Public["Indexable site"]
```

The launch controls in the second diagram are on LOCAL commits, not yet merged.

## 6. Key engineering decisions

**Provider-neutral commerce package.** The storefront talks to product and cart contracts in a shared package, and a Shopify adapter implements them. Purity was the design driver for that package.
- Why: other storefronts in the same codebase can reuse the contracts, and the commerce provider can be swapped without rewriting pages.
- Trade-off: an extra abstraction layer to maintain while there is only one adapter.

**Shopify hosted checkout instead of in-app payments.** At checkout, a server action resolves the outcome and redirects to Shopify's checkout URL. There is no payment code in the app.
- Why: card and payment data stay in Shopify's checkout, outside the custom code, which keeps the security and compliance scope small.
- Trade-off: less control over the look and flow of the checkout pages.

**Server-side Storefront API only.** All Shopify calls run on the server.
- Why: the API credential stays out of browser code.
- Trade-off: every product and cart read goes through the server.

**Rich text through an allowlist parser.** Product descriptions from Shopify are parsed into React elements through an allowlist rather than injected as raw HTML.
- Why: this reduces cross-site scripting risk from content edited in the Shopify admin.
- Trade-off: formatting outside the allowlist is dropped and needs a deliberate code change to support.

**Fail-closed launch controls (LOCAL commits).** Policy pages (shipping, returns, privacy, terms, contact) are built from drafts with marked gaps, and the production build is refused while any gap remains. Search indexing is off unless it is explicitly enabled *and* the site is running in production, and pre-launch features such as newsletter, search and account sit behind switches.
- Why: to keep an unfinished legal page or an early search-engine listing from going out by accident.
- Trade-off: launching needs deliberate configuration steps.

**Prices computed from live data, not hard-coded.** The homepage bundle works out its "savings versus buying separately" from live Shopify prices. Prices are shown as Shopify returns them, with no custom currency conversion.
- Why: one source of truth for pricing.
- Trade-off: multi-currency display depends on configuring Shopify's own market features later.

## 7. Challenges and how they were resolved

**Product wording for two markets.** Cosmetic product-claim rules for both markets were researched (not legal advice). An automated test holds a list of banned claim phrases and fails the test suite if any of them appears in the website code or ingredient copy (LOCAL commit); content managed outside the codebase is outside its scope.

**Readable ingredient information.** Full ingredient lists are long. Each individual product page has an introduction and two accordions, "Full Ingredients" and "Understanding Your Ingredients". Copy supplied by the owner is keyed by product, and long sections scroll inside a height-limited region.

**Shipping a critical framework fix without disturbing other apps.** When critical Next.js advisories were published, the upgrade and its lockfile changes had to stay scoped to this storefront alone. The fix is on the staging branch (pull request open, not merged). See Security and privacy.

## 8. Security and privacy

- **Framework vulnerabilities fixed (on the staging branch, pull request open).** Next.js was upgraded to fix two critical remote-code-execution advisories and one high-severity denial-of-service advisory. The dependency audit reported zero vulnerabilities as of 6 November 2026, and the change stayed scoped to this app.
- **Dependency gate in CI (on the staging branch, pull request open).** The production dependency audit fails the job on high-severity issues.
- **Payment handled by Shopify.** The hosted checkout handles payment; the app contains no payment code.
- **Server-only commerce credential.** The Storefront API is only called server-side.
- **Allowlist rich-text parsing** for content from the Shopify admin.
- **HttpOnly cart cookie.**
- **Pre-launch privacy (LOCAL commits).** Fail-closed `noindex, nofollow` through both a meta tag and a response header, and an empty sitemap.
- **Private staging** behind sign-in, with no custom domain.

## 9. Testing and quality assurance

| Milestone | Tests | Date | Label |
|---|---|---|---|
| Original build (mostly the shared commerce package) | 71 tests, about 92% coverage | Aug 2026 | Historical |
| Ingredient and storefront work | 52 passing | 6 Nov 2026 | Staging branch (pull request open) |
| Launch controls | 134 passing | 15 Nov 2026 | LOCAL commit |
| Latest local commit | **163 passing** across 9 test files | 15 Nov 2026 | LOCAL commit |

Coverage includes the rich-text parser, the policy build gate, cart quantity handling and indexing rules. On the staging branch, CI runs typecheck, lint, unit tests and a credential-free build in a job isolated from the other storefronts. Each review round had separate AI functional and security reviews, saved as review documents. Pre-launch validation included a first end-to-end checkout with test payments on 10 November 2026.

## 10. Deployment and infrastructure

- Vercel (private staging only): a separate project, sign-in required on every deployment, no custom domain, automatic production builds refused, and commerce environment variables scoped to the preview environment.
- No production deployment exists.
- A GitHub Actions CI job dedicated to this storefront, on the staging branch (pull request open, not merged).

## 11. Verified results

- A working storefront with live Shopify product data, a persistent cart and hosted checkout, validated with test payments before launch.
- A reusable, provider-neutral commerce package.
- Critical framework advisories fixed on the staging branch, with zero audit findings as of 6 November 2026.
- 163 automated tests on the latest LOCAL commit (15 November 2026).
- Fail-closed launch controls for policy pages and search indexing (LOCAL commits).

## 12. Current status

- **Not launched.** No production release has been approved.
- **Customer payments: not yet live.** No real payments have been taken.
- **Development is paused ahead of launch decisions.**
- The staging pull request is open and not merged; later work is on unreleased LOCAL commits.

## 13. What's next

- Resume development once launch decisions are made, then finish the policy texts so the build gate passes.
- Merge the staging work after review.
- Configure multi-market pricing display through Shopify's market features.
- Launch customer payments only after an explicit launch approval.
