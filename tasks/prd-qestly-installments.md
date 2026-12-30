# PRD: Qestly, Installments for Electronics Stores

Status: Draft. Items marked **(assumption)** need confirmation.
Builder: one person, about 8 weeks, portfolio project. No real money.

## 1. Overview and problem

Qestly is a Buy Now, Pay Later system for electronics stores in Egypt. Stores sell on 6, 12 or 18 month installments. The cashier gets a credit decision at the counter, the customer sees the full cost before signing, and every payment is tracked.

**Problem**
- Stores lose sales when approval is slow or manual.
- Customers do not always see the total cost, or why they were refused.
- Customers can take on more debt than they can pay by buying at several stores.
- Risk staff cannot easily explain past decisions or follow late payments.

**Decisions already made**
- Markup is a flat rate on the financed amount, set by the admin for each duration.
- No down payment is required.
- The customer confirms with a signature on the tablet and a one-time code (mocked).
- Debt at all stores counts in a decision. A store never sees another store's contracts.

## 2. Users

| User | What they do | Data they can see |
|---|---|---|
| Cashier | Finds customers, creates contracts, takes payments | Own store only |
| Customer | Reviews terms, signs, pays at the counter. No login in V1 | What the cashier shows them, and receipts |
| Risk officer | Reviews referrals, follows risk | All stores **(assumption)** |
| Admin | Manages stores, users, rates and fees | All stores **(assumption)** |

## 3. Goals and success metrics

All targets must pass before the demo at the end of week 8.

| Goal | Target | Measured by |
|---|---|---|
| Fast decision | 95% of decisions under 2 s with 20 requests at the same time and 10,000 contracts in the database **(assumption)** | Load test with the mock bureau answering normally |
| Fast approval at the counter | Existing customer: lookup to decision on screen in under 1 minute (start and end points are an **(assumption)**) | Timed walkthrough |
| Fast sale | Existing customer: lookup to signed contract, including code and signature, in under 3 minutes | Timed walkthrough |
| Exact money | Installments add up to the total, to the piastre | Automated tests over many prices, rates and durations |
| Explainable | 100% of decisions store inputs, reason codes and rules version | Automated tests |
| No duplicates | Zero duplicate contracts, payments or late fees | Automated tests, including parallel requests |
| Store isolation | No screen or API call returns another store's contracts | Automated tests for every endpoint |
| ID protection | No plain national ID in the database or logs | Automated test and manual check |

## 4. User stories

P0 = must have for the first release. P1 = should have. Each story fits one work session. Every story with a screen also needs: **checked in a browser at tablet size**.

### P0

**US-001: Sign in with a role**
As a staff member, I want to sign in so that I only see what my role allows.
- [ ] Roles are cashier, risk officer and admin; a cashier belongs to exactly one store
- [ ] A user opening a page their role does not allow gets a 403
- [ ] A deactivated user cannot sign in

**US-002: Manage stores and users**
As an admin, I want to create stores and staff accounts so that stores can start selling.
- [ ] Admin can create and deactivate stores and users
- [ ] Users of a deactivated store cannot sign in

**US-003: Set rates and late fee**
As an admin, I want to set markup rates and the late fee so that new sales use them.
- [ ] One rate for each of 6, 12 and 18 months, and one late fee amount
- [ ] A change applies to new previews only; signed contracts keep their values
- [ ] Each change records who made it and when

**US-004: Find a customer**
As a cashier, I want to find a customer by mock national ID so that I can start a sale.
- [ ] An exact 14-digit ID returns name, masked ID and this store's contracts
- [ ] Contracts and balances from other stores are not shown
- [ ] There is no partial search and no customer list across stores
- [ ] An unknown ID offers registration

**US-005: Register a customer**
As a cashier, I want to register a new customer so that they can apply.
- [ ] Requires name, national ID, birth date, phone and monthly income
- [ ] A second customer with the same national ID is rejected
- [ ] The ID is stored encrypted and shown masked (last 4 digits)

**US-006: Preview a plan**
As a cashier, I want to enter a product, price and duration so that the customer sees the cost.
- [ ] Offers 6, 12 and 18 months; down payment is optional and starts at 0
- [ ] Shows price, down payment, financed amount, rate, markup, total and every installment with its due date
- [ ] Price 10,000.00, no down payment, 12 months at 24% shows total 12,400.00, 11 x 1,033.33 and 1 x 1,033.37

**US-007: Get a credit decision**
As a cashier, I want an instant decision so that the customer does not wait.
- [ ] Returns approve, approve_lower, refer or decline with at least one reason code
- [ ] Stores inputs, rules version, reason codes and time
- [ ] Each rule in FR-12 has a test at its boundary
- [ ] A bureau timeout returns refer

