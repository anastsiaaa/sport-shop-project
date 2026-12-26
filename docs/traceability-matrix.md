# Матрица трассируемости требований

| ID требования | Бизнес-цель | Пользовательская история | Use Case | Класс / метод | Таблица БД | Тест-кейс |
|---|---|---|---|---|---|---|
| FR-01 | Прозрачный каталог | Как покупатель, хочу искать товар с фильтрами | UC-01 | ProductRepository.findByCategory | product, category | TC-01 |
| FR-02 | Быстрое оформление заказа | Как покупатель, хочу оформить заказ онлайн | UC-02 | ProjectService.createOrder | orders, order_item | TC-02 |
| FR-03 | Исключить перепродажу | Как менеджер, хочу, чтобы товар резервировался | UC-03 | StockService.reserveProduct | product.stock_qty | TC-03 |
| FR-04 | Офлайн-продажи | Как менеджер, хочу создавать заказ вручную | UC-04 | ProjectService.createOrder | orders | TC-04 |
| FR-05 | Целостность каталога | Как администратор, хочу уникальные артикулы | UC-05 | Product.validateSku | product.sku UNIQUE | TC-05 |
| FR-06 | Учёт поступлений | Как кладовщик, хочу фиксировать поступление | UC-06 | StockService.receiveSupply | supply | TC-06 |
| FR-07 | Учёт отгрузок | Как кладовщик, хочу фиксировать отгрузку | UC-07 | StockService.shipOrder | supply, order_item | TC-07 |
| FR-08 | Управление каталогом | Как администратор, хочу редактировать карточки | UC-08 | ProductRepository.save | product | TC-08 |
| FR-09 | Справочники | Как администратор, хочу управлять категориями и поставщиками | UC-09 | CategoryRepository, SupplierRepository | category, supplier | TC-09 |
| FR-10 | Уведомления | Как покупатель, хочу получать уведомления о статусе | UC-10 | NotificationService.notifyOrderStatus | notification | TC-10 |
| FR-11 | Аналитика | Как координатор, хочу отчёт по продажам | UC-11 | ReportService.generateReport | report | TC-11 |
| FR-12 | Безопасность | Как координатор, хочу разграничение прав | UC-12 | AuthService.checkRole | app_user.role | TC-12 |