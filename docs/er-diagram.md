# ER-диаграмма базы данных

```

mermaid
erDiagram
    CATEGORY ||--o{ PRODUCT : contains
    CATEGORY ||--o{ CATEGORY : parent
    CUSTOMER ||--o{ ORDER : places
    ORDER ||--|{ ORDER_ITEM : includes
    PRODUCT ||--o{ ORDER_ITEM : ordered
    SUPPLIER ||--o{ SUPPLY : supplies
    PRODUCT ||--o{ SUPPLY : received
    ORDER ||--o{ NOTIFICATION : generates
    USER ||--o{ REPORT : generates

    PRODUCT {
        bigint id PK
        varchar sku UK
        varchar name
        bigint category_id FK
        numeric price
        int stock_qty
        varchar brand
    }
    CATEGORY {
        bigint id PK
        varchar name
        bigint parent_id FK
    }
    CUSTOMER {
        bigint id PK
        varchar name
        varchar email UK
        varchar phone
        varchar type
    }
    ORDER {
        bigint id PK
        bigint customer_id FK
        varchar status
        timestamp created_at
        varchar delivery_method
        varchar payment_method
    }
    ORDER_ITEM {
        bigint id PK
        bigint order_id FK
        bigint product_id FK
        int qty
        numeric price_at_order
    }
    SUPPLIER {
        bigint id PK
        varchar name
        varchar contact
    }
    SUPPLY {
        bigint id PK
        bigint supplier_id FK
        bigint product_id FK
        int qty
        date supply_date
    }
    NOTIFICATION {
        bigint id PK
        bigint order_id FK
        varchar type
        text message
        timestamp sent_at
    }
    USER {
        bigint id PK
        varchar login UK
        varchar password_hash
        varchar role
    }
    REPORT {
        bigint id PK
        bigint user_id FK
        varchar period
        numeric total_sum
        int orders_count
        timestamp generated_at
    }
    
```