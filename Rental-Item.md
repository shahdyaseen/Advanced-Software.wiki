##  Overview


##  Models


### items:
* **Attributes**
* `id` unique identifier.
* `user_id,category_id,title,quantity,description,pricePerDay,imageUrl,availability_status,created_at,updated_at`

###  rentals:
* **Attributes**
* `id` unique identifier.
* `item_id,renter_id,start_date,end_date,total_price,status,created_at,updated_at,Note`

##  Repositories
* `RentalRepository`
Provides CRUD operations for Rental.


* `ItemRepository`
Provides CRUD operations for Item.

##  Services
###  RentalService
**Methods:**
* `confirmRental`
* `rejectRental`


###  ItemServiceImpl
**Methods:**
* `getAllItems`
* `getItemById`
* `saveItem`
* `deleteItem`
* `updateItem`
* `searchItemsByTitle`
* `hasItemsForCategory`
* `deleteItemsByCategory`

##  Controllers
### RentalController
* Endpoints
 * **POST**`/rentals/{rentalId}/confirm`: Retrieves all materials or materials by type.
 * **POST** `/rentals/{rentalId}/reject`: Creates a new material.
