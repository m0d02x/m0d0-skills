---
name: bukku-bill-payment-recording
description: Extract bank transfer receipts (PDF) and record payments against Bukku bills — match transfers, validate amounts, create missing contacts/bills, and zero balances.
---

# Bukku Bill Payment Recording

## Salary / Payroll receipts

When the receipt contains multiple salary transfers for different staff (Recipient Reference contains "Salary"), consolidate into **ONE bill** — not one per person. Use a single contact (e.g. employee/staff contact) with each person as a separate `form_items` line item. The user expects one consolidated record.

## Statutory body payments (PCB / EPF / SOCSO / EIS / MTD / LHDN)

LHDN/MOF/EPF/SOCSO are **not** real suppliers — they are statutory remittances on behalf of staff. There is no valid `entity_type` for them in Bukku (`GOVERNMENT_BODY`, `MALAYSIAN_GOVERNMENT*`, `GOVERNMENT` all return 422 "The selected entity type is invalid"). The user's established workaround: book these as **self-bills under the Monocal Sdn Bhd contact** (id 15) — Monocal paying itself.

**Consolidate multi-month slips into ONE bill** with one `form_items` line per month. The bill reference field carries all LHDNM transaction numbers. Use the actual payment date (today) as bill date and payment date.

**Always ask the user which expense account to debit** — Monocal books PCB under 6503 EIS (per user, June 2026) even though the chart-of-accounts-correct account is 6504 MTD. User override wins. Chart-of-accounts-correct mapping:
- PCB / MTD deduction → 6504 MTD - Employer's Contribution (id 29) — Monocal convention uses 6503 EIS
- EPF → 6501 EPF - Employer's Contribution (id 26)
- SOCSO → 6502 SOCSO - Employer's Contribution (id 27)
- EIS → 6503 EIS - Employer's Contribution (id 28)

**Don't try to create an LHDN contact.** Skip the contact step. Use the Monocal self-contact (id 15) directly. The bill description should explicitly mention "LHDN" / "PCB" / "EPF" etc. so it's findable later.

## Trigger
User sends a PDF bank transfer receipt and says to "validate and update" or "pay" or "record" bills.

## Workflow

### 1. Extract PDF
```bash
python3 -c "
import pymupdf
doc = pymupdf.open('PATH_TO_PDF')
for page in doc:
    print(page.get_text())
"
```
Use inline pymupdf — the wrapper script `extract_pymupdf.py` may fail.

### 2. Parse Transfers
Extract each transfer's: payee name, bank, amount (RM), reference, status (✅/❌).

### 3. Match to Existing Bukku Bills
- Search bills by payee name (partial match via `search_term` or `contact_id`)
- List recent unpaid bills: `GET /purchases/bills?status=awaiting_payment`
- Present a match table to user showing: Receipt Payee | Amount | Bill # | Match ✅/❌

### 4. Flag Discrepancies
- Extra transfers with no matching bill → offer to create contact + bill
- Amount mismatches → confirm with user before proceeding
- Transfers not marked successful → flag to user

### 5. Record Payments
For each matched bill:

**a) Set bill status to ready (required before payment):**
```bash
curl -s -X PATCH "https://monocal.bukku.my/api/purchases/bills/{BILL_ID}" \
  -H "Authorization: Bearer $BUKKU_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"status":"ready"}'
```
Note: PATCH accepts `{"status":"ready"}` at top level (not nested under `bill`).

**b) Record payment:**
```bash
curl -s -X POST "https://monocal.bukku.my/api/purchases/bills/{BILL_ID}/payments" \
  -H "Authorization: Bearer $BUKKU_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"payment":{"date":"YYYY-MM-DD","amount":AMOUNT,"payment_method_id":PAYMENT_METHOD_ID}}'
```
Use transfer date as payment date. Payment auto-zeros balance when amount = bill total.

