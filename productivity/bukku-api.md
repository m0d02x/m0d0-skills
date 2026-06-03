---
name: bukku-api
description: Interact with Bukku accounting software via REST API — create contacts, quotations, invoices, purchase bills, products, and accounts. Uses Bearer Token auth with Company-Subdomain header.
version: 1.3.0
tags: [api, accounting, bukku, malaysia, invoicing]
---

# Bukku API Workflows

Bukku is a Malaysian cloud accounting software for SMEs. API docs: https://developers.bukku.my

## Authentication

```python
token = "YOUR_ACCESS_TOKEN"
subdomain = "your_company_subdomain"  # e.g. "monocal" for monocal.bukku.my
```

**PITFALL: Env var truncation in Hermes sandbox.** `os.environ["BUKKU_API_TOKEN"]` silently truncates long tokens (317 chars → 13 chars), causing 401 Unauthorized. Use `printenv` via terminal and read from file instead:

```python
from hermes_tools import terminal
terminal("printenv BUKKU_API_TOKEN > /tmp/bukku_token.txt")
with open("/tmp/bukku_token.txt") as f:
    token = f.read().strip()
```

```python
headers = {
    "Authorization": f"Bearer {token}",
    "Company-Subdomain": subdomain,
    "Accept": "application/json",
    "Content-Type": "application/json"
}
```

## 1. Create Contact

Required fields: `entity_type`, `legal_name`, `tax_id_no`, `types`

### Malaysian Company
```python
import urllib.request, json

contact_data = {
    "entity_type": "MALAYSIAN_COMPANY",
    "legal_name": "Acme Solutions Sdn Bhd",
    "tax_id_no": "123456789012",  # 11-14 chars
    "types": ["customer"]
}

url = "https://api.bukku.my/contacts"
req = urllib.request.Request(url,
    data=json.dumps(contact_data).encode(),
    headers=headers, method="POST")

with urllib.request.urlopen(req) as resp:
    contact = json.loads(resp.read())['contact']
    print(f"Contact ID: {contact['id']}")  # e.g. 185
```

### Malaysian Individual
```python
contact_data = {
    "entity_type": "MALAYSIAN_INDIVIDUAL",
    "legal_name": "Ahmad bin Ali",
    "registration_number": "701203145521",  # 12 digits, NO dashes. Field is "registration_number" not "reg_no"
    "phone": "012-3456789",
    "bank_name": "Maybank",
    "bank_account_name": "Ahmad bin Ali",
    "bank_account_number": "123456789012",
    "types": ["supplier"],  # use "supplier" for vendors/talents
    "tag_ids": [3]          # Monocal tag
}
# PITFALL: Do NOT use "display_name" — it's deprecated, use "legal_name" for the display name
# PITFALL: Do NOT use "contact_type: vendor" or "name" — use "legal_name" + "types"
```

### Statutory bodies (LHDN, EPF, SOCSO) — NOT creatable as contacts

LHDN, EPF, SOCSO, EIS, MTD and other Malaysian statutory/government bodies **cannot be created as Bukku contacts**. All government-related `entity_type` values return 422: `GOVERNMENT_BODY`, `MALAYSIAN_GOVERNMENT_BODY`, `MALAYSIAN_GOVERNMENT`, `GOVERNMENT` — all fail with "The selected entity type is invalid."

**Workaround (Monocal convention):** Book statutory payments as self-bills under the **Monocal Sdn Bhd** contact (id 15). One consolidated bill per remittance, with one `form_items` line per month/period. Reference field carries all official transaction numbers. Always confirm the expense account with the user — Monocal books PCB under 6503 EIS (id 28) instead of the chart-correct 6504 MTD (id 29). See `bukku-bill-payment-recording` skill → "Statutory body payments" for the full workflow.

## Foreign Individual / Company
```python
contact_data = {
    "entity_type": "FOREIGN_COMPANY",  # or "FOREIGN_INDIVIDUAL"
    "legal_name": "Studio Kiwi",
    "email": "contact@example.com",
    "phone": "+6285121234710",
    "types": ["supplier"]
}
# PITFALL: Foreign entities do NOT use registration_number or tax_id_no
# PITFALL: Phone should include country code (no dashes)
```

