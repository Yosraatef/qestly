# PRD: Qestly, Installments for Electronics Stores

Status: Draft. Items marked **(assumption)** need confirmation.
Builder: one person, about 8 weeks, portfolio project. No real money.
Scope: backend only, a versioned JSON API. A separate React app will use it later.

## 1. Overview and problem

Qestly is a Buy Now, Pay Later system for electronics stores in Egypt. Stores sell on 6, 12 or 18 month installments. The cashier gets a credit decision at the counter, the customer sees the full cost before signing, and every payment is tracked.

This project builds the Laravel API under `/api/v1`, with Sanctum token authentication. It has no web screens. The React app is a separate project.

**Problem**
- Stores lose sales when approval is slow or manual.
- Customers do not always see the total cost, or why they were refused.
- Customers can take on more debt than they can pay by buying at several stores.
- Risk staff cannot easily explain past decisions or follow late payments.

**Decisions already made**
- Markup is a flat rate on the financed amount, set by the admin for each duration.
- No down payment is required.
- The customer confirms with a signature and a one-time code (mocked).
- Debt at all stores counts in a decision. A store never sees another store's contracts.
- Backend only: a JSON API with Sanctum tokens.

## 2. Users

Staff use the API through a client. Until the React app exists, that client is a test or an HTTP collection.

| User | What they do | Data they can see |
|---|---|---|
| Cashier | Finds customers, creates contracts, takes payments | Own store only |
| Customer | Reviews terms, signs, pays at the counter. No login or token | What the cashier's app shows them, and receipts |
| Risk officer | Reviews referrals, follows risk | All stores **(assumption)** |
| Admin | Manages stores, users, rates and fees | All stores **(assumption)** |

A store's own software can also call the API with a store system token (US-020).

## 3. Goals and success metrics

| Goal | Target | Measured by |
|---|---|---|
| Fast decision | 95% of decision requests under 2 s with 20 requests at the same time and 10,000 contracts in the database **(assumption)** | Load test with the mock bureau answering normally |
| Exact money | Installments add up to the total, to the piastre | Automated tests over many prices, rates and durations |
| Explainable | 100% of decisions store inputs, reason codes and rules version | Automated tests |
| No duplicates | Zero duplicate contracts, payments or late fees | Automated tests, including parallel requests |
| Store isolation | No endpoint returns another store's contracts | Automated tests for every endpoint |
| ID protection | No plain national ID in the database, logs or URLs | Automated test and manual check |

These goals must pass before the demo at the end of week 8.

**Counter targets (need the React app, so they do not block this project) (assumption)**
- Approval at the counter: existing customer, lookup to decision shown, under 1 minute.
- Full sale: existing customer, lookup to signed contract, including code and signature, under 3 minutes.

## 4. User stories

P0 = must have for the first release. P1 = should have. Each story fits one work session.

Every story with an endpoint also needs:
- Feature tests for success, a missing token (401), a wrong role (403) and invalid input (422), where each applies.
- One request and response example.

Endpoint paths are proposals **(assumption)**. All start with `/api/v1`.

### P0

**US-001: Sign in and get a token**
As a staff member, I want to sign in so that my requests only do what my role allows.
- [ ] `POST /auth/login` returns a Sanctum token and the user's role and store
- [ ] Roles are cashier, risk officer and admin; a cashier belongs to exactly one store
- [ ] A missing, expired or revoked token gets 401; a role without permission gets 403
- [ ] `POST /auth/logout` revokes the token
- [ ] A deactivated user cannot sign in, and their tokens stop working
- [ ] Too many failed logins get 429

**US-002: Manage stores and users**
As an admin, I want to create stores and staff accounts so that stores can start selling.
- [ ] `/stores` and `/users` let an admin create, list and deactivate
- [ ] Tokens of users in a deactivated store stop working
- [ ] A console command creates the first admin

