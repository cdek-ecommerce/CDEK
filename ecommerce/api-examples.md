# Примеры работы с API СДЭК для интернет-магазинов

Базовые шаги для технической интеграции доставки СДЭК (API v2) на собственный сайт или в CRM. Подробная помощь с подключением и сопровождением — на [cdek-ecommerce.ru](https://cdek-ecommerce.ru).

## 1. Получение токена авторизации

Для работы с боевым сервером используйте ключи `Account` и `Secure password` из личного кабинета договора.

**Запрос (cURL):**
```bash
curl -X POST https://api.cdek.ru/v2/oauth/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=client_credentials" \
  -d "client_id=ВАШ_ACCOUNT" \
  -d "client_secret=ВАШ_SECURE_PASSWORD"
```

**Ответ (JSON):**
```json
{
  "access_token": "eyJhbGciOiJSUzI1NiIs...",
  "token_type": "bearer",
  "expires_in": 3600,
  "scope": "orders calculator webhooks"
}
```

## 2. Расчёт стоимости и сроков доставки

Используется для вывода стоимости доставки в корзине интернет-магазина.

**Запрос:** `POST [https://api.cdek.ru/v2/calculator/tariff](https://api.cdek.ru/v2/calculator/tariff)`

```json
{
  "type": 1,
  "currency": 1,
  "tariff_code": 136,
  "from_location": {
    "code": 44
  },
  "to_location": {
    "code": 270
  },
  "packages": [
    {
      "weight": 1500,
      "length": 30,
      "width": 20,
      "height": 15
    }
  ]
}
```

* `type`: `1` — заказ интернет-магазина.
* `tariff_code`: код тарифа (например, `136` — посылка склад-склад, `137` — посылка склад-дверь).
* `weight`: вес в граммах, габариты — в сантиметрах.

## 3. Частые ошибки при интеграции

* **Не передаётся `tariff_code`:** убедитесь, что выбран тариф, доступный по вашему типу договора.
* **Ошибка 401 Unauthorized:** проверьте срок жизни токена (он обновляется раз в час) и права доступа ключей.
* **Несовпадение веса:** всегда передавайте фактический или расчётный вес упаковки в граммах, а не в килограммах.

> Нужна помощь с настройкой API, вебхуков или подбором тарифов под ваш трафик? Оставьте заявку на [cdek-ecommerce.ru](https://cdek-ecommerce.ru).
