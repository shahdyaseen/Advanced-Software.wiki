# Rental Management and Pricing

## Overview
The Rental Management and Pricing system is designed to facilitate seamless operations for renting items, processing payments, managing commissions, and generating financial reports. It involves interactions between users, items, rental processes, and financial transactions to ensure a comprehensive and user-friendly experience. The system is implemented using the Spring Framework and includes various entities, services, and controllers that collaborate to achieve these functionalities.


# Implementation
## Models Layer:
=== Entities: ===

* '''User:''' Represents users in the system with fields like: [[File:userId]], [[File:name]], [[File:email]], [[File:balance]], [[File:role]], and [[File:password]].
* '''Item:''' Represents items available for rent with fields like: [[File:id]], [[File:title]], [[File:description]], [[File:quantity]], [[File:pricePerDay]], [[File:availabilityStatus]], and [[File:category]].
* '''Rental:''' Represents a rental transaction with fields like: [[File:id]], [[File:item]], [[File:renter]], [[File:startDate]], [[File:endDate]], [[File:totalPrice]], and [[File:status]].
* '''Commission:''' Tracks commissions generated from rental transactions.
* '''Payment:''' Contains payment details such as: [[File:id]], [[File:rental]], [[File:amount]], [[File:paymentMethod]], [[File:status]], [[File:transactionId]], and [[File:deliveryFee]].
* '''Shopping Cart:''' Represents the user's cart with fields like: [[File:id]], [[File:user]], [[File:item]], [[File:quantity]], [[File:startDate]], [[File:endDate]], and [[File:priceAtAddition]].




###Enums:
Enums define specific, controlled values used across the system:

RentalStatus:
Defines possible states of a rental (e.g., PENDING, CONFIRMED, COMPLETED, REJECTED).
PaymentMethod:
Enumerates available payment methods such as CREDIT_CARD, PAYPAL, STRIPE, BANK_TRANSFER.
PaymentStatus:
Indicates the status of a payment (e.g., PENDING, COMPLETED, PARTIALLY_PAID).
AvailabilityStatus:
Used to indicate if an item is AVAILABLE, UNAVAILABLE, or RESERVED.
Role:
Represents user roles within the system (e.g., ADMIN, USER).

## Controller Layer
RentalController:
Handles endpoints for confirming or rejecting rental requests.
Provides endpoints such as /rentals/{rentalId}/confirm for confirming rentals and /rentals/{rentalId}/reject for rejecting them with optional notes.
CommissionController:
Manages requests related to commissions, including retrieving all commissions and calculating the total commission amount.
PaymentController:
Processes payments and manages payment statuses, supporting multiple payment methods through dedicated services.
ShoppingCartController:
Facilitates adding items to a user's cart, updating cart items, and removing them.
FinancialReportController:
Provides endpoints for generating financial reports within a specified date range.


## Service Layer
The service layer handles the business logic of the system, ensuring the smooth operation of various components:

RentalService:
Responsible for managing rental operations, including confirming and rejecting rentals.
Integrates with the NotificationService to send user notifications about rental status changes.
PaymentService:
Processes payments through different methods, verifies user balance, and updates financial records.
Integrates with PaymentProcessors (e.g., CreditCardPaymentProcessor, PayPalPaymentProcessor) for method-specific processing.
CommissionService:
Calculates and saves commissions earned from rental transactions.
NotificationService:
Sends notifications via email and saves them in the database for tracking user communication.
InvoiceService:
Generates and saves invoices as PDF files for payment records.

## Repository Layer
Repositories provide the data access layer and interact with the database:

UserRepository:
Manages User entities and provides methods for finding users by ID and role.
ItemRepository:
Handles Item entities, including queries to find available items.
RentalRepository:
Provides methods for querying Rental entities based on status and user interactions.
PaymentRepository:
Manages Payment entities and supports finding payments by transactionId.
CommissionRepository:
Provides access to Commission entities for CRUD operations.

# Key Code Snippets
Adding an Item to Cart in ShoppingCartService:
![image](https://github.com/user-attachments/assets/182351ad-2107-439e-8557-50f937de1ed8)
Confirming a Rental in RentalService:
![image](https://github.com/user-attachments/assets/6749a3f9-80bb-441f-b1e3-333d88e111b8)
Processing Payment in PaymentService:
![image](https://github.com/user-attachments/assets/d7c6199d-e24d-4895-af44-f7bd932b2cac)


# Usage Instructions



# Error Handling and Exceptions
