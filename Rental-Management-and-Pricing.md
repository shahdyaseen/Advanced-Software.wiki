# Rental Management and Pricing

## Overview
The Rental Management and Pricing system is designed to facilitate seamless operations for renting items, processing payments, managing commissions, and generating financial reports. It involves interactions between users, items, rental processes, and financial transactions to ensure a comprehensive and user-friendly experience. The system is implemented using the Spring Framework and includes various entities, services, and controllers that collaborate to achieve these functionalities.


# Implementation
## Models Layer:
> **_ ### Entities:_**
#### User
Represents users in the system

* `userid` unique identifier. 
* `name`, `email`, `balance`, `role`
* `password` 
Includes validation annotations to enforce security and data integrity (e.g., password strength, email format).
#### Item
Represents items available for rent
* `id` unique identifier.
* `title`, `description`, `quantity`, `pricePerDay`, `availabilityStatus`, and `category`.
#### Rental
Represents a rental transaction 
* `id` unique identifier.
* `item` forigen key
* `renter forigen key
* `startDate`, `endDate`, `totalPrice`
* `status` Enumeration (e.g., PENDING, CONFIRMED).
#### Commission
Used to track the commission earned from rental transactions. 
* `id` unique identifier.
* `rentel` forigen key
* `amount`, `timestamps`.
#### Payment:
Captures payment details  
* `id` unique identifier.
* `rentel` forigen key
* `amount`, `paymentMethod`, `status`, `transactionId`, `deliveryFee`.
#### ShoppingCart
Represents a user's cart and includes fields
* `id` unique identifier.
* `user` forigen key
* `item` forigen key
* `quantity`, `startDate`, `endDate`, `priceAtAddition`.


> **_ ### Enumes:_**
#### RentalStatus
Defines possible states of a rental 
 `PENDING`, `CONFIRMED`, `COMPLETED`, `REJECTED`
#### PaymentMethod
Enumerates available payment methods 
* `CREDIT_CARD`, `PAYPAL`, `STRIPE`, `BANK_TRANSFER`.
#### PaymentStatus
Indicates the status of a payment 
* `PENDING`, `COMPLETED`, `PARTIALLY_PAID`
#### AvailabilityStatus
Used to indicate if an item is
* `AVAILABLE`, `UNAVAILABLE`, or `RESERVED`.
#### Role
Represents user roles within the system
* `ADMIN`, `USER`.



## Controller Layer

#### RentalController
Handles endpoints for confirming or rejecting rental requests.
`/rentals/{rentalId}/confirm` for confirming rentals and `/rentals/{rentalId}/reject` for rejecting them with optional notes.

#### CommissionController
Manages requests related to commissions, including retrieving all commissions and calculating the total commission amount.

#### PaymentController:
Processes payments and manages payment statuses, supporting multiple payment methods through dedicated services.
`/payments/process`, `/payments/status/{transactionId}`, `/payments/partial`


![image](https://github.com/user-attachments/assets/ebcaadf9-817b-416a-9adf-6c5af4251f67)

#### ShoppingCartController
Facilitates adding items to a user's cart, updating cart items, and removing them.
`/ShoppingCart/item`, `/ShoppingCart/{userId}/{categoryId}`,....
### FinancialReportController:
Provides endpoints for generating financial reports within a specified date range.
`/reports/financial`

![image](https://github.com/user-attachments/assets/dad8bbe2-45c7-4fbd-a158-ed8664666a2a)



## Service Layer
The service layer handles the business logic of the system, ensuring the smooth operation of various components:

#### RentalService
* Responsible for managing rental operations, including confirming and rejecting rentals.
* Integrates with the NotificationService to send user notifications about rental status changes.
#### PaymentService
* Processes payments through different methods, verifies user balance, and updates financial records.
* Integrates with PaymentProcessors (e.g., CreditCardPaymentProcessor, PayPalPaymentProcessor) for method-specific processing.
#### CommissionService
* Calculates and saves commissions earned from rental transactions.
#### NotificationService:
* Sends notifications via email and saves them in the database for tracking user communication.
#### InvoiceService:
* Generates and saves invoices as PDF files for payment records.

## Repository Layer
Repositories provide the data access layer and interact with the database:

#### UserRepository:
Manages User entities and provides methods for finding users by ID and role.
#### ItemRepository:
Handles Item entities, including queries to find available items.
#### RentalRepository:
Provides methods for querying Rental entities based on status and user interactions.
#### PaymentRepository:
Manages Payment entities and supports finding payments by transactionId.
#### CommissionRepository:
Provides access to Commission entities for CRUD operations.

# Key Code Snippets
*** Adding an Item to Cart in ShoppingCartService:**


![image](https://github.com/user-attachments/assets/182351ad-2107-439e-8557-50f937de1ed8)
*** Confirming a Rental in RentalService:**


![image](https://github.com/user-attachments/assets/6749a3f9-80bb-441f-b1e3-333d88e111b8)
*** Processing Payment in PaymentService:**


![image](https://github.com/user-attachments/assets/d7c6199d-e24d-4895-af44-f7bd932b2cac)



## Data Transfer Objects (DTOs)

`CartItemRequest`, `CartItemResponse`, `FinancialReport`, `PaymentRequest`



## Security:
Uses Spring Security annotations like `@PreAuthorize` to restrict access to certain endpoints based on user roles.


## Error Handling:
Custom exceptions such as `ItemNotFoundException`, `UserNotFoundException`, and `DateRangeException` ensure robust error reporting.
Logging:
The system uses `SLF4J` for logging important operations, which helps with monitoring and debugging.

