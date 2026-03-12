# ByteBites UML Class Diagram

```mermaid
classDiagram
    class Customer {
        -str name
        -list~Order~ purchase_history
        +verify_user() bool
    }

    class MenuItem {
        -str name
        -float price
        -str category
        -float popularity_rating
    }

    class Menu {
        -list~MenuItem~ items
        +filter_by_category(category: str) list~MenuItem~
    }

    class Order {
        -list~MenuItem~ items
        +compute_total() float
    }

    Menu "1" o-- "0..*" MenuItem : contains
    Order "1" o-- "1..*" MenuItem : groups
    Customer "1" --> "0..*" Order : places
```

## Improvements Over Prior Draft

1. **Visibility modifiers** — attributes are now private (`-`), only public-facing methods use `+`
2. **Typed generics** — `list` → `list~MenuItem~` / `list~Order~` for clarity
3. **Aggregation over composition** — `o--` instead of `*--` for Order→MenuItem, since MenuItems exist independently on the Menu and are just referenced by an Order
4. **`purchase_history` typed as `list~Order~`** — the spec implies it tracks past orders, not arbitrary data
5. **Better relationship label** — "groups" aligns with the spec's wording ("group them into a single transaction")
