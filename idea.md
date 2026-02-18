# AntiquesHub — Buy & Sell Antique Items Platform

## Overview

**AntiquesHub** is a full-stack e-commerce platform dedicated to the buying and selling of antique items. The platform allows everyday users to **submit antiques they own** for appraisal and listing, while buyers can browse a curated marketplace to **purchase authenticated antique items**. AntiquesHub acts as a trusted intermediary — collecting, appraising, photographing, and listing items on behalf of sellers, and ensuring buyers receive genuine, verified antiques.

Unlike generic marketplaces, AntiquesHub specializes entirely in antiques and collectibles, providing expert appraisal workflows, provenance tracking, and a community of enthusiasts — making it the go-to platform for antique lovers.

---

## Problem Statement

1. **No trusted marketplace** — Antique sellers struggle to find genuine buyers, and buyers fear purchasing fakes or misrepresented items.
2. **Appraisal gap** — Most sellers don't know the true value of their antiques, leading to underpricing or failed sales.
3. **Fragmented market** — Antique trading is scattered across physical auctions, flea markets, and generic platforms with no specialization.
4. **Provenance uncertainty** — Buyers have no way to verify the history and authenticity of an item.
5. **Logistics complexity** — Handling, packaging, and shipping fragile antiques requires specialized coordination that sellers cannot manage alone.

---

## Scope

### In Scope
- User registration with roles: Seller, Buyer, Appraiser, Admin
- Antique submission workflow (Seller submits → Appraiser reviews → Admin approves → Listed)
- Product listing with rich details: category, era, condition, provenance, photos
- Buyer-facing marketplace with search, filter, and sort
- Shopping cart and checkout (simulated payment)
- Offer/bidding system for high-value items
- Order management and shipment tracking
- Appraisal management dashboard for Appraisers
- Admin panel for user management, listings, and reports
- Review and rating system for completed transactions
- Wishlist and price-drop alerts for buyers
- Seller earnings dashboard and payout tracking

### Out of Scope (Milestone 1)
- Real payment gateway integration (simulated)
- Physical pickup/logistics integration
- Mobile application (web-only)
- AI-based image authentication
- Blockchain provenance ledger (placeholder only)

---

## Key Features

### 1. Antique Submission & Appraisal
- **Submit Antique**: Sellers fill a detailed submission form — item name, category, era, condition, description, photos, and asking price.
- **Appraisal Queue**: Submitted items enter an appraisal queue assigned to expert Appraisers.
- **Appraisal Report**: Appraiser sets estimated value, authenticity status, condition grade, and notes.
- **Admin Approval**: Admin reviews appraisal and approves/rejects the listing.
- **Rejection Feedback**: Sellers receive feedback if their item is rejected.

### 2. Marketplace & Product Listings
- **Browse Listings**: Buyers can browse all approved antique listings.
- **Search & Filter**: Filter by category (furniture, jewelry, coins, art, ceramics, etc.), era, price range, condition, and location.
- **Product Detail Page**: Full item details — photos gallery, appraisal report summary, provenance notes, seller info, and price.
- **Featured Listings**: Admin can promote select items to the homepage.

### 3. Offer & Bidding System
- **Make an Offer**: Buyers can submit a custom offer price for negotiation.
- **Seller Response**: Sellers can accept, reject, or counter-offer.
- **Auction Mode**: High-value items can be listed as timed auctions with bidding.

### 4. Shopping Cart & Checkout
- **Cart Management**: Add multiple items to cart, update quantities.
- **Checkout Flow**: Enter shipping address, review order, confirm payment (simulated).
- **Order Confirmation**: Email notification with order summary.

### 5. Order & Shipment Management
- **Order Tracking**: Buyers track order status (Processing → Packed → Shipped → Delivered).
- **Seller Payout**: After delivery confirmation, seller earnings are credited to their account.
- **Return Request**: Buyers can raise a return request within a defined window.

### 6. Seller Dashboard
- **My Submissions**: Track all submitted antiques and their appraisal status.
- **My Listings**: View active, sold, and rejected listings.
- **Earnings**: View total earnings, pending payouts, and transaction history.

### 7. Buyer Features
- **Wishlist**: Save items for later.
- **Price Alerts**: Get notified when a wishlisted item drops in price.
- **Purchase History**: View all past orders and download receipts.

### 8. Admin Panel
- **User Management**: View, activate, deactivate users and assign roles.
- **Listing Management**: Approve, reject, feature, or remove listings.
- **Appraiser Assignment**: Assign appraisers to submitted items.
- **Reports & Analytics**: Sales volume, revenue, top categories, user growth.

### 9. Review & Rating System
- **Buyer Reviews**: Buyers rate and review items after purchase.
- **Seller Ratings**: Aggregate seller reputation score based on reviews.

---

## Tech Stack

| Layer          | Technology                                      |
|----------------|--------------------------------------------------|
| **Frontend**   | React.js, Tailwind CSS, Axios                   |
| **Backend**    | Node.js (Express.js), TypeScript                |
| **Database**   | PostgreSQL (relational data), Redis (sessions/cache) |
| **Auth**       | JWT + RBAC (Role-Based Access Control)          |
| **File Storage** | AWS S3 / Cloudinary (item photos)             |
| **Real-time**  | Socket.io (offer negotiations, notifications)   |
| **Email**      | Nodemailer / SendGrid                           |
| **Testing**    | Jest, Supertest                                 |
| **DevOps**     | Docker, GitHub Actions CI/CD                    |

---

## Architecture Principles

- **Clean Architecture**: Controllers → Services → Repositories separation
- **OOP Principles**: Encapsulation, Abstraction, Inheritance, Polymorphism throughout the domain model
- **Design Patterns** (used where they naturally fit):
  - **Strategy** — Different pricing strategies (fixed price, auction, offer-based)
  - **Observer** — Notifications for offer updates, price drops, order status changes
  - **State** — Submission lifecycle (SUBMITTED → UNDER_APPRAISAL → APPROVED → LISTED → SOLD)
  - **Factory** — Creating different listing types (fixed price, auction)
  - **Chain of Responsibility** — Submission validation pipeline
  - **Command** — Buyer actions (place order, make offer, cancel order)
  - **Builder** — Generating appraisal reports and order receipts
  - **Template Method** — Order fulfillment and payout process
  - **Decorator** — Adding featured/promoted status to listings
- **SOLID Principles** adherence across all modules
- **Repository Pattern** for data access abstraction
- **DTO Pattern** for data transfer between layers

---

## User Roles

| Role          | Description                                                              |
|---------------|--------------------------------------------------------------------------|
| **Seller**    | Submits antiques for appraisal and sale. Manages listings and earnings.  |
| **Buyer**     | Browses marketplace, purchases items, makes offers, leaves reviews.      |
| **Appraiser** | Expert who evaluates submitted antiques and writes appraisal reports.    |
| **Admin**     | Full system access — approves listings, manages users, views analytics.  |
