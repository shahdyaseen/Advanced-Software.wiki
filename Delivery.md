#  Delivery Management

The Delivery Management component handles the management of deliveries associated with rental items, as well as delivery reviews. This functionality includes updating delivery statuses, calculating delivery fees, estimating delivery times, and managing delivery ratings.

## Overview

This component is responsible for:

* **Delivery Status Management**: Tracking the status of deliveries from PENDING to DELIVERED.

* **Delivery Review Management**: Allowing users to add, edit, and delete reviews of delivery experiences.

* **Fee and Timing Calculations**: Setting delivery fees and estimating delivery times based on rental and user details.


## Classes and Methods

### DeliveryStatus Enum

The DeliveryStatus enum defines the various stages of delivery for a rental item.

* **Values**:
  * `PENDING`: Delivery is pending and not yet started.

  * `SHIPPED`: Delivery has been shipped.

  * `IN_TRANSIT`: Delivery is on the way.

  * `DELIVERED`: Delivery has been completed and received by the user.

  * `CANCELED`: Delivery has been canceled.

### Delivery 

The Delivery entity represents delivery details associated with a rental item, including address, fee, status, and estimated delivery time.

* **Attributes**
  * `deliveryId`: Unique identifier for the delivery.

  * `rental`: Associated rental item for the delivery.

  * `deliveryAddress`: Address where the item is to be delivered.

  * `deliveryDate`: Date the item is expected to be delivered.

  * `deliveryStatus`: Current status of the delivery (from DeliveryStatus enum).

  * `deliveryFee`: Fee for the delivery service.

  * `estimatedDeliveryTime` : Estimated time of arrival.

  * `remainingDeliveryTime`: Transient attribute to calculate the remaining time until delivery.


 ### Methods

`getRemainingDeliveryTime`: Calculates and returns the remaining time until the estimated delivery.


### DeliveryReview

The `DeliveryReview` entity allows users to provide feedback and ratings for the delivery experience.

 * **Attributes**:
   * `id`: Unique identifier for the delivery review.

   * `delivery`: The associated delivery for this review.

   * `rating`: User-provided rating for the delivery (1 to 5).

   * `comment`: User-provided comment about the delivery experience.

   * `createdAt`: Timestamp when the review was created.

### DeliveryInfoResponse

The `DeliveryInfoResponse` is a DTO (Data Transfer Object) that packages delivery information along with the remaining delivery time, which is useful for tracking delivery status in client applications.

* **Attributes**:

   * **delivery**: The delivery instance associated with the response.

   * **remainingDeliveryTime**: Remaining time until delivery, calculated based on the estimated delivery time.

### DeliveryController

The `DeliveryController` class defines the REST API endpoints related to delivery management, allowing external systems or client applications to interact with delivery data. It handles HTTP requests for viewing and updating delivery statuses, calculating company profits, and managing delivery reviews.

**Endpoints:**

`GET /deliveries/rental/{rentalId}`

 * **Description**: Retrieves delivery information for a specific rental item by rentalId.

 * **Path Variable**: rentalId - ID of the rental associated with the delivery.

 * **Returns**: A DeliveryInfoResponse object containing the delivery details and remaining delivery time.

 * **Response Codes**:
     `200 OK`: Returns the delivery information and remaining time until arrival.
     `404 Not` Found: Delivery not found for the specified rental ID.

`GET /deliveries/company-profits`

* **Description**: Calculates and retrieves the total profits from all deliveries.

* **Pre-Authorization**: Requires ADMIN role.

* **Returns**: BigDecimal total profit amount, calculated by summing up the delivery fees from all completed deliveries.

`PATCH /deliveries/{deliveryId}/status`

* **Description**: Updates the status of a delivery by deliveryId.

* **Path Variable**: deliveryId - ID of the delivery to update.

* **Request Parameter**: newStatus - The new status to apply, chosen from DeliveryStatus values.

* **Pre-Authorization**: Requires ADMIN role.

* **Returns**: A message indicating successful update.

* **Response Codes**:
  `200 OK`: Delivery status updated successfully.
  `404 Not Found`: Delivery not found with the given deliveryId

***

This documentation covers the core components of the Delivery Management system, including details on entities, attributes, methods, and controllers that handle delivery-related operations.