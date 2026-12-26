# Модель предметной области (Domain Model)

| Сущность | Тип | Ключевые атрибуты | Связи и кратность |
|---|---|---|---|
| Product (Товар) | Агрегат | id, sku, name, category_id, price, stock_qty, brand | → Category (M:1), → OrderItem (1:N), → Supply (1:N) |
| Category (Категория) | Сущность | id, name, parent_id | → Product (1:N), self (1:N иерархия) |
| Customer (Покупатель) | Сущность | id, name, email, phone, type | → Order (1:N) |
| Order (Заказ) | Агрегат | id, customer_id, status, created_at, delivery_method, payment_method | → Customer (M:1), → OrderItem (1:N), → Notification (1:N) |
| OrderItem (Позиция заказа) | Сущность | id, order_id, product_id, qty, price_at_order | → Order (M:1), → Product (M:1) |
| Supply (Поступление) | Сущность | id, supplier_id, product_id, qty, date | → Supplier (M:1), → Product (M:1) |
| Supplier (Поставщик) | Сущность | id, name, contact | → Supply (1:N) |
| Notification (Уведомление) | Сущность | id, order_id, type, message, sent_at | → Order (M:1) |
| User (Пользователь) | Сущность | id, login, password_hash, role | → Report (1:N) |
| Report (Отчёт) | Value Object | id, period, total_sum, orders_count | → User (координатор) |