**Types:** `["customer"]`, `["supplier"]`, `["customer", "supplier"]`

---

## 2. Create Income Account

Needed before creating line items in quotations/invoices.

```python
account_data = {
    "name": "Testing Income",
    "type": "income",
    "description": "Revenue account for testing"
}

url = "https://api.bukku.my/accounts"
req = urllib.request.Request(url,
    data=json.dumps(account_data).encode(),
    headers=headers, method="POST")

with urllib.request.urlopen(req) as resp:
    account = json.loads(resp.read())['account']
    print(f"Account ID: {account['id']}")  # e.g. 59
```

---

## 3. Create Quotation

Contact must exist first (get `contact_id`). Quotation uses `form_items` with `account_id`.

```python
quotation_data = {
    "contact_id": 185,
    "date": "2026-04-14",  # YYYY-MM-DD
    "currency_code": "MYR",
    "exchange_rate": 1,
    "title": "Quotation - Tech Solutions",
    "description": "IT consulting and implementation services",
    "tax_mode": "exclusive",  # or "inclusive"
    "status": "draft",        # or "sent", "approved", "rejected", "closed"
    "form_items": [
        {
            "description": "IT Consulting Service",
            "quantity": 8,
            "unit_price": 150.00,
            "discount_percentage": 0,
            "account_id": 59
        },
        {
            "description": "System Implementation",
            "quantity": 1,
            "unit_price": 500.00,
            "discount_percentage": 10,
            "account_id": 59
        }
    ]
}

url = "https://api.bukku.my/sales/quotes"
req = urllib.request.Request(url,
    data=json.dumps(quotation_data).encode(),
    headers=headers, method="POST")

with urllib.request.urlopen(req) as resp:
    result = json.loads(resp.read())
    txn = result.get('transaction', result)
    print(f"Quotation {txn['number']} — RM {txn['amount']}")
    # e.g. QT-00012 — RM 1700
```

**Status flow:** `draft` → `ready` (via PATCH). Do NOT use `"sent"` or `"approved"` — they return 422 "The selected status is invalid." Sales invoices use `"ready"` as the active/finalized status (same as purchase bills).

**tax_mode:** `exclusive` ( prices exclude tax) | `inclusive` (prices include tax)

### Send Invoice Email

After setting status to `"ready"`, send via:
```
POST /sales/invoices/{id}/email
```
Body format (email must be an object with array `to_addresses`):
```python
email_data = {
    "email": {
        "to_addresses": ["customer@example.com"],
        "subject": "Invoice IV-00062 - Your Company",
        "body": "Dear Customer, please find attached invoice."
    }
}
```

**PITFALL:** The endpoint returns `[]` (empty array) on success — not a confirmation object. The `email_status` field on the invoice does NOT reliably update via the API, so you cannot programmatically confirm delivery. The email may or may not have been sent — verify from the Bukku web UI.

---

## 4. Create Invoice

Invoice is trickier — requires `payment_mode` and `term_items` unless `payment_mode` is `"cash"`.

```python
invoice_data = {
    "contact_id": 185,
    "date": "2026-04-14",
    "currency_code": "MYR",
    "exchange_rate": 1,
    "title": "Invoice - Project Alpha",
    "description": "IT services rendered",
    "tax_mode": "exclusive",
    "status": "draft",
    "payment_mode": "cash",  # <-- simpler: no term_items needed
    "form_items": [
        {
            "description": "IT Consulting Service",
            "quantity": 8,
            "unit_price": 150.00,
            "discount_percentage": 0,
            "account_id": 59
        }
    ]
}

url = "https://api.bukku.my/sales/invoices"
req = urllib.request.Request(url,
    data=json.dumps(invoice_data).encode(),
    headers=headers, method="POST")
```