**US-003: Set rates and late fee**
As an admin, I want to set markup rates and the late fee so that new sales use them.
- [ ] `PUT /settings` takes one rate for each of 6, 12 and 18 months, and one late fee amount
- [ ] A change applies to new previews only; signed contracts keep their values
- [ ] Each change records who made it and when

**US-004: Find a customer**
As a cashier, I want to find a customer by mock national ID so that I can start a sale.
- [ ] `POST /customers/lookup` takes an exact 14-digit ID in the body, never in the URL
- [ ] Returns a customer reference, name, masked ID and this store's contracts
- [ ] Contracts and balances from other stores are not returned
- [ ] There is no partial search and no endpoint that lists customers
- [ ] An unknown ID gets 404

**US-005: Register a customer**
As a cashier, I want to register a new customer so that they can apply.
- [ ] `POST /customers` requires name, national ID, birth date, phone and monthly income
- [ ] A second customer with the same national ID is rejected with 422
- [ ] The ID is stored encrypted and returned masked (last 4 digits only)

**US-006: Preview a plan**
As a cashier, I want the cost of a product and duration so that the customer can compare plans.
- [ ] `POST /plan-previews` takes product name, price, duration and an optional down payment (default 0)
- [ ] Accepts only 6, 12 or 18 months
- [ ] Returns price, down payment, financed amount, rate, markup, total and every installment with its due date
- [ ] Price 1,000,000 piastres, no down payment, 12 months at 2400 basis points returns total 1,240,000, 11 x 103,333 and 1 x 103,337

**US-007: Get a credit decision**
As a cashier, I want an instant decision so that the customer does not wait.
- [ ] `POST /decisions` takes the customer reference and the plan
- [ ] Returns approve, approve_lower, refer or decline with at least one reason code
- [ ] Stores inputs, rules version, reason codes and time
- [ ] Each rule in FR-12 has a test at its boundary
- [ ] A bureau timeout returns refer

**US-008: Explain the result**
As a cashier, I want a clear result so that I can tell the customer what happens next.
- [ ] Each reason code in the response has a short plain message
- [ ] approve_lower returns the highest financed amount allowed and the down payment needed for this price
- [ ] A new decision request with that down payment is checked again from the start
- [ ] No response contains another store's contracts or totals

**US-009: Get the terms**
As a customer, I want to see the full cost and rules before signing so that I know what I owe.
- [ ] `POST /contract-terms` takes an approved, unexpired decision
- [ ] Returns the US-006 figures, late fee amount, grace period and early payoff rule
- [ ] Saves an exact copy of the returned terms with a timestamp and a hash

**US-010: Send a one-time code**
As a customer, I want a code on my phone so that nobody signs for me.
- [ ] `POST /contract-terms/{id}/code` creates a 6-digit code; the response never contains it
- [ ] The code appears in a mock SMS inbox endpoint that exists only outside production **(assumption)**
- [ ] It expires after 5 minutes and allows 3 wrong tries **(assumption)**
- [ ] A new code cancels the old one

**US-011: Sign and create the contract**
As a customer, I want to confirm with my code and signature so that the purchase is completed.
- [ ] `POST /contracts` needs the terms ID, a correct code, a signature image and an idempotency key
- [ ] Creates the contract, schedule and ledger entries together, or nothing
- [ ] No endpoint changes or deletes the saved terms
- [ ] Sending the same request twice creates one contract
- [ ] Two sales at the same moment cannot put a customer over their limit

**US-012: View a contract**
As a cashier, I want to read a contract so that I can answer the customer's questions.
- [ ] `GET /contracts/{id}` returns the saved terms, schedule, status, payments and amount overdue
- [ ] A cashier from another store gets 404

**US-013: Record a payment**
As a cashier, I want to record a full or partial payment so that the balance goes down.
- [ ] `POST /contracts/{id}/payments` applies money as in FR-22 and returns a receipt
- [ ] A payment of zero, or above the payoff amount, gets 422
- [ ] When nothing is left to pay, the contract becomes settled

