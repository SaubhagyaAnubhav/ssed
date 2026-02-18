# Use Case Diagram — AntiquesHub

## Overview

This diagram shows all major use cases for the AntiquesHub platform, organized by the four primary actors: **Seller**, **Buyer**, **Appraiser**, and **Admin**.

---

```mermaid
graph TB
    subgraph AntiquesHub Platform
        UC1["Register / Login"]
        UC2["Manage Profile"]
        UC3["Submit Antique Item"]
        UC4["Track Submission Status"]
        UC5["View My Listings"]
        UC6["Edit / Remove Listing"]
        UC7["View Earnings & Payouts"]
        UC8["Respond to Offer"]
        UC9["Browse Marketplace"]
        UC10["Search & Filter Items"]
        UC11["View Item Details"]
        UC12["Add to Wishlist"]
        UC13["Add to Cart"]
        UC14["Checkout & Place Order"]
        UC15["Make an Offer / Bid"]
        UC16["Track Order"]
        UC17["Request Return"]
        UC18["Leave Review"]
        UC19["Set Price Alert"]
        UC20["View Purchase History"]
        UC21["View Appraisal Queue"]
        UC22["Conduct Appraisal"]
        UC23["Submit Appraisal Report"]
        UC24["Manage Users"]
        UC25["Approve / Reject Listing"]
        UC26["Assign Appraiser"]
        UC27["Feature a Listing"]
        UC28["View Analytics & Reports"]
        UC29["Manage Categories"]
        UC30["Send Notifications"]
        UC31["Process Payout"]
        UC32["Handle Return Request"]
    end

    Seller((Seller))
    Buyer((Buyer))
    Appraiser((Appraiser))
    Admin((Admin))

    %% Seller use cases
    Seller --> UC1
    Seller --> UC2
    Seller --> UC3
    Seller --> UC4
    Seller --> UC5
    Seller --> UC6
    Seller --> UC7
    Seller --> UC8

    %% Buyer use cases
    Buyer --> UC1
    Buyer --> UC2
    Buyer --> UC9
    Buyer --> UC10
    Buyer --> UC11
    Buyer --> UC12
    Buyer --> UC13
    Buyer --> UC14
    Buyer --> UC15
    Buyer --> UC16
    Buyer --> UC17
    Buyer --> UC18
    Buyer --> UC19
    Buyer --> UC20

    %% Appraiser use cases
    Appraiser --> UC1
    Appraiser --> UC21
    Appraiser --> UC22
    Appraiser --> UC23

    %% Admin use cases
    Admin --> UC1
    Admin --> UC24
    Admin --> UC25
    Admin --> UC26
    Admin --> UC27
    Admin --> UC28
    Admin --> UC29
    Admin --> UC32

    %% System-driven (internal)
    UC3 -.->|triggers| UC21
    UC26 -.->|assigns| UC22
    UC22 -.->|produces| UC23
    UC23 -.->|triggers| UC25
    UC25 -.->|on approve| UC30
    UC14 -.->|triggers| UC31
    UC17 -.->|triggers| UC32
    UC15 -.->|triggers| UC8
    UC19 -.->|triggers| UC30
```

---

## Use Case Descriptions

| # | Use Case | Actors | Description |
|---|----------|--------|-------------|
| UC1 | Register / Login | All | Create account or authenticate with JWT. Role assigned at registration. |
| UC2 | Manage Profile | Seller, Buyer | Update personal info, address, profile photo. |
| UC3 | Submit Antique Item | Seller | Fill submission form with item details, photos, asking price, and provenance info. |
| UC4 | Track Submission Status | Seller | Monitor the appraisal and approval progress of submitted items. |
| UC5 | View My Listings | Seller | See all active, sold, pending, and rejected listings. |
| UC6 | Edit / Remove Listing | Seller | Modify listing details or remove an active listing. |
| UC7 | View Earnings & Payouts | Seller | See total earnings, pending payouts, and transaction history. |
| UC8 | Respond to Offer | Seller | Accept, reject, or counter-offer a buyer's price offer. |
| UC9 | Browse Marketplace | Buyer | View all approved antique listings on the marketplace. |
| UC10 | Search & Filter Items | Buyer | Search by keyword; filter by category, era, price, condition. |
| UC11 | View Item Details | Buyer | See full item description, photos, appraisal summary, and seller info. |
| UC12 | Add to Wishlist | Buyer | Save items for future purchase consideration. |
| UC13 | Add to Cart | Buyer | Add one or more items to the shopping cart. |
| UC14 | Checkout & Place Order | Buyer | Enter shipping details, confirm payment, and place order. |
| UC15 | Make an Offer / Bid | Buyer | Submit a custom price offer or bid in an auction. |
| UC16 | Track Order | Buyer | Monitor order status from processing to delivery. |
| UC17 | Request Return | Buyer | Initiate a return request within the allowed window. |
| UC18 | Leave Review | Buyer | Rate and review a purchased item and the seller. |
| UC19 | Set Price Alert | Buyer | Get notified when a wishlisted item drops to a target price. |
| UC20 | View Purchase History | Buyer | See all past orders and download receipts. |
| UC21 | View Appraisal Queue | Appraiser | See all submitted items assigned for appraisal. |
| UC22 | Conduct Appraisal | Appraiser | Evaluate item authenticity, condition, and estimated value. |
| UC23 | Submit Appraisal Report | Appraiser | Write and submit the official appraisal report for admin review. |
| UC24 | Manage Users | Admin | Create, update, deactivate users; assign and revoke roles. |
| UC25 | Approve / Reject Listing | Admin | Review appraised items and approve or reject them for marketplace listing. |
| UC26 | Assign Appraiser | Admin | Assign a qualified appraiser to a submitted item. |
| UC27 | Feature a Listing | Admin | Promote select listings to the homepage or featured section. |
| UC28 | View Analytics & Reports | Admin | Sales volume, revenue, top categories, user growth reports. |
| UC29 | Manage Categories | Admin | Create and manage antique categories and sub-categories. |
| UC30 | Send Notifications | System | Email and in-app notifications for status changes, offers, and alerts. |
| UC31 | Process Payout | System | Credit seller earnings after successful delivery confirmation. |
| UC32 | Handle Return Request | Admin, System | Review return requests and process refunds or rejections. |