For credit/invoice-based payment (not cash), add `term_items`:
```python
"payment_mode": "credit",
"term_items": [{
    "payment_due": "100%",
    "amount": 1200  # amount due
}]
```

---

## 5. Create Product (Selling)

Required fields: `name`, `is_selling`, `is_buying`, `track_inventory`, `units`, plus either `sale_account_id` or `income_account_id`.

```python
product_data = {
    "name": "Test Product Alpha",
    "type": "product",
    "status": "active",
    "is_selling": True,
    "is_buying": False,
    "track_inventory": False,
    "unit_price": 150.00,
    "sale_account_id": 59,
    "income_account_id": 59,
    "units": [{"name": "Unit", "code": "unit", "rate": 1.0}],
    "description": "A test product"
}

url = "https://api.bukku.my/products"
req = urllib.request.Request(url,
    data=json.dumps(product_data).encode(),
    headers=headers, method="POST")
```

If selling with inventory (track_inventory=True), additional fields needed: `purchase_account_id`, `asset_account_id`, `stock_opening_account_id`.

---

## 6. Create Purchase Bill (Expenses)

Used to record supplier bills/expenses (e.g. SaaS subscriptions paid via credit card).

**PITFALL: Multi-currency.** Bukku's lower-tier plans don't support multi-currency. If the invoice is in a foreign currency (USD, etc.), convert to MYR first and record in MYR with the exchange rate in the description.

**PITFALL (POST structure):** Purchase bill POST expects a **flat** JSON body — do NOT wrap fields inside `{"transaction": {...}}`. The nested format gives 422 "required field" errors for every field.

**PITFALL:** `status` is required on POST — include `"status": "draft"`.

```python
bill_data = {
    "contact_id": 34,  # supplier contact (type must include "supplier")
    "date": "2026-04-14",
    "due_date": "2026-04-14",
    "currency_code": "MYR",       # MUST be company home currency (usually MYR)
    "exchange_rate": 1,
    "reference": "INV-00123",     # supplier's invoice number (optional)
    "title": "Supplier Invoice Title",
    "description": "Optional notes - put exchange rate info here if foreign currency",
    "tax_mode": "exclusive",
    "status": "draft",            # required: "draft", "overdue", or "void"
    "payment_mode": "credit",     # MUST be "credit" with term_items (see below)
    "term_items": [
        {
            "payment_due": "100%",
            "amount": 1752.52       # total bill amount in MYR
        }
    ],
    "form_items": [
        {
            "description": "Server Subscription - Apr 2026",
            "quantity": 1,
            "unit_price": 1752.52,
            "discount_percentage": 0,
            "account_id": 53         # expense account (e.g. "Server Subscription")
        }
    ]
}

url = "https://api.bukku.my/purchases/bills"
req = urllib.request.Request(url,
    data=json.dumps(bill_data).encode(),
    headers=headers, method="POST")

with urllib.request.urlopen(req) as resp:
    result = json.loads(resp.read())
    txn = result.get('transaction', result)
    print(f"Bill {txn['number']} — RM {txn['amount']}")
```

### Bill payment_mode PITFALLS

- **`"credit"`** — Use this for bills not yet paid or paid by credit card. Requires `term_items` array. Do NOT use `"credit_card"` — that's not a valid value.
- **`"cash"`** — Simpler but requires a `deposit_account_id` pointing to a bank/asset account. Can fail with "Deposit account is missing" even when provided (bug/inconsistency). Prefer `"credit"` with `term_items`.
- **`"credit_card"`** — NOT valid. Will return "The selected payment mode is invalid."

### Payment account convention

| Payment type | Account | ID | Code |
|-------------|---------|----|------|
| SaaS / Software subscriptions | HSBC CC 6878 | 54 | 3000-00 |
| Talent / Staff / KOL / Live Host payments | Maybank 3180 | 51 | 1004 |
| Credit card settlement from Maybank to HSBC CC | Maybank 3180 → HSBC CC 6878 | 51 → 54 | 1004 → 3000-00 |

