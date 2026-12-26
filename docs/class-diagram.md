# Диаграмма классов
```
mermaid
classDiagram
    class Product {
        <<entity>>
        +int id
        +str sku
        +str name
        +float price
        +int stock_qty
        +validateSku()
    }
    class Order {
        <<entity>>
        +int id
        +str status
        +datetime created_at
        +addItem(product, qty)
        +changeStatus(new_status)
    }
    class OrderItem {
        <<entity>>
        +int id
        +int qty
        +float price_at_order
    }
    class Customer {
        <<entity>>
        +int id
        +str name
        +str email
        +str type
    }
    class ProjectService {
        <<service>>
        +createOrder(customer_id, items)
        +cancelOrder(order_id)
        +updateStatus(order_id, status)
    }
    class StockService {
        <<service>>
        +reserveProduct(product_id, qty)
        +receiveSupply(supplier_id, product_id, qty)
        +shipOrder(order_id)
    }
    class NotificationService {
        <<service>>
        +notifyOrderStatus(order_id, status)
        +notifyDeadline()
    }
    class ProductRepository {
        <<repository>>
        +findBySku(sku)
        +save(product)
        +findByCategory(category_id)
    }
    class OrderRepository {
        <<repository>>
        +save(order)
        +findById(id)
        +findByCustomer(customer_id)
    }

    Customer "1" --> "*" Order : places
    Order "1" *-- "*" OrderItem : contains
    Product "1" --> "*" OrderItem : referenced
    ProjectService ..> OrderRepository : uses
    ProjectService ..> StockService : uses
    StockService ..> ProductRepository : uses
    ProjectService ..> NotificationService : uses
    NotificationService ..> OrderRepository : uses
```