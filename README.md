# One Way Zine

Public portfolio showcase for a live, single-product e-commerce storefront. One Way Zine sells a limited-edition hardcover photo book of Philadelphia one-way streets, with Stripe checkout, inventory tracking, and a password-protected admin dashboard.

**Live storefront:** [https://www.onewayzine.com](https://www.onewayzine.com)

This repository documents the production application for portfolio review. The storefront source remains in a private repository.

## Storefront

The public site presents the edition details, a product image carousel, live price and remaining stock, and a photo archive of the source images. Checkout collects a customer email, then redirects to Stripe Checkout for payment and U.S. shipping.

The screenshots below were captured from the live storefront. Price, stock, and availability are loaded from the production database.

![Desktop storefront with product gallery, edition details, price, and live inventory](docs/screenshots/storefront-home.jpg)

![Photo archive of Philadelphia one-way street images](docs/screenshots/storefront-archive.jpg)

<p align="center">
  <img src="docs/screenshots/storefront-mobile.jpg" alt="Mobile storefront layout with gallery, edition details, and checkout state" width="320" />
</p>

## Technology stack

| Layer | Technology |
| --- | --- |
| Application | Next.js 14, React 18, TypeScript |
| Styling and UI | Tailwind CSS, Framer Motion, Embla Carousel |
| Data | PostgreSQL on Neon, Prisma ORM |
| Payments | Stripe Checkout and signed webhooks |
| Email | Resend |
| Hosting | Vercel |
| Analytics | Google Analytics 4, enabled when configured |
| Testing | Vitest unit tests and isolated Postgres integration tests |

## Application architecture

The storefront, checkout API, webhook handler, and admin dashboard run in one Next.js application. Product and order state live in PostgreSQL. Stripe owns card collection. Transactional email is sent after payment and again when a tracking number is added.

```mermaid
flowchart LR
  Customer[Customer browser] --> Storefront[Next.js storefront]
  Storefront --> CheckoutAPI[Checkout API]
  CheckoutAPI --> Stripe[Stripe Checkout]
  Stripe --> Webhook[Signed webhook]
  Webhook --> DB[(PostgreSQL)]
  Webhook --> Email[Resend]
  Admin[Admin dashboard] --> AdminAPI[Protected admin APIs]
  AdminAPI --> DB
  AdminAPI --> Email
  Storefront --> DB
```

Request flow:

1. The homepage reads the current product record and renders price, stock, and purchase state.
2. Checkout creates a Stripe session from the server-side product price and records a pending fulfillment entry.
3. Stripe redirects the customer to Checkout, then back to a confirmation page after payment.
4. A signed webhook fulfills the paid session, writes the order, decrements stock, and sends confirmation email.
5. The admin dashboard manages inventory, order status, tracking numbers, and shipping notices.

## Stripe checkout and webhook processing

Checkout is created on the server. The API validates the customer email, loads the current product, rejects unavailable or invalid inventory, and uses the database price for the Stripe line item. Stripe Checkout collects card payment, a U.S. shipping address, and a phone number, with a fixed standard shipping rate.

Webhook processing verifies the Stripe signature before any order work begins. Fulfillment runs only for paid Checkout sessions. Each Stripe session ID is unique on the order record, and a fulfillment ledger records whether that session has already been processed. Duplicate webhook deliveries return the existing fulfillment result.

Paid fulfillment writes the order, stores shipping details from the Stripe session, and decrements stock in one database transaction. Confirmation email is sent to the customer, and a notification is sent to the store administrator. Historical sessions that lack the current fulfillment marker are held for exact-ID reconciliation.

## Inventory and admin order management

The homepage and product API expose live stock. Checkout refuses to start when no copies remain. After payment, stock is decremented only when at least one copy is still available. If payment succeeds after the last copy is gone, the order is still recorded and the oversell is logged for follow-up.

The admin dashboard shows remaining stock, copies sold, merchandise sales, and current price. Administrators can update price and stock, review orders, change status, add a tracking number, and delete orders. Adding a new tracking number sends a shipping notification email. Dashboard sales totals use merchandise revenue from paid and shipped orders.

## Authentication and security

Admin pages and admin APIs require a signed session cookie. Login compares the submitted password with a timing-safe check, then issues an HTTP-only cookie with a 12-hour expiry. The cookie stores a signed session token. Middleware blocks unauthenticated admin page and API access, and admin route handlers verify the session again before changing data.

Additional controls:

- Login attempts are rate-limited.
- Checkout redirect URLs are resolved from a configured site URL or an allowlisted host.
- Webhook requests without a valid Stripe signature are rejected.
- Order status, tracking numbers, price, and stock updates are validated before persistence.
- Customer and shipping values interpolated into email HTML are escaped.
- Search indexing is allowed for the public storefront and disallowed for admin and API routes.
- Secrets for the database, Stripe, admin access, and email stay in environment variables.

## Recent maintenance and reliability improvements

Recent work focused on checkout correctness, fulfillment safety, and operational reliability:

- Server-side checkout validation, trusted redirect URLs, and paid-session checks.
- Idempotent webhook fulfillment keyed by Stripe session ID, with a fulfillment ledger that survives order deletion.
- Conditional stock updates, oversell logging, and merchandise revenue stored separately from shipping.
- Signed admin sessions, timing-safe password checks, login rate limiting, and repeated authorization on admin APIs.
- Product API responses marked private and uncached so inventory on the storefront stays current.
- Canonical metadata, Open Graph tags, `robots.txt`, and a sitemap for the public storefront.
- Unit tests for session handling, fulfillment, validation, and admin auth, plus isolated Postgres integration tests for order creation.

## Repository scope

This public repository is a portfolio write-up of the live product. It includes documentation and storefront screenshots only. Production source, environment configuration, customer records, and admin data remain private.