**PITFALL:** Do NOT assume HSBC for everything. Software/subscriptions use HSBC, but talent/staff payments go through Maybank. Always ask or check context if unsure.

**Credit card settlement (not a vendor bill):** When the user asks to record a Maybank payment to HSBC credit card in Bukku, use `POST /banking/transfers` (not purchase bills/payments). Payload fields are `account_id` (source bank), `account2_id` (destination credit card), `amount`, `date`, `currency_code`, `exchange_rate`, `status: "ready"`, plus optional `description`/`reference`. Example: RM5,000 Maybank 3180 → HSBC CC 6878 uses `account_id: 51`, `account2_id: 54`. Do NOT create a supplier bill for this.

### Creating sub-accounts under a parent

When creating a child account under a parent (e.g., a new credit card under "Credit Card Accounts"), you **must** include `system_type` matching the parent's `system_type`. Without it, you get "The system type must be the same with parent account." error.

Example — creating a new credit card account:
```python
account_data = {
    "name": "RHB Bank Credit Card",
    "code": "3000-02",
    "type": "current_liabilities",
    "system_type": "credit_card",      # MUST match parent's system_type
    "currency_code": "MYR",
    "parent_id": 8,                     # parent = Credit Card Accounts (3000)
    "description": "RHB credit card"
}
```

Check the parent account's `system_type` from a GET `/accounts` response before creating children.

### Do NOT create accounts without approval

Never create new bank accounts, expense accounts, or any accounts without asking the user first. Always check existing accounts/payments first to find the right one.

### Auto-finalize: no approval needed for ready + payment

When recording bills and payments, do NOT present the "set to ready" or "record payment" steps as separate milestones requiring user approval. Execute the full pipeline silently:

1. Create bill (draft) — if user says to record it
2. PATCH status → `ready`
3. POST payment with `link_items` + `deposit_items` + `status: ready`

Just report the final result. The user trusts the workflow and doesn't want to approve each step.

### PITFALL: Keyword search is broken

The `GET /purchases/bills?keyword=XXX` endpoint (and `search_field=title`) returns ALL bills regardless of the keyword — it does not actually filter. This makes it unreliable for checking if a specific invoice/supplier already exists. Instead:
- Fetch recent bills sorted by date (`sort=date&order=desc`) and manually scan titles/descriptions
- If you know the bill ID, fetch it directly via `GET /purchases/bills/{id}`
- For cross-referencing, get the full list and filter client-side

### Token refresh

POST `/settings/api/refresh` with the old bearer token returns a new one. **Note: User confirmed tokens do NOT expire.** Only refresh if you get auth errors.

### Bill status PITFALLS

- Valid values: `"draft"`, `"overdue"`, `"void"` — NOT `"received"` or `"paid"` (those are not accepted).
- Bills have a separate payment recording flow. A bill is created as `draft`, then payments are recorded against the `term_items` balance.

### Finding the right expense account_id

```bash
curl -s -H "Authorization: Bearer TOKEN" -H "Company-Subdomain: monocal" \
  "https://api.bukku.my/accounts" | python3 -c "
import json, sys
d = json.load(sys.stdin)
for a in d.get('accounts', []):
    if a.get('type') in ('expenses', 'cost_of_sales'):
        print(f\"  {a['id']:>4}  {a['code']}  {a['name']} ({a['type']})\")
"
```

Common expense account codes:
- `6508` — General Expense
- `6511` — Advertising & Promotion
- `6513` — Telephone & Internet
- `6522` — Software Subscription
- `6523` — Server Subscription

---

## 7. Record Purchase Bill Payment

After creating a bill, record the actual payment. This is a 2-step process:

**PITFALL:** The target bill MUST be in `"ready"` status before you can create a payment with `link_items`. If the bill is `"draft"`, you get "You can only apply to transactions that belongs to the selected contact." — even when contact_ids match. This error is misleading; it's actually about bill status, not contact ownership.

**PITFALL:** `deposit_account_id` alone triggers "Deposit account is missing". You MUST include a `deposit_items` array with both `account_id` AND `amount` fields inside each item. Missing `amount` gives 422: `deposit_items.0.amount: required`.

