##  Overview


##  Models


### deliveries:
* **Attributes**
* `id` unique identifier.
* `rental_id,delivery_address,delivery_date,delivery_status,delivery_fee,estimated_delivery_time`

###  delivery_reviews:
* **Attributes**
* `id` unique identifier.
* `delivery_id,rating,comment,createdAt`

##  Repositories
* `DeliveryRepository`
Provides CRUD operations for Delivery.


* `DeliveryReviewRepository`
Provides CRUD operations for Delivery Review.

##  Services
###  DeliveryService
**Methods:**
* `createDelivery`
* `updateDeliveryStatus`
* `getDeliveriesByRental`


##  Controllers
### DeliveryController
* Endpoints
 * **POST**`/rental/{rentalId}`: Retrieves all materials or materials by type.
 * **POST** `/rentals/{rentalId}/reject`: Creates a new material.


### DeliveryReviewController
* Endpoints
 * **POST**`/rental/{rentalId}`: Retrieves all materials or materials by type.
 * **POST** `/rentals/{rentalId}/reject`: Creates a new material.
