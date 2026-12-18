# API-тесты для Restful Booker

Учебный проект: коллекция Postman с автотестами для API бронирований
https://restful-booker.herokuapp.com (документация: https://restful-booker.herokuapp.com/apidoc)

В коллекции 20 запросов и 34 автотеста. Прогон 16.12.2026 в Collection Runner: 34 из 34 прошли.

## Что проверяется

- доступность API: `GET /ping`
- авторизация: получение токена, вход с неверным паролем
- CRUD бронирований: GET, POST, PUT, PATCH, DELETE
- фильтры: по имени, по дате заезда, пустой результат
- доступ: PUT, PATCH и DELETE без токена, PUT с неверным токеном - 403, данные не меняются
- неверные данные: создание без `firstname`, строка вместо числа в `totalprice`
- удаление: после DELETE бронирование возвращает 404

## Как запустить

1. Импортировать в Postman оба файла: `restful-booker.postman_collection.json` и `restful-booker.postman_environment.json`
2. Выбрать окружение **Restful Booker**
3. Запустить коллекцию целиком (**Run collection**)

Запросы идут по порядку: токен и id бронирования сохраняются в переменные `token` и `bookingId` и используются дальше.

## Находки

| Запрос | Ожидалось | API возвращает |
|---|---|---|
| `POST /auth` с неверным паролем | 401 | 200 и `Bad credentials` |
| `POST /booking` без `firstname` | 400 | 500 |
| `POST /booking` со строкой в `totalprice` | 400 | 200, `totalprice` сохраняется как `null` |
| `DELETE /booking/{id}` | 200 или 204 | 201 |

Тесты фиксируют фактическое поведение API, поэтому на этих запросах они проходят.
