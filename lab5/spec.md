# Специфікація компонентної архітектури підсистеми оплати (`UC-10`)

## 1. Намір, межі системи та обрана нотація
**Мета:** спроєктувати компонентну архітектуру оплати, фіскалізації та закриття чека , об'єднавши моделі даних, вимог, взаємодії та процесу.

**Межа системи (`System Boundary`):** усередині контуру `Ресторанна система` розташовані модулі інтерфейсу, API, бізнес-логіки, доступу до даних. Поза межею залишаються актори (`Гість`, `Офіціант`) та зовнішні сервіси `Expirenza` , `ПРРО` .

**Обрана нотація:** **UML Component Diagram у синтаксисі `Mermaid`** у diagram із явним позначенням інтерфейсів `«provided»` та `«required»`.
## 2. Модулі системи та інтерфейси

| Шар / Контур         | Компонент                            | Відповідальність та зв'язок                                 | Provided / Required інтерфейси                                                                                 |
| :------------------- | :----------------------------------- | :---------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------- |
| **UI**               | `GuestPaymentUI`                     | Веб-форма QR-оплати гостя (`SC-10`, `SC-11`)                | **Required:** `IExpirenzaQr` (`payByQr`), прийом `showPaymentResult`                                           |
| **UI**               | `WaiterPosUI`                        | Екран каси офіціанта (`SC-12`–`SC-15`)                      | **Required:** `IPaymentCommand` (`confirmPayment`), прийом `notifyWaiter` / `printFiscalReceipt`               |
| **API / Backend**    | `PaymentApiController`               | Прийом команд від POS та webhook від шлюзу                  | **Provided:** `IPaymentCommand`, `IPaymentWebhook` (`sendPaymentWebhook`); **Required:** `IPaymentProcess`     |
| **Сервіси**          | `PaymentOrchestratorService`         | Координація оплати, перевірка `PAID`/`FAILED` і таймаутів   | **Provided:** `IPaymentProcess`; **Required:** `IFiscalization`, `ICheckManagement`, `INotification`           |
| **Сервіси**          | `FiscalizationService`               | Запит фіскалізації в ПРРО та обробка `fiscalError`/таймауту | **Provided:** `IFiscalization`; **Required:** `IPrroGateway` (`registerReceipt`)                               |
| **Сервіси**          | `CheckAndTableService`               | Читання/закриття чека та похідний стан «стіл вільний»       | **Provided:** `ICheckManagement`; **Required:** `ICheckRepo`, `ITableRepo`                                     |
| **Сервіси**          | `NotificationService`                | Асинхронні сповіщення та друк чека                          | **Provided:** `INotification`                                                                                  |
| **Data Access**      | `CheckRepository`, `TableRepository` | Доступ до сутностей `CHECK` і `TABLE` за `table_id`         | **Provided:** `ICheckRepo`, `ITableRepo`; **Required:** `ISqlConnection`                                       |
| **БД**               | `RestaurantDB (PostgreSQL)`          | Зберігання таблиць `CHECK` та `TABLE`                       | **Provided:** `ISqlConnection`                                                                                 |
| **Зовнішні сервіси** | `Expirenza`, `ПРРО`                  | Онлайн-еквайринг та державна фіскалізація                   | `Expirenza` **Provided:** `IExpirenzaQr`, **Required:** `IPaymentWebhook`; `ПРРО` **Provided:** `IPrroGateway` |

## 3. Критерії прийняття
* Чітко виділено межу системи (`System Boundary`) та всі внутрішні шари (`UI`, `API`, `Сервіси`, `Data Access`, `БД`).
* Для кожного модуля та зовнішньої інтеграції визначено `provided`/`required` інтерфейси й відсутні циклічні залежності між шарами.
* Усі назви контрактів і сутностей узгоджено з попередніми лабораторними.
