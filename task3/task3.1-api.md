# Задача 3.1 — Описание REST API: Регистрация пользователя (Book Store)

## Анализ интерфейса (что видно на экранах)

На скриншотах показана форма **"Register to Book Store"** со следующими элементами:
- **First Name** — имя пользователя
- **Last Name** — фамилия пользователя
- **Username** — имя пользователя в системе
- **Password** — пароль (с кнопкой показать/скрыть)
- **reCAPTCHA** — Google reCAPTCHA v2 «I'm not a robot»
- Кнопки: **Register** и **Back to Login**

**Экраны с ошибками/успехом:**
1. Ошибка пароля: *"Passwords must have at least one non alphanumeric character, one digit ('0'-'9'), one uppercase ('A'-'Z'), one lowercase ('a'-'z'), one special character and Password must be eight characters or longer"*
2. Ошибка существующего пользователя: *"User exists"*
3. Ошибка reCAPTCHA: *"Please verify reCaptcha to register"*
4. Успех: модальное окно *"User Register Successfully"*

---

## HTTP-метод и URL

```
POST /api/v1/auth/register
```

**Content-Type запроса:** `application/json`
**Content-Type ответа:** `application/json`

---

## Входные параметры (Request Body)

| Наименование | Тип | Обязательность | Ограничения |
|---|---|---|---|
| `firstName` | string | Обязательное | Длина: 1–50 символов. Допустимые символы: буквы латинского и кириллического алфавита, дефис. Пробелы в начале/конце обрезаются (trim). |
| `lastName` | string | Обязательное | Длина: 1–50 символов. Допустимые символы: буквы латинского и кириллического алфавита, дефис. Trim. |
| `username` | string | Обязательное | Длина: 3–30 символов. Допустимые символы: латинские буквы (a-z, A-Z) и цифры (0-9). Без пробелов и спецсимволов. Должен быть уникальным в системе. Регистронезависимость при проверке уникальности. |
| `password` | string | Обязательное | Минимум 8 символов. Должен содержать: ≥1 цифры (0-9), ≥1 буквы в верхнем регистре (A-Z), ≥1 буквы в нижнем регистре (a-z), ≥1 небуквенно-цифрового (специального) символа. Передаётся в открытом виде по HTTPS — хэшируется на бэкенде. |
| `recaptchaToken` | string | Обязательное | Токен от Google reCAPTCHA v2, полученный после прохождения проверки «I'm not a robot». Токен одноразовый, истекает через ~2 минуты. |

---

## Выходные параметры при успешном ответе

**HTTP Status: `201 Created`**

| Наименование | Тип | Обязательность | Описание |
|---|---|---|---|
| `userId` | string (UUID v4) | Обязательное | Уникальный идентификатор созданного пользователя в системе. Генерируется бэкендом. |
| `username` | string | Обязательное | Username, под которым пользователь будет входить в систему. |
| `firstName` | string | Обязательное | Имя пользователя. |
| `lastName` | string | Обязательное | Фамилия пользователя. |
| `createdAt` | string (ISO 8601) | Обязательное | Дата и время создания пользователя в формате UTC. Пример: `2025-05-01T10:30:00Z`. |

> **Почему не возвращаем токен авторизации сразу?**
> В данном приложении после регистрации показывается экран «User Register Successfully» и далее пользователь
> переходит на экран логина. Следовательно, сессионный/JWT-токен при регистрации не выдаётся —
> пользователь должен отдельно войти через форму Login.

---

## Выходные параметры при ответе с ошибкой

**Общая структура объекта ошибки:**

| Наименование | Тип | Обязательность | Описание |
|---|---|---|---|
| `error` | string | Обязательное | Машиночитаемый код ошибки для обработки на фронтенде. |
| `message` | string | Обязательное | Человекочитаемое сообщение. Именно этот текст отображается пользователю на экране. |
| `details` | array of string | Необязательное | Список конкретных нарушений. Используется только при `VALIDATION_ERROR` для пароля — перечисляет каждое нарушенное правило. |

---

## Коды ответов и описание ошибок

