<!--
Sync Impact Report (remove before committing)
- Version change: unfilled template -> 1.0.0 (first adoption)
- Principles added:
  I. Money Is Integer Piastres
  II. Every Business Rule Has a Test
  III. Money Events Are Idempotent
  IV. The Ledger Is Append-Only
  V. National IDs Are Encrypted and Masked
  VI. Each Store Sees Only Its Own Contracts
  VII. Keep It Simple
- Sections added: Technical Constraints; Development Workflow and Quality Gates
- Removed sections: none
- Source: tasks/prd-qestly-installments.md
- Follow-up TODOs: none
-->

# Qestly Constitution

Qestly is a Laravel system for selling electronics on installments, built by one person.
Product behaviour is defined in `tasks/prd-qestly-installments.md`.

## Core Principles

### I. Money Is Integer Piastres

- All money MUST be stored, calculated and passed around as integer piastres. Rates MUST be
  integers in basis points.
- Floating point MUST NOT be used for money. Conversion to EGP happens only for display and
  input parsing.
- Every rounding step MUST have a stated rule. A schedule MUST add up to its total exactly, with
  remainders on the last installment.

Rationale: one lost piastre makes the schedule, the ledger and the signed terms disagree.

### II. Every Business Rule Has a Test (NON-NEGOTIABLE)

- Every rule that affects money, a credit decision, a contract status or access to data MUST have
  an automated test. Code that adds or changes such a rule is not done without it.
- Rules with thresholds (age, affordability cap, grace period, default, expiry) MUST be tested at
  the boundary.
- A bug fix MUST include a test that fails without the fix.

Rationale: with no second reviewer, tests are the check on correctness.

### III. Money Events Are Idempotent

- Every request that records a payment or creates a contract MUST carry an idempotency key,
  unique per store. Repeating it MUST return the first result. The same key with different data
  MUST be rejected.
- Scheduled jobs MUST be safe to run twice. An installment MUST get at most one late fee.
- These guarantees MUST be enforced by database unique constraints and transactions, not only by
  application checks or disabled buttons.

Rationale: retries and double taps are normal at a counter and must not charge anyone twice.

### IV. The Ledger Is Append-Only

- Ledger entries MUST NOT be updated or deleted, by any role, job or fix script.
- A correction MUST be a new entry that points to the entry it corrects.
- A money event and its ledger entries MUST be written in one database transaction.
- For every contract, the ledger balance MUST equal the unpaid schedule plus unpaid late fees.
- The saved copy of signed terms MUST NOT be changed or deleted either.

Rationale: balances and past decisions have to be explainable later.

### V. National IDs Are Encrypted and Masked

- National IDs MUST be encrypted at rest. Lookup and duplicate checks MUST use a keyed hash.
- Every screen and API response MUST show only the last 4 digits.
- National IDs MUST NOT appear in logs, error messages, URLs or committed files.
- Only mock national IDs are used.

Rationale: the ID is the most sensitive value in the system.

### VI. Each Store Sees Only Its Own Contracts

- A cashier or store API token MUST NOT be able to read or change another store's contracts,
  payments or receipts. Such a request MUST get "not found".
- Scoping MUST be enforced on the server for every screen and endpoint, with a test for each.
- Credit rules MAY use a customer's debt at all stores, but the store MUST receive only the
  result, reason codes and allowed amount, never another store's contracts or totals.
- Risk officers and admins see all stores. A store opens a customer only by exact national ID.

Rationale: stores share a risk check, not their business.

### VII. Keep It Simple

- Use Laravel's built-in features before adding a package or writing your own layer.
- New abstractions MUST serve a present need. An interface is justified by a second
  implementation or a test double, such as the mock credit bureau.
- One application and one database. No microservices or event sourcing.
- Work outside the PRD MUST NOT start until the PRD is changed to include it.

Rationale: one builder and about 8 weeks. Every extra layer has to be built and maintained alone.

## Technical Constraints

- Laravel 13, PHP 8.3 or later, MySQL.
- Tests that depend on row locks or parallel requests MUST run against MySQL.
- Business rules MUST live outside controllers, so the screens and the API `/api/v1` share them.
- Decision rules MUST be versioned, and every decision MUST store its inputs, reason codes and
  rules version.
- Dates for schedules and late fees use Cairo time.
- No real money, SMS or credit bureau.

## Development Workflow and Quality Gates

- Work in small steps, one user story at a time, P0 before P1.
- Before a story is done: tests pass, `vendor/bin/pint` has run, and any screen is checked in a
  browser at tablet size.
- Before merging to `main`, review your own diff against the principles above.

## Governance

- This constitution overrides other project practices. The PRD defines what to build; this
  document defines rules the build must follow. If they conflict, fix one before coding.
- Every feature plan MUST check itself against these principles. An exception MUST be written in
  the plan with its reason and the simpler option that was rejected. Principle II allows none.
- Amendments are made by editing this file, with a version bump and date: MAJOR for removing or
  redefining a principle, MINOR for adding a principle or section, PATCH for wording.

**Version**: 1.0.0 | **Ratified**: 2026-12-30 | **Last Amended**: 2026-12-30
