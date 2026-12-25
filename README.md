# Marketplace

Учебный проект по дисциплине «Учебно-исследовательская работа студента» на тему «Проектирование микросервисной архитектуры маркетплейса». За четыре этапа спроектирована архитектура, реализованы вход и каталог, описаны REST-интерфейсы и добавлен GraphQL, настроена асинхронная обработка заказов. Проект включает Auth, два экземпляра Catalog, Order, Payment, Notification и GraphQL Gateway. Nginx принимает HTTP-запросы и балансирует каталог, Consul показывает состояние зарегистрированных сервисов, RabbitMQ связывает участников Saga.

## Запуск

Выполните из этой папки при свободных портах `80`, `8500`, `5672` и `15672`:

```powershell
docker compose -p uirs-marketplace config --quiet
docker compose -p uirs-marketplace up -d --build
docker compose -p uirs-marketplace ps
```

Если на этих портах уже работает основной Marketplace, задайте для стенда УИРС другие порты хоста через отдельный Compose override. Другое имя проекта само по себе порты не меняет. Стенд УИРС использует учебные настройки и предназначен для локального запуска.

| Интерфейс | Адрес |
|---|---|
| REST API через Nginx | http://localhost |
| Swagger Auth | http://localhost/api/auth/api-docs/index.html |
| Swagger Catalog | http://localhost/api/catalog/api-docs/index.html |
| GraphQL Playground | http://localhost/graphql |
| Consul | http://localhost:8500/ui/ |
| RabbitMQ Management | http://localhost:15672/ |

## Демонстрация

1. Зарегистрируйте тестового пользователя через `POST /api/auth/register`. В JSON передайте `username` и `password`. Через `POST /api/auth/login` получите JWT. В `GET /api/auth/me` передайте `Authorization: Bearer <JWT>`.
2. Создайте тестовый товар через `POST /api/catalog/products` с полями `name` и `price`. Повторите `GET /api/catalog/products` и сравните `instance_id`. Данные в двух репликах хранятся отдельно, поэтому список может отличаться.
3. Создайте заказ. В примере `<product-id>` замените на полученный ID товара. В ответе `201` тело содержит объект `order` с ID и статусом `PENDING`.

   ```powershell
   $body = @{
     user_id = 'demo-user'
     items = @(@{ product_id = '<product-id>'; quantity = 1; price = 100 })
   } | ConvertTo-Json -Depth 4
   $result = Invoke-RestMethod -Method Post -Uri 'http://localhost/api/orders' -ContentType 'application/json' -Body $body
   Invoke-RestMethod -Uri "http://localhost/api/orders/$($result.order.id)"
   ```

4. Повторите чтение заказа через несколько секунд. При положительной сумме Payment имитирует успех с вероятностью 70%. Для гарантированного отказа Payment используйте `price = 0` в **заказе**. Тогда Order должен записать `CANCELLED` и передать уведомление об отмене. Посмотрите журнал обработки:

   ```powershell
   docker compose -p uirs-marketplace logs order payment notification
   ```

5. В GraphQL Playground выполните `{ ordersByUserId(userId: "demo-user") { id items { quantity product { id name price } } } }`. Для товара нужна запись на реплике, которую выберет Nginx. Кэш GraphQL хранится в памяти процесса.

## Особенности реализации

- При успешной оплате Order устанавливает `CONFIRMED`, если получит `payment_completed`. Order и Notification конкурируют за сообщения этой очереди. Если сообщение получил Notification, заказ может остаться `PENDING`. Для демонстрации `CONFIRMED` может понадобиться несколько заказов.
- JWT проверяется на маршруте профиля Auth. Для каталога и заказов Nginx не проверяет JWT. Заказы, пользователи и товары хранятся в памяти.
- Swagger UI описывает часть REST API. Для запросов Auth через Nginx используйте префикс `/api/auth/`.