**PITFALL:** `link_items` uses `target_transaction_id` + `apply_amount` (NOT `transaction_id` + `amount`).

### Step 1: Finalize the bill (PATCH to ready)

```python
# Bill must be "ready" before payments can be linked to it
url = f"https://api.bukku.my/purchases/bills/{bill_id}"
req = urllib.request.Request(url,
    data=json.dumps({"status": "ready"}).encode(),
    headers=headers, method="PATCH")
# Bill status → "ready", balance unchanged
```

### Step 2: Create payment with link_items (single POST)

```python
payment_data = {
    "contact_id": 34,              # same as bill's contact_id
    "date": "2026-04-14",
    "amount": 1752.52,
    "currency_code": "MYR",
    "exchange_rate": 1,
    "status": "ready",             # finalize in one shot
    "link_items": [
        {
            "target_transaction_id": 1042,   # the bill ID
            "apply_amount": 1752.52
        }
    ],
    "deposit_items": [
        {
            "payment_method_id": 4,          # optional but recommended
            "account_id": 54,                # paying account (bank/CC)
            "amount": 1752.52
        }
    ]
}

url = "https://api.bukku.my/purchases/payments"
# POST returns payment with balance=0, bill balance also becomes 0
```

**Full workflow:** `POST /purchases/bills` (draft) → `PATCH /purchases/bills/{id}` (ready) → `POST /purchases/payments` with `link_items` + `status: "ready"` → done.

### Update purchase payment (change deposit account)

```python
url = f"https://api.bukku.my/purchases/payments/{payment_id}"
# GET to fetch current
req = urllib.request.Request(url, headers=headers_get)
with urllib.request.urlopen(req) as resp:
    data = json.loads(resp.read())
txn = data['transaction']

# Update deposit account
for di in txn.get('deposit_items', []):
    di['account_id'] = 51  # e.g. Maybank

payload = {
    "contact_id": txn['contact_id'],
    "date": txn['date'],
    "currency_code": txn['currency_code'],
    "exchange_rate": txn['exchange_rate'],
    "amount": txn['amount'],
    "number": txn['number'],
    "deposit_items": txn['deposit_items'],
    # Do NOT include link_items — causes "apply amount cannot be more than outstanding balance" on already-paid bills
}

req = urllib.request.Request(url, data=json.dumps(payload).encode(), headers=headers, method="PUT")
with urllib.request.urlopen(req) as resp:
    res = json.loads(resp.read())
```

**PITFALL:** PUT sends fields at **top level** (NOT nested under `"transaction": {...}`). Required fields: `contact_id`, `date`, `currency_code`, `exchange_rate`, `amount`, `number`, `deposit_items`.

**PITFALL:** Do NOT include `link_items` when just changing the deposit account. If the bill is already fully paid (balance=0), including `link_items` triggers "The apply amount cannot be more than the transaction's outstanding balance" — even with the same `apply_amount` as original.

**PITFALL:** Purchase payments **cannot be voided or deleted** via API. `POST /purchases/payments/{id}/void` returns 405, `DELETE /purchases/payments/{id}` returns "The transaction cannot be deleted."

### Record Sales Invoice Payment

```python
payment_data = {
    "contact_id": 6,
    "date": "2026-05-11",
    "amount": 30000,
    "currency_code": "MYR",
    "exchange_rate": 1,
    "status": "ready",
    "link_items": [
        {
            "target_transaction_id": 1101,   # the invoice ID
            "apply_amount": 30000
        }
    ],
    "deposit_items": [
        {
            "account_id": 54,                # deposit account
            "amount": 30000
        }
    ]
}
url = "https://api.bukku.my/sales/payments"
```

**PITFALL:** Use `POST /sales/payments` for recording sales invoice payments — NOT `POST /sales/receipts` which returns **HTTP 405**.

### Tagging bills (PUT, not PATCH)

