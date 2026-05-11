# Тестування OAuth 2.0 за допомогою Keycloak та OpenAPI Client

У цьому документі описано результати тестування 4 потоків авторизації OAuth 2.0, реалізованих за допомогою сервера авторизації Keycloak, з використанням Postman як OpenAPI Client.

## Конфігурація середовища
- **Realm**: `Kostiuk`
- **Client ID**: `nest-app`
- **Test User**: `user1` (Password: `pass1`)
- **Token Endpoint**: `http://localhost:8080/realms/Kostiuk/protocol/openid-connect/token`
- **Authorization Endpoint**: `http://localhost:8080/realms/Kostiuk/protocol/openid-connect/auth`

## 1. Authorization Code Flow

**Крок 1 - Перенаправлення користувача на сторінку логіну:**
GET localhost:8080/realms/Kostiuk/protocol/openid-connect/auth?response_type=code&client_id=nest-app&redirect_uri=https://oauth.pstmn.io/v1/callback&scope=openid HTTP/1.1

*Відповідь: Keycloak повертає HTML-сторінку форми авторизації.*

**Крок 2 - Авторизація та Редирект:**
Вводимо `user1` та `pass1`. Keycloak перевіряє дані та перенаправляє браузер за адресою `redirect_uri`, додаючи параметр `code`:
HTTP/1.1 302 Found
Location: https://oauth.pstmn.io/v1/callback?session_state=...&iss=...&code=eyJhbGciOiJIUzI1Ni...

**Крок 3 - Обмін коду на токен:**
Клієнт бере отриманий code і робить прихований запит до сервера авторизації:
POST localhost:8080/realms/Kostiuk/protocol/openid-connect/token HTTP/1.1
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code
&code=eyJhbGciOiJIUzI1Ni...
&client_id=nest-app
&client_secret=**********
&redirect_uri=https://oauth.pstmn.io/v1/callback

**Кінцева Відповідь сервера (видано токен):**
{
    "access_token": "eyJhbGciOiJSUzI1Ni...",
    "expires_in": 300,
    "refresh_expires_in": 1800,
    "refresh_token": "eyJhbGciOiJIUzI1Ni...",
    "token_type": "Bearer",
    "scope": "openid profile email",
    "session_state": "b9a55b3c-..."
}

## 2. Implicit Flow

**Запит (Відкриття сторінки авторизації):**
GET localhost:8080/realms/Kostiuk/protocol/openid-connect/auth?response_type=token&client_id=nest-app&redirect_uri=https://oauth.pstmn.io/v1/callback&scope=openid HTTP/1.1


**Типова Відповідь (Редирект із токеном у URL):**
HTTP/1.1 302 Found
Location: https://oauth.pstmn.io/v1/callback#access_token=eyJhbGciOiJSU...&token_type=Bearer&expires_in=300&session_state=b9a55b3c-...


## 3. Password Credentials Flow

**Запит (Postman напряму надсилає логін та пароль):**
POST localhost:8080/realms/Kostiuk/protocol/openid-connect/token HTTP/1.1
Content-Type: application/x-www-form-urlencoded

grant_type=password
&client_id=nest-app
&client_secret=**********
&username=user1
&password=pass1


**Типова Відповідь:**
{
    "access_token": "eyJhbGciOiJSUzI1Ni...",
    "expires_in": 300,
    "refresh_expires_in": 1800,
    "refresh_token": "eyJhbGciOiJIUzI1Ni...",
    "token_type": "Bearer",
    "not-before-policy": 0,
    "session_state": "_7w4d6FrSOGBJMMAkbw1hiHh",
    "scope": "profile email"
}

## 4. Client Credentials Flow

**Запит (Postman надсилає лише ID та Secret клієнта):**
POST localhost:8080/realms/Kostiuk/protocol/openid-connect/token HTTP/1.1
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials
&client_id=nest-app
&client_secret=**********


**Типова Відповідь:**
{
    "access_token": "eyJhbGciOiJSUzI1Ni...",
    "expires_in": 300,
    "refresh_expires_in": 0,
    "token_type": "Bearer",
    "not-before-policy": 0,
    "scope": "profile email"
}