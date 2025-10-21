# Voice OTP Backend — API Documentation
**Product:** Voice OTP Backend by iotscience  
**Updated:** 2025-08-14 17:14:06Z

Base URL examples in this doc use `https://voiceotp-api.iotscience.in`

---

## Authentication

Most protected routes require API credentials via headers:

```
x-api-key: <YOUR_API_KEY>
x-api-secret: <YOUR_API_SECRET>
Content-Type: application/json
```

Some routes (e.g., `/get-api-key`) use email/password + account UUID in the request body.

---

## 1) Account Management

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
curl -X POST https://your-host/activate-account   -H "Content-Type: application/json"   -d '{"email":"alice@example.com","code":"12345678"}'
```

---

### POST `/get-api-key`
Retrieve API key(s) for an account. Can fetch all keys or a specific key by `id`.

> This route authenticates using **email + password + account_uuid** in the body (not headers).

**Request (all keys)**
```json
{
  "email": "alice@example.com",
  "password": "YourStrongPassword123!",
  "account_uuid": "a3b9e0c6-3c7a-4cbe-9f4a5d3f0a12"
}
```

**Request (specific key by id)**
```json
{
  "email": "alice@example.com",
  "password": "YourStrongPassword123!",
  "account_uuid": "a3b9e0c6-3c7a-4cbe-9f4a5d3f0a12",
  "id": 42
}
```

**Response — 200 (list)**
```json
{
  "account_uuid": "a3b9e0c6-3c7a-4cbe-9f4a5d3f0a12",
  "keys": [
    {
      "id": 42,
      "api_key": "pk_live_7f4c...",
      "api_secret": "sk_live_5e93...",
      "description": "server-prod",
      "created_at": "2025-08-14T12:18:22Z",
      "updated_at": "2025-08-14T12:18:22Z"
    }
  ]
}
```

**Response — 200 (single)**
```json
{
  "account_uuid": "a3b9e0c6-3c7a-4cbe-9f4a5d3f0a12",
  "key": {
    "id": 42,
    "api_key": "pk_live_7f4c...",
    "api_secret": "sk_live_5e93...",
    "description": "server-prod",
    "created_at": "2025-08-14T12:18:22Z",
    "updated_at": "2025-08-14T12:18:22Z"
  }
}
```

**cURL (all keys)**
```bash
curl -X POST https://your-host/get-api-key   -H "Content-Type: application/json"   -d '{"email":"alice@example.com","password":"YourStrongPassword123!","account_uuid":"a3b9e0c6-3c7a-4cbe-9f4a5d3f0a12"}'
```

**cURL (specific key)**
```bash
curl -X POST https://your-host/get-api-key   -H "Content-Type: application/json"   -d '{"email":"alice@example.com","password":"YourStrongPassword123!","account_uuid":"a3b9e0c6-3c7a-4cbe-9f4a5d3f0a12","id":42}'
```

---

## 2) OTP

### POST `/send-otp`
Send a voice OTP. Supports `en`, `es`, `pt`. Premium‑rate numbers are blocked for US/BR/MX.

**Headers (required)**
```
x-api-key: <YOUR_API_KEY>
x-api-secret: <YOUR_API_SECRET>
Content-Type: application/json
```

**Request**
```json
{
  "phone_number": "+15551234567",
  "otp_code": "482913",
  "language": "en"
}
```

**Response — 200**
```json
{
  "status": "sent",
  "otp": "482913",
  "trx_id": "a1b2c3d4-..."
}
```

**cURL**
```bash
curl -X POST https://your-host/send-otp   -H "Content-Type: application/json"   -H "x-api-key: YOUR_KEY"   -H "x-api-secret: YOUR_SECRET"   -d '{"phone_number":"+15551234567","otp_code":"482913","language":"en"}'
```

---

## 3) Payments (Plisio)

### POST `/create-invoice`
Create a Plisio invoice for USDT/USDC payments and return the invoice URL.

**Headers**
```
x-api-key: <YOUR_API_KEY>
x-api-secret: <YOUR_API_SECRET>
```

**Request**
```json
{
  "amount": 10.0,
  "currency": "USDT"
}
```

**Response — 200**
```json
{
  "order_id": "acc-<uuid>-<short-id>",
  "invoice_url": "https://plisio.net/invoice/....",
  "status": "pending"
}
```

**cURL**
```bash
curl -X POST https://your-host/create-invoice   -H "Content-Type: application/json"   -H "x-api-key: YOUR_KEY"   -H "x-api-secret: YOUR_SECRET"   -d '{"amount":10.0,"currency":"USDC"}'
```

---

### POST `/payment-callback`
Webhook target for Plisio to notify payment status. **Server‑to‑server only.**

**Verification**
- Validates `verify_hash` HMAC with your Plisio secret key.
- Idempotent: updates status only if changed.

**Payload example**
```json
{
  "order_number": "acc-<uuid>-<short-id>",
  "txid": "PLISIO_TX_ID",
  "status": "completed",
  "amount": 10.0,
  "currency": "USDT",
  "verify_hash": "hmac_signature_here"
}
```

**Response — 200**
```json
{ "detail": "Callback processed" }
```

**Behavior**
- On `completed`: marks payment as success and credits the account balance.
- On other statuses: updates payment record, no credit applied.

---

## 4) Reporting

### POST `/otp-report`
Summary metrics and success rate for an account within a date range (max 30 days history).

**Headers**
```
x-api-key: <YOUR_API_KEY>
x-api-secret: <YOUR_API_SECRET>
```

**Request**
```json
{
  "start_date": "2025-08-01T00:00:00Z",
  "end_date": "2025-08-14T23:59:59Z"
}
```

**Response — 200**
```json
{
  "total_sent": 123,
  "total_success": 118,
  "success_rate": 95.93,
  "start_date": "2025-08-01T00:00:00Z",
  "end_date": "2025-08-14T23:59:59Z"
}
```

**cURL**
```bash
curl -X POST https://your-host/otp-report   -H "Content-Type: application/json"   -H "x-api-key: YOUR_KEY"   -H "x-api-secret: YOUR_SECRET"   -d '{"start_date":"2025-08-10T00:00:00Z","end_date":"2025-08-14T23:59:59Z"}'
```

---

## Error Codes (general)
- **400** — Validation or business rule violation
- **401** — Invalid credentials
- **403** — Account disabled or forbidden
- **404** — Resource not found
- **429** — Rate limited
- **500** — Internal server error

---

## Notes
- Premium‑rate blocking uses libphonenumber detection for US/BR/MX.
- Credits are deducted atomically when sending OTP; failures refund the cost.
- Plisio callbacks are verified via HMAC to prevent spoofing.
