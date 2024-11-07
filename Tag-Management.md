# Tag Management

## Overview  
The Tag Management system is designed to allow users to categorize and filter items based on relevant tags. It provides an efficient way to organize items in the system and helps in searching and managing inventory. Tags can be associated with items, enabling users to apply multiple labels such as "electronics", "furniture", or "outdoor" to the same item, and allowing for flexible searching and filtering.

The system utilizes the Spring Framework and consists of entities, services, and controllers that work together to manage tags and their relationships with items.

---

## Implementation

### Models Layer:
#### Entities

##### Tag
Represents a tag that can be associated with items.

- **`id`**: Unique identifier for each tag.
- **`name`**: A non-nullable, unique field representing the tag's name (e.g., "electronics", "outdoor").
- **`items`**: A set of items associated with this tag, implemented using a `@ManyToMany` relationship.
  
##### Item
Represents items available in the system that can be tagged.

- **`id`**: Unique identifier for each item.
- **`title`**: Name or title of the item.
- **`description`**: A short description of the item.
- **`tags`**: A set of tags associated with the item, managed using the `@ManyToMany` relationship.

#### Relationships
- **Many-to-Many between Tag and Item**:
  - A tag can be applied to multiple items, and an item can have multiple tags. This is managed by the `item_tags` join table.
  - `item_tags` contains:
    - `item_id`: Foreign key to `Item`.
    - `tag_id`: Foreign key to `Tag`.

### Enums
#### TagType
Defines possible types of tags that could be used for categorizing items, such as:
- **`CATEGORY`**: Tags that define the category of an item (e.g., "electronics").
- **`FEATURE`**: Tags that describe specific features of an item (e.g., "wireless", "portable").

---

## Controller Layer

#### TagController
Handles endpoints related to tag management.

- **`/tags`**: Retrieves all available tags.
- **`/tags/{tagId}`**: Retrieves a specific tag by its ID.
- **`/tags/add`**: Adds a new tag to the system.
- **`/tags/{tagId}/items`**: Retrieves all items associated with a specific tag.

#### ItemController
Handles endpoints for managing items, including associating tags with items.

- **`/items/{itemId}/tags`**: Adds or removes tags from an item.

---

## Service Layer
The service layer processes the business logic for managing tags and their relationships with items.

#### TagService
- Manages tag creation, retrieval, and deletion.
- Provides methods to associate and disassociate tags with items.
  
#### ItemService
- Provides functionality for retrieving items and adding/removing tags to/from items.
- Ensures that an item can be queried by its associated tags.

---

## Repository Layer
Repositories handle data access and interactions with the database.

#### TagRepository
- Manages Tag entities.
- Provides methods to find tags by name or ID.

#### ItemRepository
- Manages Item entities.
- Supports querying items by their associated tags.

---

# Key Code Snippets

**Adding a Tag to an Item in ItemService:**
```java
public Item addTagsToItem(Long itemId, Set<String> tagNames) {
    Item item = itemRepository.findById(itemId).orElseThrow(ItemNotFoundException::new);
    Set<Tag> tags = tagRepository.findByNameIn(tagNames);
    item.setTags(tags);
    return itemRepository.save(item);
}

# Error Handling
* Custom exceptions such as `TagNotFoundException` and `ItemNotFoundException` ensure appropriate error handling when interacting with tags and items.

