# Payment Gateway — System Design Notes

**What we're designing:** a **payment gateway** like Razorpay or Stripe.
Merchants (like Swiggy) integrate with it so their customers can pay, without the merchant building payment infrastructure.

**Example used throughout:** you order food on Swiggy for ₹500.

| Actor | Role |
|---|---|
| **Customer** | You — pays for the order |
| **Merchant** | Swiggy — wants to collect ₹500 for order #123 |
| **Payment gateway** | Razorpay / Stripe — the system we design |
| **Bank / card network / UPI** | External black box — approves or declines the money movement |

---

## 1. Functional requirements

| # | Requirement | Why | Key points |
|---|---|---|---|
| 1 | Merchant registers a payment | The amount must come from Swiggy's server, not the browser (else customer edits ₹500 → ₹1) | • Gets back a `paymentId`<br>• Same orderId sent again → same paymentId, no duplicate |
| 2 | Customer pays on the payment gateway's page | Only the payment gateway touches card details | • Card or UPI<br>• Bank step (OTP / PIN) if needed |
| 3 | Merchant gets the result | Swiggy sends food only after money is confirmed | • Webhook to Swiggy, retried until OK<br>• Status API as backup |
| 4 | Merchant refunds | Orders get cancelled | • Full or partial<br>• Can't exceed amount paid |
| 5 | Merchant dashboard | Finance team checks collections | • Filter, search, paginate<br>• Daily totals |
| 6 | Payment gateway checks each payment for fraud **before** charging | Stolen card = chargeback, lost money, bank penalty | • Risk score → allow / ask OTP / block<br>• Must decide in < 100 ms |

