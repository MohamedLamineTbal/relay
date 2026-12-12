# Relay

**Payment requests for businesses, with the operational side handled: webhooks, retries, alerts and an audit trail.**

![Relay](frontend/public/og.png)

**Live demo:** [relay-coral-eight.vercel.app](https://relay-coral-eight.vercel.app) · **API docs:** [relay-api-1y1j.onrender.com/api](https://relay-api-1y1j.onrender.com/api)
Stripe test mode: pay with `4242 4242 4242 4242`. See [Try the live demo](#try-the-live-demo).

## What it does

A business signs up, gets an isolated workspace and connects its own Stripe account. From there it can create a payment request for a customer, send the link by email, and follow the payment until it settles.

1. The business creates a **customer** and a **payment request** (amount, currency, description).
2. Relay creates a Stripe Checkout session on the business's connected Stripe account and returns a payment link.
3. The link is copied or emailed to the customer, who pays on Stripe Checkout.
4. Stripe sends a webhook. Relay verifies it, updates the payment and records the event in the payment's timeline.
5. If the business has its own system, Relay sends it a signed webhook about the change.

```text
PENDING → PAID → REFUNDED
PENDING → FAILED
PENDING → EXPIRED
```

## Architecture

```mermaid
flowchart LR
    U[Business owner] --> FE[Next.js app<br/>Vercel]
    C[Customer] --> SC[Stripe Checkout]
    FE -->|/api/backend proxy| API[NestJS API<br/>Render]
    API --> DB[(PostgreSQL<br/>Render)]
    API -->|Connect accounts,<br/>Checkout sessions| ST[Stripe]
    SC --> ST
    ST -->|signed webhooks| API
    API -->|payment link emails| RS[Resend]
    API -->|signed outbound webhooks| BX[Business's own system]
```

* The browser only talks to the Next.js app. Its `/api/backend/*` route forwards requests to the API, so the API needs no CORS setup and its URL stays server-side.
* The API runs two background workers in the same process: one delivers outbound webhooks, the other sends payment-link emails.

## Design decisions

**Payments are charged on the business's own Stripe account.** Relay is a Connect platform using Express accounts and direct charges: Checkout sessions are created with the connected account's ID, so the money goes straight to the business and Relay never holds funds.

**Stripe webhooks are the source of truth.** A payment only changes state when a verified Stripe event says so. The signature is checked against the raw request body, events from outside a connected account are rejected, and each event is stored with Stripe's event ID as a unique key, so a redelivered event is recognised and ignored.

**Duplicate requests can't create duplicate payments.** Creating a payment request takes an `Idempotency-Key` header that is unique per workspace. A retried request returns the original payment instead of creating a second Checkout session.

**Outbound webhooks use a durable outbox.** The payment update, the timeline event and the delivery to send are written in one database transaction, together with a snapshot of the destination URL and signing secret at that moment. A worker then delivers it. If the API restarts mid-delivery, the stale attempt is picked up again, and changing the destination later doesn't rewrite where past events were meant to go.

**Failures are visible and recoverable.** A failed delivery records the HTTP status and raises an alert. It can be replayed from the dashboard as a new attempt, which keeps the original attempt and who requested the replay. Payment-link emails retry with a delay, and every attempt is kept.

**Outbound webhooks are signed and their destinations are restricted.** Each delivery carries a `Payment-Signature: t=<timestamp>,v1=<HMAC-SHA256>` header. Destination URLs must resolve to public addresses, which blocks requests to internal networks (SSRF). Signing secrets are stored encrypted with AES-256-GCM.

**Workspaces are isolated.** Every query is scoped to the caller's workspace, and an end-to-end test suite checks that one workspace can't read or change another's data. Passwords are hashed with bcrypt and session tokens are stored only as hashes.

**The API runs on Render, not on Vercel.** The background workers need a long-running process, which serverless functions don't provide. The frontend is a good fit for Vercel; the API is not.

## Features

* Workspace sign-up and authentication
* Customers and one-time payment requests
* Stripe Connect onboarding and Stripe Checkout payment links
* Payment-link emails through Resend, with retries and delivery history
* Payment status tracking and an event timeline per payment
* Outbound webhooks with delivery history and replay
* Operational alerts for failed payments and failed webhook deliveries
* Swagger / OpenAPI documentation

## Tech stack

| Area | Technology |
|---|---|
| Backend | NestJS, TypeScript |
| Database | PostgreSQL, Prisma |
| Frontend | Next.js, React, TypeScript, Tailwind CSS |
| Payments | Stripe Connect, Stripe Checkout, Stripe webhooks |
| Email | Resend |
| Testing | Jest, Supertest |
| Hosting | Vercel (frontend), Render (API and database) |

## Running locally

**Requirements:** Node.js, PostgreSQL, the Stripe CLI and a Stripe test account. A Resend account is only needed to send emails.

### 1. Backend

```bash
git clone https://github.com/MohamedLamineTbal/relay.git
cd relay
npm install
cp .env.example .env
```

Set at least these values in `.env`:

```env
DATABASE_URL="postgresql://USER:PASSWORD@localhost:5432/payment_saas"
PORT=3000
FRONTEND_APP_URL="http://localhost:3001"

STRIPE_SECRET_KEY="sk_test_..."
STRIPE_WEBHOOK_SECRET="whsec_..."
STRIPE_CONNECT_RETURN_URL="http://localhost:3001/stripe"
STRIPE_CONNECT_REFRESH_URL="http://localhost:3001/stripe"
STRIPE_CHECKOUT_SUCCESS_URL="http://localhost:3001/payments/success?session_id={CHECKOUT_SESSION_ID}"
STRIPE_CHECKOUT_CANCEL_URL="http://localhost:3001/payments/cancel"

WEBHOOK_SECRET_ENCRYPTION_KEY="a-long-random-value"

# Optional, for emails
RESEND_API_KEY="re_..."
EMAIL_FROM="Relay <onboarding@resend.dev>"
```

Create the `payment_saas` database, then:

```bash
npx prisma generate
npx prisma migrate deploy
npm run start:dev
```

The API runs on http://localhost:3000, with Swagger at http://localhost:3000/api.

### 2. Stripe webhooks

In another terminal:

```bash
npm run stripe:listen
```

Copy the `whsec_...` secret it prints into `STRIPE_WEBHOOK_SECRET` and restart the backend. Keep the listener running: it forwards Stripe events to your local API.

### 3. Frontend

In another terminal:

```bash
cd frontend
npm install
cp .env.example .env.local
npm run dev
```

The app runs on http://localhost:3001.

## Testing

```bash
npm test            # unit tests
npm run test:e2e    # end-to-end tests
npm run test:cov    # coverage
```

The end-to-end suite covers authentication, workspace isolation, checkout, Stripe webhook handling, the payment timeline, email retries, outbound webhook deliveries and the frontend-to-backend proxy.

## Try the live demo

1. Open [relay-coral-eight.vercel.app](https://relay-coral-eight.vercel.app) and create an account.
2. Go to **Integrations → Stripe** and connect a Stripe test account, using Stripe's test data and the SMS code `000000`.
3. Add a customer, create a payment request and open the payment link.
4. Pay with `4242 4242 4242 4242`, any future expiry date and any CVC.
5. Back in Relay, the payment shows as **PAID** with its event timeline.

## Deployment

The frontend is deployed on Vercel from the `frontend` folder. The API and PostgreSQL run on Render, defined in [`render.yaml`](render.yaml), which also runs the database migrations on each deploy. Stripe sends webhooks for connected accounts to `/stripe/webhooks`.

## Known limitations

* **Free hosting plans.** The API sleeps when idle, so the first request can take up to a minute and the background workers pause while it sleeps. The free database expires after 30 days.
* **Test mode only.** The demo uses Stripe test keys, and emails can only be delivered to the Resend account owner until a sending domain is verified.
* **Workers run inside the API.** That keeps a single service to deploy, but scaling the API to several instances would also run several workers. Deliveries are claimed in the database, so this is safe, but a separate worker service would scale more cleanly.
