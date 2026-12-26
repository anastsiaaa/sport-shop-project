# Диаграммы последовательности

## Сценарий 1: Создание и подтверждение заказа

```mermaid
sequenceDiagram
    actor P as Покупатель
    participant UI as UI
    participant PS as ProjectService
    participant SS as StockService
    participant PR as ProductRepository
    participant OR as OrderRepository
    participant NS as NotificationService
    participant DB as DB

    P->>UI: Отправляет форму заказа
    UI->>UI: Валидация ввода
    UI->>PS: createOrder(customer_id, items)
    PS->>PR: findBySku(sku)
    PR->>DB: SELECT product
    DB-->>PR: product
    PR-->>PS: product
    PS->>SS: reserveProduct(product_id, qty)
    SS->>DB: UPDATE stock_qty (транзакция)
    DB-->>SS: ok
    SS-->>PS: reserved
    PS->>OR: save(order)
    OR->>DB: INSERT orders + order_item
    DB-->>OR: order_id
    OR-->>PS: order_id
    PS->>NS: notifyOrderStatus(order_id, 'new')
    NS->>DB: INSERT notification
    NS-->>P: Уведомление о создании заказа
    P->>UI: Открывает заказ, подтверждает
    UI->>PS: updateStatus(order_id, 'processing')
    PS->>OR: save(order)
    PS->>NS: notifyOrderStatus(order_id, 'processing')
    NS-->>P: Уведомление о смене статуса
```

## Сценарий 2: Отгрузка товара

```mermaid
sequenceDiagram
    actor K as Кладовщик
    participant UI as UI
    participant SS as StockService
    participant PR as ProductRepository
    participant NS as NotificationService

    K->>UI: Фиксирует отгрузку
    UI->>SS: shipOrder(order_id)
    SS->>PR: findBySku(product_id)
    SS->>SS: списание остатка
    SS->>NS: notifyOrderStatus(order_id, 'shipped')
    NS-->>K: Уведомление об отгрузке
```