= Categories & Items Management =

Welcome to the wiki for managing Categories and Items in the Rental system. This guide details all endpoints, services, and the functionality provided by the CategoryController and ItemController. Here, you’ll find what each endpoint does, the data models used, and the inner workings of handling categories and items.

== Overview ==

The Categories and Items APIs manage entities in the Rental system, from CRUD operations to specialized searches and filtering. Each service and repository is designed to meet performance and scalability needs.

== Category Management ==

=== Get All Categories ===

**Endpoint:** `GET /api/categories`

Retrieves a list of all available categories. This endpoint returns a JSON array of Category objects.

```java
@GetMapping("/api/categories")
public ResponseEntity<List<Category>> getAllCategories() {
    List<Category> categories = categoryService.findAll();
    return ResponseEntity.ok(categories);
}
```

=== Search Categories by Name ===

**Endpoint:** `GET /api/categories/search?name={categoryName}`

Allows a search by category name. Ideal for finding categories with specific names (case-insensitive search).

=== Create a Category ===

**Endpoint:** `POST /api/categories`

Adds a new category to the system. Ensures uniqueness of category names; if a name already exists, it responds with 409 Conflict.

**Data Requirement:** `name` (String), `description` (optional).

```java
@PostMapping("/api/categories")
public ResponseEntity<Category> createCategory(@RequestBody Category category) {
    if (categoryService.existsByName(category.getName())) {
        return ResponseEntity.status(HttpStatus.CONFLICT).build();
    }
    Category savedCategory = categoryService.save(category);
    return ResponseEntity.status(HttpStatus.CREATED).body(savedCategory);
}
```

This snippet checks for category name uniqueness using `existsByName()`, handling conflicts gracefully.

=== Update a Category ===

**Endpoint:** `PUT /api/categories/{id}`

Updates an existing category by ID. Updates include name, description, and automatic updatedAt timestamp.

== Item Management ==

=== Get All Items ===

**Endpoint:** `GET /api/items`

Fetches all items in the system, presenting each item’s title, category, pricePerDay, and more.

```java
@GetMapping("/api/items")
public ResponseEntity<List<Item>> getAllItems() {
    List<Item> items = itemService.findAll();
    return ResponseEntity.ok(items);
}
```

=== Create an Item ===

**Endpoint:** `POST /api/items`

Creates an item within a specific category, uploading an associated image URL (auto-generated for now).

**Data Requirement:** `title` (String), `category` (ID reference), `quantity`, `pricePerDay`, `description`, and optional `imageUrl`.

```java
@PostMapping("/api/items")
public ResponseEntity<Item> createItem(@RequestBody ItemDto itemDto) {
    Category category = categoryService.findById(itemDto.getCategoryId())
                                       .orElseThrow(() -> new ResourceNotFoundException("Category not found"));
    Item newItem = new Item(itemDto, category);
    itemService.save(newItem);
    return ResponseEntity.status(HttpStatus.CREATED).body(newItem);
}
```

== Additional Search Functionalities ==

The following methods allow flexible item searching:

=== Category and Title Search ===

**Endpoint:** `GET /api/items/category/{categoryId}/search?title={title}`

```java
public List<Item> findItemsByCategoryAndTitle(Long categoryId, String title) {
    return itemRepository.findByCategoryIdAndTitleContainingIgnoreCase(categoryId, title);
}
```

=== Title and Price Range ===

**Endpoint:** `GET /api/items/search/title-price?title={title}&minPrice={min}&maxPrice={max}`

```java
public List<Item> findByTitleAndPriceRange(String title, double minPrice, double maxPrice) {
    return itemRepository.findByTitleContainingIgnoreCaseAndPricePerDayBetween(title, minPrice, maxPrice);
}
```

== Data Models ==

=== Category Model ===

Defines the structure for a category, with attributes and relationships.

```java
@Entity
public class Category {
    @Id @GeneratedValue
    private Long id;
    private String name;
    private String description;
    // Timestamps, relationships, etc.
}
```

=== Item Model ===

The main item class, linked to categories, tracking essential details and statuses.

```java
@Entity
public class Item {
    @Id @GeneratedValue
    private Long id;
    private String title;
    private double pricePerDay;
    private String imageUrl;
    // Relationships, status enums, ratings, etc.
}
```

== Code Highlights & Explanations ==

=== Transactional Deletion ===

Ensures consistency when deleting categories and related items:

```java
@Transactional
public void deleteCategoryWithItems(Long categoryId) {
    List<Item> items = itemRepository.findByCategoryId(categoryId);
    itemRepository.deleteAll(items);
    categoryRepository.deleteById(categoryId);
}
```

=== Recommendations Tracking ===

Here’s how user interactions are logged for recommendations:

```java
public void logUserInteraction(Long userId, Long itemId) {
    UserInteraction interaction = new UserInteraction(userId, itemId);
    interactionRepository.save(interaction);
}
```

== Additional Notes ==

* 🛠️ **Transactional Deletion:** We’ve added extra assurance to avoid accidental orphaning of data when deleting categories and their items.
* 💡 **Smart Recommendations:** When searching, user interactions are recorded to offer better, tailored recommendations in the future.
* 🔥 **Conflict Checks:** Prevents duplicate entries for category names, ensuring each name remains unique.