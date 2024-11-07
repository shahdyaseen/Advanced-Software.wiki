# Revenue Model (Commission)

## Overview
The Commission module is a core part of the revenue model for our rental system. It calculates and manages commission fees generated from rentals. The commission is automatically calculated as a percentage of the total rental amount once the user completes the payment. This process is handled in the `PaymentService` and then recorded in the commission table for further reporting and analysis.

## Features
* **Commission Calculation:** Calculates a 10% commission on the total rental amount.
* **Date-based Filtering:** Filter commissions by date, allowing for flexible reporting on commission data.
* **CRUD Operations:** Full Create, Read, Update, Delete functionality for managing commission records.
* **Total Revenue Calculation:** Aggregates the total revenue from all commissions.

# Implementation
## Controller Layer
The CommissionController is responsible for handling incoming HTTP requests related to commission management. It provides endpoints for fetching, updating, deleting, and filtering commissions.

```java
@GetMapping("/total")
public ResponseEntity<BigDecimal> getTotalCommission() {
    BigDecimal totalCommission = commissionService.getTotalCommission();
    return ResponseEntity.ok(totalCommission);
}
```

## Service Layer
The CommissionService class encapsulates business logic for commissions, handling calculations, and persistence.

```java
public BigDecimal getTotalCommission() {
    List<Commission> commissions = commissionRepository.findAll();
    return commissions.stream()
            .map(Commission::getAmount)
            .reduce(BigDecimal.ZERO, BigDecimal::add);
}
```
## Repository Layer
The CommissionRepository interfaces with the database, providing methods to retrieve commission data, including date-based queries.

```java
List<Commission> findByCreatedAtBetween(LocalDateTime start, LocalDateTime end);
```

# Key Code Snippets
## 1.Commission Calculation
Calculates a 10% commission based on the total rental amount when payment is processed:

```java
public Commission calculateAndSaveCommission(Rental rental) {
    BigDecimal commissionRate = new BigDecimal("0.10");
    BigDecimal commissionAmount = rental.getTotalPrice().multiply(commissionRate);

    Commission commission = new Commission();
    commission.setRental(rental);
    commission.setAmount(commissionAmount);

    return commissionRepository.save(commission);
}
```

## 2.Date Filtering for Reports
Flexible date filter for generating commission reports within specified date ranges.

```java
public List<Commission> getCommissionsByFlexibleDateRange(
    Integer year, Integer month, Integer day, String start, String end) {
    // Date range processing logic
    ...
}
```

# Usage Instructions
* **Retrieve Total Revenue**: Send a GET request to `/api/commissions/total` to get the aggregated revenue.

* **Update a Commission**: Use a PUT request on `/api/commissions/{id}` to update the commission record.

# Error Handling and Exceptions
* **CommissionNotFoundException**: Thrown when a commission record with the specified ID is not found.

* **DateRangeException**: Thrown when invalid date inputs are provided for filtering commissions.