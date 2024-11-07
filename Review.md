# Item Review 

The Review Management component allows users to add, edit, and delete reviews for rental items within the system. This component also includes functionality for aggregating review ratings, enabling users to view average ratings and review details associated with each rental item.

## Overview 

The ReviewController provides a REST API for handling reviews, including the following endpoints:
* Add a new review
* Edit an existing review
* Delete a review
* Retrieve reviews by item

The ReviewService contains the core business logic for handling reviews, including creating, updating, deleting, and retrieving reviews. Additionally, it calculates the average rating of an item based on the reviews it has received.

The ReviewRepository is a JPA repository that allows querying the database for review records related to rental items, including custom queries to calculate average ratings.


# Classes and Methods
## ReviewController
The ReviewController class defines the REST API endpoints and handles HTTP requests related to reviews.

**Endpoint:** 
* `PUT /reviews/add`: Adds a new review for a rental item 

   **Request Body**: `ReviewResponseDto` containing `rentalId` `rating` `comment` 

   **Response**: The created `Review` object with status `201 Created`, or an error message with status `400 Bad Request`

* `POST /reviews/edit/{id}`: Edits an existing review identified by its `id`

    **Path Variable**: id - The ID of the review to edit.
   
    **Request Body**: `ReviewResponseDto` containing `rating` and `comment`.

    **Response**: The updated `Review` object with status `200 OK`, or an error message with status `400 Bad Request`.

* `DELETE /reviews/delete/{id}`: Deletes a review identified by its `id`.

    **Path Variable**: id - The ID of the review to delete.

    **Response**: Success message with status `200 OK`, or an error message with status `400 Bad Request`.

* `GET /reviews/item/{itemId}`: Retrieves all reviews for a specific item.

   **Path Variable**: `itemId` - The ID of the rental item.

  **Response**: An `ItemReviewsResponseDto` containing the item title and a list of `ReviewResponseDtos`. Returns `404 Not Found` if the item does not 
   exist.

## ReviewService

The `ReviewService` class contains the main business logic for managing reviews.


* `addReview` Creates a new review for a rental item.

  **Parameters**: rentalId - the ID of the rental, rating - the rating score, comment - the review text.

  **Returns**: The newly created Review object.

  **Throws**: Exception if the rental item is not found.
![image](https://github.com/user-attachments/assets/bc1ffbf0-1666-4b07-9074-32fe09873775)


* `editReview`: Edits an existing review.

  **Parameters**: `reviewId` - the ID of the review, rating - the new rating score, comment - the updated review text.

  **Returns**: The updated Review object.

  **Throws**: Exception if the review is not found.
![image](https://github.com/user-attachments/assets/56db1080-4f59-4d1c-9e9e-50634e9bf457)


* `deleteReview`: Deletes a review from the database.

   **Parameters**: reviewId - the ID of the review to delete.

   **Throws**: Exception if the review is not found.
![image](https://github.com/user-attachments/assets/e68d4fc9-f8ef-4279-bea7-8cc49c844c1e)

* `getReviewsByItemId`: Retrieves all reviews for a specified rental item.

   **Parameters**: itemId - the ID of the item.

   **Returns**: A list of Review objects associated with the item.
![image](https://github.com/user-attachments/assets/0ee53707-a297-4495-b97e-3f007e0fcf9b)


* `updateItemRatingSummary`: Calculates and updates the average rating for a given item based on all its reviews.

   **Parameters**: item - The item whose ratings are updated.

   **Logic**: Fetches the count and average rating of reviews for the item and updates these values in the item entity.
![image](https://github.com/user-attachments/assets/94f08774-2a6b-4de5-8f52-ad514d5545d1)

## Review

The `Review` entity represents a review left by a user for a rental item.

### Fields

  `id`: Unique identifier for each review.

  `rental`: Reference to the Rental entity that this review is associated with.

  `rating`: An integer value (1 to 5) representing the user's rating of the item.

  `comment`: A text field containing the review content.

  `createdAt`: Timestamp for when the review was created.

  `updatedAt`: Timestamp for the last update of the review


## ReviewRepository
The `ReviewRepository` provides methods to query the database for reviews and perform rating-related calculations.

**Custom Queries**

`countByRentalItemId(Long itemId)`: Counts the total number of reviews associated with a given item ID.

`calculateAverageRating(Long itemId)`: Calculates the average rating for a specified item.

`findByRentalItemId(Long itemId)`: Retrieves all reviews associated with a specific item.


# Data Transfer Objects (DTOs)

`ReviewResponseDto`: Data transfer object for representing review information in the API responses.

 **Fields**: `rentalId`, `renterName`, `rating, comment`, `createdAt`.

  `ItemReviewsResponseDto`: Data transfer object representing reviews for a specific item.

 **Fields**: `itemTitle`, reviews (list of `ReviewResponseDto`).


***


This documentation provides a comprehensive overview of the Review Management functionality within the rental project, detailing endpoints, service methods, and the underlying entity relationships