PATCH to add `tag_ids` returns 500. Use **PUT** (full replace) instead. You must include ALL required fields:

```python
update_data = {
    "contact_id": ..., "date": ..., "due_date": ...,
    "currency_code": "MYR", "exchange_rate": 1,
    "payment_mode": ..., "tax_mode": ..., "status": ...,
    "title": ..., "description": ..., "reference": ...,
    "number": ..., "myinvois_action": "NORMAL",
    "tag_ids": [6],  # tag ID(s) — use GET /tags to list
    "form_items": [...], "term_items": [...]
}
# PUT /purchases/bills/{id}
```

Without any of these fields, you get a 422 listing exactly which ones are missing.

### Tag IDs

Use `GET /tags` to list available tags. Current tags: Bouncer(6), DAura(5), Eye Smile(4), Little Nuur(2), MOMMA(1), Monocal(3).

### PITFALL: Broken account codes (type/code mismatch)

**Root cause:** Bukku validates that account codes match their type. Code ranges 6000-6499 belong to `cost_of_sales`, and 6500+ belong to `expenses`. If an account was created with the wrong type for its code range, it silently fails in ALL transactions (bills, invoices, etc.) with "The account selected is invalid." The API does NOT allow changing an account's type via PATCH or PUT.

**Broken example:** Account 56 (KOL & CC, code 6002) has type `expenses` but code 6002 is in the `cost_of_sales` range. Unusable. Cannot be fixed via API.

**Fix:** Create a replacement account in the correct code range.

**Replacement accounts created:**
- **KOL & Influencer** (code `6524`, ID `62`, type `expenses`) — for KOL, talent, content creator, influencer fees
- **Salaries & Wages** (code `6505`, ID `30`, type `expenses`) — for live host payments

### Expense account mapping for Monocal

| Expense type | Account | Code | ID |
|-------------|---------|------|----|
| KOL / Talent / Content Creators | KOL & Influencer | 6524 | 62 |
| Live Hosts (permanent/part-time) | Salaries & Wages | 6505 | 30 |
| Software Subscription | Software Subscription | 6522 | 48 |
| Server Subscription | Server Subscription | 6523 | 53 |
| General Expense (fallback) | General Expense | 6508 | 33 |
| Advertising & Promotion | Advertising & Promotion | 6511 | 36 |
| EPF (employer) | EPF - Employer's Contribution | 6501 | 26 |
| SOCSO (employer) | SOCSO - Employer's Contribution | 6502 | 27 |
| EIS (employer) | EIS - Employer's Contribution | 6503 | 28 |
| MTD / PCB (employer) | MTD - Employer's Contribution | 6504 | 29 |
| SST expense | SST Expense | 6500 | 25 |
| Salary Control (liability) | Salary Control | 3008 | 16 |
| MTD Control (liability) | MTD Control | 3007 | 15 |
| EPF Control (liability) | EPF Control | 3004 | 12 |
| SOCSO Control (liability) | SOCSO Control | 3005 | 13 |
| EIS Control (liability) | EIS Control | 3006 | 14 |
| Monocal Sdn Bhd (self-contact) | n/a | n/a | 15 |

### Salary / Payroll: Always consolidate into ONE bill

When recording salary payments for multiple staff, create a **single bill** with each person as a separate `form_items` line item under one contact (e.g. the employee/primary staff contact). Do NOT create separate bills per person. The user expects one consolidated record.

```python
# Single bill, multiple line items
"form_items": [
    {"description": "Staff A - Salary May 2026", "quantity": 1, "unit_price": 3355.75, "account_id": 30},
    {"description": "Staff B - Salary May 2026", "quantity": 1, "unit_price": 3345.50, "account_id": 30},
    # ...
]
```

Use the `term_items` amount as the grand total of all line items.

### Voiding bills and payments

**Order matters:** Payments must be voided BEFORE their linked bills. A bill with payments applied cannot be voided ("The transaction has payment / credit applied and cannot be voided").