**US-014: Make payments safe to repeat**
As a cashier, I want a retried payment to count once so that the customer is not charged twice.
- [ ] A payment without an idempotency key gets 422
- [ ] Repeating a request with the same key returns the first receipt
- [ ] The same key with different data gets 409
- [ ] Two parallel requests with one key record one payment

**US-015: Charge late fees**
As a store, I want late installments charged once so that fees are fair and correct.
- [ ] An installment still unpaid after the 5-day grace period gets one fee
- [ ] Running the job twice, or after missed days, never adds a second fee
- [ ] An installment paid within the grace period gets no fee, even if the job runs later

**US-016: Pay off early**
As a customer, I want to close my contract early so that I avoid future markup.
- [ ] `GET /contracts/{id}/payoff` returns the payoff amount and waived markup
- [ ] `POST /contracts/{id}/payoff` with that amount and an idempotency key settles the contract and records the waiver
- [ ] If the amount is no longer correct, it gets 409 and records nothing
- [ ] The amount matches FR-25 in tests before, on and after a due date

**US-017: Keep a ledger**
As an admin, I want every money event recorded so that balances can be checked.
- [ ] Contract, markup, late fee, payment and waiver each create entries
- [ ] `GET /contracts/{id}/ledger` returns them; no endpoint edits or deletes them
- [ ] For every contract, the ledger balance equals the unpaid schedule plus unpaid fees

### P1

**US-018: Review referrals**
As a risk officer, I want to approve or decline referred applications so that unclear cases get a decision.
- [ ] `GET /referrals` returns open referrals with reason codes and the customer's total exposure
- [ ] `POST /referrals/{id}/review` needs approve or decline and a note; reviewer and time are logged
- [ ] An officer cannot approve above the affordability cap **(assumption)**
- [ ] An approval expires after 7 days **(assumption)**

**US-019: Get risk figures**
As a risk officer, I want key figures so that I can spot problems.
- [ ] `GET /risk/summary` returns approval rate, overdue contracts and amount, and default rate by origination month
- [ ] Figures match a known set of test data

**US-020: Use a store system token**
As a store owner, I want my own software to use Qestly so that sales finish in my system.
- [ ] An admin creates and revokes a token for one store
- [ ] It can look up and register customers, preview, decide and create contracts (with the terms and code steps), and nothing else **(assumption)**
- [ ] It cannot read another store's data
- [ ] Contracts it creates record the token instead of a cashier

**US-021: Publish the API description**
As the React developer, I want one description of the API so that I can build against it.
- [ ] An OpenAPI file lists every endpoint, field, error and required role
- [ ] An HTTP collection runs a full sale from login to payoff, for the demo

**US-022: Load demo data**
As the builder, I want sample data so that the demo and risk figures look real.
- [ ] One command creates stores, users, customers and contracts over 12 past months
- [ ] Includes paid, late, settled early and defaulted contracts

## 5. Functional requirements

**Money and schedule**
- FR-1: All money is stored and calculated as integer piastres. Rates are integers in basis points.
- FR-2: Financed amount = price - down payment. Down payment is 0 or more and less than the price.
- FR-3: Markup = financed amount x the rate for the chosen duration, rounded half up to a piastre. The rate covers the whole term, not one year **(assumption)**.
- FR-4: Total to pay through installments = financed amount + markup.
- FR-5: Principal and markup are each divided equally over the installments, rounded down, with each remainder added to the last one. An installment is its principal part plus its markup part.
- FR-6: The first installment is due one month after signing, then monthly. If a month has no such day, use its last day. Dates use Cairo time.
- FR-7: The down payment is paid at the counter and included in the receipt data. It is not part of the installments.
- FR-8: There are no fees other than markup and late fees **(assumption)**.
- FR-9: Requests carry the product name and price. There is no product catalogue **(assumption)**.

