# EXAMPLE — Expense claims, before and after

A small procedure rewritten for an agent. The "before" is how a human SOP usually reads. The "after" is what an agent needs. Every line of the before is still there — the after just names what the before assumed.

## Before (written for humans)

> **Expense claims**
>
> 1. Submit claims by the 25th of each month.
> 2. Attach receipts for anything above $20.
> 3. Send to finance for approval.
> 4. Finance pays out within two weeks.

The human reader knows: what "finance" means, what format the claim takes, what happens when a receipt is missing, what to do with rejected claims. An agent knows none of it.

## After (agent-ready)

**Purpose:** Reimburse staff for approved business expenses, once a month.

**Owner:** Finance manager.

**Trigger:** The 25th of the month, or a staff member submits a claim.

**Inputs:**
- `expenses/submissions/[staff-id]-[YYYYMM].csv` — one row per expense: date, category, amount, description.
- `expenses/receipts/[staff-id]/[claim-id].pdf|jpg` — receipt images for amounts above $20.
- `finance/payout-details.csv` — bank account per staff id. Finance manager maintains this.

**Steps:**
1. Read the submission file. If it is missing or empty, reply "no claim received" and stop.
2. For each row:
   - If amount > $20, check that a receipt exists for the claim id.
     - If YES: continue.
     - If NO: mark the row "receipt missing" and do not include it in the payout.
   - If amount ≤ $20, no receipt is required.
3. Sum the valid rows. Write `expenses/approved/[staff-id]-[YYYYMM].csv` with the approved rows only.
4. Send the approved file to the finance manager with the total and the count of rows marked "receipt missing".

**Decision table:**

| Situation | Do this |
|---|---|
| Amount > $20, receipt present | Include in payout |
| Amount > $20, receipt missing | Exclude, mark "receipt missing" |
| Amount ≤ $20 | Include, no receipt needed |
| Duplicate claim id | Include once, flag the duplicate to the owner |

**Outputs:** One approved-file per staff member, in `expenses/approved/`.

**Stop conditions:** Never create a bank transfer. Never change `finance/payout-details.csv`. Never invent a receipt.

**Escalation:** If a claim is above $500, or the total for one staff member is above $2,000, stop and ask the finance manager to approve before writing the file.
