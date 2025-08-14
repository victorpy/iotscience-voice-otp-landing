
# Voice OTP API — Route Documentation

_Last updated: 2025-08-14T13:41:56Z_

This document describes the public HTTP routes available in the Voice OTP backend.

## Getting Started

To use the Voice OTP Backend API, follow these steps:

1. **Register an Account**  
   Call the [`/register`](#post-register) endpoint with your email and password.  
   You will receive an `account_uuid` and an activation code sent to your email.

2. **Activate the Account**  
   Use the [`/activate-account`](#post-activate-account) endpoint with your email and the 8-digit activation code you received.  
   Your account will now be marked as active.

3. **Top Up Account Credit**  
   Create an invoice using the [`/create-invoice`](#post-create-invoice) endpoint.  
   Complete the payment using the returned invoice URL.  
   When the payment is confirmed (via callback), credits will be added to your account.

4. **Start Sending OTPs**  
   Retrieve your API key and secret with [`/get-api-key`](#post-get-api-key).  
   Use them in the request headers to call [`/send-otp`](#post-send-otp) and start delivering voice OTPs to your users.


## Authentication

All protected routes require API key headers:
```
x-api-key: <your_api_key>
x-api-secret: <your_api_secret>
```
---
## Account Management

### POST `/register`
Create a new account. An 8‑digit activation code is emailed to the user. Account stays inactive until activation.

**Request**
```json
{
  "email": "alice@example.com",
  "password": "YourStrongPassword123!"
}
```

**Response — 200**
```json
{
  "message": "Account created. Activation code sent to email.",
  "account_uuid": "a3b9e0c6-3c7a-4cbe-9b2b-9f4a5d3f0a12",
  "is_active": false
}
```

**cURL**
```bash
curl -X POST https://your-host/register   -H "Content-Type: application/json"   -d '{"email":"alice@example.com","password":"YourStrongPassword123!"}'
```
---

### POST `/activate-account`
Activate an account using the emailed 8‑digit code.

**Request**
```json
{
  "email": "alice@example.com",
  "account_uuid": "a3b9e0c6-3c7a-4cbe-9b2b-9f4a5d3f0a12",
  "code": "12345678"
}
```

**Response — 200**
```json
{
  "message": "Account activated successfully",
  "account_uuid": "a3b9e0c6-3c7a-4cbe-9f4a5d3f0a12",
  "is_active": true
}
```

**cURL**
```bash
curl -X POST https://your-host/activate-account   -H "Content-Type: application/json"   -d '{"email":"alice@example.com", "account)uuid":"a3b9e0c6-3c7a-4cbe-9b2b-9f4a5d3f0a12","code":"12345678"}'
```

---

---

## Generate Auth Code

### POST `/generate-auth-code`
Generates an **8-digit activation code** for an account and sends it to the registered email address.  
This is typically used when a user needs to re-request their account activation code.

**Request**
```json
{
  "email": "alice@example.com",
  "password": "YourStrongPassword123!"
}
```

**Response (200):**
```json
{
  "message": "Code sent to account email. Code expires at 2025-08-14 17:14:06 UTC"
}
```

**cURL**
```bash
curl -X POST https://your-host/generate-auth-code   -H "Content-Type: application/json"   -d '{"email":"alice@example.com","password":"YourStrongPassword123!"}'
```

---

## POST `/send-otp`

Send a Voice OTP call to a phone number.

**Auth:** required (API key headers)

**Request body:**
```json
{
  "phone_number": "+595991234567",
  "otp_code": "123456",
  "language": "en" // one of: "en", "es", "pt" (default "en")
}
```

**Response (200):**
```json
{
  "status": "sent",
  "otp": "123456",
  "trx_id": "a1b2c3d4-..." 
}
```

**Response (400):**
```json
{ "detail": "Error message" }
```

**Notes:**
- Credits are deducted atomically; on failure, the cost is refunded.
- Language affects the voice prompt (en/es/pt).

---

## POST `/create-invoice`

Create an invoice to add credits (USDT/USDC). Returns a hosted payment URL.

**Auth:** required (API key headers)

**Request body:**
```json
{
  "amount": 10.0,
  "currency": "USDT" // or "USDC"
}
```

**Response (200):**
```json
{
  "order_id": "acc-<uuid>-<short-id>",
  "invoice_url": "https://plisio.net/invoice/....",
  "status": "pending"
}
```

**Errors:**
- `400` – unsupported currency or provider error
- `500` – invoice creation failure

**Notes:**
- The server associates the invoice with your account and stores it in `payments` with `order_id` and `tx_id` (when available).
- The server sets the callback URL to receive payment status updates.

---

### POST `/get-api-keys`
Retrieve API key(s) for an account. Can fetch all keys.

> This route authenticates using **email + password + account_uuid** in the body (not headers).

**Request (all keys)**
```json
{
  "email": "alice@example.com",
  "password": "YourStrongPassword123!",
  "account_uuid": "a3b9e0c6-3c7a-4cbe-9f4a5d3f0a12"
}
```

**Response — 200 (list)**
```json
{
  "account_uuid": "a3b9e0c6-3c7a-4cbe-9f4a5d3f0a12",
  "keys": [
    {
      "id": 42,
      "api_key": "abc1234567",
      "api_secret": "zxy345656768...",
      "description": "server-prod",
      "created_at": "2025-08-14T12:18:22Z"
    }
  ]
}
```
---

### POST `/generate-api-key`
Generate a new API key for the account.

> This route authenticates using **email + password + account_uuid** in the body (not headers).

**Request (all keys)**
```json
{
  "email": "alice@example.com",
  "password": "YourStrongPassword123!",
  "account_uuid": "a3b9e0c6-3c7a-4cbe-9f4a5d3f0a12",
  "otp_code": "123456" //Generated with /generate-auth-code
}
```

**Response — 200 (list)**
```json
{"message": "API key generated successfully", "api_key": "key", "api_secret": "secret"}
```
---

## POST `/otp-report`

Returns summary metrics for a date range (per authenticated account).

**Auth:** required

**Request body:**
```json
{
  "start_date": "2025-08-01T00:00:00Z",
  "end_date": "2025-08-14T23:59:59Z"
}
```

**Response (200):**
```json
{
  "total_sent": 123,
  "total_success": 118,
  "success_rate": 95.93,
  "start_date": "2025-08-01T00:00:00Z",
  "end_date": "2025-08-14T23:59:59Z"
}
```

**Notes:**
- Dates must be within the last 30 days (UTC).

---

## POST `/otp-logs`

Paginated list of OTP attempts for a date range (per authenticated account).

**Auth:** required

**Request body:**
```json
{
  "start_date": "2025-08-10T00:00:00Z",
  "end_date": "2025-08-14T23:59:59Z",
  "page": 1,
  "page_size": 50
}
```

**Response (200):**
```json
{
  "logs": [
    {
      "id": 123,
      "account_uuid": "....",
      "phone_number": "+595****4567",
      "otp_code": "123456",
      "language": "es",
      "success": true,
      "status": "sent",
      "created_at": "2025-08-14T15:23:00Z"
    }
  ],
  "start_date": "2025-08-10T00:00:00Z",
  "end_date": "2025-08-14T23:59:59Z",
  "page": 1,
  "page_size": 50
}
```

**Notes:**
- Results are sorted by `created_at` descending.
- Page size defaults are enforced server-side if not provided.

---

## Error Codes

- `400 Bad Request` — Validation or business rule violation.
- `401 Unauthorized` — Invalid API credentials or signature.
- `403 Forbidden` — Account not activated or insufficient credits.
- `404 Not Found` — Resource not found (e.g., payment/order).
- `429 Too Many Requests` — Rate-limited (if enabled).
- `500 Internal Server Error` — Unexpected server error.

---

## Headers Summary

```
Content-Type: application/json
x-api-key: <api_key>
x-api-secret: <api_secret>
```

---