**Credit decision**
- FR-10: Monthly cap = 35% of monthly income **(assumption)** minus the monthly installments of the customer's unsettled contracts at all stores.
- FR-11: A plan is affordable if its largest installment is not above the cap.
- FR-12: Rules and reason codes:

| Result | Reason code | When |
|---|---|---|
| decline | UNDERAGE | Age under 21 **(assumption)** |
| decline | ACTIVE_DEFAULT | Any defaulted contract at any store |
| decline | NO_CAPACITY | The highest affordable financed amount is under EGP 500 **(assumption)** |
| refer | BUREAU_UNAVAILABLE | Mock bureau fails or does not answer in 1.5 s **(assumption)** |
| refer | BUREAU_ADVERSE | Mock bureau reports a problem **(assumption)** |
| refer | CURRENT_OVERDUE | Any installment at any store is past grace **(assumption)** |
| approve_lower | OVER_AFFORDABILITY | Requested plan is above the cap |
| approve | WITHIN_LIMITS | No rule above applies |

- FR-13: When several rules apply, the order is decline, refer, approve_lower, approve. All matching codes are stored.
- FR-14: A decision is valid for one customer, price, down payment, duration and rate, for 30 minutes **(assumption)**.
- FR-15: Signing checks the cap again and fails if the plan no longer fits.
- FR-16: A referred application cannot be signed until a risk officer approves it. Until US-018 is built, a referred sale stops.

**Contract**
- FR-17: The contract stores the copy of the terms returned by the API, its hash, the signature, the code confirmation time, the store and the user or store token that created it.
- FR-18: A contract is active, settled or defaulted. It is defaulted when an installment is 90 days past due **(assumption)**, and stays so until fully paid **(assumption)**.

**Payments and fees**
- FR-19: Payments are cash, recorded by a cashier of the store that sold the contract **(assumption)**.
- FR-20: Every payment, payoff and contract request carries an `Idempotency-Key` header, unique per store.
- FR-21: A payment may not be above the current payoff amount.
- FR-22: Apply a payment to unpaid late fees first (oldest first), then installments oldest first, including future ones. Inside an installment, markup before principal **(assumption)**.
- FR-23: An installment with an unpaid amount at the end of the 5th day after its due date **(assumption)** gets one late fee. The database allows only one per installment.
- FR-24: The late fee is a fixed amount, for example EGP 50 **(assumption)**, taken from the signed terms.
- FR-25: Payoff amount = unpaid late fees + unpaid amounts of installments due today or earlier + unpaid principal of later installments. Markup of later installments is waived **(assumption)**. Markup already paid is not returned **(assumption)**.

**Ledger and access**
- FR-26: Ledger entries are only added. A correction is a new entry that points to the old one.
- FR-27: A store sees only its own contracts, payments and receipts. Customer identity is shared so that debt can be added up, and a store can open it only by exact national ID **(assumption)**. The customer reference cannot be guessed **(assumption)**.
- FR-28: National IDs are encrypted, masked in every response, never logged and never put in a URL. Duplicate checks use a keyed hash of the ID.
- FR-29: The system logs sign-in, customer lookup, decisions, referral reviews, contracts, payments and setting changes.

**API**
- FR-30: All endpoints are under `/api/v1` and accept and return JSON. Images are uploaded as files.
- FR-31: Every endpoint except login needs a Sanctum token. Staff tokens last 12 hours **(assumption)**. Store system tokens last until revoked **(assumption)**.
- FR-32: Money fields are integer piastres. Dates use ISO 8601. The client does the display formatting.
- FR-33: Errors use one shape: a code, a message and field errors. Statuses: 401, 403, 404, 409, 422, 429.
- FR-34: Login, customer lookup and code requests are rate limited **(assumption)**.
- FR-35: A change that breaks existing clients needs a new API version.

## 6. Non-goals (V1)

