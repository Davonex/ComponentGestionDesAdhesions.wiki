```mermaid
erDiagram
    users {
        int id PK
        string name
        string username
        string email
    }

    ORDER {
        int id PK
        date createdAt
        int userId FK
    }

    ORDER_ITEM {
        int id PK
        int orderId FK
        int productId FK
        int quantity
    }

    PRODUCT {
        int id PK
        string name
        float price
    }

    USER ||--o{ ORDER : "possède"
    ORDER ||--o{ ORDER_ITEM : "contient"
    PRODUCT ||--o{ ORDER_ITEM : "listé dans"

```