| HTTP-код | Тип | `error` | Когда возникает | `message` |
|---|---|---|---|---|
| `201 Created` | — | — | Пользователь успешно создан | — |
| `400 Bad Request` | **Клиентская** | `VALIDATION_ERROR` | Не заполнены обязательные поля; пароль не удовлетворяет требованиям; некорректный формат данных | Описание конкретного нарушения |
| `409 Conflict` | **Клиентская** | `USER_ALREADY_EXISTS` | Пользователь с таким `username` уже существует в БД | `"User exists"` |
| `422 Unprocessable Entity` | **Клиентская** | `RECAPTCHA_FAILED` | reCAPTCHA токен не прошёл верификацию Google или отсутствует | `"Please verify reCaptcha to register"` |
| `500 Internal Server Error` | **Серверная** | `INTERNAL_SERVER_ERROR` | Непредвиденная ошибка на стороне сервера (БД недоступна и т.п.) | `"An unexpected error occurred. Please try again later."` |

> **Важно:** 400, 409, 422 — **клиентские** ошибки: проблема в запросе от клиента.
> 500 — **серверная** ошибка: проблема на стороне сервера, клиент здесь ни при чём.

---

## Пример запроса

```http
POST /api/v1/auth/register HTTP/1.1
Host: api.bookstore.com
Content-Type: application/json

{
  "firstName": "Ivan",
  "lastName": "Ivanov",
  "username": "ivan",
  "password": "Passw0rd!",
  "recaptchaToken": "03AGdBq25SxWT8fZDSHpHzNL..."
}
```

---

## Примеры ответов

### ✅ Успешный сценарий — 201 Created

```http
HTTP/1.1 201 Created
Content-Type: application/json

{
  "userId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "username": "ivan",
  "firstName": "Ivan",
  "lastName": "Ivanov",
  "createdAt": "2025-05-01T10:30:00Z"
}
```

---

### ❌ Ошибка валидации пароля — 400 Bad Request

*(Пароль не соответствует требованиям — отображается текст с экрана ошибки)*

```http
HTTP/1.1 400 Bad Request
Content-Type: application/json

{
  "error": "VALIDATION_ERROR",
  "message": "Password does not meet the requirements.",
  "details": [
    "Passwords must have at least one non alphanumeric character.",
    "Passwords must have at least one digit ('0'-'9').",
    "Passwords must have at least one uppercase ('A'-'Z').",
    "Passwords must have at least one lowercase ('a'-'z').",
    "Password must be eight characters or longer."
  ]
}
```

---

### ❌ Отсутствует обязательное поле — 400 Bad Request

```http
HTTP/1.1 400 Bad Request
Content-Type: application/json

{
  "error": "VALIDATION_ERROR",
  "message": "Validation failed.",
  "details": [
    "Field 'firstName' is required.",
    "Field 'username' is required."
  ]
}
```

---

### ❌ Пользователь уже существует — 409 Conflict

```http
HTTP/1.1 409 Conflict
Content-Type: application/json

{
  "error": "USER_ALREADY_EXISTS",
  "message": "User exists"
}
```

---

### ❌ reCAPTCHA не пройдена — 422 Unprocessable Entity

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json

{
  "error": "RECAPTCHA_FAILED",
  "message": "Please verify reCaptcha to register"
}
```

---

### ❌ Внутренняя ошибка сервера — 500 Internal Server Error

```http
HTTP/1.1 500 Internal Server Error
Content-Type: application/json

{
  "error": "INTERNAL_SERVER_ERROR",
  "message": "An unexpected error occurred. Please try again later."
}
```

---

## Почему именно такие коды ответов — объяснение для собеседования

### Почему 201, а не 200?
- `200 OK` означает «запрос выполнен успешно» для уже существующих ресурсов.
- `201 Created` означает «в результате запроса был создан новый ресурс». Регистрация создаёт нового пользователя → 201.

### Почему 409, а не 400, для «User exists»?
- `400` — данные некорректны (нарушена валидация формата).
- `409 Conflict` — данные корректны по формату, но конфликтуют с уже существующим состоянием системы (username занят). Username технически валиден — он просто уже используется.

### Почему 422, а не 400, для reCAPTCHA?
- `400` — сервер не понял запрос (синтаксическая/форматная ошибка).
- `422 Unprocessable Entity` — сервер понял запрос, поля заполнены, но семантически обработать не может (токен не прошёл внешнюю верификацию). Это более точный код для ситуации, когда поле есть, но проверка не пройдена.

### Почему не возвращать детали ошибки при 500?
- При 500 детали ошибки (stack trace, имена таблиц БД и т.п.) **нельзя** возвращать клиенту — это раскрывает внутреннюю архитектуру и создаёт уязвимости. Ошибка логируется на сервере, пользователю отдаётся нейтральное сообщение.
