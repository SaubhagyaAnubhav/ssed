# ER Diagram — AntiquesHub

## Overview

This Entity-Relationship diagram shows the complete database schema for the AntiquesHub platform. All tables, columns, types, and relationships are defined below.

---

```mermaid
erDiagram
    USERS {
        uuid id PK
        varchar email UK
        varchar password_hash
        varchar name
        varchar phone
        enum role "SELLER | BUYER | APPRAISER | ADMIN"
        jsonb address
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }

    SELLER_PROFILES {
        uuid id PK
        uuid user_id FK, UK
        jsonb bank_details
        decimal total_earnings
        decimal pending_payout
        decimal rating
        int total_sales
        timestamp created_at
    }

    BUYER_PROFILES {
        uuid id PK
        uuid user_id FK, UK
        jsonb default_shipping_address
        timestamp created_at
    }

    APPRAISER_PROFILES {
        uuid id PK
        uuid user_id FK, UK
        text bio
        varchar[] specializations
        int completed_appraisals
        timestamp created_at
    }

    SUBMISSIONS {
        uuid id PK
        uuid seller_id FK
        uuid appraiser_id FK
        varchar title
        enum category "FURNITURE | JEWELRY | COINS | ART | CERAMICS | BOOKS | CLOCKS | TEXTILES | OTHER"
        varchar era
        enum condition "MINT | EXCELLENT | GOOD | FAIR | POOR"
        text description
        text[] photo_urls
        decimal asking_price
        text provenance_notes
        enum status "SUBMITTED | UNDER_APPRAISAL | APPRAISED | APPROVED | REJECTED"
        text rejection_reason
        timestamp created_at
        timestamp updated_at
    }

    APPRAISAL_REPORTS {
        uuid id PK
        uuid submission_id FK, UK
        uuid appraiser_id FK
        decimal estimated_value
        enum authenticity_status "AUTHENTIC | LIKELY_AUTHENTIC | REPRODUCTION | UNKNOWN"
        enum condition_grade "MINT | EXCELLENT | GOOD | FAIR | POOR"
        text notes
        timestamp created_at
    }

    LISTINGS {
        uuid id PK
        uuid submission_id FK, UK
        uuid seller_id FK
        varchar title
        enum category "FURNITURE | JEWELRY | COINS | ART | CERAMICS | BOOKS | CLOCKS | TEXTILES | OTHER"
        decimal price
        enum listing_type "FIXED_PRICE | AUCTION"
        enum status "ACTIVE | SOLD | REMOVED | FEATURED"
        boolean is_featured
        int view_count
        timestamp auction_end_time
        decimal starting_bid
        decimal current_highest_bid
        timestamp created_at
        timestamp updated_at
    }

    ORDERS {
        uuid id PK
        uuid buyer_id FK
        uuid listing_id FK
        uuid seller_id FK
        decimal total_amount
        jsonb shipping_address
        enum status "PENDING | CONFIRMED | PACKED | SHIPPED | DELIVERED | RETURNED | CANCELLED"
        timestamp created_at
        timestamp updated_at
    }

    PAYMENTS {
        uuid id PK
        uuid order_id FK, UK
        uuid buyer_id FK
        decimal amount
        enum status "PENDING | COMPLETED | FAILED | REFUNDED"
        varchar payment_method
        varchar transaction_id UK
        timestamp created_at
    }

    PAYOUTS {
        uuid id PK
        uuid order_id FK, UK
        uuid seller_id FK
        decimal gross_amount
        decimal platform_fee
        decimal net_amount
        enum status "PENDING | COMPLETED | FAILED"
        timestamp processed_at
    }

    OFFERS {
        uuid id PK
        uuid buyer_id FK
        uuid listing_id FK
        decimal offered_price
        decimal counter_price
        enum status "PENDING | ACCEPTED | REJECTED | COUNTERED | EXPIRED"
        timestamp expires_at
        timestamp created_at
        timestamp updated_at
    }

    BIDS {
        uuid id PK
        uuid listing_id FK
        uuid buyer_id FK
        decimal bid_amount
        boolean is_winning
        timestamp created_at
    }

    WISHLISTS {
        uuid id PK
        uuid buyer_id FK
        uuid listing_id FK
        decimal target_price
        timestamp added_at
    }

    REVIEWS {
        uuid id PK
        uuid buyer_id FK
        uuid listing_id FK
        uuid order_id FK, UK
        int rating
        text comment
        timestamp created_at
    }

    RETURN_REQUESTS {
        uuid id PK
        uuid order_id FK, UK
        uuid buyer_id FK
        text reason
        text[] photo_urls
        enum status "PENDING | APPROVED | REJECTED | COMPLETED"
        timestamp created_at
        timestamp resolved_at
    }

    NOTIFICATIONS {
        uuid id PK
        uuid user_id FK
        enum type "SUBMISSION_RECEIVED | APPRAISAL_ASSIGNED | LISTING_APPROVED | LISTING_REJECTED | ORDER_CONFIRMED | ITEM_SOLD | PAYOUT_PROCESSED | OFFER_RECEIVED | OFFER_ACCEPTED | PRICE_ALERT | SYSTEM"
        varchar title
        text message
        boolean is_read
        timestamp created_at
    }

    PRICE_ALERTS {
        uuid id PK
        uuid buyer_id FK
        uuid listing_id FK
        decimal target_price
        boolean is_active
        timestamp created_at
    }

    CATEGORIES {
        uuid id PK
        varchar name UK
        varchar slug UK
        text description
        varchar icon_url
        boolean is_active
        timestamp created_at
    }

    AUDIT_LOGS {
        uuid id PK
        uuid user_id FK
        varchar action
        varchar entity_type
        uuid entity_id
        jsonb details
        varchar ip_address
        timestamp created_at
    }

    PLATFORM_CONFIG {
        uuid id PK
        varchar config_key UK
        jsonb config_value
        varchar description
        uuid updated_by FK
        timestamp updated_at
    }

    %% ===== RELATIONSHIPS =====

    USERS ||--o| SELLER_PROFILES : "has"
    USERS ||--o| BUYER_PROFILES : "has"
    USERS ||--o| APPRAISER_PROFILES : "has"

    USERS ||--o{ SUBMISSIONS : "submits"
    USERS ||--o{ NOTIFICATIONS : "receives"
    USERS ||--o{ AUDIT_LOGS : "generates"

    SUBMISSIONS }o--|| USERS : "appraised by"
    SUBMISSIONS ||--o| APPRAISAL_REPORTS : "has"
    SUBMISSIONS ||--o| LISTINGS : "becomes"

    APPRAISAL_REPORTS }o--|| USERS : "written by appraiser"

    LISTINGS }o--|| USERS : "owned by seller"
    LISTINGS ||--o{ OFFERS : "receives"
    LISTINGS ||--o{ BIDS : "receives"
    LISTINGS ||--o{ WISHLISTS : "saved in"
    LISTINGS ||--o{ REVIEWS : "has"
    LISTINGS ||--o| ORDERS : "purchased via"

    ORDERS }o--|| USERS : "placed by buyer"
    ORDERS }o--|| USERS : "fulfilled by seller"
    ORDERS ||--o| PAYMENTS : "paid by"
    ORDERS ||--o| PAYOUTS : "triggers"
    ORDERS ||--o| RETURN_REQUESTS : "may have"
    ORDERS ||--o| REVIEWS : "results in"

    OFFERS }o--|| USERS : "made by buyer"
    BIDS }o--|| USERS : "placed by buyer"
    WISHLISTS }o--|| USERS : "belongs to buyer"
    PRICE_ALERTS }o--|| USERS : "set by buyer"
    PRICE_ALERTS }o--|| LISTINGS : "monitors"
    RETURN_REQUESTS }o--|| USERS : "raised by buyer"
```