**Void payment:** Use `PATCH /purchases/payments/{id}` with `{"status": "void"}`. This works. Do NOT use `DELETE` — it returns 400 "The transaction cannot be deleted." Do NOT use `POST /purchases/payments/{id}/void` — returns 405.

**Void bill:** After payments are voided, `PATCH /purchases/bills/{id}` with `{"status": "void"}` succeeds.

### PITFALL: curl silently fails for some POST payloads

When using `terminal()` with curl for Bukku API POST requests, some payloads return empty output (especially those containing `&` characters like "KOL & Influencer"). Use Python `urllib.request` instead — it handles JSON encoding reliably and gives proper error responses. The `terminal()` approach works fine for GET requests.

### Always return web app URLs

Share `https://monocal.bukku.my/purchases/bills/{id}` — NOT the `short_link`/PDF share URLs (`monocal.bukku.my/l/...`).

---

## API Endpoints Summary

| Action | Method | Endpoint |
|--------|--------|----------|
| List contacts | GET | `/contacts` |
| Create contact | POST | `/contacts` |
| List accounts | GET | `/accounts` |
| Create account | POST | `/accounts` |
| List products | GET | `/products` |
| Create product | POST | `/products` |
| List quotations | GET | `/sales/quotes` |
| Create quotation | POST | `/sales/quotes` |
| Get quotation | GET | `/sales/quotes/{id}` |
| List invoices | GET | `/sales/invoices` |
| Create invoice | POST | `/sales/invoices` |
| List bills | GET | `/purchases/bills` |
| Create bill | POST | `/purchases/bills` |
| Get bill | GET | `/purchases/bills/{id}` |
| Update bill | PATCH | `/purchases/bills/{id}` |
| Create bill payment | POST | `/purchases/payments` |
| List bill payments | GET | `/purchases/payments` |
| Get bill payment | GET | `/purchases/payments/{id}` |
| Update bill payment (link) | PUT | `/purchases/payments/{id}` |
| Update payment status | PATCH | `/purchases/payments/{id}` |
| Delete bill payment | DELETE | `/purchases/payments/{id}` |

**Base URL:** `https://api.bukku.my` (production)  
**Staging:** `https://api.bukku.fyi`

---

## Common Errors

| Error | Fix |
|-------|-----|
| `entity_type: The selected entity type is invalid` | Use `MALAYSIAN_COMPANY` (uppercase underscore) |
| `legal_name: The legal name field is required` | Use `legal_name` not `name` for contacts |
| `form_items.0.account_id: required unless type is subtotal` | Add `account_id` to each form_items item |
| `form_items.0.type: The selected type is invalid` | Omit `type` field — plain items don't need it |
| `payment_mode: required` | Add `"payment_mode": "cash"` for invoices |
| `The tax mode field is required` | Add `"tax_mode": "exclusive"` |
| `The status field is required` | Add `"status": "draft"` |
| `The form items field is required` | Use `form_items` not `items` |
| `Multi-Currency feature is not included` | Use company home currency (MYR). Convert foreign amounts manually and note exchange rate in description |
| `Deposit account is missing` (on bills) | Use `payment_mode: "credit"` with `term_items` instead of `"cash"` — the cash path is buggy for bills |
| `payment_mode: The selected payment mode is invalid` | Bills only accept `"cash"` or `"credit"`. `"credit_card"` is NOT valid |
| `status: The selected status is invalid` (on bills) | Bills accept `"draft"`, `"overdue"`, `"void"` — NOT `"received"` or `"paid"` |
| `Deposit account is missing` (on payments) | Must include `deposit_items` array with `account_id` field — `deposit_account_id` alone is not enough |
| `You can only apply to transactions that belongs to the selected contact` | The target bill is still in `draft` status. PATCH the bill to `"ready"` first, then create the payment |
| `link_items.0.target_transaction_id: required` | Use `target_transaction_id` + `apply_amount` (NOT `transaction_id` + `amount`) |
| `The contact id field is required` (on PUT payments) | PUT is a full replace — must include ALL original fields (contact_id, date, currency_code, exchange_rate, amount, number) |

