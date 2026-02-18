# Sequence Diagram — AntiquesHub

## Main Flow: End-to-End Antique Trade (Seller Submits → Appraisal → Listing → Buyer Purchases → Payout)

This sequence diagram illustrates the complete lifecycle of an antique item on AntiquesHub — from a seller submitting an item, through expert appraisal and admin approval, to a buyer purchasing it, and the seller receiving their payout.

---

```mermaid
sequenceDiagram
    actor S as Seller
    actor A as Appraiser
    actor Adm as Admin
    actor B as Buyer
    participant FE as Frontend (React)
    participant API as API Gateway
    participant Auth as Auth Service
    participant SubS as Submission Service
    participant AppS as Appraisal Service
    participant ListS as Listing Service
    participant OrderS as Order Service
    participant PayS as Payment Service
    participant PayoutS as Payout Service
    participant NS as Notification Service
    participant DB as PostgreSQL
    participant Store as File Storage (S3)

    Note over S, Store: Phase 1 — Seller Submits Antique Item

    S ->> FE: Fill submission form (name, category, era, condition, photos, asking price)
    FE ->> Store: Upload item photos
    Store -->> FE: Photo URLs
    FE ->> API: POST /api/submissions (itemDetails, photoUrls, askingPrice)
    API ->> Auth: Validate JWT Token
    Auth -->> API: Token Valid (userId, role: SELLER)
    API ->> SubS: createSubmission(submissionDto)
    SubS ->> SubS: Validate submission (Chain of Responsibility)
    Note right of SubS: Validators: CategoryValidator →<br/>PhotoValidator → PriceValidator →<br/>DescriptionValidator
    SubS ->> DB: INSERT INTO submissions (status=SUBMITTED)
    DB -->> SubS: Submission created (submissionId)
    SubS -->> API: 201 Created (submissionId)
    API -->> FE: Submission confirmation
    FE -->> S: "Item submitted successfully! Awaiting appraisal."
    SubS ->> NS: notifyAdminNewSubmission(submissionId)
    NS ->> DB: INSERT INTO notifications (adminId, type=NEW_SUBMISSION)

    Note over S, Store: Phase 2 — Admin Assigns Appraiser

    Adm ->> FE: View submission queue
    FE ->> API: GET /api/submissions?status=SUBMITTED
    API ->> DB: SELECT submissions WHERE status=SUBMITTED
    DB -->> API: Submission list
    API -->> FE: Submission list
    Adm ->> FE: Assign appraiser to submission
    FE ->> API: PATCH /api/submissions/:id/assign (appraiserId)
    API ->> SubS: assignAppraiser(submissionId, appraiserId)
    SubS ->> DB: UPDATE submissions SET status=UNDER_APPRAISAL, appraiser_id=?
    DB -->> SubS: Updated
    SubS ->> NS: notifyAppraiser(appraiserId, submissionId)
    NS ->> DB: INSERT INTO notifications (appraiserId, type=APPRAISAL_ASSIGNED)
    NS -->> FE: Real-time notification to Appraiser

    Note over S, Store: Phase 3 — Appraiser Conducts Appraisal

    A ->> FE: Open appraisal queue
    FE ->> API: GET /api/appraisals/queue
    API ->> DB: SELECT submissions WHERE appraiser_id=? AND status=UNDER_APPRAISAL
    DB -->> API: Assigned submissions
    API -->> FE: Appraisal queue
    A ->> FE: Submit appraisal report (estimatedValue, authenticityStatus, conditionGrade, notes)
    FE ->> API: POST /api/appraisals (submissionId, reportData)
    API ->> AppS: createAppraisalReport(reportDto)
    AppS ->> DB: INSERT INTO appraisals (submissionId, estimatedValue, status=AUTHENTIC)
    AppS ->> DB: UPDATE submissions SET status=APPRAISED
    DB -->> AppS: Appraisal saved
    AppS -->> API: 201 Created (appraisalId)
    API -->> FE: Report submitted
    FE -->> A: "Appraisal report submitted."
    AppS ->> NS: notifyAdminAppraisalReady(submissionId)

    Note over S, Store: Phase 4 — Admin Approves & Listing Goes Live

    Adm ->> FE: Review appraisal report
    FE ->> API: GET /api/submissions/:id (with appraisal)
    API ->> DB: SELECT submission JOIN appraisal
    DB -->> API: Full submission + appraisal data
    API -->> FE: Submission detail
    Adm ->> FE: Approve listing
    FE ->> API: PATCH /api/submissions/:id/approve
    API ->> ListS: createListing(submissionId)
    ListS ->> DB: INSERT INTO listings (submissionId, status=ACTIVE, price=appraisedValue)
    ListS ->> DB: UPDATE submissions SET status=APPROVED
    DB -->> ListS: Listing created (listingId)
    ListS -->> API: Listing live
    API -->> FE: Approval confirmed
    FE -->> Adm: "Listing is now live on marketplace."
    ListS ->> NS: notifySellerListingApproved(sellerId, listingId)
    NS -->> FE: "Your item is now live for sale!"

    Note over S, Store: Phase 5 — Buyer Purchases Item

    B ->> FE: Browse marketplace, view item detail
    FE ->> API: GET /api/listings/:id
    API ->> DB: SELECT listing JOIN submission JOIN appraisal
    DB -->> API: Full listing details
    API -->> FE: Item detail page
    B ->> FE: Add to cart → Checkout
    FE ->> API: POST /api/orders (listingId, shippingAddress)
    API ->> Auth: Validate JWT Token
    Auth -->> API: Token Valid (userId, role: BUYER)
    API ->> OrderS: createOrder(orderDto)
    OrderS ->> DB: BEGIN TRANSACTION
    OrderS ->> DB: INSERT INTO orders (buyerId, listingId, status=PENDING)
    OrderS ->> DB: UPDATE listings SET status=SOLD
    OrderS ->> PayS: processPayment(buyerId, amount)
    PayS ->> DB: INSERT INTO payments (orderId, amount, status=COMPLETED)
    PayS -->> OrderS: Payment confirmed
    OrderS ->> DB: UPDATE orders SET status=CONFIRMED
    OrderS ->> DB: COMMIT TRANSACTION
    DB -->> OrderS: Order confirmed (orderId)
    OrderS -->> API: 201 Created (orderId)
    API -->> FE: Order confirmation
    FE -->> B: "Order placed! You will receive your item soon."
    OrderS ->> NS: sendOrderConfirmation(buyerId, sellerId, orderId)
    NS ->> DB: INSERT INTO notifications (buyerId, type=ORDER_CONFIRMED)
    NS ->> DB: INSERT INTO notifications (sellerId, type=ITEM_SOLD)

    Note over S, Store: Phase 6 — Delivery & Seller Payout

    Note over OrderS: After delivery window, buyer confirms receipt

    B ->> FE: Confirm delivery received
    FE ->> API: PATCH /api/orders/:id/confirm-delivery
    API ->> OrderS: confirmDelivery(orderId)
    OrderS ->> DB: UPDATE orders SET status=DELIVERED
    DB -->> OrderS: Updated

    OrderS ->> PayoutS: initiatePayout(orderId)
    PayoutS ->> DB: SELECT order JOIN payment JOIN listing
    DB -->> PayoutS: Order data (amount, sellerId, platformFee)

    Note right of PayoutS: Payout Process (Template Method)<br/>1. Calculate seller amount<br/>2. Deduct platform fee<br/>3. Credit seller account<br/>4. Record payout

    PayoutS ->> PayoutS: calculatePayout(order)
    PayoutS ->> DB: INSERT INTO payouts (sellerId, amount, status=COMPLETED)
    PayoutS ->> DB: UPDATE seller_balance += payoutAmount
    DB -->> PayoutS: Payout recorded
    PayoutS -->> OrderS: Payout complete

    OrderS ->> NS: sendPayoutNotification(sellerId, amount)
    NS -->> FE: "Your item sold! ₹X has been credited to your account."
    FE -->> S: Payout confirmation + earnings summary
    FE -->> B: "Delivery confirmed. Thank you for your purchase!"
```

---

## Flow Summary

| Phase | Description | Key Patterns Used |
|-------|-------------|-------------------|
| **1. Submission** | Seller submits antique with photos and details. Validated through a pipeline of validators. | Chain of Responsibility, Observer |
| **2. Assignment** | Admin reviews submission queue and assigns an appraiser. | Command, Observer |
| **3. Appraisal** | Appraiser evaluates item and submits official report with value and authenticity. | Template Method |
| **4. Approval & Listing** | Admin approves the appraisal; listing goes live on the marketplace. Seller notified. | Observer, State |
| **5. Purchase** | Buyer browses, adds to cart, and checks out. Order created, payment processed, listing marked sold. | Command, State |
| **6. Payout** | After buyer confirms delivery, payout is calculated and credited to seller's account. | Template Method, Observer |