**c) Verify balance is 0:**
```bash
curl -s "https://monocal.bukku.my/api/purchases/bills/{BILL_ID}" \
  -H "Authorization: Bearer $BUKKU_TOKEN" | jq '.bill.balance_due'
```

### 6. Create Missing Contact + Bill (if needed)
**Create contact:**
```bash
curl -s -X POST "https://monocal.bukku.my/api/contacts" \
  -H "Authorization: Bearer $BUKKU_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"contact":{"name":"Full Name","contact_type":"vendor","display_name":"Full Name"}}'
```

**Create bill:**
```bash
curl -s -X POST "https://monocal.bukku.my/api/purchases/bills" \
  -H "Authorization: Bearer $BUKKU_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"bill":{"contact_id":CONTACT_ID,"bill_number":"auto","date":"YYYY-MM-DD","due_date":"YYYY-MM-DD","notes":"DESCRIPTION","payment_method_id":PAYMENT_METHOD_ID,"line_items":[{"description":"DESCRIPTION","quantity":1,"unit_price":AMOUNT}],"taxes_included":false}}'
```

Then finalize: PATCH status → ready, POST payment, verify balance.

## Payment Method IDs (Bukku)
- KOL/Talent: ID 62 (account 6524)
- SaaS/HSBC CC: ID 54 (account 6878)
- Live Hosts: ID 30 (account 6505)
- Fallback: ID 33 (account 6508)
- Do NOT create new accounts without user approval.

## Void workflow (undo mistakes)

If bills were created incorrectly (e.g. separate instead of consolidated):

1. **Void payments first** — `PATCH /purchases/payments/{id}` with `{"status": "void"}`
2. **Then void bills** — `PATCH /purchases/bills/{id}` with `{"status": "void"}`

Bills with linked payments cannot be voided until the payments are voided first. DELETE on payments returns 400 — always use PATCH void.

## Pitfalls
- Always PATCH status to `ready` BEFORE posting payment — payments fail on draft bills
- Use transfer date from receipt, not today's date
- Bill amounts may not match transfer exactly — always confirm discrepancies
- Contact search may need partial name matching (truncated names on receipts)
- Some bills may already be paid — check `balance_due` before recording duplicate payments

## Auto-finalize workflow

When the user sends a receipt and says "Bukku" / "paid" / "record", do NOT ask for approval to set bills to ready or record payments. Execute the full pipeline silently:

1. Create bill (draft)
2. PATCH status → `ready`
3. POST payment with `link_items` + `deposit_items`

The user should only see the final result. Do NOT present intermediate "ready" steps as milestones requiring confirmation.

## Output Format
Present results as a markdown table:
| Bill # | Payee | Amount | Status |
|---|---|---|---|
| BL-00XXX | Name | RM X,XXX | ✅ |

Give Bukku web app URLs (monocal.bukku.my/purchases/bills/{ID}), NOT short links.

### Telegram delivery pitfall (June 2026)
Telegram has no pipe-table rendering. The platform's auto-rewriter converts tables to row-group bullets **after** the response is built, but the streaming-draft path can ship a half-written raw table to the user — visible as the reply cutting off mid-row (e.g. `| BL-` then nothing).

When delivering this skill's output to the **Telegram channel specifically**, emit bullets directly instead of a pipe table. Pattern that survived testing:

```
Bukku bills recorded:
• BL-00340 — Jan 2026 — RM 1,992.00
• BL-00341 — Feb 2026 — RM 1,992.00
• BL-00342 — Mac 2026 — RM 2,592.00
• BL-00343 — Apr 2026 — RM 2,876.00
• BL-00339 — Mei 2026 — RM 3,264.00
```

Use Malay month names (Jan/Feb/Mac/Mei are the non-English ones) — matches the user's EPF payment slips.

Keep the pipe table in `references/`, internal logs, or any non-Telegram output (CLI, file export, daily cron report to local markdown). Detect the channel from session context: `platform=telegram` → bullets, otherwise the table is fine.
