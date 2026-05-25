# farhati-saas-backend-architecture

Backend architecture and system design showcase for a live digital invitation SaaS.

> Documentation-only public showcase for a private live SaaS backend.

![Node.js](https://img.shields.io/badge/Node.js-Backend-339933?logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express.js-REST_API-000000?logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-ORM-2D3748?logo=prisma&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-Live_Wall-010101?logo=socket.io&logoColor=white)
![Cloudflare R2](https://img.shields.io/badge/Cloudflare_R2-Media_Storage-F38020?logo=cloudflare&logoColor=white)
![Paymob](https://img.shields.io/badge/Paymob-Checkout_Integration-0047AB)

## Project Title & TL;DR

**Farhati is a live SaaS backend for creating digital greeting and invitation pages with premium credits, Paymob checkout, optimized Cloudflare R2 media storage, RSVP management, guest albums, and real-time Live Wall event experiences.**

This public repository contains architecture documentation only. The proprietary source code, private SaaS configuration, payment secrets, and production credentials are intentionally excluded.

## Confidentiality Notice

- No proprietary source code is included.
- No payment keys, JWT secrets, database URLs, R2 credentials, or WhatsApp provider credentials are included.
- Pricing and fulfillment logic is described conceptually without exposing exact proprietary business rules.
- The goal is to demonstrate backend architecture, SaaS data modeling, payment design, and production engineering.

## System Architecture

Farhati was implemented as a **production modular monolithic SaaS backend** using Express.js, PostgreSQL, Prisma, Cloudflare R2, Paymob, and Socket.IO. The backend serves multiple product surfaces: public invitation pages, authenticated users, admin dashboards, payment flows, media uploads, event management, and real-time guest photo walls.

```text
Frontend Applications
  |-- Public Greeting / Invitation Viewer
  |-- User Dashboard
  |-- Admin Dashboard
  |-- Manage-Token Client Dashboard
  |-- Live Wall Viewer
  |
  v
Express.js API Layer
  |-- Auth Middleware
  |-- Admin / Role Middleware
  |-- Joi Validation
  |-- Rate Limiters
  |-- Error Handling
  |
  v
SaaS Domain Modules
  |-- Auth and Users
  |-- Pages and Invitations
  |-- Credits and Payment Orders
  |-- Uploads and Media
  |-- RSVP and Guestbook
  |-- Live Wall and Guest Photos
  |-- Manage Dashboard
  |-- Admin Settings / FAQs / Partners
  |-- Data Retention
  |
  +---------------------+
  | PostgreSQL + Prisma |
  +---------------------+
  |
  +----------------------+
  | External Integrations|
  +----------------------+
  |-- Paymob Checkout
  |-- Cloudflare R2
  |-- WhatsApp Provider
  |-- Socket.IO
  |-- GitHub Actions / PM2
```

### Architectural Style

- **Backend type:** Modular monolith with clear route, controller, service, middleware, validation, utility, socket, and config boundaries.
- **API style:** REST APIs for most workflows, Socket.IO for Live Wall real-time photo delivery.
- **Database:** PostgreSQL with Prisma ORM and typed schema modeling.
- **Media strategy:** Multer memory uploads, Sharp optimization, Cloudflare R2 object storage, database-backed metadata.
- **Payment strategy:** Paymob checkout intentions, payment order records, webhook verification, transactional fulfillment.
- **Admin strategy:** Role-based admin APIs for settings, user roles, points/credits, pages, transactions, FAQs, partners, and retention.

## Tech Stack

| Area             | Technologies                                           |
| ---------------- | ------------------------------------------------------ |
| Runtime          | Node.js, ES Modules                                    |
| API Framework    | Express.js                                             |
| Database         | PostgreSQL                                             |
| ORM              | Prisma                                                 |
| Realtime         | Socket.IO                                              |
| Authentication   | JWT, bcryptjs                                          |
| Validation       | Joi                                                    |
| Media Processing | Multer, Sharp                                          |
| Object Storage   | Cloudflare R2, AWS S3 SDK                              |
| Payments         | Paymob Checkout, HMAC Webhooks                         |
| Jobs             | node-cron                                              |
| Logging          | Winston, Morgan                                        |
| Deployment       | GitHub Actions, SSH deployment, PM2, Prisma migrations |

## Core Backend Domains

### User and Role Domain

Farhati supports normal users, agencies, and admins. Roles affect page ownership, pricing options, credit behavior, admin permissions, and dashboard access.

Key backend responsibilities:

- User registration and login.
- JWT-based authentication.
- Role-aware authorization.
- Admin user management.
- Credit balances and premium credits.

### Page and Invitation Domain

Pages are the main SaaS product object. A page can represent a greeting or an invitation with dynamic content, theme configuration, privacy settings, share slugs, expiration behavior, RSVP responses, and optional premium features.

Key backend responsibilities:

- Page creation and publishing.
- Share slug management.
- Privacy and PIN behavior.
- Premium tier upgrades.
- Dynamic content storage.
- Event status and significant-update tracking.

### Credit and Payment Domain

Farhati monetizes premium features through credits, agency packages, and Live Wall activation.

Key backend responsibilities:

- Quote generation for checkout packages.
- Payment order creation.
- Paymob checkout integration.
- Webhook verification.
- Idempotent fulfillment.
- Credit increment or page activation.
- Admin review for manual transactions.

### Media and Asset Domain

Farhati includes several media workflows: page images, payment proofs, guest photos, and downloadable images.

Key backend responsibilities:

- Image upload validation.
- WebP optimization.
- Cloudflare R2 upload.
- Public URL generation.
- Image deletion.
- JPEG download streaming when needed.

### Live Wall Domain

Live Wall turns an invitation into a real-time guest photo experience.

Key backend responsibilities:

- Guest photo uploads.
- Optional event upload PIN.
- Photo count caps.
- R2 storage and DB records.
- Socket.IO broadcasts by page slug.
- Live viewer synchronization.

### Manage-Token Dashboard

Farhati supports lightweight client management without requiring every invitation owner to log into a full SaaS account.

Key backend responsibilities:

- Token-based dashboard access.
- RSVP review.
- Guestbook message moderation.
- Guest photo list.
- Guest photo deletion.
- ZIP album download.

## Core Technical Challenges & Solutions

### 1. Credit-Based SaaS Monetization

**Challenge:** Farhati needed flexible monetization for normal users, agencies, premium pages, and event-specific Live Wall activation.

**Solution:**

- Modeled user credit balances and premium credit balances.
- Created payment order records separate from user/page records.
- Used centralized quote resolution for package pricing.
- Fulfilled payment orders transactionally after verified Paymob callbacks.
- Supported both credit-based purchases and direct feature activation.

```text
User Chooses Package
  -> API resolves server-side quote
  -> API creates PaymentOrder
  -> API creates Paymob checkout intention
  -> User completes checkout
  -> Paymob sends webhook
  -> API verifies HMAC
  -> API fulfills order in DB transaction
  -> Credits increment or Live Wall activates
```

**Engineering impact:**

- Kept pricing decisions server-side.
- Reduced duplicate fulfillment risk.
- Supported multiple monetization paths with one payment-order abstraction.

### 2. Paymob HMAC Webhook Verification

**Challenge:** Payment providers call backend webhooks asynchronously, and webhook data must be trusted only after verification.

**Solution:**

- Flattened Paymob callback payloads into the expected HMAC format.
- Computed HMAC using server-side secret.
- Compared received and calculated values before fulfillment.
- Made paid-order fulfillment idempotent by checking existing order state.

**Engineering impact:**

- Protected the credit system from forged payment callbacks.
- Prevented repeated webhooks from granting duplicate credits.
- Preserved payment traceability through payment order records.

### 3. Cloudflare R2 + Sharp Media Pipeline

**Challenge:** User-generated image uploads can be large, inconsistent, and expensive to store if saved unoptimized.

**Solution:**

- Accepted uploads in memory through Multer.
- Converted supported image formats to WebP using Sharp.
- Rotated images according to EXIF orientation.
- Stripped metadata by default.
- Stored only optimized images in Cloudflare R2.
- Used immutable cache headers for public assets.

```text
Image Upload
  -> API validates file
  -> Sharp converts to WebP
  -> API uploads optimized buffer to R2
  -> API stores object key/public URL in PostgreSQL
  -> Public page consumes optimized asset
```

**Engineering impact:**

- Reduced object storage size.
- Improved public page load performance.
- Removed unnecessary metadata from uploaded images.

### 4. Real-Time Live Wall

**Challenge:** Event guests should be able to upload photos and see them appear instantly on a public event wall.

**Solution:**

- Live Wall viewers join Socket.IO rooms by page slug.
- Guest upload API validates page eligibility, upload caps, and optional PIN.
- Uploaded photos are optimized and stored in R2.
- Guest photo records are persisted in PostgreSQL.
- API emits a `guest photo created` event to the page room.

**Engineering impact:**

- Delivered real-time event interaction.
- Kept Live Wall state recoverable through database records.
- Controlled abuse with caps, PINs, rate limits, and pre-upload checks.

### 5. Tokenized Client Management

**Challenge:** Invitation owners need simple management access for RSVPs and guest photos without a full admin dashboard.

**Solution:**

- Each page has a management token.
- Management APIs resolve page context from the token.
- Owners can view RSVPs, moderate messages, manage guest photos, and download ZIP archives.
- Guest photo deletions remove both database records and R2 objects.

**Engineering impact:**

- Improved usability for non-technical event owners.
- Reduced support burden.
- Preserved secure scoped access without exposing full account permissions.

### 6. Retention and Storage Cleanup

**Challenge:** Free user pages and associated media can accumulate storage cost over time.

**Solution:**

- Added retention rules for stale free pages.
- Identified eligible pages based on owner role, tier, premium state, creation date, and event date.
- Deleted related images and guest photo objects from R2.
- Removed page data through controlled cleanup flow.

**Engineering impact:**

- Controlled storage cost.
- Preserved paid/agency pages.
- Created measurable cleanup summaries for admin visibility.

## Database Modeling (High-Level)

Farhati uses PostgreSQL through Prisma. The schema is relational because the SaaS domain needs strong relationships between users, pages, payments, images, RSVPs, and guest photos.

### Conceptual Model Groups

| Group         | Conceptual Models                                            |
| ------------- | ------------------------------------------------------------ |
| Identity      | User, UserRole                                               |
| Product       | Page, PageCategory, PageTier, PrivacyType, EventStatus       |
| Media         | Image, GuestPhoto                                            |
| Engagement    | RSVP                                                         |
| Monetization  | PaymentOrder, Transaction, CreditRequest, PaymentPackageType |
| Admin Content | SystemSettings, Faq, Partner                                 |

### Modeling Decisions

- **Shareable pages:** Pages use unique share slugs for public access.
- **Scoped management:** Pages include management tokens for limited dashboard access.
- **JSONB content:** Dynamic invitation content and theme configuration are stored as structured JSON.
- **Soft deletes:** Important user/page/media/payment records can be excluded without immediate physical removal.
- **Indexed timelines:** Page, payment, transaction, image, RSVP, and guest photo indexes support dashboard and public-page performance.
- **Payment separation:** Payment orders are separate from users/pages to support asynchronous checkout and webhook fulfillment.

## Security & DevOps

### Authentication and Authorization

- JWT authentication for protected APIs.
- bcryptjs password hashing.
- Role-based admin checks.
- Optional auth attachment for public APIs that can behave differently when a user is logged in.
- Joi validation for request body/query/params.
- Centralized error handling.

### API Protection

- Global API rate limiting.
- Auth-specific rate limiting.
- Upload-specific rate limiting.
- Live Wall upload limiting.
- Credit proof upload limiting.
- Page creation limiting.
- Origin-aware CORS allowlist.
- Request body size limits.

### Storage Security

- Sanitized folder and object key handling.
- Rejection of invalid storage paths.
- Controlled public URL construction.
- Origin checks when resolving object keys from public URLs.
- Object deletion through backend-controlled storage service.

### Payment Security

- Server-side quote generation.
- Paymob HMAC verification.
- Idempotent payment fulfillment.
- Payment order state tracking.
- Failed checkout handling.

### Deployment Strategy

Farhati uses a production deployment flow suitable for a live SaaS:

```text
GitHub main branch
  -> GitHub Actions
  -> Install dependencies
  -> Generate Prisma Client
  -> Run available checks/tests
  -> SSH into VPS
  -> Pull latest code
  -> Apply Prisma migrations
  -> Regenerate Prisma Client
  -> Restart PM2 backend process
```

Environment-managed secrets are used for:

- PostgreSQL database URL.
- JWT secret.
- Cloudflare R2 credentials.
- Paymob keys and HMAC secret.
- WhatsApp provider credentials.
- Frontend/backend public URLs.

## Recruiter / Tech Lead Highlights

- Built and shipped a live SaaS backend as the sole backend developer.
- Designed a PostgreSQL/Prisma model for users, pages, media, RSVPs, payments, credits, admin settings, and retention.
- Integrated payment checkout, HMAC webhooks, idempotent fulfillment, and credit-based monetization.
- Built a production-grade image pipeline using Sharp and Cloudflare R2.
- Delivered real-time Socket.IO Live Wall experiences for event guests.
- Implemented retention automation to manage storage cost and data lifecycle.
- Set up CI/CD with Prisma migrations and PM2 restart automation.

## Repository Scope

This showcase repository is intentionally documentation-only. It demonstrates backend architecture, system design, and technical leadership without exposing the proprietary SaaS implementation.
