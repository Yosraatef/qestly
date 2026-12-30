# Feature Specification: Staff Sign-In and Customer Lookup and Registration

**Feature Branch**: `001-staff-auth-customers`

**Created**: 2026-12-30

**Status**: Draft

**Input**: User description: "US-001 (staff login, logout, token expiry and revocation) and the customer lookup and registration story from tasks/prd-qestly-installments.md. Only these two. No credit decision or contracts yet."

**Source**: PRD stories US-001, US-004 and US-005.

## User Scenarios & Testing *(mandatory)*

Qestly has no screens. "Staff member does X" means they do it through a client application.

### User Story 1 - Sign in and act within a role (Priority: P1)

A staff member signs in with their email and password and receives an access pass (token). They
use it for later requests, which allow only what their role allows.

**Why this priority**: Nothing else can be used safely without knowing who is asking.

**Independent Test**: Sign in with a prepared account of each role and confirm who the system says
they are and what they are refused.

**Acceptance Scenarios**:

1. **Given** an active cashier, **When** they sign in with correct details, **Then** they receive
   a token, their role and their store.
2. **Given** an active risk officer or admin, **When** they sign in, **Then** they receive a token
   and their role, with no store.
3. **Given** a wrong password or unknown email, **When** someone signs in, **Then** they are
   refused with the same message in both cases.
4. **Given** a deactivated account, **When** its owner signs in with correct details, **Then**
   they are refused and no token is issued.
5. **Given** 5 failed attempts for one email from one source within a minute, **When** another
   attempt is made, **Then** it is refused as "too many attempts".
6. **Given** a signed-in admin or risk officer, **When** they try to find or register a customer,
   **Then** they are refused as "not allowed".

---

### User Story 2 - Access ends when it should (Priority: P2)

A token stops working when the staff member signs out, when it expires, or when the account is
deactivated.

**Why this priority**: A lost or shared counter device must not give lasting access.

**Independent Test**: Sign in, then sign out, move time forward, or deactivate the account, and
confirm the token is refused.

**Acceptance Scenarios**:

1. **Given** a signed-in staff member, **When** they sign out, **Then** that token is refused
   from then on.
2. **Given** a staff member signed in on two devices, **When** they sign out on one, **Then** the
   other stays signed in.
3. **Given** a token issued 12 hours ago or more, **When** it is used, **Then** it is refused.
4. **Given** a signed-in staff member, **When** their account is deactivated, **Then** their next
   request is refused.
5. **Given** no token, or a made-up one, **When** any action other than sign-in is requested,
   **Then** it is refused as "not signed in".

---

### User Story 3 - Find a customer (Priority: P3)

A cashier enters a customer's full mock national ID to check whether the customer is known.

**Why this priority**: It is the first step of every sale.

**Independent Test**: With prepared customers, look up a known and an unknown ID.

**Acceptance Scenarios**:

1. **Given** a registered customer, **When** a cashier looks up the exact ID, **Then** they see a
   customer reference, name, masked ID and this store's contracts (an empty list in this feature).
2. **Given** a customer registered at another store, **When** a cashier looks up the exact ID,
   **Then** they see the same reference, name and masked ID, and nothing about the other store.
3. **Given** an unknown ID, **When** it is looked up, **Then** the result is "not found".
4. **Given** an ID that is not exactly 14 digits, **When** it is looked up, **Then** the input is
   refused as invalid.

---

### User Story 4 - Register a new customer (Priority: P4)

A cashier registers a customer who was not found.

**Why this priority**: New customers cannot buy without it. It follows lookup in the sale.

**Independent Test**: Register a new customer, then find them by their ID.

**Acceptance Scenarios**:

1. **Given** an unknown ID, **When** a cashier submits name, national ID, birth date, phone and
   monthly income, **Then** the customer is created and returned with the ID masked.
2. **Given** a registered ID, **When** anyone registers it again, **Then** it is refused and the
   existing record is unchanged.
3. **Given** a missing or invalid field, **When** registration is submitted, **Then** it is
   refused, each bad field is named, and nothing is saved.

---

### Edge Cases

- Two cashiers register the same ID at the same moment: exactly one record is created.
- A customer under 21 can be registered. Age is judged later by the credit decision.
- A refusal or error message never repeats the national ID that was sent.
- A birth date in the future, or an income of zero or less, is invalid.
- A token expires between lookup and registration: registration is refused and nothing is saved.

## Requirements *(mandatory)*

### Functional Requirements

**Access**

- **FR-001**: System MUST let active staff sign in with email and password and receive a token.
- **FR-002**: System MUST give each account one role: cashier, risk officer or admin. A cashier
  MUST belong to exactly one store.
- **FR-003**: System MUST refuse every action except sign-in without a valid token.
- **FR-004**: System MUST refuse an action the signed-in role is not allowed to do.
- **FR-005**: Staff MUST be able to sign out, which ends only the token used.
- **FR-006**: Tokens MUST expire 12 hours after sign-in, whether or not they are in use.
- **FR-007**: A deactivated account MUST NOT sign in, and its existing tokens MUST stop working.
- **FR-008**: System MUST limit failed sign-ins to 5 per minute for one email from one source.

**Customers**

- **FR-009**: Only cashiers MUST be able to look up and register customers.
- **FR-010**: Lookup MUST match the full 14-digit ID exactly. There MUST be no partial search and
  no way to list customers.
- **FR-011**: System MUST keep one record per national ID, shared by all stores.
- **FR-012**: Each customer MUST have a reference that cannot be guessed from other references.
- **FR-013**: Registration MUST require name, national ID (14 digits), birth date (in the past),
  phone (11 digits starting with 01) and monthly income (above zero, in whole piastres).
- **FR-014**: National IDs MUST be stored encrypted, returned with only the last 4 digits, and
  never written to logs, error messages or request addresses.
- **FR-015**: System MUST limit customer lookups to 30 per minute for one staff account.

**Audit**

- **FR-016**: System MUST record successful and failed sign-ins, sign-outs, customer lookups
  (found or not) and registrations, with who, which store and when.

### Key Entities

- **Store**: a shop that sells on installments. Has a name and its cashiers.
- **Staff account**: name, email, password, role, active or deactivated, and store (cashiers).
- **Access token**: belongs to one staff account, with an expiry time, and can be revoked.
- **Customer**: reference, name, national ID, birth date, phone, monthly income, and the store
  and cashier that registered them.
- **Audit record**: who did what, at which store and when. Holds no national ID.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: In all tests, 100% of requests with no, expired or revoked access are refused.
- **SC-002**: In all tests, every role is refused every action it is not allowed to do.
- **SC-003**: No full national ID appears in stored data, logs or responses.
- **SC-004**: 95% of sign-ins, lookups and registrations finish in under 1 second with 20
  requests at the same time.
- **SC-005**: Registering the same ID any number of times, including at once, leaves one record.
- **SC-006**: No lookup returns information about another store's activity.

## Assumptions

- Staff accounts and stores already exist as prepared data. Creating and deactivating them
  (US-002), including what deactivating a store does, is a separate feature.
- Staff sign in with email and password. There is no password reset or second factor.
- The limits in FR-008 and FR-015, the phone format and the speed target in SC-004 are
  assumptions not fixed by the PRD.
- A staff member may hold several tokens at once.
- Editing a customer's details is not included. The PRD has no story for it.
- National IDs are mock values. Only the length and digits are checked.
- Credit decisions, plans, contracts and store system tokens (US-020) are out of scope.
- The interface is the versioned JSON API set by the PRD and constitution. Paths and response
  codes are settled in planning.