- Any web screen, including cashier, admin and dashboard screens
- The React app
- Machine learning and drift report
- Full customer app or any customer login
- API v2
- Real money, real SMS or a real credit bureau
- Product catalogue and stock **(assumption)**
- Returns, cancellations and refunds **(assumption)**
- An endpoint to reverse a wrong payment **(assumption)**
- Online or card payments **(assumption)**
- Arabic messages **(assumption)**

## 7. Design considerations

There are no screens, so this section is about the API as the React developer sees it.

- One sale is a clear sequence: lookup, preview, decision, terms, code, contract.
- Responses carry everything a screen needs, so the client does no money calculations.
- Reason and error codes are stable. Messages may change.
- The API can only record the terms it returned. The React app must show all of them to the customer before signing.
- The client keeps entered data if the connection drops, and retries with the same idempotency key.

## 8. Technical considerations

- Laravel 13, PHP 8.3 or later, MySQL, Sanctum.
- Decision rules live in one versioned place, apart from controllers.
- The mock bureau sits behind an interface, with test IDs that force each answer **(assumption)**.
- Signing and payments use database transactions and row locks. Signing locks the customer.
- Late fees and default status run in a daily job that is safe to run twice.
- The application clock can be set in tests to check due dates, grace and default.
- The signature image is kept in private storage.
- Cross-origin requests are allowed only from configured origins **(assumption)**.
- This PRD states no legal requirements. A real launch would need legal review, including FRA rules.

## 9. Release plan

| Weeks | Work | Stories |
|---|---|---|
| 1 | Tokens, roles, error format, stores, settings | US-001 to US-003 |
| 2 | Customers and schedule calculation | US-004 to US-006 |
| 3 | Rules engine and mock bureau | US-007, US-008 |
| 4 | Terms, code, signature, contract, ledger | US-009 to US-012, US-017 |
| 5 | Payments, late fees, early payoff | US-013 to US-016 |
| 6 | Referrals, risk figures, demo data | US-018, US-019, US-022 |
| 7 | Store system token, API description | US-020, US-021 |
| 8 | Load test, fixes, demo, spare time | All |

First release = P0 (end of week 5). If time runs short, cut in this order: US-020, US-019. **(assumption)**

## 10. Risks

| Risk | Effect | Response |
|---|---|---|
| One builder, 8 weeks | P1 work slips | P0 first, fixed cut order, week 8 partly spare |
| No screens to show | The portfolio demo is harder to follow | HTTP collection that runs a full sale, and the API description |
| The API does not fit the React app | Rework later | API description, one full sale sequence, versioning |
| The client hides part of the terms | Customer signs without seeing the full cost | The API returns all terms together; the React app must show them |
| A stolen token | Someone acts as a cashier or store | Short staff tokens, revoke, rate limits, logs |
| The mock SMS inbox is reachable in production | Anyone can read signing codes | The endpoint does not exist in production; test this |
| Money rounding or allocation errors | Wrong balances | One calculation module, tests on many values, ledger balance check |
| The lower limit or refusal hints at debt elsewhere | A store learns something about other stores' data | Return only result and reason; never other contracts or totals |
| Cashier can look up any national ID | Privacy misuse | Exact match only, rate limit, log every lookup |
| No down payment and self-declared income | Weak decisions | Accepted for a mock system; affordability cap and bureau check |
| Parallel requests | Duplicates or limit exceeded | Database unique rules, locks, parallel tests |
| No way to reverse or cancel | A cashier mistake cannot be undone through the API | Ledger supports correction entries; decide on an endpoint (question 3) |

## 11. Open questions

1. What markup rates should the demo use? Suggested: 12%, 24% and 36% for 6, 12 and 18 months **(assumption)**.
2. Should API messages be in Arabic for V1?
3. Do you need cancellation, return or payment reversal in V1?
4. Should the terms tell the customer that their debt at other stores is checked?
5. Should the cashier record proof of income, or is the typed value enough? V1 assumes typed **(assumption)**.
