# Revenue Model (Commission)

## Overview
The Commission module is a core part of the revenue model for our rental system. It calculates and manages commission fees generated from rentals. The commission module provides key functionalities such as calculating commission, filtering by date, and updating commission records.

## Features
* **Commission Calculation:** Calculates a 10% commission on the total rental amount.
* **Date-based Filtering:** Filter commissions by date, allowing for flexible reporting on commission data.
* **CRUD Operations:** Full Create, Read, Update, Delete functionality for managing commission records.
* **Total Revenue Calculation:** Aggregates the total revenue from all commissions.

# Implementation

## Controller Layer
The RecommendationController manages API requests related to recommendations, including retrieval by user ID, item category, and item name.

```java
@GetMapping("/{userId}/combined")
public ResponseEntity<List<Item>> getCombinedRecommendations(@PathVariable Long userId) {
    List<Item> recommendedItems = recommendationService.getCombinedRecommendations(userId);
    return ResponseEntity.ok(recommendedItems);
} 
```


## Service Layer
The RecommendationService performs the core recommendation logic and interacts with the repository for data persistence.

```java
public List<Item> getRecommendationsForUser(Long userId) {
    return recommendationRepository.findItemsByUserId(userId);
} 
```

## Repository Layer
The RecommendationRepository provides methods for querying recommendations based on user and item properties.

```java
@Query("SELECT r.item FROM Recommendations r WHERE r.user.id = ?1")
List<Item> findItemsByUserId(Long userId);
 ```

# Key Code Snippets
## 1.Combined Recommendations Logic

Combines category and name-based recommendations to suggest the best-matched items:

```java
public List<Item> getCombinedRecommendations(Long userId) {
    List<Item> categoryRecommendations = getRecommendationsByCategory(userId);
    List<Item> nameRecommendations = getRecommendationsByName(userId);
    Set<Item> combined = new HashSet<>(categoryRecommendations);
    combined.addAll(nameRecommendations);
    return new ArrayList<>(combined);
} 
```

## 2.Delete Recommendations by User

Clears all recommendations for a specific user:

```java
public void deleteRecommendationsForUser(Long userId) {
    recommendationRepository.deleteByUser_UserId(userId);
}
 ```

# Usage Instructions
* **Fetch User Recommendations**: Send a GET request to `/api/recommendations/user/{userId}` to get recommendations for a user.

* **Delete All Recommendations**: Use the DELETE request on `/api/recommendations` to clear all recommendations from the system.


# Error Handling and Exceptions
* **RecommendationNotFoundException**: Raised when a recommendation record is not found for a specified user.

* **InvalidUserInputException**: Thrown if an invalid user ID or other parameters are provided.