**US-008: Explain the result at the counter**
As a cashier, I want a clear result so that I can tell the customer what happens next.
- [ ] Each reason code has a short plain message
- [ ] approve_lower shows the highest financed amount allowed and the down payment needed for this price
- [ ] Accepting that down payment creates a new preview and decision
- [ ] No result shows another store's contracts or amounts

**US-009: Show the terms**
As a customer, I want to see the full cost and rules before signing so that I know what I owe.
- [ ] One screen shows the US-006 figures, late fee amount, grace period and early payoff rule
- [ ] An exact copy of what was shown is saved with a timestamp

**US-010: Confirm with a one-time code**
As a customer, I want to confirm with a code sent to my phone so that nobody signs for me.
- [ ] A 6-digit code appears in a mock SMS inbox (no real SMS)
- [ ] It expires after 5 minutes and allows 3 wrong tries **(assumption)**
- [ ] A new code cancels the old one

**US-011: Sign and create the contract**
As a customer, I want to sign on the tablet so that the purchase is completed.
- [ ] Needs both a correct code and a drawn signature
- [ ] Creates the contract, schedule and ledger entries together, or nothing
- [ ] The saved terms cannot be changed or deleted by any role
- [ ] Sending the same request twice creates one contract
- [ ] Two sales at the same moment cannot put a customer over their limit

**US-012: View a contract**
As a cashier, I want to open a contract so that I can answer the customer's questions.
- [ ] Shows the saved terms, schedule, status, payments and amount overdue
- [ ] A cashier from another store gets "not found"

**US-013: Record a payment**
As a cashier, I want to record a full or partial payment so that the balance goes down.
- [ ] Money is applied as in FR-22 and a receipt is issued
- [ ] A payment of zero, or above the payoff amount, is rejected
- [ ] When nothing is left to pay, the contract becomes settled

**US-014: Make payments safe to repeat**
As a cashier, I want a retried payment to count once so that the customer is not charged twice.
- [ ] Repeating a request with the same idempotency key returns the first receipt
- [ ] The same key with different data is rejected
- [ ] Two parallel requests with one key record one payment

**US-015: Charge late fees**
As a store, I want late installments charged once so that fees are fair and correct.
- [ ] An installment still unpaid after the 5-day grace period gets one fee
- [ ] Running the job twice, or after missed days, never adds a second fee
- [ ] An installment paid within the grace period gets no fee, even if the job runs later

**US-016: Pay off early**
As a customer, I want to close my contract early so that I avoid future markup.
- [ ] Shows the payoff amount and waived markup before confirming
- [ ] Payment of that amount settles the contract and records the waiver
- [ ] The amount matches FR-25 in tests before, on and after a due date

**US-017: Keep a ledger**
As an admin, I want every money event recorded so that balances can be checked.
- [ ] Contract, markup, late fee, payment and waiver each create entries
- [ ] Entries cannot be edited or deleted
- [ ] For every contract, the ledger balance equals the unpaid schedule plus unpaid fees

### P1

**US-018: Review referrals**
As a risk officer, I want to approve or decline referred applications so that unclear cases get a decision.
- [ ] A list shows open referrals with reason codes and the customer's total exposure
- [ ] A note is required; reviewer and time are logged
- [ ] An officer cannot approve above the affordability cap **(assumption)**
- [ ] An approval expires after 7 days **(assumption)**

**US-019: See the risk dashboard**
As a risk officer, I want to see key figures so that I can spot problems.
- [ ] Shows approval rate, overdue contracts and amount, and default rate by origination month
- [ ] Figures match a known set of test data

**US-020: Check a decision through the API**
As a store system, I want to request a decision so that I can use Qestly from my own software.
- [ ] `POST /api/v1/decisions` uses the same rules as the screen
- [ ] A missing or wrong store token gets 401; invalid input gets 422

**US-021: Create a contract through the API**
As a store system, I want to create a contract so that the sale finishes in my software.
- [ ] Needs a valid decision, the one-time code and a signature image
- [ ] Requires an idempotency key
- [ ] A request example is documented for each endpoint

**US-022: Load demo data**
As the builder, I want sample data so that the demo and dashboard look real.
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
- FR-7: The down payment is paid at the counter and shown on the receipt. It is not part of the installments.
- FR-8: There are no fees other than markup and late fees **(assumption)**.
- FR-9: The cashier types the product name and price. There is no product catalogue **(assumption)**.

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
- FR-17: The contract stores a copy of the terms shown, the signature, the code confirmation time, the cashier, the store and a hash of the copy.
- FR-18: A contract is active, settled or defaulted. It is defaulted when an installment is 90 days past due **(assumption)**, and stays so until fully paid **(assumption)**.