---

## Table Summary

| Table | Description | Key Relationships |
|-------|-------------|-------------------|
| `USERS` | All platform users (sellers, buyers, appraisers, admins) | → Profiles, Submissions, Orders |
| `SELLER_PROFILES` | Extended seller info: bank details, earnings | ← User (1:1) |
| `BUYER_PROFILES` | Extended buyer info: default address | ← User (1:1) |
| `APPRAISER_PROFILES` | Appraiser specializations and stats | ← User (1:1) |
| `SUBMISSIONS` | Antique items submitted by sellers for appraisal | ← User (seller), → Appraisal, Listing |
| `APPRAISAL_REPORTS` | Expert appraisal results for each submission | ← Submission (1:1), User (appraiser) |
| `LISTINGS` | Approved antique items live on the marketplace | ← Submission (1:1), → Orders, Offers |
| `ORDERS` | Purchase records linking buyer, listing, and seller | ← Listing, User → Payment, Payout |
| `PAYMENTS` | Payment transaction records for each order | ← Order (1:1) |
| `PAYOUTS` | Seller payout records after delivery confirmation | ← Order (1:1) |
| `OFFERS` | Buyer price offers on fixed-price listings | ← Listing, User (buyer) |
| `BIDS` | Buyer bids on auction listings | ← Listing, User (buyer) |
| `WISHLISTS` | Buyer-saved listings for future purchase | ← User, Listing |
| `REVIEWS` | Buyer reviews and ratings for purchased items | ← Order (1:1), Listing |
| `RETURN_REQUESTS` | Return requests raised by buyers after delivery | ← Order (1:1) |
| `NOTIFICATIONS` | In-app notifications for all platform events | ← User |
| `PRICE_ALERTS` | Buyer alerts triggered when a listing drops to target price | ← User, Listing |
| `CATEGORIES` | Antique categories (Furniture, Jewelry, Coins, etc.) | Referenced by Submissions, Listings |
| `AUDIT_LOGS` | Tamper-proof action log for all admin/system operations | ← User |
| `PLATFORM_CONFIG` | System-wide configuration key-value pairs | ← User (admin) |

---

## Key Indexes

| Table | Index | Purpose |
|-------|-------|---------|
| `SUBMISSIONS` | `(seller_id, status)` | Seller's submission tracking |
| `SUBMISSIONS` | `(appraiser_id, status)` | Appraiser's queue queries |
| `LISTINGS` | `(category, status, price)` | Marketplace browse and filter |
| `LISTINGS` | `(seller_id, status)` | Seller's active listings |
| `ORDERS` | `(buyer_id, status)` | Buyer's order history |
| `ORDERS` | `(seller_id, status)` | Seller's sales history |
| `OFFERS` | `(listing_id, status)` | Active offers per listing |
| `BIDS` | `(listing_id, bid_amount DESC)` | Highest bid lookup |
| `NOTIFICATIONS` | `(user_id, is_read)` | Unread notification count |
| `AUDIT_LOGS` | `(entity_type, entity_id)` | Entity audit trail lookup |
