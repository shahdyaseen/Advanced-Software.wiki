``# Item Review 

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
* `PUT /reviews/add`: Adds a new review for a rental item > 
  **Request Body** `ReviewResponseDto` containing `rentalId` `rating` `comment` > 
  **Response**  The created `Review` object with status `201 Created`, or an error message with status `400 Bad Request`> 
