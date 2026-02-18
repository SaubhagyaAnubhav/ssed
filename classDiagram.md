# Class Diagram — AntiquesHub

## Overview

This class diagram shows the major classes, their attributes, methods, and relationships across the AntiquesHub platform. The design follows **Clean Architecture** (Controller → Service → Repository) with strong **OOP principles** and **design patterns**.

---

```mermaid
classDiagram
    direction TB

    %% ===== DOMAIN MODELS =====

    class User {
        -id: string
        -email: string
        -passwordHash: string
        -name: string
        -role: UserRole
        -phone: string
        -address: Address
        -isActive: boolean
        -createdAt: Date
        +getProfile(): UserProfile
        +updateProfile(dto: UpdateProfileDto): void
        +deactivate(): void
    }

    class UserRole {
        <<enumeration>>
        SELLER
        BUYER
        APPRAISER
        ADMIN
    }

    class Seller {
        -bankDetails: BankDetails
        -totalEarnings: number
        -rating: number
        +submitAntique(dto: SubmissionDto): Submission
        +respondToOffer(offerId: string, response: OfferResponse): void
        +getEarnings(): EarningsSummary
    }

    class Buyer {
        -wishlist: string[]
        -shippingAddresses: Address[]
        +addToWishlist(listingId: string): void
        +removeFromWishlist(listingId: string): void
        +placeOrder(dto: CreateOrderDto): Order
        +makeOffer(listingId: string, price: number): Offer
    }

    class Appraiser {
        -specializations: AntiqueCategory[]
        -completedAppraisals: number
        +getAppraisalQueue(): Submission[]
        +submitReport(dto: AppraisalReportDto): AppraisalReport
    }

    class Submission {
        -id: string
        -sellerId: string
        -title: string
        -category: AntiqueCategory
        -era: string
        -condition: ItemCondition
        -description: string
        -photoUrls: string[]
        -askingPrice: number
        -provenanceNotes: string
        -status: SubmissionStatus
        -appraiserId: string
        -createdAt: Date
        +assignAppraiser(appraiserId: string): void
        +approve(): Listing
        +reject(reason: string): void
        +getStateHandler(): SubmissionStateHandler
    }

    class SubmissionStatus {
        <<enumeration>>
        SUBMITTED
        UNDER_APPRAISAL
        APPRAISED
        APPROVED
        REJECTED
    }

    class AntiqueCategory {
        <<enumeration>>
        FURNITURE
        JEWELRY
        COINS
        ART
        CERAMICS
        BOOKS
        CLOCKS
        TEXTILES
        OTHER
    }

    class ItemCondition {
        <<enumeration>>
        MINT
        EXCELLENT
        GOOD
        FAIR
        POOR
    }

    class AppraisalReport {
        -id: string
        -submissionId: string
        -appraiserId: string
        -estimatedValue: number
        -authenticityStatus: AuthenticityStatus
        -conditionGrade: ItemCondition
        -notes: string
        -createdAt: Date
        +getSummary(): string
    }

    class AuthenticityStatus {
        <<enumeration>>
        AUTHENTIC
        LIKELY_AUTHENTIC
        REPRODUCTION
        UNKNOWN
    }

    class Listing {
        -id: string
        -submissionId: string
        -sellerId: string
        -title: string
        -category: AntiqueCategory
        -price: number
        -status: ListingStatus
        -isFeatured: boolean
        -viewCount: number
        -createdAt: Date
        +feature(): void
        +markSold(): void
        +updatePrice(newPrice: number): void
    }

    class ListingStatus {
        <<enumeration>>
        ACTIVE
        SOLD
        REMOVED
        FEATURED
    }

    class ListingFactory {
        <<interface>>
        +createListing(submission: Submission, type: ListingType): Listing
    }

    class FixedPriceListing {
        +createListing(submission: Submission, type: ListingType): Listing
    }

    class AuctionListing {
        -startingBid: number
        -auctionEndTime: Date
        -currentHighestBid: number
        +createListing(submission: Submission, type: ListingType): Listing
        +placeBid(buyerId: string, amount: number): Bid
    }

    class Order {
        -id: string
        -buyerId: string
        -listingId: string
        -sellerId: string
        -totalAmount: number
        -shippingAddress: Address
        -status: OrderStatus
        -createdAt: Date
        +confirmDelivery(): void
        +requestReturn(): ReturnRequest
        +getStateHandler(): OrderStateHandler
    }

    class OrderStatus {
        <<enumeration>>
        PENDING
        CONFIRMED
        PACKED
        SHIPPED
        DELIVERED
        RETURNED
        CANCELLED
    }

    class Payment {
        -id: string
        -orderId: string
        -buyerId: string
        -amount: number
        -status: PaymentStatus
        -method: string
        -transactionId: string
        -createdAt: Date
    }

    class Payout {
        -id: string
        -orderId: string
        -sellerId: string
        -grossAmount: number
        -platformFee: number
        -netAmount: number
        -status: PayoutStatus
        -processedAt: Date
    }

    class Offer {
        -id: string
        -buyerId: string
        -listingId: string
        -offeredPrice: number
        -status: OfferStatus
        -createdAt: Date
        +accept(): Order
        +reject(): void
        +counter(newPrice: number): Offer
    }

    class OfferStatus {
        <<enumeration>>
        PENDING
        ACCEPTED
        REJECTED
        COUNTERED
        EXPIRED
    }

    class Review {
        -id: string
        -buyerId: string
        -listingId: string
        -orderId: string
        -rating: number
        -comment: string
        -createdAt: Date
    }

    class Wishlist {
        -id: string
        -buyerId: string
        -listingId: string
        -targetPrice: number
        -addedAt: Date
    }

    class Notification {
        -id: string
        -userId: string
        -type: NotificationType
        -title: string
        -message: string
        -isRead: boolean
        -createdAt: Date
        +markAsRead(): void
    }

    class ReturnRequest {
        -id: string
        -orderId: string
        -buyerId: string
        -reason: string
        -status: ReturnStatus
        -createdAt: Date
    }

    %% ===== SERVICE LAYER =====

    class SubmissionService {
        -submissionRepo: ISubmissionRepository
        -validationChain: SubmissionValidator
        -notificationService: NotificationService
        +createSubmission(dto: SubmissionDto): Submission
        +assignAppraiser(submissionId: string, appraiserId: string): void
        +approveSubmission(submissionId: string): Listing
        +rejectSubmission(submissionId: string, reason: string): void
    }

    class ListingService {
        -listingRepo: IListingRepository
        -listingFactory: ListingFactory
        +createListing(submission: Submission): Listing
        +featureListing(listingId: string): void
        +searchListings(filters: SearchFilters): Listing[]
        +getListingDetail(listingId: string): ListingDetail
    }

    class OrderService {
        -orderRepo: IOrderRepository
        -paymentService: PaymentService
        -payoutService: PayoutService
        +createOrder(dto: CreateOrderDto): Order
        +confirmDelivery(orderId: string): void
        +cancelOrder(orderId: string): void
    }

    class PaymentService {
        -strategy: IPaymentStrategy
        +processPayment(orderId: string, amount: number): Payment
        +refund(paymentId: string): void
        +setStrategy(strategy: IPaymentStrategy): void
    }

    class IPaymentStrategy {
        <<interface>>
        +pay(amount: number, details: PaymentDetails): PaymentResult
        +refund(transactionId: string): RefundResult
    }

    class CreditCardStrategy {
        +pay(amount: number, details: PaymentDetails): PaymentResult
        +refund(transactionId: string): RefundResult
    }

    class UPIStrategy {
        +pay(amount: number, details: PaymentDetails): PaymentResult
        +refund(transactionId: string): RefundResult
    }

    class PayoutService {
        -payoutRepo: IPayoutRepository
        +initiatePayout(orderId: string): Payout
        #calculateSellerAmount(order: Order): number
        #deductPlatformFee(gross: number): number
        #creditSeller(sellerId: string, amount: number): void
        #recordPayout(payout: Payout): void
    }

    class NotificationService {
        -observers: INotificationObserver[]
        +subscribe(observer: INotificationObserver): void
        +notify(event: AppEvent): void
        +sendAlert(userId: string, notification: Notification): void
    }

    class INotificationObserver {
        <<interface>>
        +onEvent(event: AppEvent): void
    }

    class AppraisalService {
        -appraisalRepo: IAppraisalRepository
        -submissionService: SubmissionService
        +getQueue(appraiserId: string): Submission[]
        +submitReport(dto: AppraisalReportDto): AppraisalReport
    }

    %% ===== VALIDATION CHAIN =====

    class SubmissionValidator {
        <<abstract>>
        #next: SubmissionValidator
        +setNext(v: SubmissionValidator): SubmissionValidator
        +validate(submission: Submission): ValidationResult
        #doValidate(submission: Submission): ValidationResult*
    }

    class CategoryValidator {
        #doValidate(submission: Submission): ValidationResult
    }

    class PhotoValidator {
        #doValidate(submission: Submission): ValidationResult
    }

    class PriceValidator {
        #doValidate(submission: Submission): ValidationResult
    }

    class DescriptionValidator {
        #doValidate(submission: Submission): ValidationResult
    }

    %% ===== REPOSITORY INTERFACES =====

    class ISubmissionRepository {
        <<interface>>
        +findById(id: string): Submission
        +findByStatus(status: SubmissionStatus): Submission[]
        +save(submission: Submission): Submission
        +update(submission: Submission): void
    }

    class IListingRepository {
        <<interface>>
        +findById(id: string): Listing
        +findActive(filters: SearchFilters): Listing[]
        +save(listing: Listing): Listing
        +update(listing: Listing): void
    }

    class IOrderRepository {
        <<interface>>
        +findById(id: string): Order
        +findByBuyer(buyerId: string): Order[]
        +save(order: Order): Order
        +update(order: Order): void
    }

    class IPayoutRepository {
        <<interface>>
        +findBySeller(sellerId: string): Payout[]
        +save(payout: Payout): Payout
    }

    class IAppraisalRepository {
        <<interface>>
        +findBySubmission(submissionId: string): AppraisalReport
        +save(report: AppraisalReport): AppraisalReport
    }

    %% ===== RELATIONSHIPS =====

    User <|-- Seller : extends
    User <|-- Buyer : extends
    User <|-- Appraiser : extends
    User --> UserRole

    Seller "1" --> "*" Submission : submits
    Appraiser "1" --> "*" AppraisalReport : writes
    Submission --> SubmissionStatus
    Submission --> AntiqueCategory
    Submission --> ItemCondition
    Submission "1" --> "1" AppraisalReport : has
    Submission "1" --> "1" Listing : becomes

    Listing --> ListingStatus
    ListingFactory <|.. FixedPriceListing : implements
    ListingFactory <|.. AuctionListing : implements

    Buyer "1" --> "*" Order : places
    Buyer "1" --> "*" Offer : makes
    Buyer "1" --> "*" Wishlist : maintains
    Buyer "1" --> "*" Review : writes

    Order --> OrderStatus
    Order "1" --> "1" Payment : paid by
    Order "1" --> "1" Payout : triggers
    Order "1" --> "0..1" ReturnRequest : may have

    Offer --> OfferStatus
    Listing "1" --> "*" Offer : receives
    Listing "1" --> "*" Review : has

    NotificationService --> INotificationObserver
    PaymentService --> IPaymentStrategy
    IPaymentStrategy <|.. CreditCardStrategy : implements
    IPaymentStrategy <|.. UPIStrategy : implements

    SubmissionService --> ISubmissionRepository
    SubmissionService --> SubmissionValidator
    ListingService --> IListingRepository
    ListingService --> ListingFactory
    OrderService --> IOrderRepository
    OrderService --> PaymentService
    OrderService --> PayoutService
    PayoutService --> IPayoutRepository
    AppraisalService --> IAppraisalRepository
    AppraisalService --> SubmissionService

    SubmissionValidator <|-- CategoryValidator : extends
    SubmissionValidator <|-- PhotoValidator : extends
    SubmissionValidator <|-- PriceValidator : extends
    SubmissionValidator <|-- DescriptionValidator : extends
```