**Payments and fees**
- FR-19: Payments are cash, recorded by a cashier of the store that sold the contract **(assumption)**.
- FR-20: Every payment and contract request carries an idempotency key, unique per store.
- FR-21: A payment may not be above the current payoff amount.
- FR-22: Apply a payment to unpaid late fees first (oldest first), then installments oldest first, including future ones. Inside an installment, markup before principal **(assumption)**.
- FR-23: An installment with an unpaid amount at the end of the 5th day after its due date **(assumption)** gets one late fee. The database allows only one per installment.
- FR-24: The late fee is a fixed amount, for example EGP 50 **(assumption)**, taken from the signed terms.
- FR-25: Payoff amount = unpaid late fees + unpaid amounts of installments due today or earlier + unpaid principal of later installments. Markup of later installments is waived **(assumption)**. Markup already paid is not returned **(assumption)**.

**Ledger, access and API**
- FR-26: Ledger entries are only added. A correction is a new entry that points to the old one.
- FR-27: A store sees only its own contracts, payments and receipts. Customer identity is shared so that debt can be added up, and a store can open it only by exact national ID **(assumption)**.
- FR-28: National IDs are encrypted, masked on every screen and API response, and never logged. Duplicate checks use a keyed hash of the ID.
- FR-29: The system logs sign-in, customer lookup, decisions, referral reviews, contracts, payments and setting changes.
- FR-30: The store API is under `/api/v1`, uses one token per store and returns errors in one format **(assumption)**.

## 6. Non-goals (V1)

- Machine learning and drift report
- Full customer app or any customer login
- API v2
- Real money, real SMS or a real credit bureau
- Product catalogue and stock **(assumption)**
- Returns, cancellations and refunds **(assumption)**
- A screen to reverse a wrong payment **(assumption)**
- Online or card payments **(assumption)**
- Arabic interface **(assumption)**

## 7. Design considerations

- Cashier screens are designed for a tablet, with large touch targets.
- One sale is a clear sequence: customer, plan, decision, terms, code, signature.
- The terms screen is made to be turned toward the customer. Total cost is the largest figure.
- Money always shows as EGP with two decimals.
- Buttons that create money events are disabled while sending.
- Entered data stays on screen if the connection drops.

## 8. Technical considerations

- Laravel 13, PHP 8.3 or later, MySQL.
- Decision rules live in one versioned place, apart from controllers, used by both screen and API.
- The mock bureau sits behind an interface, with test IDs that force each answer **(assumption)**.
- Signing and payments use database transactions and row locks. Signing locks the customer.
- Late fees and default status run in a daily job that is safe to run twice.
- The application clock can be set in tests to check due dates, grace and default.
- The signature image is kept in private storage.
- This PRD states no legal requirements. A real launch would need legal review, including FRA rules.

## 9. Release plan

| Weeks | Work | Stories |
|---|---|---|
| 1 | Sign-in, roles, stores, settings | US-001 to US-003 |
| 2 | Customers and schedule calculation | US-004 to US-006 |
| 3 | Rules engine and mock bureau | US-007, US-008 |
| 4 | Terms, code, signature, contract, ledger | US-009 to US-012, US-017 |
| 5 | Payments, late fees, early payoff | US-013 to US-016 |
| 6 | Referrals, dashboard, demo data | US-018, US-019, US-022 |
| 7 | Store API | US-020, US-021 |
| 8 | Load test, fixes, demo, spare time | All |

First release = P0 (end of week 5). If time runs short, cut in this order: US-021, US-020, US-019. **(assumption)**

## 10. Risks

| Risk | Effect | Response |
|---|---|---|
| One builder, 8 weeks | P1 work slips | P0 first, fixed cut order, week 8 partly spare |
| Money rounding or allocation errors | Wrong balances | One calculation module, tests on many values, ledger balance check |
| The lower limit or refusal hints at debt elsewhere | A store learns something about other stores' data | Show only result and reason; never other contracts or totals |
| Cashier can look up any national ID | Privacy misuse | Exact match only, log every lookup |
| No down payment and self-declared income | Weak decisions | Accepted for a mock system; affordability cap and bureau check |
| Parallel requests | Duplicates or limit exceeded | Database unique rules, locks, parallel tests |
| No way to reverse or cancel | A cashier mistake cannot be fixed on screen | Ledger supports correction entries; decide on a screen (question 3) |

## 11. Open questions

1. What markup rates should the demo use? Suggested: 12%, 24% and 36% for 6, 12 and 18 months **(assumption)**.
2. Should the terms and cashier screens be in Arabic for V1?
3. Do you need cancellation, return or payment reversal in V1?
4. Should the terms tell the customer that their debt at other stores is checked?
5. Should the cashier record proof of income, or is the typed value enough? V1 assumes typed **(assumption)**.