**Out of scope (mention, don't design):** saved cards, subscriptions, payouts to merchant's bank, multi-currency.

---

## 2. Non-functional requirements

| # | Quality | Target | Why |
|---|---|---|---|
| 1 | **Correctness — exactly once** | Customer never charged twice, even if Swiggy or the payment gateway retries | Double charge is the worst bug → orderId unique per payment, merchantRefundId unique per refund |
| 2 | **Consistency over availability** | For payment status and ledger | Better "try again" than a wrong "paid" / "failed" |
| 3 | **Durability & audit** | No payment ever lost; every money movement recorded forever | Disputes, regulators → append-only ledger |
| 4 | **Security** | Card numbers only in the card vault, encrypted; Swiggy never sees them | PCI rules; a leak destroys trust |
| 5 | **Scale** | ~10k payments/sec at peak (festival sales) | Peaks are 10× a normal day |
| 6 | **Latency** | Payment gateway's own work < 300 ms; fraud check < 100 ms | Bank adds its own 1–3 s; slow checkout = abandoned orders |

**Trade-off:** the payment path (status, ledger) picks **consistency (CP)**. Dashboard, analytics and webhooks can be **eventually consistent** (a few seconds late).

---

## 3. APIs

The payment page = the checkout screen the payment gateway shows inside Swiggy's app (owned by the payment gateway, runs on your phone).

**1. Tap "Proceed to Pay ₹500" on Swiggy's cart**

| Who → whom | API | Protocol | Why this protocol |
|---|---|---|---|
| Swiggy's server → payment gateway | `POST /payments {orderId, amount} → {paymentId}` | REST | • One request, instant reply<br>• Retry with same orderId → same paymentId |

**2. Enter card / UPI on the payment page, tap "Pay"**

| Who → whom | API | Protocol | Why this protocol |
|---|---|---|---|
| Payment page (your phone) → payment gateway | `POST /payments/{paymentId}/pay {cardToken or upiId}` | REST | • Sent once<br>• Reply: "accepted, processing" |

**3. Waiting while you enter OTP on the bank's page / PIN in your UPI app (this API only checks status)**

| Who → whom | API | Protocol | Why this protocol |
|---|---|---|---|
| Payment page (your phone) → payment gateway | `GET /payments/{paymentId}/status → {status}` | Short polling (every 2–3 s) | • Phone can't receive a webhook<br>• Wait is short (10–60 s)<br>• Cheap requests; no open connections |

**4. Bank approves / declines**

| Who → whom | API | Protocol | Why this protocol |
|---|---|---|---|
| Bank → payment gateway | `POST /bank-callback {paymentId, result}` | Webhook | • Only the bank knows when it's done<br>• Polling the bank for every pending payment = huge load<br>• Backup: job asks the bank if no callback |

**5. Right after the bank's result**

| Who → whom | API | Protocol | Why this protocol |
|---|---|---|---|
| Payment gateway → Swiggy's server | `POST https://swiggy.com/webhook {paymentId, orderId, status}` | Webhook (signed, retried) | • Swiggy learns instantly<br>• Works even if your app is closed<br>• Signature proves it's genuine |

**6. No webhook yet, a few seconds after paying**

| Who → whom | API | Protocol | Why this protocol |
|---|---|---|---|
| Swiggy's server → payment gateway | `GET /payments/{paymentId} → {status, amount}` | REST | • One-time check<br>• Backup for a missed webhook |

**7. Order cancelled**

| Who → whom | API | Protocol | Why this protocol |
|---|---|---|---|
| Swiggy's server → payment gateway | `POST /payments/{paymentId}/refunds {merchantRefundId, amount}` | REST, then webhook | • REST starts it instantly<br>• Bank takes hours/days → result by webhook |

**8. Finance team opens the dashboard**

| Who → whom | API | Protocol | Why this protocol |
|---|---|---|---|
| Swiggy's dashboard (browser) → payment gateway | `GET /payments?from&to&status&page` | REST + pagination | • Plain reads<br>• Thousands of rows → pages |

**9. Inside step 2, before the bank is called**

| Who → whom | API | Protocol | Why this protocol |
|---|---|---|---|
| Payment service → fraud service (both inside the payment gateway) | `FraudService.score(paymentId, card, amount) → {score}` | gRPC | • Internal service-to-service<br>• Binary + kept-open connection<br>• Fits the < 100 ms budget |

**Summary**

- No SSE / WebSocket anywhere
- Payments are short request/reply steps
- Anything that finishes later → webhook

## 4. Entities

| Entity | Key fields | What happens there |
|---|---|---|
| **Merchant** | merchantId, name, apiKey, webhookUrl | • Identifies Swiggy<br>• Where to send webhooks<br>• webhookUrl is a column (one URL per merchant)<br>• Many URLs per merchant (payments / refunds, test / live) → separate WebhookEndpoint table |
| **Payment** | paymentId, merchantId, orderId (unique per merchant), amount, status, bankRef, fraudScore | • The main row<br>• Status moves forward through the APIs |
| **CardToken** | token, last4, brand, expiry | • Full card only inside the vault<br>• Payment stores only the token |
| **Refund** | refundId, paymentId, merchantRefundId (unique), amount, status | • Money going back<br>• Its own status |
| **LedgerEntry** | entryId, paymentId or refundId, account (customer / Swiggy), amount (+ / −), createdAt | • Record of money moved<br>• Never edited, only added |

Fraud check is an action, not an entity: its score is stored as fraudScore on the Payment row.

**Ledger example**

Why a ledger when Payment and Refund exist? Payment/Refund rows say what happened to one order; the ledger says how much money the payment gateway owes Swiggy. Rows are only added (never edited), so the total can always be explained.

| Event | Rows added | Meaning |
|---|---|---|
| Payment ₹500 succeeds | Customer −500, Swiggy +500 | Payment gateway now owes Swiggy ₹500 |
| Refund ₹500 succeeds | Swiggy −500, Customer +500 | Owes Swiggy ₹0 for this order |
| End of day | Sum of Swiggy's rows | Amount the payment gateway transfers to Swiggy's bank |

---

## 5. High-level design

Only three outside players: Swiggy, the customer's phone, the bank. Everything inside the dashed box is the payment gateway. Coloured tags show where idempotency, retries, Kafka, Redis, webhooks and reconciliation sit; each service's details come next.

```
 Swiggy server ──REST──▶ ┌──────────── Payment gateway ────────────┐
       ▲                 │ Payment service [idempotency: orderId]   │──▶ Card vault (PCI)
       │                 │      │                                   │──▶ Fraud service [Redis]
 Customer's phone ─pay+poll─▶   ▼                                   │──▶ Bank connector [retries, idempotency] ◀──▶ Bank
       │                 │ Postgres (payments, refunds, ledger)                               │
       │                 │      ▼                                   │                         │ daily settlement file
       │                 │ Kafka (payment events)                   │                         ▼
       └──webhook─────── │ Webhook service [retries, signed]        │   Reconciliation job [nightly]
                         └──────────────────────────────────────────┘
```

**Services inside the payment gateway:** Payment service · Card vault · Fraud service · Bank connector · Webhook service · Reconciliation job (+ Postgres and Kafka as storage / pipe)

---

## 5b. Payment service — idempotency, Redis, Kafka

### 5.1 What the Payment service does

The front desk of the payment gateway: it receives every API call (create, pay, status, refund) and coordinates the other services. It does not move money itself.

| Talks to | When | What it does |
|---|---|---|
| Postgres | Create, pay, status, refund | • Saves the Payment row (CREATED → PROCESSING → SUCCESS / FAILED)<br>• Rejects a duplicate orderId |
| Card vault (via the payment page) | Pay by card | • Payment page sends the card number straight to the vault<br>• Vault returns a token<br>• Payment service stores only the token |
| Fraud service | Pay, before the bank | • "Is this risky?" → score<br>• Block / ask OTP / allow |
| Bank connector | Pay, after fraud passes | • Hands over the charge<br>• Bank connector deals with the bank |
| Kafka | Bank result saved | • Publishes "P1 succeeded / failed / refunded" |

### 5.2 Idempotency — what if a reply is lost?

orderId is the key for creating a payment. Once a paymentId exists, the payment's status itself stops a second charge. Which key is resent depends on which reply was lost.

| Lost reply | Who resends | Key sent | Payment gateway does |
|---|---|---|---|
| Create (POST /payments) | Swiggy's server | orderId (no paymentId yet) | • Finds the existing row<br>• Returns the same paymentId + current status<br>• Nothing is charged at create |
| Pay (POST /pay) | Payment page | paymentId | • PROCESSING / SUCCESS → return it, no second charge<br>• Only CREATED or FAILED can start a charge |
| Bank call times out | Bank connector | paymentId sent to the bank | • Bank sees the same ID → no double charge<br>• Still unknown → UNKNOWN, reconciliation settles it |

- Keep returning PROCESSING until the bank answers
- FAILED → the customer may tap Pay again on the same paymentId (their choice; the payment gateway never retries a charge on its own)
- Real guarantee = unique orderId in Postgres

### 5.3 Redis — two entries, both only a speed-up

Postgres is the source of truth. Redis only saves database hits. The payment page never talks to Redis directly: it polls the payment gateway's status API, which reads Redis first.

| Redis entry | Purpose | Who updates it | If Redis is lost |
|---|---|---|---|
| orderId → paymentId | Fast duplicate check on create (also stops two copies running at the same moment) | Payment service, right after the Postgres insert (milliseconds; no bank involved) | Postgres unique orderId still blocks the duplicate |
| paymentId → status | Answers the page's polling every 2–3 s without hitting Postgres | Payment service, after saving the bank result in Postgres | Status API reads Postgres, just slower |

**How the bank result reaches the status entry:**

1. Bank → bank connector (webhook)
2. Bank connector → Payment service
3. Payment service → Postgres: SUCCESS
4. Payment service → Redis: overwrite status (short expiry, e.g. 5 s, in case this write fails)

### 5.4 Webhook or polling?

| Receiver | Publicly reachable? | Gets the result by |
|---|---|---|
| Swiggy's server | Yes (fixed URL, always listening) | Webhook (API 5), retried until OK; API 6 as backup |
| Payment gateway's server (from the bank) | Yes | Webhook (API 4); job asks the bank as backup |
| Payment page on the customer's phone | No (behind router / carrier, no listening server) | Short polling (API 3) |

Rule: receiver is public → webhook, plus a status API as backup for missed webhooks. Receiver not public → polling.

### 5.5 Kafka — why it is needed

When P1 succeeds, three separate services must each react to the same event: the webhook service (tell Swiggy), the fraud service (update Redis counters, e.g. "this card paid 5 times in 10 min") and ledger / analytics (daily totals). Postgres holds the status; Kafka announces the change, so the Payment service publishes once and moves on instead of calling each service and waiting.

| Need | RabbitMQ | Kafka |
|---|---|---|
| Same event to 3 readers | • Message deleted once read<br>• Needs 3 queues + a copy each | • One topic<br>• Each service = its own consumer group + position |
| Replay (webhook service had a bug yesterday) | Already deleted | Kept ~7 days; move that service's position back |
| New reader added later | Only new messages | Can read from the start |
| Order per payment (SUCCESS before REFUNDED) | Not guaranteed with many consumers | Guaranteed within a partition |

**Partition key = paymentId.** All events of P1 go to the same partition, so they are read in order (a REFUNDED read before SUCCESS would confuse Swiggy). Different payments spread across partitions → scale to ~10k/s.

**Acknowledgements — on both sides:**

| Side | Setting | Why |
|---|---|---|
| Payment service → Kafka | acks = all | A money event must not be lost if a broker dies |
| Webhook service ← Kafka | Mark as read only after Swiggy replies OK | Crash before that → re-read and resend |
| Any reader | Skip events already handled (paymentId + status) | Re-reading means duplicates are possible |

**Which replicas?** Kafka brokers — not application servers, not Postgres. Postgres holds the Payment row; Kafka holds the event in a partition's log file, copied across brokers.

| Setting | Value | Meaning |
|---|---|---|
| Replication factor | 3 | Each partition copied on 3 brokers |
| acks | all | Leader replies only after the in-sync copies have it |
| Min in-sync replicas | 2 | At least 2 copies must have it; 1 broker can be down without blocking payments |

Without acks = all: leader saves, dies before followers copy → event gone from Kafka → Postgres says SUCCESS but Swiggy is never told.

---

## 6. Important concepts (SD2 level)

| Concept | What it is | Why it matters |
|---|---|---|
| **Append-only, double-entry ledger** | Every payment adds two rows (−₹500 customer, +₹500 merchant); refund adds reverse rows; nothing is edited | Full audit trail; totals always balance; rebuild anything from the start; no "two threads overwrote the balance" |
| **Payment state machine** | CREATED → PROCESSING → SUCCESS / FAILED → REFUNDED; only allowed moves | A late bank reply can't flip SUCCESS back to FAILED |
| **"Unknown" outcome** | Bank times out → mark UNKNOWN; a job asks the bank "what happened to txn X?" | Can't say failed (maybe charged) or success (maybe not) |
| **Idempotency to the bank too** | Send the bank the same paymentId on every retry | A retry to the bank must not charge twice |

The append-only rule is for the **ledger**. The payment status row is still updated — but only through state-machine moves.

### Whose ledger is it?

| Ledger | Kept by | Records |
|---|---|---|
| Payment gateway ledger | Payment gateway (Razorpay) | "Customer paid ₹500 → Swiggy is owed ₹500 − fee" |
| Bank ledger | Customer's bank / card network | "₹500 debited from your account, sent to Razorpay" |
| Merchant's books | Swiggy | Orders and payments it expects |

They're separate — the nightly **reconciliation job** compares the payment gateway's ledger with the bank's settlement file.

---

## 7. Card vault — where are cards stored?

When you open Swiggy and see your saved cards, the full card number is **never** sent to your phone.

| What you see | Where it's stored | Who can read the full card |
|---|---|---|
| "VISA •••• 4242, HDFC, exp 08/28" | Swiggy's DB: last 4 digits, brand, a **token** like `tok_8fK2…` | Nobody — display data only |
| Full card `4242 4242 4242 4242` | **Card vault** — separate, locked-down, encrypted DB at the payment gateway (PCI DSS certified) | Only the vault service |

**Paying with a saved card:** Swiggy sends only the token → the payment gateway swaps the token for the real card inside the vault → sends it to the bank.

**PCI DSS:** the security standard any company storing raw cards must pass (encryption, audits, network isolation). The payment gateway does it so Swiggy doesn't have to.

**India-specific:** since Oct 2022, RBI says merchants and payment gateways **can't store full card numbers at all**. Saved cards are **tokens issued by Visa / Mastercard** themselves; the payment gateway keeps only that network token.

---

## 8. Fraud check — rules, ML model, Redis

Every payment goes through two checks, in order:

| Step | Check | Example | Result |
|---|---|---|---|
| 1 | **Rules** (fixed if-conditions written by people) | Same card used 10 times in 1 minute; card on blocked list | Obvious fraud → **block** |
| 2 | **ML model** — only for payments that passed the rules (~99%) | ₹40,000 at 3 am, new device, different city than usual — no rule matches, but looks odd | Fraud probability, e.g. 0.82 |
| 3 | **Decide on the score** | 0.82 | < 0.3 allow · 0.3–0.8 ask OTP · > 0.8 block |

Rules catch patterns we already know; the model catches odd combinations nobody wrote a rule for.

**Why Redis:** the model needs facts about the card's recent behaviour, within 100 ms.

| Question the model asks | From Postgres | From Redis |
|---|---|---|
| How many payments did this card make in the last hour? | Count over millions of rows — slow | Ready counter — instant |
| What city does this card usually pay from? | Scan history — slow | Stored value "Bangalore" — instant |
| Is this device new for this card? | Join and search — slow | Set of known devices — instant |

**Keeping Redis fresh:** every payment event → Kafka → a worker updates that card's counters in Redis → the next fraud check reads them in ~1 ms.