---

## Design Patterns in the Class Diagram

| Pattern | Where Applied | Purpose |
|---------|---------------|---------|
| **Strategy** | `IPaymentStrategy` (CreditCard, UPI) | Swap payment methods at runtime |
| **Factory** | `ListingFactory` (FixedPrice, Auction) | Create different listing types |
| **Chain of Responsibility** | `SubmissionValidator` chain | Validate submissions through a pipeline |
| **Observer** | `NotificationService` + `INotificationObserver` | Decouple event producers from notification consumers |
| **Template Method** | `PayoutService.initiatePayout()` | Define payout steps with customizable sub-steps |
| **State** | `SubmissionStatus`, `OrderStatus`, `OfferStatus` | Manage lifecycle transitions |
| **Repository** | `ISubmissionRepository`, `IOrderRepository`, etc. | Abstract data access from business logic |

## OOP Principles

| Principle | Application |
|-----------|-------------|
| **Encapsulation** | Private fields with public methods in all domain models (e.g., `Wallet.holdEscrow()`) |
| **Abstraction** | Interfaces for repositories and strategies hide implementation details |
| **Inheritance** | `Seller`, `Buyer`, `Appraiser` extend `User`; validators extend `SubmissionValidator` |
| **Polymorphism** | `IPaymentStrategy` implementations swapped at runtime; `ListingFactory` creates different listing types |
