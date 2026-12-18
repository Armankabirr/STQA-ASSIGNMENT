# System Testing Report
**Course:** STQA (CSE 4495)
**Section:** B
**Project:** Wallet-Lite API
**Submission date:** 18.12.2026
**TEAM:** B10

## Team Members

| No. | Name | Student ID |
|---|---|---|
| 1 | Arman Kabir | 0112230478 |
| 2 | Tasniya Khan | 011221522 |
| 3 | Anjon Biswas | 0112230365 |
| 4 | Md. Reza | 011221420 |



## 1. Test Plan

### 1.1 /auth/register

Choices and representative values:

| Choice | Values |
|---|---|
| Role | customer, agent, merchant, admin |
| Name | present, missing |
| Email | new, already used, missing |
| Phone | valid (starts 013 or 019), second digit 2, 10 digits, 12 digits, already used, missing |
| Password | 6 characters, 5 characters, missing |
| PIN | 5 digits, 4 digits, 6 digits, contains letters, number instead of string, missing |


| Choice 1: Role | Choice 2: Name | Choice 3: Email | Choice 4: Phone | Choice 5: Password | Choice 6: PIN | Expected Response | Expected Status |
|---|---|---|---|---|---|---|---|
| customer | Alice Rahman | alice@example.com | 01311111111 | pass123 | 12345 | User object with role customer, status active, kycStatus unverified, tier BASIC | 201 |
| agent | Rahim Uddin | rahim@example.com | 01911111111 | pass123 | 12345 | User object with role agent, status active, tier BASIC | 201 |
| merchant | Shop Ltd | shop@example.com | 01711111111 | pass123 | 12345 | User object with role merchant, status active, tier BASIC | 201 |
| admin | Alice Rahman | admin.try@example.com | 01311112222 | pass123 | 12345 | "role must be one of customer, agent, merchant" | 400 |
| customer | (missing) | alice2@example.com | 01311113333 | pass123 | 12345 | "name, email, phone, password, pin and role are required" | 400 |
| customer | Alice Rahman | alice@example.com (already registered) | 01311114444 | pass123 | 12345 | "Email already in use" | 409 |
| customer | Alice Rahman | new2@example.com | 01311111111 (already registered) | pass123 | 12345 | "Phone already in use" | 409 |
| customer | Alice Rahman | new3@example.com | 01211116666 | pass123 | 12345 | "phone must be a valid 11-digit Bangladeshi mobile number" | 400 |
| customer | Alice Rahman | new4@example.com | 0131111777 (10 digits) | pass123 | 12345 | "phone must be a valid 11-digit Bangladeshi mobile number" | 400 |
| customer | Alice Rahman | new5@example.com | 013111178889 (12 digits) | pass123 | 12345 | "phone must be a valid 11-digit Bangladeshi mobile number" | 400 |
| customer | Alice Rahman | new6@example.com | 01311116666 | abc12 (5 characters) | 12345 | "Password must be at least 6 characters long" | 400 |
| customer | Alice Rahman | new7@example.com | 01311117777 | pass123 | 1234 (4 digits) | "PIN must be exactly 5 digits" | 400 |
| customer | Alice Rahman | new8@example.com | 01311118888 | pass123 | 123456 (6 digits) | "PIN must be exactly 5 digits" | 400 |
| customer | Alice Rahman | new9@example.com | 01311119999 | pass123 | abcde (letters) | "PIN must be exactly 5 digits" | 400 |
| customer | Alice Rahman | new10@example.com | 01311110000 | pass123 | 12345 sent as a number, not a string | Confirm with the spec, which doesn't say whether a number is rejected | To confirm |

---
### 1.2 POST /auth/login

Choices and representative values:

| Choice | Values |
|---|---|
| Email | customer email , admin email, unknown email, missing |
| Password | correct for that account, wrong, missing |
| Account status | active, suspended (customers only, admins can't suspended) |

Before CIT there are 24 combinations (4 × 3 × 2). After CIT there are 12. Admin accounts can't be suspended, so the admin case is removed, leaving 11 cases.

| Choice 1: Email | Choice 2: Password | Choice 3: Account status | Expected Response | Expected Status |
|---|---|---|---|---|
| alice@example.com (customer) | pass123 (correct) | active | Token returned | 200 |
| suspended.customer@example.com (customer) | pass123 (correct) | suspended | Token returned, since suspended users can log in | 200 |
| alice@example.com (customer) | wrongpass (wrong) | active | "Invalid credentials" | 401 |
| suspended.customer@example.com (customer) | wrongpass (wrong) | suspended | "Invalid credentials" | 401 |
| alice@example.com (customer) | (missing) | active | "email and password are required" | 400 |
| admin@wallet.lab (admin) | admin123 (correct) | active | Token returned | 200 |
| admin@wallet.lab (admin) | wrongpass (wrong) | active | "Invalid credentials" | 401 |
| admin@wallet.lab (admin) | (missing) | active | "email and password are required" | 400 |
| nobody@example.com (unknown) | pass123 (correct) | not applicable | "Invalid credentials" | 401 |
| nobody@example.com (unknown) | wrongpass (wrong) | not applicable | "Invalid credentials" | 401 |
| (missing) | pass123 (correct) | active | "email and password are required" | 400 |
| alice@example.com (customer) | admin123 (admin's password) | active | "Invalid credentials" | 401 |

---
### 1.3 GET /me

Choices and representative values:

| Choice | Values |
|---|---|
| Token | none, active customer, admin, suspended customer, malformed |
| Account role | customer, admin |
| Account status | active, suspended |



| Choice 1: Token | Choice 2: Account role | Choice 3: Account status | Expected Response | Expected Status |
|---|---|---|---|---|
| Active customer token (alice@example.com) | customer | active | User object with id, name "Alice Rahman", email alice@example.com, role customer, status active, kycStatus unverified, tier BASIC | 200 |
| Admin token (admin@wallet.lab) | admin | active | User object with role admin and status active | 200 |
| Suspended customer token (suspended.customer@example.com) | customer | suspended | User object with status suspended | 200 |
| No Authorization header | not applicable | not applicable | "Missing token" | 401 |
| Malformed token (eyJbad.token) | not applicable | not applicable | Error message  | 401  |

---

### 1.4 POST /me/pin

Choices and representative values:

| Choice | Values |
|---|---|
| Token | none, customer, agent, merchant, admin |
| currentPin | correct, wrong, missing |
| newPin | valid, 4 digits, contains letters, missing, same as currentPin |
| Lockout counter | 0, 1, 2 wrong attempts, locked (3 consecutive wrong attempts) |



| Choice 1: Token | Choice 2: currentPin | Choice 3: newPin | Choice 4: Lockout counter | Expected Response | Expected Status |
|---|---|---|---|---|---|
| customerToken (pinuser.customer@example.com) | 12345 (correct) | 54321 (valid) | 0 | "pin changed" | 200 |
| agentToken (pinuser.agent@example.com) | 12345 (correct) | 54321 (valid) | 0 | "pin changed" | 200 |
| merchantToken (pinuser.merchant@example.com) | 12345 (correct) | 54321 (valid) | 0 | "pin changed" | 200 |
| No Authorization header | 12345 (correct) | 54321 (valid) | 0 | "Missing token" | 401 |
| adminToken (admin@wallet.lab) | 12345 (correct) | 54321 (valid) | not applicable | "Admin accounts do not have a PIN" | 403 |
| customerToken | (missing) | 54321 (valid) | 0 | "currentPin and newPin are required" | 400 |
| customerToken | 12345 (correct) | (missing) | 0 | "currentPin and newPin are required" | 400 |
| customerToken | 12345 (correct) | 1234 (4 digits) | 0 | "PIN must be exactly 5 digits" | 400 |
| customerToken | 12345 (correct) | abcde (letters) | 0 | "PIN must be exactly 5 digits" | 400 |
| customerToken | 12345 (correct) | 12345 (same as currentPin) | 0 | "New PIN must be different from the current PIN" | 400 |
| customerToken | 99999 (wrong) | 54321 (valid) | 0 to 1 (first wrong attempt) | Wrong-PIN message (the spec doesn't define the text, so confirm) | 401 |
| customerToken (fresh user) | 99999 (wrong) three times in a row | 54321 (valid) | 0 to 3 (third wrong attempt locks) | Third attempt returns 401 (confirm against the spec) | 401 |
| customerToken (locked user) | 12345 (correct) | 54321 (valid) | locked | "PIN is locked. Try again later." | 403 |
| customerToken (fresh user) | 99999 (wrong) once, then 12345 (correct) | 54321 (valid) | 1 to cleared by correct PIN | "pin changed" | 200 |

---

### 1.5 POST /kyc

Choices and representative values:

| Choice | Values |
|---|---|
| Caller | none, merchant, admin, active customer, suspended customer |
| Current KYC status | unverified, rejected, submitted, verified |
| fullName | 1 character, 2 characters, 100 characters, 101 characters, missing |
| nidNumber | 10, 13, 17, 9, 11, 18 digits, letters, missing, NID used by a submitted account |
| dateOfBirth | normal date, exactly 18 years old today, one day under 18, wrong format, impossible date, missing |

All combinations: 5 × 4 × 5 × 9 × 6 = 5,400. Pairwise coverage on nidNumber × dateOfBirth gives 54 combinations. The other choices are covered by the cases below, where each case changes one choice from a valid baseline. 26 cases were executed.

| Choice 1: Caller | Choice 2: Current KYC status | Choice 3: fullName | Choice 4: nidNumber | Choice 5: dateOfBirth | Expected Response | Expected Status |
|---|---|---|---|---|---|---|
| Customer A (new user, customerAToken) | unverified | "Alice Rahman" | 1000000001 (10 digits) | 1999-05-20 | KYC submitted, status submitted | 201 |
| Customer B (rejected, customerBToken) | rejected | "Rahim Uddin" | 1000000002 (10 digits) | 1999-05-20 | Resubmitted, status submitted | 201 |
| Customer C (new user) | unverified | "Al" (2 characters) | 1000000003 (10 digits) | 1999-05-20 | KYC submitted | 201 |
| Customer D (new user) | unverified | 100-character name | 1000000004 (10 digits) | 1999-05-20 | KYC submitted, with the full 100-character fullName returned | 201 |
| Customer E (new user) | unverified | "A" (1 character) | 1000000005 (10 digits) | 1999-05-20 | Length error. The spec doesn't define this message, so confirm | 400 |
| Customer F (new user) | unverified | 101-character name | 1000000006 (10 digits) | 1999-05-20 | Length error. The spec doesn't define this message, so confirm | 400 |
| Customer G (new user) | unverified | (missing) | 1000000007 (10 digits) | 1999-05-20 | "fullName, nidNumber and dateOfBirth are required" | 400 |
| Customer H (new user) | unverified | "Alice Rahman" | 123456789 (9 digits) | 1999-05-20 | "nidNumber must be 10, 13 or 17 digits" | 400 |
| Customer H (new user) | unverified | "Alice Rahman" | 12345678901 (11 digits) | 1999-05-20 | "nidNumber must be 10, 13 or 17 digits" | 400 |
| Customer H (new user) | unverified | "Alice Rahman" | 123456789012345678 (18 digits) | 1999-05-20 | "nidNumber must be 10, 13 or 17 digits" | 400 |
| Customer H (new user) | unverified | "Alice Rahman" | 12345abcde (letters) | 1999-05-20 | "nidNumber must be 10, 13 or 17 digits" | 400 |
| Customer H (new user) | unverified | "Alice Rahman" | (missing) | 1999-05-20 | "fullName, nidNumber and dateOfBirth are required" | 400 |
| Customer I (new user) | unverified | "Alice Rahman" | 1000000001 (already used by Customer A's submission) | 1999-05-20 | "NID is already registered to another account" | 409 |
| Customer J (new user) | unverified | "Alice Rahman" | 1000000008 (10 digits) | 2008-12-18 (exactly 18 today) | KYC submitted | 201 |
| Customer K (new user) | unverified | "Alice Rahman" | 1000000009 (10 digits) | 2008-12-19 (one day under 18) | "You must be at least 18 years old" | 400 |
| Customer L (new user) | unverified | "Alice Rahman" | 1000000010 (10 digits) | 18-12-1999 (wrong format) | "dateOfBirth must be a valid date in YYYY-MM-DD format" | 400 |
| Customer M (new user) | unverified | "Alice Rahman" | 1000000011 (10 digits) | 2001-02-30 (impossible date) | "dateOfBirth must be a valid date in YYYY-MM-DD format" | 400 |
| Customer N (new user) | unverified | "Alice Rahman" | 1000000012 (10 digits) | (missing) | "fullName, nidNumber and dateOfBirth are required" | 400 |
| No token | not applicable | "Alice Rahman" | 1000000013 (10 digits) | 1999-05-20 | "Missing token" | 401 |
| Merchant (merchantToken) | not applicable | "Alice Rahman" | 1000000013 (10 digits) | 1999-05-20 | "Only customer accounts can submit KYC" | 403 |
| Admin (adminToken) | not applicable | "Alice Rahman" | 1000000013 (10 digits) | 1999-05-20 | "Only customer accounts can submit KYC" | 403 |
| Suspended customer (suspendedToken) | unverified | "Alice Rahman" | 1000000013 (10 digits) | 1999-05-20 | "Your account is suspended" | 403 |
| Customer A after its own submission | submitted | "Alice Rahman" | 1000000014 (10 digits) | 1999-05-20 | "KYC is already submitted and awaiting review" | 409 |
| Verified customer (customerVToken) | verified | "Alice Rahman" | 1000000015 (10 digits) | 1999-05-20 | "KYC is already verified" | 409 |

---

### 1.6 GET /kyc

Choices and representative values:

| Choice | Values |
|---|---|
| Choice 1: Caller | none, merchant, admin, customer |
| Choice 2: KYC state | no submission, submitted, rejected, resubmitted after rejection, verified |

| Choice 1 | Choice 2 | Preconditions | Expected Response | Expected Status |
|---|---|---|---|---|
| none | no submission | No token | Missing token | 401 |
| none | submitted | No token | Missing token | 401 |
| none | rejected | No token | Missing token | 401 |
| none | resubmitted | No token | Missing token | 401 |
| none | verified | No token | Missing token | 401 |
| merchant | no submission | Merchant logged in | Only customer accounts have KYC | 403 |
| merchant | submitted | Merchant logged in | Only customer accounts have KYC | 403 |
| merchant | rejected | Merchant logged in | Only customer accounts have KYC | 403 |
| merchant | resubmitted | Merchant logged in | Only customer accounts have KYC | 403 |
| merchant | verified | Merchant logged in | Only customer accounts have KYC | 403 |
| admin | no submission | Seeded admin logged in | Only customer accounts have KYC | 403 |
| admin | submitted | Seeded admin logged in | Only customer accounts have KYC | 403 |
| admin | rejected | Seeded admin logged in | Only customer accounts have KYC | 403 |
| admin | resubmitted | Seeded admin logged in | Only customer accounts have KYC | 403 |
| admin | verified | Seeded admin logged in | Only customer accounts have KYC | 403 |
| customer | no submission | Fresh customer, no submission | No KYC submission found | 404 |
| customer | submitted | Customer with submitted KYC | Status submitted | 200 |
| customer | rejected | Customer rejected, not resubmitted | Status rejected, rejectionReason set | 200 |
| customer | resubmitted | Customer rejected, then resubmitted | Latest submission returned | 200 |
| customer | verified | Customer with verified KYC | Status verified | 200 |

---

### 1.7 POST /transactions/cash-in

Choices and representative values:

| Choice | Values |
|---|---|
| Caller | none, customer, merchant, admin, agent |
| Agent float | enough for the amount, not enough (float 100) |
| Target phone | active customer, suspended customer, agent's phone, merchant's phone, unregistered phone, missing |
| Amount | missing, 0, -500, 1000.5, 999, 1000, 100100, above BASIC maximum balance, above FULL maximum balance, above float |
| PIN | correct, wrong, locked |
| Customer tier | BASIC, FULL (sets the maximum balance) |

| Choice 1: Caller | Choice 2: Agent float | Choice 3: Target | Choice 4: Amount | Choice 5: PIN | Choice 6: Tier | Preconditions | Expected Response | Expected Status |
|---|---|---|---|---|---|---|---|---|
| agent | enough | active customer | 1000 | correct | BASIC | Agent with enough float | Cash-in completed, commission 5 | 201 |
| agent | enough | active customer | 1000 | correct | FULL | Agent with enough float | Cash-in completed, commission 5 | 201 |
| agent | enough | active customer | 100100 | correct | BASIC | Agent with enough float | Cash-in completed, commission 501 | 201 |
| agent | enough | active customer | 100100 | correct | FULL | Agent with enough float | Cash-in completed, commission 501 | 201 |
| customer | enough | active customer | 1000 | correct | BASIC | Customer logged in | Only agent accounts can perform cash-in | 403 |
| merchant | enough | active customer | 1000 | correct | BASIC | Merchant logged in | Only agent accounts can perform cash-in | 403 |
| admin | enough | active customer | 1000 | correct | BASIC | Seeded admin logged in | Only agent accounts can perform cash-in | 403 |
| none | enough | active customer | 1000 | correct | BASIC | No token | Missing token | 401 |
| agent | not enough (100) | active customer | 1000 | correct | BASIC | Float below amount | Insufficient balance | 400 |
| agent | enough | suspended customer | 1000 | correct | BASIC | Customer suspended | Recipient account is suspended | 400 |
| agent | enough | agent's phone | 1000 | correct | n/a | None | Cash-in target must be a customer account | 400 |
| agent | enough | merchant's phone | 1000 | correct | n/a | None | Cash-in target must be a customer account | 400 |
| agent | enough | unregistered phone | 1000 | correct | n/a | None | Customer not found | 404 |
| agent | enough | missing | 1000 | correct | n/a | None | customerPhone, amount and pin are required | 400 |
| agent | enough | active customer | missing | correct | BASIC | None | customerPhone, amount and pin are required | 400 |
| agent | enough | active customer | 1000 | missing | BASIC | None | customerPhone, amount and pin are required | 400 |
| agent | enough | active customer | 0 | correct | BASIC | None | amount must be a positive integer (poisha) | 400 |
| agent | enough | active customer | -500 | correct | BASIC | None | amount must be a positive integer (poisha) | 400 |
| agent | enough | active customer | 1000.5 | correct | BASIC | None | amount must be a positive integer (poisha) | 400 |
| agent | enough | active customer | 999 | correct | BASIC | None | amount must be at least 1000 | 400 |
| agent | enough | active customer | above BASIC maximum | correct | BASIC | Customer near BASIC maximum | Recipient wallet balance limit exceeded | 400 |
| agent | enough | active customer | above FULL maximum | correct | FULL | Customer near FULL maximum | Recipient wallet balance limit exceeded | 400 |
| agent | enough | active customer | 1000 | wrong | BASIC | Agent PIN 12345 | Incorrect PIN (not defined in spec) | 401 |
| agent | enough | active customer | 1000 | locked | BASIC | Three wrong attempts | PIN is locked. Try again later. | 403 |
| agent | enough | active customer | 1000 | correct | BASIC | Same Idempotency-Key, same body, after a success | Original result replayed, Idempotent-Replayed: true, no second debit | 201 |
| agent | enough | active customer (different from first) | 5500 | correct | BASIC | Same Idempotency-Key, different body | Key reuse error | 409 |

---

### 1.8 POST /transactions/send

Choices:

| Choice | Values |
|---|---|
| 1. Caller | none, agent, merchant, admin, BASIC customer, FULL customer, suspended customer |
| 2. Recipient | active customer, sender's own phone, agent, merchant, suspended customer, unregistered phone, missing |
| 3. Amount | missing, 0, 100.5, 999, 1000 (fee hits 500 minimum), 50000, 150050 (fee 1501), 250000 (fee hits 2500 maximum), 300000 (fee capped at 2500), 500001 (over BASIC per-transaction limit) |
| 4. PIN | correct, wrong, locked |
| 5. Idempotency-Key | missing, new, same key with same body, same key with different body |
| 6. Balance | enough for amount plus fee, not enough |
| 7. Usage and recipient balance | under daily and monthly limits, over daily limit, over monthly limit, recipient under maximum, recipient over maximum |
| 8. Reference | missing, 100 characters, 101 characters |



| Choice 1: Caller | Choice 2: Recipient | Choice 3: Amount | Choice 4: PIN | Choice 5: Idempotency-Key | Choice 6: Balance | Choice 7: Usage / recipient balance | Choice 8: Reference | Expected Response | Expected Status |
|---|---|---|---|---|---|---|---|---|---|
| BASIC customer | active customer | 1000 | correct | new | enough | under limits | missing | Fee 500 | 201 |
| BASIC customer | active customer | 50000 | correct | new | enough | under limits | 100 characters | Fee 500 | 201 |
| BASIC customer | active customer | 150050 | correct | new | enough | under limits | missing | Fee 1501 | 201 |
| BASIC customer | active customer | 250000 | correct | new | enough | under limits | 100 characters | Fee 2500 | 201 |
| BASIC customer | active customer | 300000 | correct | new | enough | under limits | missing | Fee 2500 (capped) | 201 |
| FULL customer | active customer | 1000 | correct | new | enough | under limits | 100 characters | Fee 500 | 201 |
| FULL customer | active customer | 50000 | correct | new | enough | under limits | missing | Fee 500 | 201 |
| FULL customer | active customer | 150050 | correct | new | enough | under limits | 100 characters | Fee 1501 | 201 |
| FULL customer | active customer | 250000 | correct | new | enough | under limits | missing | Fee 2500 | 201 |
| FULL customer | active customer | 300000 | correct | new | enough | under limits | 100 characters | Fee 2500 | 201 |
| none | active customer | 1000 | correct | new | enough | under limits | missing | Missing token | 401 |
| agent | active customer | 1000 | correct | new | enough | under limits | missing | Only customer accounts can send money | 403 |
| merchant | active customer | 1000 | correct | new | enough | under limits | missing | Only customer accounts can send money | 403 |
| admin | active customer | 1000 | correct | new | enough | under limits | missing | Only customer accounts can send money | 403 |
| suspended customer | active customer | 1000 | correct | new | enough | under limits | missing | Your account is suspended | 403 |
| BASIC customer | missing | 1000 | correct | new | enough | under limits | missing | recipientPhone, amount and pin are required | 400 |
| BASIC customer | active customer | missing | correct | new | enough | under limits | missing | recipientPhone, amount and pin are required | 400 |
| BASIC customer | active customer | 1000 | missing | new | enough | under limits | missing | recipientPhone, amount and pin are required | 400 |
| BASIC customer | active customer | 0 | correct | new | enough | under limits | missing | amount must be a positive integer (poisha) | 400 |
| BASIC customer | active customer | 100.5 | correct | new | enough | under limits | missing | amount must be a positive integer (poisha) | 400 |
| BASIC customer | active customer | 999 | correct | new | enough | under limits | missing | amount must be at least 1000 | 400 |
| BASIC customer | unregistered phone | 1000 | correct | new | enough | under limits | missing | Recipient not found | 404 |
| BASIC customer | sender's own phone | 1000 | correct | new | enough | under limits | missing | Cannot send money to yourself | 400 |
| BASIC customer | agent | 1000 | correct | new | enough | under limits | missing | Recipient must be a customer account | 400 |
| BASIC customer | merchant | 1000 | correct | new | enough | under limits | missing | Recipient must be a customer account | 400 |
| BASIC customer | suspended customer | 1000 | correct | new | enough | under limits | missing | Recipient account is suspended | 400 |
| BASIC customer | active customer | 1000 | wrong | new | enough | under limits | missing | Incorrect PIN (not defined in spec) | 401 |
| BASIC customer | active customer | 1000 | locked | new | enough | under limits | missing | PIN is locked. Try again later. | 403 |
| BASIC customer | active customer | 1000 | correct | new | not enough | under limits | missing | Insufficient balance | 400 |
| BASIC customer | active customer | 500001 | correct | new | enough | under limits | missing | Per-transaction limit exceeded | 400 |
| FULL customer | active customer | 500001 | correct | new | enough | under limits | missing | Should succeed (under FULL limit of 2,500,000) | 201 |
| BASIC customer | active customer | 1000 | correct | new | enough | over daily limit | missing | Daily limit exceeded (not defined in spec) | 400 |
| BASIC customer | active customer | 1000 | correct | new | enough | over monthly limit | missing | Monthly limit exceeded (not defined in spec) | 400 |
| BASIC customer | active customer | 1000 | correct | new | enough | recipient over maximum | missing | Recipient balance limit exceeded (not defined in spec) | 400 |
| BASIC customer | active customer | 1000 | correct | new | enough | under limits | 101 characters | reference must be at most 100 characters | 400 |
| BASIC customer | active customer | 1000 | correct | missing | enough | under limits | missing | Idempotency-Key header is required | 400 |
| BASIC customer | active customer | 1000 | correct | 7 characters | enough | under limits | missing | Idempotency-Key must be 8-64 characters | 400 |
| BASIC customer | active customer | 15500 (different from first) | correct | same key, different body | enough | under limits | missing | Key reuse error | 409 |
| BASIC customer | active customer | 1000 | correct | same key, same body | enough | under limits | missing | Original result replayed, Idempotent-Replayed: true, no second debit | 201 |

---

### 1.9 POST /transactions/cash-out

Choices:

| Choice | Values |
|---|---|
| 1. Caller and tier | none, agent, merchant, admin, BASIC customer, FULL customer, suspended customer |
| 2. Agent target | active agent, customer's phone, merchant's phone, suspended agent, unregistered phone, missing |
| 3. Amount | missing, 0, 100.5, 999, 1000, 100000, 100100, 400000, 500001, 2500001 |
| 4. PIN | correct, wrong, locked, missing |
| 5. Balance | enough for amount plus fee, not enough |
| 6. Usage | under limits, over daily limit, over monthly limit |



| Choice 1: Caller and tier | Choice 2: Agent target | Choice 3: Amount | Choice 4: PIN | Choice 5: Balance | Choice 6: Usage | Expected Response | Expected Status |
|---|---|---|---|---|---|---|---|
| BASIC customer | active agent | 1000 | correct | enough | under limits | Fee 1000, agent 700, customer debited 2000 | 201 |
| BASIC customer | active agent | 100000 | correct | enough | under limits | Fee 1500, agent 1050, customer debited 101500 | 201 |
| BASIC customer | active agent | 100100 | correct | enough | under limits | Fee 1502, agent 1051, customer debited 101602 | 201 |
| BASIC customer | active agent | 400000 | correct | enough | under limits | Fee 5000 (cap), agent 3500, customer debited 405000 | 201 |
| FULL customer | active agent | 1000 | correct | enough | under limits | Fee 1000, agent 700, customer debited 2000 | 201 |
| FULL customer | active agent | 100000 | correct | enough | under limits | Fee 1500, agent 1050, customer debited 101500 | 201 |
| FULL customer | active agent | 100100 | correct | enough | under limits | Fee 1502, agent 1051, customer debited 101602 | 201 |
| FULL customer | active agent | 400000 | correct | enough | under limits | Fee 5000 (cap), agent 3500, customer debited 405000 | 201 |
| none | active agent | 1000 | correct | enough | under limits | Missing token | 401 |
| agent | active agent | 1000 | correct | enough | under limits | Only customer accounts can cash out | 403 |
| merchant | active agent | 1000 | correct | enough | under limits | Only customer accounts can cash out | 403 |
| admin | active agent | 1000 | correct | enough | under limits | Only customer accounts can cash out | 403 |
| suspended customer | active agent | 1000 | correct | enough | under limits | Your account is suspended | 403 |
| BASIC customer | missing | 1000 | correct | enough | under limits | agentPhone, amount and pin are required | 400 |
| BASIC customer | active agent | missing | correct | enough | under limits | agentPhone, amount and pin are required | 400 |
| BASIC customer | active agent | 1000 | missing | enough | under limits | agentPhone, amount and pin are required | 400 |
| BASIC customer | active agent | 0 | correct | enough | under limits | amount must be a positive integer (poisha) | 400 |
| BASIC customer | active agent | 100.5 | correct | enough | under limits | amount must be a positive integer (poisha) | 400 |
| BASIC customer | active agent | 999 | correct | enough | under limits | amount must be at least 1000 | 400 |
| BASIC customer | unregistered phone | 1000 | correct | enough | under limits | Agent not found | 404 |
| BASIC customer | customer's phone | 1000 | correct | enough | under limits | Cash-out target must be an agent account | 400 |
| BASIC customer | merchant's phone | 1000 | correct | enough | under limits | Cash-out target must be an agent account | 400 |
| BASIC customer | suspended agent | 1000 | correct | enough | under limits | Recipient account is suspended | 400 |
| BASIC customer | active agent | 1000 | wrong | enough | under limits | Incorrect PIN  | 401 |
| BASIC customer | active agent | 1000 | locked | enough | under limits | PIN is locked. Try again later. | 403 |
| BASIC customer | active agent | 1000 | correct | not enough | under limits | Insufficient balance | 400 |
| BASIC customer | active agent | 500001 | correct | enough | under limits | Per-transaction limit exceeded | 400 |
| FULL customer | active agent | 2500001 | correct | enough | under limits | Per-transaction limit exceeded | 400 |
| BASIC customer | active agent | 1000 | correct | enough | over daily limit | Daily limit exceeded  | 400 |
| BASIC customer | active agent | 1000 | correct | enough | over monthly limit | Monthly limit exceeded  | 400 |

---

### 1.10 POST /transactions/merchant-payment

Choices:

| Choice | Values |
|---|---|
| 1. Caller and tier | none, agent, merchant, admin, BASIC customer, FULL customer, suspended customer |
| 2. Merchant target | active merchant, customer's phone, agent's phone, suspended merchant, unregistered phone, missing |
| 3. Amount | missing, 0, 100.5, 999, 1000, 10050, 100000, 1000000, 2000000 |
| 4. PIN | correct, wrong, locked, 4 digits |
| 5. Reference | missing, "Order #881" |
| 6. Balance | enough for amount, not enough |
| 7. Usage | under limits, over limits |

Idempotency-Key is left out, as for the other money-movement endpoints.

| Choice 1: Caller and tier | Choice 2: Merchant target | Choice 3: Amount | Choice 4: PIN | Choice 5: Reference | Choice 6: Balance | Choice 7: Usage | Expected Response | Expected Status |
|---|---|---|---|---|---|---|---|---|
| BASIC customer | active merchant | 1000 | correct | missing | enough | under limits | Fee 10, merchant +990, customer −1000 | 201 |
| BASIC customer | active merchant | 10050 | correct | Order #881 | enough | under limits | Fee 101 (rounds half up), merchant +9949, customer −10050 | 201 |
| BASIC customer | active merchant | 100000 | correct | missing | enough | under limits | Fee 1000, merchant +99000, customer −100000 | 201 |
| BASIC customer | active merchant | 100000 | correct | Order #881 | enough | under limits | Fee 1000, merchant +99000, customer −100000 | 201 |
| FULL customer | active merchant | 1000 | correct | Order #881 | enough | under limits | Fee 10, merchant +990, customer −1000 | 201 |
| FULL customer | active merchant | 10050 | correct | missing | enough | under limits | Fee 101, merchant +9949, customer −10050 | 201 |
| FULL customer | active merchant | 100000 | correct | Order #881 | enough | under limits | Fee 1000, merchant +99000, customer −100000 | 201 |
| FULL customer | active merchant | 1000000 | correct | missing | enough | under limits | Fee 10000 (cap), merchant +990000, customer −1000000 | 201 |
| FULL customer | active merchant | 2000000 | correct | missing | enough | under limits | Fee 10000 (cap), merchant +1990000, customer −2000000 | 201 |
| none | active merchant | 1000 | correct | missing | enough | under limits | Missing token | 401 |
| agent | active merchant | 1000 | correct | missing | enough | under limits | Only customer accounts can pay merchants | 403 |
| merchant | active merchant | 1000 | correct | missing | enough | under limits | Only customer accounts can pay merchants | 403 |
| admin | active merchant | 1000 | correct | missing | enough | under limits | Only customer accounts can pay merchants | 403 |
| suspended customer | active merchant | 1000 | correct | missing | enough | under limits | Your account is suspended (status to confirm with instructor) | 403 |
| BASIC customer | missing | 1000 | correct | missing | enough | under limits | merchantPhone, amount and pin are required | 400 |
| BASIC customer | active merchant | missing | correct | missing | enough | under limits | merchantPhone, amount and pin are required | 400 |
| BASIC customer | active merchant | 1000 | missing | missing | enough | under limits | merchantPhone, amount and pin are required | 400 |
| BASIC customer | active merchant | 0 | correct | missing | enough | under limits | amount must be a positive integer (poisha) | 400 |
| BASIC customer | active merchant | 100.5 | correct | missing | enough | under limits | amount must be a positive integer (poisha) | 400 |
| BASIC customer | active merchant | 999 | correct | missing | enough | under limits | amount must be at least 1000 | 400 |
| BASIC customer | suspended merchant | 1000 | correct | missing | enough | under limits | Recipient account is suspended | 400 |
| BASIC customer | unregistered phone | 1000 | correct | missing | enough | under limits | Merchant not found | 404 |
| BASIC customer | customer's phone | 1000 | correct | missing | enough | under limits | Payment target must be a merchant account | 400 |
| BASIC customer | agent's phone | 1000 | correct | missing | enough | under limits | Payment target must be a merchant account | 400 |
| BASIC customer | active merchant | 1000 | wrong (99999) | missing | enough | under limits | Incorrect PIN (not defined in spec) | 401 |
| BASIC customer | active merchant | 1000 | 4 digits (1234) | missing | enough | under limits | PIN must be exactly 5 digits | 400 |
| BASIC customer | active merchant | 1000 | locked | missing | enough | under limits | PIN is locked. Try again later. | 403 |
| BASIC customer | active merchant | 1000 | correct | missing | not enough | under limits | Insufficient balance | 400 |
| BASIC customer | active merchant | 1000000 | correct | missing | enough | under limits | Per-transaction limit exceeded | 400 |
| FULL customer | active merchant | 2600000 | correct | missing | enough | under limits | Per-transaction limit exceeded | 400 |

---

### 1.11 POST /transactions/:id/refund

Choices:

| Choice | Values |
|---|---|
| 1. Caller | none, customer, agent, admin, receiving merchant, second merchant |
| 2. Original transaction | completed merchant payment (10050, merchantFee 101), fresh merchant payment (10050), reversed merchant payment, merchant payment older than 30 days, send, unknown ID |
| 3. Refund amount | missing, 0, 99, 100, 3333, 6717, 6718, 10050, 10051 |
| 4. Refund sequence | single full refund, first of two partial refunds, final refund after a partial |
| 5. PIN | correct, wrong (99999), locked |
| 6. Merchant balance | enough for amount minus feeReturned, not enough |
| 7. Refund window | inside 30 days, past 30 days |

Idempotency-Key is left out, as for the other money-movement endpoints.

| Choice 1: Caller | Choice 2: Original transaction | Choice 3: Refund amount | Choice 4: Sequence | Choice 5: PIN | Choice 6: Merchant balance | Choice 7: Window | Expected Response | Expected Status |
|---|---|---|---|---|---|---|---|---|
| receiving merchant | completed merchant payment 10050 | 3333 | first of two | correct | enough | inside 30 days | feeReturned 33, merchant −3300, refundedAmount 3333 | 201 |
| receiving merchant | completed merchant payment 10050 | 6717 | final, after 3333 | correct | enough | inside 30 days | feeReturned 68, merchant −6649, refundedAmount 10050 | 201 |
| receiving merchant | fresh merchant payment 10050 | 10050 | single full | correct | enough | inside 30 days | feeReturned 101, merchant −9949 | 201 |
| receiving merchant | fresh merchant payment 10050 | 100 | single minimum | correct | enough | inside 30 days | feeReturned 1, merchant −99 | 201 |
| none | completed merchant payment 10050 | 3333 | first of two | correct | enough | inside 30 days | Missing token | 401 |
| customer | completed merchant payment 10050 | 3333 | first of two | correct | enough | inside 30 days | Only merchant accounts can issue refunds | 403 |
| agent | completed merchant payment 10050 | 3333 | first of two | correct | enough | inside 30 days | Only merchant accounts can issue refunds | 403 |
| admin | completed merchant payment 10050 | 3333 | first of two | correct | enough | inside 30 days | Only merchant accounts can issue refunds | 403 |
| second merchant | completed merchant payment 10050 | 3333 | first of two | correct | enough | inside 30 days | Only the merchant who received this payment can refund it | 403 |
| receiving merchant | completed merchant payment 10050 | missing | first of two | correct | enough | inside 30 days | amount and pin are required | 400 |
| receiving merchant | completed merchant payment 10050 | 3333 | first of two | missing | enough | inside 30 days | amount and pin are required | 400 |
| receiving merchant | completed merchant payment 10050 | 0 | first of two | correct | enough | inside 30 days | amount must be a positive integer (poisha) | 400 |
| receiving merchant | completed merchant payment 10050 | 99 | first of two | correct | enough | inside 30 days | amount must be at least 100 | 400 |
| receiving merchant | unknown transaction ID | 3333 | first of two | correct | enough | inside 30 days | Transaction not found | 404 |
| receiving merchant | reversed merchant payment | 3333 | first of two | correct | enough | inside 30 days | Transaction has been reversed | 409 |
| receiving merchant | merchant payment older than 30 days | 3333 | first of two | correct | enough | past 30 days | Refund window has passed | 400 |
| receiving merchant | fresh merchant payment 10050 | 10051 | single | correct | enough | inside 30 days | Refund amount exceeds the refundable balance | 400 |
| receiving merchant | completed merchant payment 10050 | 3333 | first of two | wrong (99999) | enough | inside 30 days | Incorrect PIN (status open with instructor) | 401 or 403 |
| receiving merchant | completed merchant payment 10050 | 3333 | first of two | locked | enough | inside 30 days | PIN is locked. Try again later. | 403 |
| receiving merchant | completed merchant payment 10050 | 3333 | first of two | correct | not enough | inside 30 days | Insufficient balance | 400 |

---

### 1.12 GET /transactions

Choices:

| Choice | Values |
|---|---|
| 1. Caller | none, customer (sender), customer (receiver), unrelated customer, merchant (receiver), agent, admin |
| 2. Sort | none, asc, desc, invalid value (sideways) |
| 3. Filter | none, field with value, field without value, value without field, invalid field (nonsense) |
| 4. Filter field | type, status, fromUserId, amount, createdAt (other allowed fields covered by pairwise) |

| Choice 1: Caller | Choice 2: Sort | Choice 3: Filter | Expected Response | Expected Status |
|---|---|---|---|---|
| custA (sender) | none | none | Includes the send. Every item has custA as fromUserId or toUserId | 200 |
| custA (sender) | asc | none | Ordered by createdAt, oldest first | 200 |
| merchant (receiver) | desc | none | Ordered by createdAt, newest first. Includes merchant payments and refunds | 200 |
| custA (sender) | none | type=send | Every item has type send | 200 |
| admin | none | status=reversed | Only reversed transactions, including mpTxnReversed | 200 |
| custB (receiver) | none | amount=10050 | Only items with amount 10050 | 200 |
| admin | none | none | Includes transactions between other users | 200 |
| agent | desc | fromUserId=agentId | Only items where the agent is the sender | 200 |
| none | none | none | Missing token | 401 |
| custA (sender) | sideways | none | sort_by must be asc or desc | 400 |
| custA (sender) | none | filter_field=type, no value | filter_field and filter_value must be provided together | 400 |
| custA (sender) | none | filter_value=send, no field | filter_field and filter_value must be provided together | 400 |
| custA (sender) | none | filter_field=nonsense, value x | Error lists the allowed fields | 400 |
| custC (unrelated) | none | none | No transaction where custC is not a party | 200 |
| agent | none | filter_field=type, value refund | Empty array (agent isn't in any refund) | 200 |
| custA (sender) | none | filter_field=status, value COMPLETED | Matches completed items (text filters are case-insensitive) | 200 |

---

### 1.13 GET /transactions/:id

Choices:

| Choice | Values |
|---|---|
| 1. Caller | none, sender, receiver, admin, unrelated customer, merchant who isn't a party |
| 2. Transaction | send, merchant payment, refund, reversed merchant payment, unknown ID, malformed ID |
| 3. Ledger visibility | caller's own entries only, all entries (admin) |

The timeline is returned oldest first for every allowed caller.

| Choice 1: Caller | Choice 2: Transaction | Choice 3: Ledger visibility | Expected Response | Expected Status |
|---|---|---|---|---|
| custA (sender) | send | own entries only | Ledger entries are only custA's. Timeline oldest first | 200 |
| custB (receiver) | send | own entries only | Ledger entries are only custB's | 200 |
| admin | send | all entries | All ledger entries shown, including FEE_POOL | 200 |
| merchant (receiver) | mpTxnPartial | own entries only | Ledger entries are only the merchant's. Timeline shows the payment event | 200 |
| merchant (sender of refund) | refundId1 | own entries only | type is refund. Ledger entries are only the merchant's | 200 |
| custA (receiver of refund) | refundId1 | own entries only | Ledger entries are only custA's | 200 |
| admin | mpTxnReversed | all entries | status is reversed. Timeline includes a reversed event | 200 |
| none | send | not applicable | Missing token | 401 |
| custA | random UUID (not in database) | not applicable | Transaction not found | 404 |
| custC (unrelated customer) | send | not applicable | You do not have permission to view this transaction | 403 |
| second merchant | mpTxnPartial | not applicable | You do not have permission to view this transaction | 403 |
| agent | send | not applicable | You do not have permission to view this transaction | 403 |
| custA (sender) | mpTxnPartial (custA is not a party) | not applicable | You do not have permission to view this transaction | 403 |
| custA | malformed ID (abc) | not applicable | Not defined in spec. A 500 is a defect | Not defined |

---

### 1.14 GET /transactions/:id/timeline

Choices:

| Choice | Values |
|---|---|
| 1. Caller | none, sender, receiver, admin, unrelated customer, non-party merchant or agent |
| 2. Transaction | send, merchant payment, refund, reversed merchant payment, unknown ID, malformed ID |
| 3. Sort | none, asc, desc, invalid value |
| 4. Filter | none, valid field with value, field without value, value without field, invalid field name |
| 5. Filter field | event, actorRole, actorId, transactionId, occurredAt |

| Choice 1: Caller | Choice 2: Transaction | Choice 3: Sort | Choice 4: Filter | Expected Response | Expected Status |
|---|---|---|---|---|---|
| custA (sender) | sendTxnId | none | none | Array of events, oldest first by occurredAt | 200 |
| custB (receiver) | sendTxnId | desc | none | Events newest first | 200 |
| admin | mpTxnPartial | none | event=refunded | Only refunded events, one per refund | 200 |
| merchant (receiver) | mpTxnPartial | none | none | Payment event and both refund events, in order | 200 |
| admin | mpTxnReversed | none | none | Last event is reversed | 200 |
| custA (refund receiver) | refundId1 | none | none | Timeline of the refund transaction | 200 |
| custA (sender) | sendTxnId | none | actorRole=customer | Only events where actor role is customer | 200 |
| merchant | mpTxnPartial | none | EVENT=REFUNDED | Same as refunded-only result (text filters case-insensitive) | 200 |
| none | sendTxnId | none | none | Missing token | 401 |
| custA | random valid UUID | none | none | Transaction not found | 404 |
| custC (unrelated) | sendTxnId | none | none | You do not have permission to view this transaction | 403 |
| agent (not a party) | sendTxnId | none | none | You do not have permission to view this transaction | 403 |
| custA | sendTxnId | sideways | none | sort_by must be asc or desc | 400 |
| custA | sendTxnId | none | event with no value | filter_field and filter_value must be provided together | 400 |
| custA | sendTxnId | none | nonsense=x | 400, error lists the allowed fields | 400 |

---
### 1.15 GET /wallet

Choices:

| Choice | Values |
|---|---|
| 1. Caller | customer, agent, merchant, admin, no token |
| 2. Account state | BASIC/unverified, BASIC/rejected, BASIC/submitted, FULL/verified |
| 3. Usage | none used, some daily and monthly usage, at the daily limit |

Agents and merchants have no KYC state, so they're tested with usage only. Customers cover every pair of account state and usage. Admin and no token are tested one at a time.

| Choice 1: Caller | Choice 2: Account state | Choice 3: Usage | Expected Response | Expected Status |
|---|---|---|---|---|
| Customer | BASIC/unverified | none used | Balance = seeded value, tier BASIC, kycStatus unverified, limits 500000 / 1000000 / 3000000 / 2500000, usage 0 / 0, maxBalance 2500000 | 200 |
| Customer | BASIC/rejected | some used | Tier BASIC, kycStatus rejected, usage 200000 / 800000 | 200 |
| Customer | BASIC/submitted | at daily limit | Tier BASIC, kycStatus submitted, dailyUsed 1000000 | 200 |
| Customer | FULL/verified | none used | Tier FULL, kycStatus verified, limits 2500000 / 5000000 / 20000000 / 50000000, usage 0 / 0 | 200 |
| Customer | BASIC/unverified | some used | Tier BASIC, usage 200000 / 800000 | 200 |
| Customer | BASIC/rejected | at daily limit | Tier BASIC, dailyUsed 1000000 | 200 |
| Customer | BASIC/submitted | none used | Tier BASIC, usage 0 / 0 | 200 |
| Customer | FULL/verified | some used | Tier FULL, usage 200000 / 800000 | 200 |
| Customer | BASIC/unverified | at daily limit | Tier BASIC, dailyUsed 1000000 | 200 |
| Customer | BASIC/rejected | none used | Tier BASIC, usage 0 / 0 | 200 |
| Customer | BASIC/submitted | some used | Tier BASIC, usage 200000 / 800000 | 200 |
| Customer | FULL/verified | at daily limit | Tier FULL, dailyUsed 5000000 | 200 |
| Agent | not applicable | none used | Limits FULL (2500000 / 5000000 / 20000000), maxBalance null, usage 0 / 0 | 200 |
| Agent | not applicable | some used | Limits FULL, maxBalance null, usage 200000 / 800000 | 200 |
| Agent | not applicable | at daily limit | Limits FULL, maxBalance null, dailyUsed 5000000 | 200 |
| Merchant | not applicable | none used | Limits FULL, maxBalance null, usage 0 / 0 | 200 |
| Merchant | not applicable | some used | Limits FULL, maxBalance null, usage 200000 / 800000 | 200 |
| Merchant | not applicable | at daily limit | Limits FULL, maxBalance null, dailyUsed 5000000 | 200 |
| Admin | not applicable | not applicable | "Admin accounts do not have a wallet" | 403 |
| No token | not applicable | not applicable | "Missing token" | 401 |

---
### 1.16 GET /wallet/statement

Choices:

| Choice | Values |
|---|---|
| 1. Caller | customer, agent, merchant, admin, no token |
| 2. Ledger history | none, one entry, several entries including a fee, refund or reversal entries |
| 3. Sort | none, asc, desc, invalid value |
| 4. Filter | none, valid field with value, field without value, value without field, invalid field |
| 5. Filter field | id, transactionId, kind, direction, amount, balanceAfter, createdAt |

Valid combinations were reduced with pairwise (CIT) to 32 cases. The 6 invalid values are tested one at a time, giving 38 cases in total.

| Choice 1: Caller | Choice 2: Ledger history | Choice 3: Sort | Choice 4: Filter | Expected Response | Expected Status |
|---|---|---|---|---|---|
| Customer | none | none | none | Empty array | 200 |
| Customer | one entry | asc | id = {{entryId}} | The one entry with that id | 200 |
| Customer | several incl fee | desc | transactionId = {{sendTxnId}} | That transaction's entries, newest first | 200 |
| Agent | none | asc | transactionId = {{sendTxnId}} | Empty array, with no other user's entries | 200 |
| Agent | one entry | none | kind = fee | Own fee entries only | 200 |
| Agent | refund/reversal | desc | none | Own entries, newest first, including refund or reversal entries | 200 |
| Merchant | none | desc | id = {{entryId}} | Empty array | 200 |
| Merchant | several incl fee | none | direction = debit | Debit entries only | 200 |
| Merchant | refund/reversal | asc | kind = refund | Refund entries, oldest first | 200 |
| Customer | refund/reversal | none | amount = 1000 | Entries with amount exactly 1000 | 200 |
| Agent | several incl fee | asc | amount = 500 | Entries with amount exactly 500 | 200 |
| Merchant | one entry | desc | amount = 1000 | Matching entries only | 200 |
| Customer | none | none | balanceAfter = 957201 | Empty array | 200 |
| Customer | none | none | createdAt = {{entryCreatedAt}} | Empty array | 200 |
| Customer | none | asc | direction = credit | Empty array | 200 |
| Customer | none | desc | kind = fee | Empty array | 200 |
| Agent | one entry | asc | balanceAfter = {{entryBalanceAfter}} | The matching entry | 200 |
| Agent | one entry | asc | createdAt = {{entryCreatedAt}} | The matching entry | 200 |
| Agent | one entry | desc | direction = credit | Credit entries only | 200 |
| Agent | several incl fee | none | id = {{entryId}} | One entry with that id | 200 |
| Merchant | one entry | none | transactionId = {{mpTxnPartial}} | That transaction's merchant entries | 200 |
| Merchant | one entry | asc | none | One entry | 200 |
| Merchant | several incl fee | desc | balanceAfter = {{entryBalanceAfter}} | Matching entries only | 200 |
| Merchant | several incl fee | desc | createdAt = {{entryCreatedAt}} | Matching entries, newest first | 200 |
| Customer | none | none | amount = 1000 | Empty array | 200 |
| Customer | several incl fee | none | none | All own entries, newest first, balance chain holds | 200 |
| Customer | several incl fee | none | kind = fee | Fee entries only | 200 |
| Customer | refund/reversal | none | id = {{refundEntryId}} | One entry | 200 |
| Customer | refund/reversal | none | transactionId = {{refundId1}} | Refund entries for that transaction | 200 |
| Customer | refund/reversal | none | direction = credit | Credit entries only | 200 |
| Customer | refund/reversal | none | balanceAfter = {{entryBalanceAfter}} | Matching entries | 200 |
| Customer | refund/reversal | none | createdAt = {{entryCreatedAt}} | Matching entries | 200 |
| Customer | not applicable | sideways | not applicable | "sort_by must be asc or desc" | 400 |
| Customer | not applicable | not applicable | kind, no value | "filter_field and filter_value must be provided together" | 400 |
| Customer | not applicable | not applicable | debit, no field | Same message | 400 |
| Customer | not applicable | not applicable | nonsense = x | Error lists the allowed fields | 400 |
| Admin | not applicable | not applicable | not applicable | "Admin accounts do not have a wallet" | 403 |
| No token | not applicable | not applicable | not applicable | "Missing token" | 401 |

---

### 1.17 POST /admin/users/:id/status

Choices:

| Choice | Values |
|---|---|
| 1. Caller | admin, customer, agent, merchant, no token |
| 2. Target account | active customer, suspended customer, active agent, suspended agent, active merchant, suspended merchant, seeded admin, unknown user ID |
| 3. Requested status | suspended, active, banned (invalid), missing |

| Choice 1: Caller | Choice 2: Target account | Choice 3: Requested status | Expected Response | Expected Status |
|---|---|---|---|---|
| Admin (loginAdminToken) | Active customer A | suspended | User object with status suspended | 200 |
| Admin (loginAdminToken) | Suspended customer A | active | User object with status active | 200 |
| Admin (loginAdminToken) | Suspended customer B | suspended | "User is already suspended" | 409 |
| Admin (loginAdminToken) | Active customer A | active | "User is already active" | 409 |
| Admin (loginAdminToken) | Active agent | suspended | User object with status suspended | 200 |
| Admin (loginAdminToken) | Suspended agent | active | User object with status active | 200 |
| Admin (loginAdminToken) | Active merchant | suspended | User object with status suspended | 200 |
| Admin (loginAdminToken) | Suspended merchant | active | User object with status active | 200 |
| Admin (loginAdminToken) | Seeded admin account | suspended | "Admin accounts cannot be suspended" | 400 |
| Admin (loginAdminToken) | Seeded admin account | active | Spec doesn't define this: 409 "User is already active" or 400 "Admin accounts cannot be suspended" | Pending |
| Admin (loginAdminToken) | Active customer A | banned | "status must be one of active, suspended" | 400 |
| Admin (loginAdminToken) | Active customer A | (missing) | "status must be one of active, suspended" (spec doesn't define this case) | 400 |
| Admin (loginAdminToken) | Random valid UUID, not in database | suspended | "User not found" | 404 |
| Customer (customerAToken) | Active customer B | suspended | "Only admin accounts can perform this action" | 403 |
| Agent (agentToken) | Active customer B | suspended | "Only admin accounts can perform this action" | 403 |
| Merchant (merchantToken) | Active customer B | suspended | "Only admin accounts can perform this action" | 403 |
| No token | Active customer B | suspended | "Missing token" | 401 |

---

## 2. Test Cases

### 2.1 /auth/register

| ID | Short Title | Endpoint | Pre-conditions | Steps | Expected Status Code + Result | Actual Status Code + Result | Verdict |
|---|---|---|---|---|---|---|---|
| a69b8e | Customer registers with lowest valid phone number | POST /auth/register | None | Send valid customer body with phone 01311111111 | 201 Created | 201 Created | Pass |
| faa129 | Email case sensitivity | POST /auth/register | user with email exists | Send  same email in upper letter case | 409, Email already in use | 201 Created | fail |
| c88a64 | Customer registers with highest valid phone number | POST /auth/register | None | Send valid customer body with phone 01911111111 | 201 Created | 201 Created | Pass |
| 994f37 | Agent registers with phone starting 0131 | POST /auth/register | None | Send valid agent body with phone 01311111111 | 201 Created | 201 Created | Pass |
| f7c321 | Agent registers with phone starting 0191 | POST /auth/register | None | Send valid agent body with phone 01911111111 | 201 Created | 201 Created | Pass |
| 0e997f | Merchant registers with phone starting 0131 | POST /auth/register | None | Send valid merchant body with phone 01311111111 | 201 Created | 201 Created | Pass |
| d022eb | Merchant registers with phone starting 0191 | POST /auth/register | None | Send valid merchant body with phone 01911111111 | 201 Created | 201 Created | Pass |
| c2eda5 | Role admin | POST /auth/register | None | Send valid body with role admin | 400, role must be one of customer, agent, merchant | 400, role must be one of customer, agent, merchant | Pass |
| 2a0c1f | Role missing | POST /auth/register | None | Send valid body without role | 400, name, email, phone, password, pin and role are required | 400, same message | Pass |
| 585497 | Name missing | POST /auth/register | None | Send valid body without name | 400, required-fields message | 400, same message | Pass |
| e9b197 | Email missing | POST /auth/register | None | Send valid body without email | 400, required-fields message | 400, same message | Pass |
| 8e1476 | Phone missing | POST /auth/register | None | Send valid body without phone | 400, required-fields message | 400, same message | Pass |
| 2ea043 | Password missing | POST /auth/register | None | Send valid body without password | 400, required-fields message | 400, same message | Pass |
| 0fdcb1 | PIN missing | POST /auth/register | None | Send valid body without pin | 400, required-fields message | 400, same message | Pass |
| 3628ba | Phone with second digit 2 | POST /auth/register | None | Send valid body with phone 01211111111 | 400, phone must be a valid 11-digit Bangladeshi mobile number | 201 Created | **Fail** |
| 77620f | Phone with 10 digits | POST /auth/register | None | Send valid body with phone 0171111111 | 400, phone must be a valid 11-digit Bangladeshi mobile number | 201 Created | **Fail** |
| 018656 | Phone with 12 digits | POST /auth/register | None | Send valid body with phone 017111111111 | 400, phone must be a valid 11-digit Bangladeshi mobile number | 201 Created | **Fail** |
| 35aebf | Phone already in use | POST /auth/register | Fixture user with that phone exists | Send valid body with existing phone | 409, Phone already in use | 409 Conflict, Phone already in use | Pass |
| ee6940 | Email already in use | POST /auth/register | Fixture user with that email exists | Send valid body with existing email | 409, Email already in use | 409 Conflict, Email already in use | Pass |
| 635b03 | Password of 5 characters | POST /auth/register | None | Send valid body with password abcde | 400, Password must be at least 6 characters long | 201 Created | **Fail** |
| 5c34f2 | PIN with 4 digits | POST /auth/register | None | Send valid body with pin 1234 | 400, PIN must be exactly 5 digits | 400, PIN must be exactly 5 digits | Pass |
| 472429 | PIN with 6 digits | POST /auth/register | None | Send valid body with pin 123456 | 400, PIN must be exactly 5 digits | 400, same message | Pass |
| 0d9dd6 | PIN with letters | POST /auth/register | None | Send valid body with pin 12a45 | 400, PIN must be exactly 5 digits | 400, same message | Pass |
| 3c52be | PIN sent as number | POST /auth/register | None | Send valid body with pin as number 12345 | 400, PIN must be exactly 5 digits | 400, same message | Pass |


---

### 2.2 POST /auth/login

| ID | Short Title | Endpoint | Pre-conditions | Steps | Expected Status Code + Result | Actual Status Code + Result | Verdict |
|---|---|---|---|---|---|---|---|
| ec6cdb | Active customer logs in | POST /auth/login | Active customer exists | Send customer email and correct password | 200, token returned | 200 OK, token returned | Pass |
| 83b1ca | Suspended customer logs in | POST /auth/login | Customer suspended via the suspend endpoint | Send customer email and correct password | 200, token returned (suspended users can log in) | 200 OK, token returned | Pass |
| cf5ea6 | Admin logs in | POST /auth/login | Seeded admin exists | Send admin email and correct password | 200, token returned | 200 OK, token returned | Pass |
| 83c331 | Unknown email rejected | POST /auth/login | None | Send nobody@stqa.test with a customer password | 401, Invalid credentials | 401 Unauthorized, Invalid credentials | Pass |
| 95f007 | Wrong password rejected | POST /auth/login | Active customer exists | Send customer email with a wrong password | 401, Invalid credentials | 401 Unauthorized, Invalid credentials | Pass |
| 6376d7 | Email missing rejected | POST /auth/login | None | Send body without email | 400, email and password are required | 400 Bad Request, same message | Pass |
| 1a5947 | Password missing rejected | POST /auth/login | None | Send body without password | 400, email and password are required | 400 Bad Request, same message | Pass |
| 3c62ff | Email and password missing rejected | POST /auth/login | None | Send empty body | 400, email and password are required | 400 Bad Request, same message | Pass |
| 2891c9 | Admin email with wrong password rejected | POST /auth/login | Seeded admin exists | Send admin email with a wrong password | 401, Invalid credentials | 401 Unauthorized, Invalid credentials | Pass |
| 9694cd | Customer email with admin password rejected | POST /auth/login | Customer and admin exist | Send customer email with the admin's password | 401, Invalid credentials | 401 Unauthorized, Invalid credentials | Pass |
| 3f8160 | Suspended customer with wrong password rejected | POST /auth/login | Customer suspended | Send suspended customer email with a wrong password | 401, Invalid credentials | 401 Unauthorized, Invalid credentials | Pass |

---

### 2.3 GET /me

| ID | Short Title | Endpoint | Pre-conditions | Steps | Expected Status Code + Result | Actual Status Code + Result | Verdict |
|---|---|---|---|---|---|---|---|
| 5d3cf3 | Active customer gets own user | GET /me | Customer logged in | Send GET /me with the customer token | 200, User object with customer's id and email, role customer, status active | 200 OK | Pass |
| 7676e4 | Admin gets own user | GET /me | Admin logged in | Send GET /me with the admin token | 200, User object with role admin, status active | 200 OK | Pass |
| 8312a7 | Suspended customer token | GET /me | Customer suspended after login | Send GET /me with the suspended customer token | 200 OK | 200 OK | pass |
| 1147b9 | No token | GET /me | None | Send GET /me with no Authorization header | 401, Missing token | 401  | Pass |
| 5e27ff | Malformed token | GET /me | None | Send GET /me with token abc.def.ghi |401 | 401  | pass |

---

### 2.4 POST /me/pin

| ID | Short Title | Endpoint | Pre-conditions | Steps | Expected Status Code + Result | Actual Status Code + Result | Verdict |
|---|---|---|---|---|---|---|---|
| 6addb6 | Customer changes PIN | POST /me/pin | Dedicated customer, PIN 12345 | Send currentPin 12345 and newPin 54321 with customer token | 200, pin changed | 200 OK, pin changed | Pass |
| 8fcf67 | Agent changes PIN | POST /me/pin | Dedicated agent, PIN 12345 | Send currentPin 12345 and newPin 54321 with agent token | 200, pin changed | 200 OK, pin changed | Pass |
| 39e5db | Merchant changes PIN | POST /me/pin | Dedicated merchant, PIN 12345 | Send currentPin 12345 and newPin 54321 with merchant token | 200, pin changed | 200 OK, pin changed | Pass |
| 626c0a | No token | POST /me/pin | None | Send body with no Authorization header | 401, Missing token | 401 Unauthorized | Pass |
| 7bf864 | Admin has no PIN | POST /me/pin | Seeded admin | Send currentPin 12345 and newPin 54321 with admin token | 403, Admin accounts do not have a PIN | 403 Forbidden | Pass |
| 4859cc | currentPin missing | POST /me/pin | Dedicated customer | Send body without currentPin | 400, currentPin and newPin are required | 400 Bad Request | Pass |
| ef9411 | newPin missing | POST /me/pin | Dedicated customer | Send body without newPin | 400, currentPin and newPin are required | 400 Bad Request | Pass |
| 5b8b7e | Both PINs missing | POST /me/pin | Dedicated customer | Send empty body | 400, currentPin and newPin are required | 400 Bad Request | Pass |
| 8cd401 | newPin has 4 digits | POST /me/pin | Dedicated customer | Send newPin 1234 | 400, PIN must be exactly 5 digits | 400 Bad Request | Pass |
| 6e3ee3 | newPin contains letters | POST /me/pin | Dedicated customer | Send newPin 12a45 | 400, PIN must be exactly 5 digits | 400 Bad Request | Pass |
| 0f709e | newPin same as currentPin | POST /me/pin | Dedicated customer, PIN 12345 | Send currentPin 12345 and newPin 12345 | 400, New PIN must be different from the current PIN | 400 Bad Request | Pass |
| 6634ee | Wrong currentPin, counter 0 to 1 | POST /me/pin | Dedicated customer, counter 0 | Send currentPin 99999 | 401, not defined in spec | 401 Unauthorized, message "Incorrect PIN" | Pass |
| 33b7fe | Lockout, wrong attempt 1 | POST /me/pin | Dedicated lockout user, counter 0 | Send currentPin 99999 | 401, not defined in spec | 401 Unauthorized | Pass  |
| 05ce6c | Lockout, wrong attempt 2 | POST /me/pin | Same user, counter 1 | Send currentPin 88888 | 401, not defined in spec | 401 Unauthorized | Pass  |
| b6df2e | Lockout, wrong attempt 3 | POST /me/pin | Same user, counter 2 | Send currentPin 77777 | 401 or 403 | 401 Unauthorized | Pass |
| f5dc0a | Correct PIN while locked | POST /me/pin | Same user, locked | Send correct currentPin 12345 | 403, PIN is locked | 403 Forbidden, "PIN is locked. Try again later." | Pass |
| 0fb1e9 | Recovery: counter clears after correct PIN | POST /me/pin | Dedicated recovery user, PIN 12345 | Wrong 99999, wrong 88888, then correct 12345 with newPin 54321 | 200, pin changed, counter cleared | 200 OK, pin changed | Pass |
| 762a87 | Recovery: counter restarts at 0 | POST /me/pin | Same recovery user, PIN now 54321 | Send wrong currentPin 77777 | 401, not defined in spec | 401 Unauthorized | Pass |

---

### 2.5 POST /kyc

| ID | Short Title | Endpoint | Pre-conditions | Steps | Expected Status Code + Result | Actual Status Code + Result | Verdict |
|---|---|---|---|---|---|---|---|
| c075c4 | Unverified customer, 2-character name, 13-digit NID, normal DOB | POST /kyc | Unverified customer | Send valid body | 201, submitted | 201 Created | Pass |
| 9cbaea | Unverified customer, 100-character name, 17-digit NID, DOB exactly 18 today | POST /kyc | Unverified customer | Send valid body | 201, submitted, fullName stored as sent | 201 Created, fullName returned as 100 characters | pass |
| c0c240 | Unverified customer, 2-character name, 10-digit NID, DOB exactly 18 today | POST /kyc | Unverified customer | Send valid body | 201, submitted | 201 Created | Pass |
| d0a0e6 | Rejected customer, 100-character name, 17-digit NID, DOB exactly 18 today | POST /kyc | Customer rejected by admin | Send valid body | 201, resubmitted | 201 Created | Pass |
| f72809 | Rejected customer, 2-character name, 13-digit NID, normal DOB | POST /kyc | Customer rejected by admin | Send valid body | 201, resubmitted | 201 Created | Pass |
| c38f30 | Rejected customer, 2-character name, 10-digit NID, normal DOB | POST /kyc | Customer rejected by admin | Send valid body | 201, resubmitted | 201 Created | Pass |
| 83f9c8 | No token | POST /kyc | None | Send valid body with no Authorization header | 401, Missing token | 401 Unauthorized | Pass |
| a106d1 | Merchant caller | POST /kyc | Merchant logged in | Send valid body with merchant token | 403, Only customer accounts can submit KYC | 403 Forbidden | Pass |
| 83f14a | Admin caller | POST /kyc | Seeded admin | Send valid body with admin token | 403, Only customer accounts can submit KYC | 403 Forbidden | Pass |
| 60c978 | Suspended customer | POST /kyc | Customer suspended | Send valid body with suspended customer token | 403, Your account is suspended | 403 Forbidden | Pass |
| 09bd44 | Customer already submitted | POST /kyc | Submitted customer | Send valid body | 409, KYC is already submitted and awaiting review | 409 Conflict | Pass |
| 11a113 | Customer already verified | POST /kyc | Verified customer | Send valid body | 409, KYC is already verified | 409 Conflict | Pass |
| c9f80c | fullName 1 character | POST /kyc | Unverified customer | Send valid body with a 1-character fullName | 400, not defined in spec (spec gives 2 to 100 characters) | 400 Bad Request | Pass |
| 89281a | fullName 101 characters | POST /kyc | Unverified customer | Send valid body with a 101-character fullName | 400, not defined in spec (spec gives 2 to 100 characters) | 400 Bad Request | Pass |
| 119330 | fullName missing | POST /kyc | Unverified customer | Send body without fullName | 400, fullName, nidNumber and dateOfBirth are required | 400 Bad Request | Pass |
| 610ab7 | NID with 9 digits | POST /kyc | Unverified customer | Send nidNumber with 9 digits | 400, nidNumber must be 10, 13 or 17 digits | 400 Bad Request | Pass |
| 79345c | NID with 11 digits | POST /kyc | Unverified customer | Send nidNumber with 11 digits | 400, nidNumber must be 10, 13 or 17 digits | 400 Bad Request | Pass |
| b187a2 | NID with 18 digits | POST /kyc | Unverified customer | Send nidNumber with 18 digits | 400, nidNumber must be 10, 13 or 17 digits | 400 Bad Request | Pass |
| 1f6610 | NID with letters | POST /kyc | Unverified customer | Send nidNumber 12345abcde | 400, nidNumber must be 10, 13 or 17 digits | 400 Bad Request | Pass |
| d7f19f | NID missing | POST /kyc | Unverified customer | Send body without nidNumber | 400, fullName, nidNumber and dateOfBirth are required | 400 Bad Request | Pass |
| a70019 | NID used by a submitted account | POST /kyc | Another account has submitted that NID | Send valid body with the same NID | 409, NID is already registered to another account | 409 Conflict | Pass |
| 7dce40 | DOB in wrong format | POST /kyc | Unverified customer | Send dateOfBirth 20-05-1999 | 400, dateOfBirth must be a valid date in YYYY-MM-DD format | 400 Bad Request | Pass |
| 0339ef | DOB impossible date | POST /kyc | Unverified customer | Send dateOfBirth 1999-02-30 | 400, dateOfBirth must be a valid date in YYYY-MM-DD format | 400 Bad Request | Pass |
| 1d75f6 | DOB one day under 18 | POST /kyc | Unverified customer | Send dateOfBirth one day under 18 | 400, You must be at least 18 years old | 400 Bad Request | Pass |
| b430b0 | DOB missing | POST /kyc | Unverified customer | Send body without dateOfBirth | 400, fullName, nidNumber and dateOfBirth are required | 400 Bad Request | Pass |
| 2882c3 | Customer rejected earlier, NID used by a rejected account | POST /kyc | Another account was rejected with that NID | Send valid body with that NID | 201, NID not blocked | 201 Created | Pass |

---

### 2.6 GET /kyc

| ID | Short Title | Endpoint | Pre-conditions | Steps | Expected Status Code + Result | Actual Status Code + Result | Verdict |
|---|---|---|---|---|---|---|---|
| d0a3b8 | Submitted customer gets own submission | GET /kyc | Customer with submitted KYC | Send GET /kyc with kycUserAToken | 200, status submitted, fullName and nidNumber match the submission | 200 OK | Pass |
| 3a0545 | Verified customer gets own KYC | GET /kyc | Customer with verified KYC | Send GET /kyc with kycUserCToken | 200, status verified | 200 OK | Pass |
| f0f7a2 | Customer with no submission | GET /kyc | Fresh customer with no submission | Send GET /kyc with fresh customer token | 404, No KYC submission found | 404 Not Found | Pass |
| e49d30 | Rejected customer, not resubmitted | GET /kyc | Customer rejected by admin | Send GET /kyc with kycUserBToken | 200, status rejected, rejectionReason set | 200 OK | Pass |
| 19a726 | Customer rejected, then resubmitted | GET /kyc | P4 user, rejected then resubmitted | Send GET /kyc with P4 user token | 200, returns the resubmission, not the rejected one | 200 OK | Pass |
| cdde60 | Merchant caller | GET /kyc | Merchant logged in | Send GET /kyc with merchantToken | 403, Only customer accounts have KYC | 403 Forbidden | Pass |
| fb595b | Admin caller | GET /kyc | Seeded admin | Send GET /kyc with loginAdminToken | 403, Only customer accounts have KYC | 403 Forbidden | Pass |
| 983ad9 | No token | GET /kyc | None | Send GET /kyc with no Authorization header | 401, Missing token | 401 Unauthorized | Pass |
| ffb733 | Suspended customer | GET /kyc | Customer suspended | Send GET /kyc with loginSuspendedToken | Not defined in spec, record actual result | 404 Not Found | pass |

---
### 2.7 POST /transactions/cash-in

| ID | Short Title | Endpoint | Pre-conditions | Steps | Expected Status Code + Result | Actual Status Code + Result | Verdict |
|---|---|---|---|---|---|---|---|
| 1f62b2 | BASIC customer, amount 1000 | POST /transactions/cash-in | Agent with enough float, BASIC customer | Send 1000 to customer phone with agent token | 201, agentCommission 5 | 201 Created | Pass |
| 672233 | BASIC customer, amount 100100 | POST /transactions/cash-in | Agent with enough float, BASIC customer | Send 100100 to customer phone with agent token | 201, agentCommission 501 | 201 Created, agentCommission 500 | Fail |
| 790e32 | FULL customer, amount 1000 | POST /transactions/cash-in | Agent with enough float, FULL customer | Send 1000 to customer phone with agent token | 201, agentCommission 5 | 201 Created | Pass |
| 66e5af | FULL customer, amount 100100 | POST /transactions/cash-in | Agent with enough float, FULL customer | Send 100100 to customer phone with agent token | 201, agentCommission 501 | 201 Created, agentCommission 500 | Fail |
| 5a179d | No token | POST /transactions/cash-in | None | Send valid body with no Authorization header | 401, Missing token | 401 Unauthorized, Missing token | Pass |
| d407b6 | Customer caller | POST /transactions/cash-in | Customer logged in | Send valid body with customer token | 403, Only agent accounts can perform cash-in | 403 Forbidden, same message | Pass |
| d8c239 | Merchant caller | POST /transactions/cash-in | Merchant logged in | Send valid body with merchant token | 403, Only agent accounts can perform cash-in | 403 Forbidden, same message | Pass |
| bae0e9 | Admin caller | POST /transactions/cash-in | Seeded admin | Send valid body with admin token | 403, Only agent accounts can perform cash-in | 403 Forbidden, same message | Pass |
| e19ada | Agent float below amount | POST /transactions/cash-in | Agent float 100 | Send amount 1000 | 400, Insufficient balance | 400 Bad Request, Insufficient balance | Pass |
| 7a82f3 | Suspended customer target | POST /transactions/cash-in | Customer suspended | Send valid amount to suspended customer | 400, Recipient account is suspended | 400 Bad Request, same message | Pass |
| c999ef | Agent's phone as target | POST /transactions/cash-in | None | Send valid amount to agent's phone | 400, Cash-in target must be a customer account | 400 Bad Request, same message | Pass |
| ca53a8 | Merchant's phone as target | POST /transactions/cash-in | None | Send valid amount to merchant's phone | 400, Cash-in target must be a customer account | 400 Bad Request, same message | Pass |
| 30cd34 | Unregistered target phone | POST /transactions/cash-in | None | Send valid amount to unregistered phone | 404, Customer not found | 404 Not Found, Customer not found | Pass |
| 547f45 | customerPhone missing | POST /transactions/cash-in | None | Send body without customerPhone | 400, customerPhone, amount and pin are required | 400 Bad Request, same message | Pass |
| c20ae2 | amount missing | POST /transactions/cash-in | None | Send body without amount | 400, customerPhone, amount and pin are required | 400 Bad Request, same message | Pass |
| b7ece9 | pin missing | POST /transactions/cash-in | None | Send body without pin | 400, customerPhone, amount and pin are required | 400 Bad Request, same message | Pass |
| cbd584 | amount 0 | POST /transactions/cash-in | None | Send amount 0 | 400, amount must be a positive integer (poisha) | 500 Internal Server Error | Fail |
| e9666d | amount -500 | POST /transactions/cash-in | None | Send amount -500 | 400, amount must be a positive integer (poisha) | 500 Internal Server Error | Fail |
| c6f232 | amount 1000.5 | POST /transactions/cash-in | None | Send amount 1000.5 | 400, amount must be a positive integer (poisha) | 400 Bad Request, same message | Pass |
| 6a1c88 | amount 999 | POST /transactions/cash-in | None | Send amount 999 | 400, amount must be at least 1000 | 400 Bad Request, same message | Pass |
| d187cc | BASIC customer over maximum balance | POST /transactions/cash-in | BASIC customer near 2,500,000 | Send amount that exceeds the maximum | Not defined in spec, record actual result | 400, Recipient wallet balance limit exceeded | Pass |
| 196be5 | FULL customer over maximum balance | POST /transactions/cash-in | FULL customer near 50,000,000 | Send amount that exceeds the maximum | 400, Recipient wallet balance limit exceeded | 400 Bad Request, same message | Pass |
| b4347a | Wrong agent PIN | POST /transactions/cash-in | Agent PIN 12345 | Send valid body with pin 99999 | 401, not defined in spec | 401 Unauthorized, Incorrect PIN | Pass |
| ebe16a | Locked agent PIN | POST /transactions/cash-in | Agent locked after three wrong attempts | Send valid body with correct PIN | 403, not defined in spec | 403 Forbidden, PIN is locked. Try again later. | Pass |
| 9a805e | Same Idempotency-Key, same body | POST /transactions/cash-in | First request succeeded | Send the same request twice with the same key | 201, Idempotent-Replayed: true, same transaction id, no second debit | 201 Created, 5000 second debit | Fail |
| c30662 | Same Idempotency-Key, different body | POST /transactions/cash-in | First request succeeded | Send a different amount and customer with the same key | 409, key reuse error | 201 Created, new transaction for 5500 | Fail |

---
### 2.8 POST /transactions/send

| ID | Short Title | Endpoint | Pre-conditions | Steps | Expected Status Code + Result | Actual Status Code + Result | Verdict |
|---|---|---|---|---|---|---|---|
| c1d8b2 | BASIC sender, amount 1000 | POST /transactions/send | BASIC sender with enough balance | Send 1000, no reference | 201, fee 500 | 201 Created, fee 500 | Pass |
| 0b1bbd | BASIC sender, amount 50000, 100-character reference | POST /transactions/send | BASIC sender with enough balance | Send 50000 with 100-character reference | 201, fee 500 | 201 Created, fee 500 | Pass |
| aa56bc | BASIC sender, amount 150050 | POST /transactions/send | BASIC sender with enough balance | Send 150050, no reference | 201, fee 1501 | 201 Created, fee 1500 | Fail |
| 380484 | BASIC sender, amount 250000 | POST /transactions/send | BASIC sender with enough balance | Send 250000 with 100-character reference | 201, fee 2500 | 201 Created, fee 2500 | Pass |
| 5d5e70 | BASIC sender, amount 300000 | POST /transactions/send | BASIC sender with enough balance | Send 300000, no reference | 201, fee 2500 (capped) | 201 Created, fee 2500 | Pass |
| ca7763 | FULL sender, amount 1000 | POST /transactions/send | FULL sender with enough balance | Send 1000 with 100-character reference | 201, fee 500 | 201 Created, fee 500 | Pass |
| c41cfb | FULL sender, amount 50000 | POST /transactions/send | FULL sender with enough balance | Send 50000, no reference | 201, fee 500 | 201 Created, fee 500 | Pass |
| 365f7b | FULL sender, amount 150050 | POST /transactions/send | FULL sender with enough balance | Send 150050 with 100-character reference | 201, fee 1501 | 201 Created, fee 1500 | Fail |
| 484906 | FULL sender, amount 250000 | POST /transactions/send | FULL sender with enough balance | Send 250000, no reference | 201, fee 2500 | 201 Created, fee 2500 | Pass |
| 6ec82b | FULL sender, amount 300000 | POST /transactions/send | FULL sender with enough balance | Send 300000 with 100-character reference | 201, fee 2500 | 201 Created, fee 2500 | Pass |
| e0350c | No token | POST /transactions/send | None | Send valid body with no Authorization header | 401, Missing token | 401 Unauthorized, Missing token | Pass |
| e54b90 | Agent caller | POST /transactions/send | Agent logged in | Send valid body with agent token | 403, Only customer accounts can send money | 403 Forbidden, same message | Pass |
| 4bad4a | Merchant caller | POST /transactions/send | Merchant logged in | Send valid body with merchant token | 403, Only customer accounts can send money | 403 Forbidden, same message | Pass |
| 7ef80e | Admin caller | POST /transactions/send | Seeded admin | Send valid body with admin token | 403, Only customer accounts can send money | 403 Forbidden, same message | Pass |
| 8f3fb5 | Suspended sender | POST /transactions/send | Sender suspended | Send valid body with suspended token | 403 (assumed), not defined in spec | 403 Forbidden, Your account is suspended | Pass |
| ca3051 | recipientPhone missing | POST /transactions/send | None | Send body without recipientPhone | 400, recipientPhone, amount and pin are required | 400 Bad Request, same message | Pass |
| 72c589 | amount missing | POST /transactions/send | None | Send body without amount | 400, recipientPhone, amount and pin are required | 400 Bad Request, same message | Pass |
| 81dda3 | pin missing | POST /transactions/send | None | Send body without pin | 400, recipientPhone, amount and pin are required | 400 Bad Request, same message | Pass |
| b14515 | amount 0 | POST /transactions/send | None | Send amount 0 | 400, amount must be a positive integer (poisha) | 500 Internal Server Error | Fail |
| a1addf | amount 100.5 | POST /transactions/send | None | Send amount 100.5 | 400, amount must be a positive integer (poisha) | 400 Bad Request, same message | Pass |
| d2732f | amount 999 | POST /transactions/send | None | Send amount 999 | 400, amount must be at least 1000 | 400 Bad Request, same message | Pass |
| b37b53 | Recipient not registered | POST /transactions/send | None | Send to unregistered phone | 404, Recipient not found | 404 Not Found, Recipient not found | Pass |
| b39ecf | Recipient is sender | POST /transactions/send | None | Send to sender's own phone | 400, Cannot send money to yourself | 400 Bad Request, same message | Pass |
| 3e3c58 | Recipient is agent | POST /transactions/send | None | Send to agent's phone | 400, Recipient must be a customer account | 400 Bad Request, same message | Pass |
| 558249 | Recipient is merchant | POST /transactions/send | None | Send to merchant's phone | 400, Recipient must be a customer account | 400 Bad Request, same message | Pass |
| 5a9514 | Recipient suspended | POST /transactions/send | Recipient suspended | Send to suspended customer | 400, Recipient account is suspended | 400 Bad Request, same message | Pass |
| 34f6d9 | Wrong PIN | POST /transactions/send | Sender PIN 12345 | Send with pin 99999 | 401, not defined in spec | 401 Unauthorized, Incorrect PIN | Pass |
| b945d5 | Locked PIN | POST /transactions/send | Sender locked after three wrong attempts | Send with correct PIN | 403, not defined in spec | 403 Forbidden, PIN is locked. Try again later. | Pass |
| d057ea | Balance below amount plus fee | POST /transactions/send | Sender balance below amount plus fee | Send amount 1000 | 400, Insufficient balance | 400 Bad Request, Insufficient balance | Pass |
| e8dde3 | BASIC amount over per-transaction limit | POST /transactions/send | BASIC sender | Send 500001 | 400, Per-transaction limit exceeded | 400 Bad Request, Per-transaction limit exceeded | Pass |
| 32db9c | Reference 101 characters | POST /transactions/send | None | Send with 101-character reference | 400, reference must be at most 100 characters | 400 Bad Request, same message | Pass |
| b0e637 | Idempotency-Key missing | POST /transactions/send | None | Send without Idempotency-Key header | 400, not defined in spec, record | 400 Bad Request, Idempotency-Key header is required | Pass |
| b8e868 | Idempotency-Key 7 characters | POST /transactions/send | None | Send with 7-character key | 400, Idempotency-Key must be 8-64 characters | 400 Bad Request, same message | Pass |
| (requestId not captured) | Same key, different body | POST /transactions/send | First request succeeded | Send 15500 with the same key | 409, not defined in spec | 201 Created, new transaction for 15500 | Fail (see Defect c30662) |
| (requestId not captured) | Same key, same body (replay) | POST /transactions/send | First request succeeded | Send the same request again | 201, Idempotent-Replayed: true, same transaction id, no second debit | 201 Created, amount 1500 returned | Fail (see Defect c30662) |

---

### 2.9 POST /transactions/cash-out

| ID | Short Title | Endpoint | Pre-conditions | Steps | Expected Status Code + Result | Actual Status Code + Result | Verdict |
|---|---|---|---|---|---|---|---|
| 25ee58 | BASIC customer, amount 1000 (minimum fee) | POST /transactions/cash-out | BASIC customer with enough balance | Cash out 1000 to active agent | 201, fee 1000, agent 700, debit 2000 | 201 Created, fee 1000, agent 700 | Pass |
| 34adf5 | BASIC customer, amount 100000 | POST /transactions/cash-out | BASIC customer with enough balance | Cash out 100000 | 201, fee 1500, agent 1050, debit 101500 | 201 Created, fee 1500, agent 1050 | Pass |
| 4c50d3 | BASIC customer, amount 100100 | POST /transactions/cash-out | BASIC customer with enough balance | Cash out 100100 | 201, fee 1502, agent 1051, debit 101602 | 201 Created, fee 1501, agent 1050 | Fail |
| ca0c7e | BASIC customer, amount 400000 (cap) | POST /transactions/cash-out | BASIC customer with enough balance | Cash out 400000 | 201, fee 5000, agent 3500, debit 405000 | 201 Created, fee 5000 | Pass |
| edcc47 | FULL customer, amount 1000 | POST /transactions/cash-out | FULL customer with enough balance | Cash out 1000 | 201, fee 1000, agent 700, debit 2000 | 201 Created | Pass |
| 158364 | FULL customer, amount 100000 | POST /transactions/cash-out | FULL customer with enough balance | Cash out 100000 | 201, fee 1500, agent 1050, debit 101500 | 201 Created | Pass |
| 9f89e7 | FULL customer, amount 100100 | POST /transactions/cash-out | FULL customer with enough balance | Cash out 100100 | 201, fee 1502, agent 1051, debit 101602 | 201 Created, fee 1501, agent 1050 | Fail |
| 44658e | FULL customer, amount 400000 (cap) | POST /transactions/cash-out | FULL customer with enough balance | Cash out 400000 | 201, fee 5000, agent 3500, debit 405000 | 201 Created | Pass |
| 80d546 | No token | POST /transactions/cash-out | None | Send valid body with no Authorization header | 401, Missing token | 401 Unauthorized, Missing token | Pass |
| 6b91cc | Agent caller | POST /transactions/cash-out | Agent logged in | Send valid body with agent token | 403, Only customer accounts can cash out | 403 Forbidden, same message | Pass |
| 1a1958 | Merchant caller | POST /transactions/cash-out | Merchant logged in | Send valid body with merchant token | 403, Only customer accounts can cash out | 403 Forbidden, same message | Pass |
| 2c1e9c | Admin caller | POST /transactions/cash-out | Seeded admin | Send valid body with admin token | 403, Only customer accounts can cash out | 403 Forbidden, same message | Pass |
| 79b82e | Suspended sender | POST /transactions/cash-out | Sender suspended | Send valid body with suspended token | 403 (assumed), not defined in spec | 403 Forbidden, Your account is suspended | Pass |
| 085457 | agentPhone missing | POST /transactions/cash-out | None | Send body without agentPhone | 400, agentPhone, amount and pin are required | 400 Bad Request, same message | Pass |
| c8a99c | amount missing | POST /transactions/cash-out | None | Send body without amount | 400, agentPhone, amount and pin are required | 400 Bad Request, same message | Pass |
| 645867 | pin missing | POST /transactions/cash-out | None | Send body without pin | 400, agentPhone, amount and pin are required | 400 Bad Request, same message | Pass |
| 6f0d21 | amount 0 | POST /transactions/cash-out | None | Send amount 0 | 400, amount must be a positive integer (poisha) | 500 Internal Server Error | Fail |
| 805dac | amount 100.5 | POST /transactions/cash-out | None | Send amount 100.5 | 400, amount must be a positive integer (poisha) | 400 Bad Request, same message | Pass |
| 5ccab3 | amount 999 | POST /transactions/cash-out | None | Send amount 999 | 400, amount must be at least 1000 | 400 Bad Request, same message | Pass |
| ed5323 | Agent not registered | POST /transactions/cash-out | None | Send to unregistered phone | 404, Agent not found | 404 Not Found, Agent not found | Pass |
| 12a82b | Target is a customer | POST /transactions/cash-out | None | Send to customer's phone | 400, Cash-out target must be an agent account | 400 Bad Request, same message | Pass |
| 1ea9aa | Target is a merchant | POST /transactions/cash-out | None | Send to merchant's phone | 400, Cash-out target must be an agent account | 400 Bad Request, same message | Pass |
| b5d5d7 | Target is a suspended agent | POST /transactions/cash-out | Agent suspended | Send to suspended agent | 400, Recipient account is suspended | 400 Bad Request, same message | Pass |
| 9fec5e | Wrong PIN | POST /transactions/cash-out | Sender PIN 12345 | Send with pin 99999 | 401, not defined in spec | 401 Unauthorized, Incorrect PIN | Pass |
| b01dd5 | Locked PIN | POST /transactions/cash-out | Sender locked after three wrong attempts | Send with correct PIN | 403, not defined in spec | 403 Forbidden, Pin is locked | Pass |
| b01dd5 | Balance below amount plus fee | POST /transactions/cash-out | Sender balance below amount plus fee | Send amount 1000 | 400, Insufficient balance | 400 Bad Request, Insufficient balance | Pass |
| fcf879 | BASIC amount over per-transaction limit | POST /transactions/cash-out | BASIC sender | Send 500001 | 400, Per-transaction limit exceeded | 400 Bad Request, Per-transaction limit exceeded | Pass |
| a10d07 | Daily limit exceeded | POST /transactions/cash-out | Sender near 1,000,000 daily | Send amount that exceeds daily limit | 400, Daily limit exceeded (not defined in spec) | 400 Bad Request, Per-transaction limit exceeded | pass|
| 808886 | Monthly limit exceeded | POST /transactions/cash-out | Sender near 3,000,000 monthly | Send amount that exceeds monthly limit | 400, Monthly limit exceeded (not defined in spec) | 400 Bad Request, Per-transaction limit exceeded | pass |
| 229ac6 | FULL amount over FULL per-transaction limit | POST /transactions/cash-out | FULL sender | Send 2500001 | 400, Per-transaction limit exceeded | 400 Bad Request, Per-transaction limit exceeded | Pass |

---

### 2.10 POST /transactions/merchant-payment

| ID | Short Title | Endpoint | Pre-conditions | Steps | Expected Status Code + Result | Actual Status Code + Result | Verdict |
|---|---|---|---|---|---|---|---|
| 7dedd5 | BASIC customer, amount 1000 | POST /transactions/merchant-payment | BASIC customer with enough balance | Pay 1000 to active merchant, no reference | 201, fee 10, merchant +990, customer −1000 | 201 Created, merchant +1000 | Fail |
| 59c0ad | BASIC customer, amount 10050 | POST /transactions/merchant-payment | BASIC customer with enough balance | Pay 10050 with "Order #881" | 201, fee 101, merchant +9949, customer −10050 | 201 Created, fee 100, merchant +10050 | Fail |
| 5f501c | BASIC customer, amount 100000 | POST /transactions/merchant-payment | BASIC customer with enough balance | Pay 100000, no reference | 201, fee 1000, merchant +99000 | 201 Created, merchant +100000 | Fail |
| ae5a3e | BASIC customer, amount 100000 with reference | POST /transactions/merchant-payment | BASIC customer with enough balance | Pay 100000 with "Order #881" | 201, fee 1000, merchant +99000 | 201 Created, merchant +100000 | Fail |
| 70186a | FULL customer, amount 1000 | POST /transactions/merchant-payment | FULL customer with enough balance | Pay 1000 with "Order #881" | 201, fee 10, merchant +990 | 201 Created, merchant +1000 | Fail |
| 41790e | FULL customer, amount 10050 | POST /transactions/merchant-payment | FULL customer with enough balance | Pay 10050, no reference | 201, fee 101, merchant +9949 | 201 Created, fee 100, merchant +10050 | Fail |
| 13be5d | FULL customer, amount 100000 | POST /transactions/merchant-payment | FULL customer with enough balance | Pay 100000 with "Order #881" | 201, fee 1000, merchant +99000 | 201 Created, merchant +100000 | Fail |
| 712a5a | FULL customer, amount 1000000 | POST /transactions/merchant-payment | FULL customer with enough balance | Pay 1000000, no reference | 201, fee 10000 (cap), merchant +990000 | 201 Created, fee 10000, merchant +1000000 | Fail |
| 5ded54 | FULL customer, amount 2000000 | POST /transactions/merchant-payment | FULL customer with enough balance | Pay 2000000, no reference | 201, fee 10000 (cap), merchant +1990000 | 201 Created, merchant +2000000 | Fail |
| 9043c1 | No token | POST /transactions/merchant-payment | None | Send valid body with no Authorization header | 401, Missing token | 401 Unauthorized, Missing token | Pass |
| 23f927 | Agent caller | POST /transactions/merchant-payment | Agent logged in | Send valid body with agent token | 403, Only customer accounts can pay merchants | 403 Forbidden, same message | Pass |
| 1f283b | Merchant caller | POST /transactions/merchant-payment | Merchant logged in | Send valid body with merchant token | 403, Only customer accounts can pay merchants | 403 Forbidden, same message | Pass |
| ba175d | Admin caller | POST /transactions/merchant-payment | Seeded admin | Send valid body with admin token | 403, Only customer accounts can pay merchants | 403 Forbidden, same message | Pass |
| 22b453 | Suspended customer | POST /transactions/merchant-payment | Customer suspended | Send valid body with suspended token | Rejected, status to confirm with instructor | 403 Forbidden, Your account is suspended | Pass |
| 5862d5 | merchantPhone missing | POST /transactions/merchant-payment | None | Send body without merchantPhone | 400, merchantPhone, amount and pin are required | 400 Bad Request, same message | Pass |
| eaae27 | amount missing | POST /transactions/merchant-payment | None | Send body without amount | 400, merchantPhone, amount and pin are required | 400 Bad Request, same message | Pass |
| 3e7043 | pin missing | POST /transactions/merchant-payment | None | Send body without pin | 400, merchantPhone, amount and pin are required | 400 Bad Request, same message | Pass |
| 9b0afa | amount 0 | POST /transactions/merchant-payment | None | Send amount 0 | 400, amount must be a positive integer (poisha) | 500 Internal Server Error | Fail |
| 2107cd | amount 100.5 | POST /transactions/merchant-payment | None | Send amount 100.5 | 400, amount must be a positive integer (poisha) | 400 Bad Request, same message | Pass |
| f437ff | amount 999 | POST /transactions/merchant-payment | None | Send amount 999 | 400, amount must be at least 1000 | 400 Bad Request, amount must be at least 1000 | Pass |
| 9836bf | Suspended merchant | POST /transactions/merchant-payment | Merchant suspended | Send to suspended merchant | 400, Recipient account is suspended | 400 Bad Request, same message | Pass |
| 8db186 | Unregistered merchant phone | POST /transactions/merchant-payment | None | Send to unregistered phone | 404, Merchant not found | 404 Not Found, Merchant not found | Pass |
| 309212 | Target is a customer | POST /transactions/merchant-payment | None | Send to customer's phone | 400, Payment target must be a merchant account | 400 Bad Request, same message | Pass |
| f34605 | Target is an agent | POST /transactions/merchant-payment | None | Send to agent's phone | 400, Payment target must be a merchant account | 400 Bad Request, same message | Pass |
| 8ca329 | Wrong PIN | POST /transactions/merchant-payment | Customer PIN 12345 | Send with pin 99999 | 401 or 403, to confirm with instructor | 401 Unauthorized, Incorrect PIN | Pass |
| 657111 | PIN with 4 digits | POST /transactions/merchant-payment | None | Send pin 1234 | 400, PIN must be exactly 5 digits | 400 Bad Request, same message | Pass |
| 7638c0 | Locked PIN | POST /transactions/merchant-payment | Customer locked after three wrong attempts | Send correct PIN | 403, PIN is locked. Try again later. | 403 Forbidden, PIN is locked. Try again later. (response block is duplicated, see notes) | Pass |
| 5a723b | Balance below amount | POST /transactions/merchant-payment | Customer balance below 1000 | Send amount 1000 | 400, Insufficient balance | 400 Bad Request, Insufficient balance | Pass |
| c45310 | BASIC amount over per-transaction limit | POST /transactions/merchant-payment | BASIC customer | Send 1000000 | 400, Per-transaction limit exceeded | 400 Bad Request, Per-transaction limit exceeded | Pass |
| e1639d | FULL amount over per-transaction limit | POST /transactions/merchant-payment | FULL customer | Send 2600000 | 400, Per-transaction limit exceeded | 400 Bad Request, Per-transaction limit exceeded | Pass |

---

### 2.11 POST /transactions/:id/refund

| ID | Short Title | Endpoint | Pre-conditions | Steps | Expected Status Code + Result | Actual Status Code + Result | Verdict |
|---|---|---|---|---|---|---|---|
| 6aac84 | First partial refund of 3333 | POST /transactions/:id/refund | Completed merchant payment 10050 | Refund 3333 with merchant token | 201, feeReturned 33, merchant −3300 | 201 Created, merchant net −3333 (no fee returned) | Fail |
| 473b81 | Final refund of 6717 after R1 | POST /transactions/:id/refund | R1 done | Refund 6717 with merchant token | 201, feeReturned 68, merchant −6649, refundedAmount 10050 | 201 Created, feeReturned 66, merchant net −6717 | Fail |
| b1987d | Single full refund of 10050 | POST /transactions/:id/refund | Fresh merchant payment 10050 | Refund 10050 | 201, feeReturned 101, merchant −9949 | 201 Created, original fee 100, merchant charged 10050 | Fail |
| 759be1 | Minimum refund of 100 | POST /transactions/:id/refund | Fresh merchant payment 10050 | Refund 100 | 201, feeReturned 1, merchant −99 | 201 Created, merchant charged 100 | Fail |
| 29f165 | No token | POST /transactions/:id/refund | None | Send valid body with no Authorization header | 401, Missing token | 401 Unauthorized, Missing token | Pass |
| ec308d | Customer caller | POST /transactions/:id/refund | Customer logged in | Send valid body with customer token | 403, Only merchant accounts can issue refunds | 403 Forbidden, same message | Pass |
| 2b72b3 | Agent caller | POST /transactions/:id/refund | Agent logged in | Send valid body with agent token | 403, Only merchant accounts can issue refunds | 403 Forbidden, same message | Pass |
| fe5595 | Admin caller | POST /transactions/:id/refund | Seeded admin | Send valid body with admin token | 403, Only merchant accounts can issue refunds | 403 Forbidden, same message | Pass |
| a9a9a4 | Second merchant | POST /transactions/:id/refund | Second merchant logged in | Send valid body with second merchant token | 403, Only the merchant who received this payment can refund it | 403 Forbidden, same message | Pass |
| ea8ccd | amount missing | POST /transactions/:id/refund | None | Send body without amount | 400, amount and pin are required | 400 Bad Request, same message | Pass |
| e049ef | pin missing | POST /transactions/:id/refund | None | Send body without pin | 400, amount and pin are required | 400 Bad Request, same message | Pass |
| bd9d86 | amount 0 | POST /transactions/:id/refund | None | Send amount 0 | 400, amount must be a positive integer (poisha) | 500 Internal Server Error | Fail |
| 81f44b | amount 99 | POST /transactions/:id/refund | None | Send amount 99 | 400, amount must be at least 100 | 400 Bad Request, same message | Pass |
| 97cce5 | Unknown transaction ID | POST /transactions/:id/refund | None | Send refund to a non-existent ID | 404, Transaction not found | 500 Internal Server Error | Fail |
| 7fd010 | Reversed merchant payment | POST /transactions/:id/refund | Payment reversed by admin | Send refund | 409, Transaction has been reversed | 409 Conflict, same message | Pass |
| cbaefc | Merchant payment older than 30 days | POST /transactions/:id/refund | Clock moved past 30 days from payment | Send refund of 3333 | 400, Refund window has passed | 400 Bad Request, same message | Pass |
| c8c440 | Amount over refundable balance | POST /transactions/:id/refund | Fresh merchant payment 10050 | Send refund of 10051 | 400, Refund amount exceeds the refundable balance | 400 Bad Request, same message | Pass |
| ac0fdb | Wrong PIN | POST /transactions/:id/refund | Merchant PIN correct | Send with pin 99999 | 401 or 403 (open with instructor) | 401 Unauthorized, Incorrect PIN | Pass |
| f48b5e | Locked PIN | POST /transactions/:id/refund | Merchant locked after three wrong attempts | Send with correct PIN | 403, PIN is locked. Try again later. | Message matches, status 403 | pass |
| 5a723b | Merchant balance too low | POST /transactions/:id/refund | Merchant drained below amount minus feeReturned | Send refund of 3333 | 400, Insufficient balance | 400 Bad Request, Insufficient balance | Pass |

---

### 2.12 GET /transactions

| ID | Short Title | Endpoint | Pre-conditions | Steps | Expected Status Code + Result | Actual Status Code + Result | Verdict |
|---|---|---|---|---|---|---|---|
| (not captured) | Sender sees own transactions | GET /transactions | custA has a send | Send GET /transactions with custAToken | 200, includes the send, every item involves custA | 200 OK | Pass |
| (not captured) | Ascending order | GET /transactions?sort_by=asc | custA has transactions | Send with custAToken | 200, oldest first | 200 OK | Pass |
| (not captured) | Descending order for merchant | GET /transactions?sort_by=desc | Merchant has payments and refunds | Send with merchantToken | 200, newest first | 200 OK | Pass |
| (not captured) | Filter by type | GET /transactions?filter_field=type&filter_value=send | custA has a send | Send with custAToken | 200, all items type send | 200 OK | Pass |
| (not captured) | Admin filter by status | GET /transactions?filter_field=status&filter_value=reversed | Reversed payment exists | Send with loginAdminToken | 200, only reversed items | 200 OK | Pass |
| (not captured) | Receiver filter by amount | GET /transactions?filter_field=amount&filter_value=10050 | custB received 10050 | Send with custBToken | 200, only amount 10050 | 200 OK | Pass |
| (not captured) | Admin sees all | GET /transactions | Transactions between other users exist | Send with loginAdminToken | 200, includes transactions not involving admin | 200 OK | Pass |
| (not captured) | Agent filter by sender | GET /transactions?sort_by=desc&filter_field=fromUserId&filter_value=agentId | Agent has sent transactions | Send with agentToken | 200, only items where agent is sender | 200 OK | Pass |
| d7fbe63a | No token | GET /transactions | None | Send with no Authorization header | 401, Missing token | 401 Unauthorized, Missing token | Pass |
| 3295b2 | Invalid sort value | GET /transactions?sort_by=sideways | None | Send with custAToken | 400, sort_by must be asc or desc | 400 Bad Request, same message | Pass |
| ace79d | Field without value | GET /transactions?filter_field=type | None | Send with custAToken | 400, filter_field and filter_value must be provided together | 400 Bad Request, same message | Pass |
| 4363d1 | Value without field | GET /transactions?filter_value=send | None | Send with custAToken | 400, filter_field and filter_value must be provided together | 400 Bad Request, same message | Pass |
| 4ef571 | Invalid filter field | GET /transactions?filter_field=nonsense&filter_value=x | None | Send with custAToken | 400, error lists the allowed fields | 500 Internal Server Error | Fail |
| (not captured) | Unrelated customer sees only own | GET /transactions | custC is not a party to custA or custB transactions | Send with custCToken | 200, no transaction where custC is not a party | 200 OK (body not captured) | Pass (confirm body) |
| (not captured) | Agent filter with no matches | GET /transactions?filter_field=type&filter_value=refund | Agent is not in any refund | Send with agentToken | 200, empty array | 200 OK (body not captured) | Pass (confirm body) |
| (not captured) | Case-insensitive status filter | GET /transactions?filter_field=status&filter_value=COMPLETED | custA has completed transactions | Send with custAToken | 200, matches completed items | 200 OK (body not captured) | Pass (confirm body) |

---
### 2.13 GET /transactions/:id

| ID | Short Title | Endpoint | Pre-conditions | Steps | Expected Status Code + Result | Actual Status Code + Result | Verdict |
|---|---|---|---|---|---|---|---|
| 996fd0 | Sender views own send | GET /transactions/:id | Send from the send run | Send with custAToken | 200, own ledger entries only, timeline oldest first | 200 OK | Pass |
| 3b0555 | Receiver views own send | GET /transactions/:id | Same send | Send with custBToken | 200, own ledger entries only | 200 OK | Pass |
| 75c051 | Admin views send | GET /transactions/:id | Same send | Send with loginAdminToken | 200, all ledger entries including FEE_POOL | 200 OK | Pass |
| d1ac32 | Merchant views payment | GET /transactions/:id | mpTxnPartial | Send with merchantToken | 200, merchant's entries only, timeline shows payment | 200 OK | Pass|
| 45b2ab | Merchant views refund it sent | GET /transactions/:id | refundId1 | Send with merchantToken | 200, type refund, merchant's entries only | 200 OK | Pass |
| 4407dd | Customer views refund it received | GET /transactions/:id | refundId1 | Send with custAToken | 200, custA's entries only | 200 OK | Pass |
| 7f0b45 | Admin views reversed payment | GET /transactions/:id | mpTxnReversed | Send with loginAdminToken | 200, status reversed, timeline has reversed event | 200 OK | Pass |
| 3c6167 | No token | GET /transactions/:id | None | Send with no Authorization header | 401, Missing token | 401 Unauthorized, Missing token | Pass |
| d9762f | Unknown ID | GET /transactions/:id | Random UUID not in database | Send with custAToken | 404, Transaction not found | 404 Not Found, Transaction not found | Pass |
| bc8599 | Unrelated customer views send | GET /transactions/:id | custC is not a party | Send with custCToken | 403, You do not have permission to view this transaction | 200 OK | Fail |
| 8e6277 | Non-party merchant views payment | GET /transactions/:id | Second merchant is not the receiver | Send with second merchant token | 403, same message | 200 OK | Fail  |
| bbea18 | Agent views send | GET /transactions/:id | Agent is not a party | Send with agentToken | 403, same message | 200 OK | Fail  |
| 409109 | Customer views payment they didn't make | GET /transactions/:id | custA is not a party to mpTxnPartial | Send with custAToken | 403, same message | 200 OK | Fail (see Defect 1) |
| 99ccfc | Malformed ID | GET /transactions/:id | None | Send with ID "abc" | Not defined in spec. A 500 is a defect | 500 Internal Server Error | Fail  |

---
### 2.14 GET /transactions/:id/timeline

| ID | Short Title | Endpoint | Pre-conditions | Steps | Expected Status Code + Result | Actual Status Code + Result | Verdict |
|---|---|---|---|---|---|---|---|
| T1 | Sender views send timeline | GET /transactions/:id/timeline | sendTxnId exists | custAToken, no query | 200, array oldest first | 200 OK | Pass  |
| T2 | Receiver views newest first | GET /transactions/:id/timeline | sendTxnId exists | custBToken, sort_by=desc | 200, newest first | 200 OK | Pass  |
| T3 | Admin filters refunded events | GET /transactions/:id/timeline | mpTxnPartial has 2 refunds | loginAdminToken, filter_field=event&filter_value=refunded | 200, two refunded events | 200 OK | Pass  |
| T4 | Merchant views full payment timeline | GET /transactions/:id/timeline | mpTxnPartial with refunds | merchantToken, no query | 200, payment and both refunds in order | 200 OK | Pass |
| T5 | Admin views reversed timeline | GET /transactions/:id/timeline | mpTxnReversed exists | loginAdminToken, no query | 200, last event reversed | 200 OK | Pass |
| T6 | Refund receiver views refund timeline | GET /transactions/:id/timeline | refundId1 exists | custAToken, no query | 200, refund timeline | 200 OK | Pass |
| T7 | Filter by actor role | GET /transactions/:id/timeline | sendTxnId exists | custAToken, filter_field=actorRole&filter_value=customer | 200, only customer actor events | 200 OK | Pass |
| T8 | Uppercase filter field and value | GET /transactions/:id/timeline | mpTxnPartial exists | merchantToken, filter_field=EVENT&filter_value=REFUNDED | 200, same as T3 | 200 OK | Pass |
| T9 | No token | GET /transactions/:id/timeline | None | No Authorization header | 401, Missing token | 401, Missing token | Pass |
| T10 | Unknown ID | GET /transactions/:id/timeline | Random valid UUID not in database | custAToken | 404, Transaction not found | 404, Transaction not found | Pass |
| T11 | Unrelated customer views timeline | GET /transactions/:id/timeline | custC is not a party | custCToken on sendTxnId | 403, no permission | 200 OK | Fail (Defect bc8599) |
| T12 | Agent views timeline | GET /transactions/:id/timeline | Agent is not a party | agentToken on sendTxnId | 403, no permission | 200 OK | Fail (Defect bc8599) |
| T13 | Invalid sort value | GET /transactions/:id/timeline | sendTxnId exists | sort_by=sideways | 400, error names sort_by | 400, "sort_by must be asc or desc" | Pass |
| T14 | Filter field without value | GET /transactions/:id/timeline | sendTxnId exists | filter_field=event only | 400, fields must be given together | 400, "filter_field and filter_value must be provided together" | Pass |
| T15 | Invalid filter field name | GET /transactions/:id/timeline | sendTxnId exists | filter_field=nonsense&filter_value=x | 400, error lists allowed fields | 500, "Internal server error" | Fail (Defect f1f0cf) |

---
### 2.15 GET /wallet

| ID | Short Title | Endpoint | Pre-conditions | Steps | Expected Status Code + Result | Actual Status Code + Result | Verdict |
|---|---|---|---|---|---|---|---|
| 002987 | Customer BASIC unverified, no usage | GET /wallet | Customer with BASIC/unverified, no usage | Send with custAToken | 200, balance, BASIC, unverified, limits and maxBalance as specified | 200 OK | Pass|
| 6dd5fe | Customer BASIC rejected, some usage | GET /wallet | Rejected KYC, usage 200000 / 800000 | Send with rejected customer token | 200, BASIC, rejected, usage 200000 / 800000 | 200 OK | Pass |
| 58f4f2 | Customer BASIC submitted, at daily limit | GET /wallet | Submitted KYC, dailyUsed 1000000 | Send with submitted customer token | 200, BASIC, submitted, dailyUsed 1000000 | 200 OK | Pass |
| 4f430b | Customer FULL verified, no usage | GET /wallet | KYC approved, no usage | Send with custBToken | 200, FULL, verified, FULL limits, usage 0 / 0 | 200 OK | Pass |
| 454ced | Customer BASIC unverified, some usage | GET /wallet | BASIC/unverified, usage 200000 / 800000 | Send with custAToken | 200, BASIC, usage 200000 / 800000 | 200 OK | Pass |
| f1b9fc | Customer BASIC rejected, at daily limit | GET /wallet | Rejected KYC, dailyUsed 1000000 | Send with rejected customer token | 200, BASIC, dailyUsed 1000000 | 200 OK | Pass |
| 15749e | Customer BASIC submitted, no usage | GET /wallet | Submitted KYC, no usage | Send with submitted customer token | 200, BASIC, usage 0 / 0 | 200 OK | Pass |
| 07d794 | Customer FULL verified, some usage | GET /wallet | KYC approved, usage 200000 / 800000 | Send with custBToken | 200, FULL, usage 200000 / 800000 | 200 OK | Pass |
| aae73c | Customer BASIC unverified, at daily limit | GET /wallet | BASIC/unverified, dailyUsed 1000000 | Send with custAToken | 200, BASIC, dailyUsed 1000000 | 200 OK | Pass |
| 9ff3ae | Customer BASIC rejected, no usage | GET /wallet | Rejected KYC, no usage | Send with rejected customer token | 200, BASIC, usage 0 / 0 | 200 OK | Pass |
| cd6387 | Customer BASIC submitted, some usage | GET /wallet | Submitted KYC, usage 200000 / 800000 | Send with submitted customer token | 200, BASIC, usage 200000 / 800000 | 200 OK | Pass |
| 0a56f2 | Customer FULL verified, at daily limit | GET /wallet | KYC approved, dailyUsed 5000000 | Send with custBToken | 200, FULL, dailyUsed 5000000 | 200 OK | Pass |
| 854d9a | Agent, no usage | GET /wallet | Agent with no usage | Send with agentToken | 200, FULL limits, maxBalance null, usage 0 / 0 | 200 OK | Pass|
| 832fe4 | Agent, some usage | GET /wallet | Agent usage 200000 / 800000 | Send with agentToken | 200, FULL limits, maxBalance null | 200 OK | Pass |
| 1ca2df | Agent, at daily limit | GET /wallet | Agent dailyUsed 5000000 | Send with agentToken | 200, FULL limits, maxBalance null, dailyUsed 5000000 | 200 OK | Pass |
| 2ebc96 | Merchant, no usage | GET /wallet | Merchant with no usage | Send with merchantToken | 200, FULL limits, maxBalance null, usage 0 / 0 | 200 OK | Pass |
| ba6f67 | Merchant, some usage | GET /wallet | Merchant usage 200000 / 800000 | Send with merchantToken | 200, FULL limits, maxBalance null | 200 OK | Pass |
| 9cc8fc | Merchant, at daily limit | GET /wallet | Merchant dailyUsed 5000000 | Send with merchantToken | 200, FULL limits, maxBalance null, dailyUsed 5000000 | 200 OK | Pass  |
| cbde58 | Admin caller | GET /wallet | Admin token | Send with loginAdminToken | 403, "Admin accounts do not have a wallet" | 403 | Pass  |
| b53ac5 | No token | GET /wallet | None | Send with no Authorization header | 401, "Missing token" | 401 | Pass |

--

### 2.16 GET /wallet/statement

| ID | Short Title | Endpoint | Pre-conditions | Steps | Expected Status Code + Result | Actual Status Code + Result | Verdict |
|---|---|---|---|---|---|---|---|
| 1 | Customer with no entries | GET /wallet/statement | Customer has no ledger entries | Send with custAToken | 200, empty array | 200 | Pass |
| 2 | Customer, one entry, id filter | GET /wallet/statement | One entry for customer | `?sort_by=asc&filter_field=id&filter_value={{entryId}}` | 200, one entry with that id | 200 | Pass |
| 3 | Customer, transaction filter, newest first | GET /wallet/statement | Several entries including fee | `?sort_by=desc&filter_field=transactionId&filter_value={{sendTxnId}}` | 200, that transaction's entries, newest first | 200 | Pass |
| 4 | Agent with no entries, other user's transaction | GET /wallet/statement | Agent has no entries | `?sort_by=asc&filter_field=transactionId&filter_value={{sendTxnId}}` | 200, empty array, no other user's entries | 200 | Pass |
| 5 | Agent, one entry, fee filter | GET /wallet/statement | One entry for agent | `?filter_field=kind&filter_value=fee` | 200, only own fee entries | 200 | Pass |
| 6 | Agent, refund and reversal entries, newest first | GET /wallet/statement | Refund or reversal entries for agent | `?sort_by=desc` | 200, newest first, including refund or reversal entries | 200 | Pass |
| 7 | Merchant with no entries, id filter | GET /wallet/statement | Merchant has no entries | `?sort_by=desc&filter_field=id&filter_value={{entryId}}` | 200, empty array | 200 | Pass  |
| 8 | Merchant, debit filter | GET /wallet/statement | Several entries including fee | `?filter_field=direction&filter_value=debit` | 200, only debit entries | 200 | Pass|
| 9 | Merchant, refund filter, oldest first | GET /wallet/statement | Refund entries for merchant | `?sort_by=asc&filter_field=kind&filter_value=refund` | 200, refund entries, oldest first | 200 | Pass |
| 10 | Customer, amount filter on refund entries | GET /wallet/statement | Refund entries for customer | `?filter_field=amount&filter_value=1000` | 200, entries with amount exactly 1000 | 200 | Pass  |
| 11 | Agent, amount filter, oldest first | GET /wallet/statement | Several entries including fee | `?sort_by=asc&filter_field=amount&filter_value=500` | 200, entries with amount exactly 500 | 200 | Pass  |
| 12 | Merchant, amount filter, newest first | GET /wallet/statement | One entry for merchant | `?sort_by=desc&filter_field=amount&filter_value=1000` | 200, matching entries only | 200 | Pass  |
| 13 | Customer with no entries, balance filter | GET /wallet/statement | Customer has no entries | `?filter_field=balanceAfter&filter_value=957201` | 200, empty array | 200 | Pass  |
| 14 | Customer with no entries, timestamp filter | GET /wallet/statement | Customer has no entries | `?filter_field=createdAt&filter_value={{entryCreatedAt}}` | 200, empty array | 200 | Pass |
| 15 | Customer with no entries, credit filter | GET /wallet/statement | Customer has no entries | `?sort_by=asc&filter_field=direction&filter_value=credit` | 200, empty array | 200 | Pass |
| 16 | Customer with no entries, fee filter | GET /wallet/statement | Customer has no entries | `?sort_by=desc&filter_field=kind&filter_value=fee` | 200, empty array | 200 | Pass |
| 17 | Agent, one entry, balance filter | GET /wallet/statement | One entry for agent | `?sort_by=asc&filter_field=balanceAfter&filter_value={{entryBalanceAfter}}` | 200, the matching entry | 200 | Pass  |
| 18 | Agent, one entry, timestamp filter | GET /wallet/statement | One entry for agent | `?sort_by=asc&filter_field=createdAt&filter_value={{entryCreatedAt}}` | 200, the matching entry | 200 | Pass|
| 19 | Agent, one entry, credit filter | GET /wallet/statement | One entry for agent | `?sort_by=desc&filter_field=direction&filter_value=credit` | 200, credit entries only | 200 | Pass |
| 20 | Agent, several entries, id filter | GET /wallet/statement | Several entries for agent | `?filter_field=id&filter_value={{entryId}}` | 200, one entry with that id | 200 | Pass |
| 21 | Merchant, one entry, transaction filter | GET /wallet/statement | One entry for merchant | `?filter_field=transactionId&filter_value={{mpTxnPartial}}` | 200, that transaction's merchant entries | 200 | Pass |
| 22 | Merchant, one entry, oldest first | GET /wallet/statement | One entry for merchant | `?sort_by=asc` | 200, one entry | 200 | Pass |
| 23 | Merchant, several entries, balance filter | GET /wallet/statement | Several entries including fee | `?sort_by=desc&filter_field=balanceAfter&filter_value={{entryBalanceAfter}}` | 200, matching entries only | 200 | Pass |
| 24 | Merchant, several entries, timestamp filter | GET /wallet/statement | Several entries including fee | `?sort_by=desc&filter_field=createdAt&filter_value={{entryCreatedAt}}` | 200, matching entries, newest first | 200 | Pass |
| 25 | Customer with no entries, amount filter | GET /wallet/statement | Customer has no entries | `?filter_field=amount&filter_value=1000` | 200, empty array | 200 | Pass |
| 26 | Customer, all entries, newest first | GET /wallet/statement | Several entries including fee | `/wallet/statement` | 200, all own entries, newest first, balance chain holds | 200 | Pass |
| 27 | Customer, fee filter on several entries | GET /wallet/statement | Several entries including fee | `?filter_field=kind&filter_value=fee` | 200, only fee entries | 200 | Pass  |
| 28 | Customer, id filter on refund entry | GET /wallet/statement | Refund or reversal entries | `?filter_field=id&filter_value={{refundEntryId}}` | 200, one entry | 200 | Pass  |
| 29 | Customer, transaction filter on refund | GET /wallet/statement | Refund or reversal entries | `?filter_field=transactionId&filter_value={{refundId1}}` | 200, refund entries for that transaction | 200 | Pass  |
| 30 | Customer, credit filter on refund entries | GET /wallet/statement | Refund or reversal entries | `?filter_field=direction&filter_value=credit` | 200, credit entries only | 200 | Pass  |
| 31 | Customer, balance filter on refund entries | GET /wallet/statement | Refund or reversal entries | `?filter_field=balanceAfter&filter_value={{entryBalanceAfter}}` | 200, matching entries | 200 | Pass  |
| 32 | Customer, timestamp filter on refund entries | GET /wallet/statement | Refund or reversal entries | `?filter_field=createdAt&filter_value={{entryCreatedAt}}` | 200, matching entries | 200 | Pass  |
| 33 | Invalid sort value | GET /wallet/statement | Customer token | `?sort_by=sideways` | 400, "sort_by must be asc or desc" | 400 | Pass  |
| 34 | Filter field without value | GET /wallet/statement | Customer token | `?filter_field=kind` | 400, "filter_field and filter_value must be provided together" | 400 | Pass  |
| 35 | Filter value without field | GET /wallet/statement | Customer token | `?filter_value=debit` | 400, same message | 400 | Pass  |
| 36 | Invalid filter field | GET /wallet/statement | Customer token | `?filter_field=nonsense&filter_value=x` | 400, lists allowed fields | 400 | Pass  |
| 37 | Admin caller | GET /wallet/statement | Admin token | `/wallet/statement` | 403, "Admin accounts do not have a wallet" | 403 | Pass  |
| 38 | No token | GET /wallet/statement | None | `/wallet/statement`, no Authorization header | 401, "Missing token" | 401 | Pass  |

---

### 2.17 POST /admin/users/:id/status

| ID | Short Title | Endpoint | Pre-conditions | Steps | Expected Status Code + Result | Actual Status Code + Result | Verdict |
|---|---|---|---|---|---|---|---|
| 454fab | Suspend an active customer | POST /admin/users/:id/status | Customer A active | Admin sends `{ "status": "suspended" }` | 200, User object with status suspended | 200 | Pass  |
| e97797 | Re-activate that customer | POST /admin/users/:id/status | Customer A suspended | Admin sends `{ "status": "active" }` | 200, User object with status active | 200 | Pass  |
| a9a684 | Suspend an already suspended customer | POST /admin/users/:id/status | Customer B suspended | Admin sends `{ "status": "suspended" }` | 409, "User is already suspended" | 409, "User is already suspended" | Pass |
| 299a06 | Activate an already active customer | POST /admin/users/:id/status | Customer A active | Admin sends `{ "status": "active" }` | 409, "User is already active" | 409, "User is already active" | Pass |
| 3fdae0 | Suspend an active agent | POST /admin/users/:id/status | Agent active | Admin sends `{ "status": "suspended" }` | 200, User object with status suspended | 200 | Pass |
| 7d2d4c | Re-activate the agent | POST /admin/users/:id/status | Agent suspended | Admin sends `{ "status": "active" }` | 200, User object with status active | 200 | Pass |
| 199971 | Suspend an active merchant | POST /admin/users/:id/status | Merchant active | Admin sends `{ "status": "suspended" }` | 200, User object with status suspended | 200 | Pass  |
| 8c70e1 | Re-activate the merchant | POST /admin/users/:id/status | Merchant suspended | Admin sends `{ "status": "active" }` | 200, User object with status active | 200 | Pass  |
| 0ac75d | Suspend the seeded admin | POST /admin/users/:id/status | Seeded admin account | Admin sends `{ "status": "suspended" }` | 400, "Admin accounts cannot be suspended" | 400, "Admin accounts cannot be suspended" | Pass |
| 37466d | Activate the seeded admin | POST /admin/users/:id/status | Seeded admin account active | Admin sends `{ "status": "active" }` | Spec doesn't define this case: 409 "User is already active" or 400 "Admin accounts cannot be suspended" | 400, "Admin accounts cannot be suspended" | pass |
| e25c41 | Invalid status value | POST /admin/users/:id/status | Customer A | Admin sends `{ "status": "banned" }` | 400, "status must be one of active, suspended" | 400, "status must be one of active, suspended" | Pass |
| 2a9013 | Missing status field | POST /admin/users/:id/status | Customer A | Admin sends `{}` | 400, same message (spec doesn't define this case) | 400, "status must be one of active, suspended" | Pass  |
| af8c6c | Unknown user ID | POST /admin/users/:id/status | Random valid UUID not in database | Admin sends `{ "status": "suspended" }` | 404, "User not found" | 404, "User not found" | Pass |
| 685850 | Customer caller | POST /admin/users/:id/status | Customer B active | Customer A token sends `{ "status": "suspended" }` | 403, "Only admin accounts can perform this action" | 200 | Fail  |
| c163d9 | Agent caller | POST /admin/users/:id/status | Customer B active | Agent token sends `{ "status": "suspended" }` | 403, same message | 200 | Fail  |
| 59aa40 | Merchant caller | POST /admin/users/:id/status | Customer B active | Merchant token sends `{ "status": "suspended" }` | 403, same message | 200 | Fail  |
| b9e84e | No token | POST /admin/users/:id/status | Customer B active | Request with no Authorization header | 401, "Missing token" | 401, "Missing token" | Pass |

## 3. Defect Reports

### 3.1 /auth/register

#### Defect faa129

| Field | Details |
|---|---|
| **ID** | faa129 |
| **Title** | Email case sensitivity |
| **Severity** | High |
| **Test Case No.** | faa129 |
| **Flag** | can create duplicate accounts for one person |

**Steps to Reproduce**
1. Register a user with an email `alice@example.com`, in lower case.
2. `POST /auth/register` with the same email in a upper case, for example `Alice@Example.com`, with other valid fields.

**Expected:** 409 `Email already in use`.

**Actual:** 201 Created. A account is created with the same email upper-case.

---
#### Defect 3628ba

| Field | Details |
|---|---|
| **ID** | 3628ba |
| **Title** | Phone number format is not validated on registration |
| **Severity** | Medium |
| **Test Case No.** | 3628ba, 77620f, 018656 |
| **Flag** | One root cause for all three cases |

**Steps to Reproduce**
1. `POST /auth/register` with a valid body, and `phone` = `01211111111` (second digit 2), then `0171111111` (10 digits), then `017111111111` (12 digits).

**Expected:** 400 `phone must be a valid 11-digit Bangladeshi mobile number`.

**Actual:** 201 Created for all three. Accounts with invalid phone numbers are stored.

---

#### Defect 635b03

| Field | Details |
|---|---|
| **ID** | 635b03 |
| **Title** | Password of 5 characters accepted |
| **Severity** | Medium |
| **Test Case No.** | 635b03 |
| **Flag** | None |

**Steps to Reproduce**
1. `POST /auth/register` with a valid body and `password` = `5 characters`.

**Expected:** 400 `Password must be at least 6 characters long`.

**Actual:** 201 Created. The account is created with a 5-character password.

---

### 3.2 POST /auth/login

No defects were found for `/auth/login`.

---

### 3.3 GET /me

No defects were found for `GET /me`.

---

### 3.4 POST /me/pin
No defects were confirmed for `POST /me/pin`.

---

### 3.5 POST /kyc
No defects are confirmed for `POST /kyc`

---

### 3.6 GET /kyc
No defects are confirmed for `GET /kyc`

---

### 3.7 POST /transactions/cash-in

#### Defect 672233

| Field | Details |
|---|---|
| **ID** | 672233|
| **Title** | Cash-in commission rounds down instead of half up |
| **Severity** | Medium |
| **Test Case No.** | 672233, 66e5af |
| **Flag** | Same result for BASIC and FULL customers |

**Steps to Reproduce**
1. Agent sends `POST /transactions/cash-in` with `amount` = `100100`.

**Expected:** `agentCommission` = 501 (0.5% of 100100 is 500.5, rounded half up).

**Actual:** `agentCommission` = 500.

---

#### Defect 672233 (ledger balances)

| Field | Details |
|---|---|
| **ID** | 672233 |
| **Title** | Cash-in ledger balanceAfter values shows balance before balance |
| **Severity** | Medium |
| **Test Case No.** | 672233, 66e5af |
| **Flag** | Confirmed with `GET /wallet` |

**Steps to Reproduce**
1. Agent sends a 100100 cash-in to a customer.
2. Read the `ledgerEntries` in the response.

**Expected:** The customer's credit `balanceAfter` equals the customer's previous balance plus 100100. The agent's commission credit `balanceAfter` equals the agent's previous debit `balanceAfter` plus 500.

**Actual:**
- BASIC case: the customer's credit shows `balanceAfter` = 2000. The agent's commission credit shows 9897910, which is the debit `balanceAfter` (9998010) minus 100100.
- FULL case: the customer's credit shows `balanceAfter` = 1000. The agent's commission credit shows 9598115, which is the debit `balanceAfter` (9698215) minus 100100.

---

#### Defect cbd584

| Field | Details |
|---|---|
| **ID** | cbd584 |
| **Title** | Zero and negative cash-in amounts cause a server error |
| **Severity** | High |
| **Test Case No.** | cbd584, e9666d |
| **Flag** | Amount validation fails before the 400 check |

**Steps to Reproduce**
1. Agent sends `POST /transactions/cash-in` with `amount` = `0`, then with `amount` = `-500`.

**Expected:** 400 `amount must be a positive integer (poisha)`.

**Actual:** 500 `Internal server error` for both.

---

#### Defect c30662

| Field | Details |
|---|---|
| **ID** | c30662 |
| **Title** | Reusing an Idempotency-Key with a different body creates a new transaction |
| **Severity** | High |
| **Test Case No.** | c30662,9a805e |
| **Flag** | Money moves a second time |

**Steps to Reproduce**
1. Agent sends a cash-in of 5000 to customer A with key K.
2. Agent sends a cash-in of 5500 to customer B with the same key K.

**Expected:** 409 (the key was already used for a different request).

**Actual:** 201 Created. A second transaction for 5500 was created.

---
### 3.8 POST /transactions/send

#### Defect aa56bc

| Field | Details |
|---|---|
| **ID** | aa56bc |
| **Title** | Send fee rounds down instead of half up for 150050 |
| **Severity** | Medium |
| **Test Case No.** | aa56bc, 365f7b |
| **Flag** | Same result for BASIC and FULL senders |

**Steps to Reproduce**
1. Sender sends `POST /transactions/send` with `amount` = `150050`.

**Expected:** `fee` = 1501 (1% of 150050 is 1500.5, rounded half up).

**Actual:** `fee` = 1500.

---

#### Defect b14515

| Field | Details |
|---|---|
| **ID** | b14515 |
| **Title** | Zero amount on send causes a server error |
| **Severity** | High |
| **Test Case No.** | b14515 |
| **Flag** | Same root cause as cash-in Defect cbd584 |

**Steps to Reproduce**
1. Sender sends `POST /transactions/send` with `amount` = `0`.

**Expected:** 400 `amount must be a positive integer (poisha)`.

**Actual:** 500 `Internal server error`.

---
### 3.9 POST /transactions/cash-out

#### Defect 4c50d3

| Field | Details |
|---|---|
| **ID** | 4c50d3 *(last 6 characters of `_lab.requestId`)* |
| **Title** | Cash-out fee rounds down and the agent share is calculated from the wrong fee for 100100 |
| **Severity** | Medium |
| **Test Case No.** | 4c50d3, 9f89e7 |
| **Flag** | Same result for BASIC and FULL customers. The agent share error follows from the fee error |

**Steps to Reproduce**
1. Customer sends `POST /transactions/cash-out` with `amount` = `100100` to an active agent.

**Expected:** `fee` = 1502 (1.5% of 100100 is 1501.5, rounded half up). `agentCommission` = 1051 (floor of 70% of 1502). Customer debited 101602.

**Actual:** `fee` = 1501. `agentCommission` = 1050. The customer's debit is not confirmed in the captured response.

---

#### Defect 6f0d21

| Field | Details |
|---|---|
| **ID** | 6f0d21 |
| **Title** | Zero amount on cash-out causes a server error |
| **Severity** | High |
| **Test Case No.** | 6f0d21 |
| **Flag** | Same root cause as the zero-amount defects on send and cash-in |

**Steps to Reproduce**
1. Customer sends `POST /transactions/cash-out` with `amount` = `0`.

**Expected:** 400 `amount must be a positive integer (poisha)`.

**Actual:** 500 `Internal server error`.

---

### 3.10 POST /transactions/merchant-payment

#### Defect 7dedd5

| Field | Details |
|---|---|
| **ID** | 7dedd5 *(last 6 characters of `_lab.requestId`)* |
| **Title** | Merchant is credited the full amount; the merchant fee is not deducted |
| **Severity** | High |
| **Test Case No.** | 7dedd5, 5f501c, ae5a3e, 70186a, 13be5d, 712a5a, 5ded54 (and 59c0ad, 41790e for the same symptom) |
| **Flag** | Affects every positive case, for BASIC and FULL customers |

**Steps to Reproduce**
1. Customer pays 1000 to an active merchant with `POST /transactions/merchant-payment`.
2. Check the merchant's ledger entry for this payment.

**Expected:** Merchant credited +990 (1000 minus fee 10). Customer debited exactly 1000. Fee 10 goes to FEE_POOL.

**Actual:** Merchant credited +1000. The response's fee does not reduce the merchant's credit.

---

#### Defect 59c0ad

| Field | Details |
|---|---|
| **ID** | 59c0ad *(last 6 characters of `_lab.requestId`)* |
| **Title** | Merchant fee rounds down instead of half up for 10050 |
| **Severity** | Medium |
| **Test Case No.** | 59c0ad, 41790e |
| **Flag** | The `merchantFee` field (100) doesn't match the merchant's credit (+10050) in the same response |

**Steps to Reproduce**
1. Customer pays 10050 to an active merchant.

**Expected:** `merchantFee` = 101 (1% of 10050 is 100.5, rounded half up). Merchant credited +9949.

**Actual:** `merchantFee` = 100. Merchant credited +10050.

---

#### Defect 8cd46f7a

| Field | Details |
|---|---|
| **ID** | 9b0afa *(last 6 characters of `_lab.requestId` for N9)* |
| **Title** | Zero amount on merchant payment causes a server error |
| **Severity** | High |
| **Test Case No.** | 9b0afa |
| **Flag** | Same root cause as the zero-amount defects on send, cash-in and cash-out |

**Steps to Reproduce**
1. Customer sends `POST /transactions/merchant-payment` with `amount` = `0`.

**Expected:** 400 `amount must be a positive integer (poisha)`.

**Actual:** 500 `Internal server error`.

---

### 3.11 POST /transactions/:id/refund

#### Defect 6aac84

| Field | Details |
|---|---|
| **ID** | 6aac84 *(last 6 characters of `_lab.requestId`)* |
| **Title** | Refund does not return the merchant's fee share |
| **Severity** | High |
| **Test Case No.** | 6aac84, 473b81, b1987d, 759be1 |
| **Flag** | Root cause is likely the merchant payment defect 7dedd5: the merchant fee is never deducted from the merchant, so there is no fee to return |

**Steps to Reproduce**
1. Merchant receives a 10050 payment.
2. Merchant refunds 3333 with `POST /transactions/:id/refund`.

**Expected:** `feeReturned` = 33. Merchant net change −3300. Customer receives 3333.

**Actual:** Merchant net change −3333. No fee is returned. Full-refund and minimum-refund cases show the same pattern.

---

#### Defect 473b81

| Field | Details |
|---|---|
| **ID** | 473b81 *(last 6 characters of `_lab.requestId`)* |
| **Title** | Final refund returns the wrong fee share and doesn't match the merchant's net change |
| **Severity** | Medium |
| **Test Case No.** | 473b81 |
| **Flag** | The response's `feeReturned` (66) and the merchant's net change (−6717) contradict each other |

**Steps to Reproduce**
1. Refund 3333, then refund 6717 on the same payment.

**Expected:** Final `feeReturned` = 68 (101 minus the earlier 33). Total returned = 101. Merchant net −6649.

**Actual:** `feeReturned` = 66. Merchant net −6717.

---

#### Defect 97cce5

| Field | Details |
|---|---|
| **ID** | 97cce5 *(last 6 characters of `_lab.requestId`)* |
| **Title** | Refund of an unknown transaction ID returns a server error |
| **Severity** | Medium |
| **Test Case No.** | 97cce5 |
| **Flag** | The lookup doesn't handle a missing transaction |

**Steps to Reproduce**
1. Merchant sends `POST /transactions/:id/refund` with an ID that doesn't exist.

**Expected:** 404 `Transaction not found`.

**Actual:** 500 `Internal server error`.

---

#### Defect bd9d86

| Field | Details |
|---|---|
| **ID** | bd9d86 *(last 6 characters of `_lab.requestId`)* |
| **Title** | Zero amount on refund causes a server error |
| **Severity** | High |
| **Test Case No.** | bd9d86 |
| **Flag** | Same root cause as the zero-amount defects on send, cash-in, cash-out and merchant payment |

**Steps to Reproduce**
1. Merchant sends `POST /transactions/:id/refund` with `amount` = `0`.

**Expected:** 400 `amount must be a positive integer (poisha)`.

**Actual:** 500 `Internal server error`.

---
### 3.12  GET /transactions

#### Defect 4ef571

| Field | Details |
|---|---|
| **ID** | 4ef571 *(last 6 characters of `_lab.requestId`)* |
| **Title** | Invalid filter field returns a server error instead of a 400 |
| **Severity** | Medium |
| **Test Case No.** | 4ef571 |
| **Flag** | The filter validation doesn't reject unknown fields before the query runs |

**Steps to Reproduce**
1. Send `GET /transactions?filter_field=nonsense&filter_value=x` with a valid customer token.

**Expected:** 400, with an error that lists the allowed fields (`id`, `type`, `status`, `fromUserId`, `toUserId`, `amount`, `fee`, `parentTransactionId`, `createdAt`).

**Actual:** 500 `Internal server error`.

---

### 3.13 GET /transactions/:id

#### Defect bc8599

| Field | Details |
|---|---|
| **ID** | bc8599 *(last 6 characters of `_lab.requestId`)* |
| **Title** | Users who aren't a party to a transaction can read it |
| **Severity** | High |
| **Test Case No.** | bc8599, 8e6277, bbea18, 409109 |
| **Flag** | Data exposure. The visibility check on the detail route appears to be missing, and the list route may be affected too |

**Steps to Reproduce**
1. Unrelated customer (custC) sends `GET /transactions/:id` for a send between custA and custB, with custC's token.
2. Repeat with a non-party merchant and agent, and with custA on a payment it didn't make.

**Expected:** 403 `You do not have permission to view this transaction`.

**Actual:** 200 OK. The full transaction is returned, including its ledger entries and timeline.

---

#### Defect 99ccfc

| Field | Details |
|---|---|
| **ID** | 99ccfc *(last 6 characters of `_lab.requestId`)* |
| **Title** | Malformed transaction ID causes a server error |
| **Severity** | Medium |
| **Test Case No.** | 99ccfc |
| **Flag** | The spec doesn't define this case, but a 500 is always a defect |

**Steps to Reproduce**
1. Send `GET /transactions/abc` with a valid customer token.

**Expected:** 400 or 404. The exact status should match how the API handles other invalid input.

**Actual:** 500 `Internal server error`.

---

### 3.14 GET /transactions/:id/timeline

#### Defect f1f0cf

| Field | Details |
|---|---|
| **ID** | f1f0cf *(last 6 characters of `_lab.requestId`)* |
| **Title** | Invalid timeline filter field causes a server error |
| **Severity** | Medium |
| **Test Case No.** | T15 (f1f0cf) |
| **Flag** | Same symptom as Defect 4ef571 on `GET /transactions`. Likely the same filter validation code, so check both together |

**Steps to Reproduce**
1. Send `GET /transactions/:id/timeline?filter_field=nonsense&filter_value=x` with a valid sender token.

**Expected:** 400 with an error that lists the allowed filter fields.

**Actual:** 500 `Internal server error`.

---

### 3.15 GET /wallet
No defects are found form `GET /wallet`

---

### 3.16 GET /wallet/statement
No defects are found form `GET /wallet/statement`

---

### 3.17 POST /admin/users/:id/status

#### Defect 685850

| Field | Details |
|---|---|
| **ID** | 685850 *(last 6 characters of `_lab.requestId`)* |
| **Title** | Non-admin users can suspend other accounts |
| **Severity** | High (any customer, agent or merchant can suspend any account) |
| **Test Case No.** | 685850, c163d9, 59aa40 |
| **Flag** | Security. The role check on this endpoint is missing or not applied |

**Steps to Reproduce**
1. Log in as a customer, then send `POST /admin/users/{{customerBUserId}}/status` with body `{ "status": "suspended" }` using the customer's token.
2. Repeat with an agent token and a merchant token.

**Expected:** 403 `Only admin accounts can perform this action`, with customer B's status unchanged.

**Actual:** 200 OK. Customer B's account is changed to suspended for each caller.

---

## 4. Individual Reflections

**Arman Kabir (0112230478):** I handled the Auth, Transactions and Internal routes, and also the KYC and admin user-status routes. For Auth I tested register, login, GET /me and POST /me/pin, including the PIN lockout. For Transactions I wrote and ran the cases for cash-in, send, cash-out, merchant payment, refund, the transaction list, the transaction detail and the timeline. For the admin status route I tested suspending and re-activating accounts, the already-in-state and admin-account rules, and the caller checks. Most of the defects I logged came from these routes. The main ones were the fee and commission rounding errors, ledger balances that don't match the running total, a refund fee that doesn't match the merchant's net change, users who aren't part of a transaction being able to read its details and timeline, and non-admin users being able to suspend accounts. I also wrote the test plans and report sections for these routes and followed the five steps for each endpoint.

Endpoints: POST /auth/register, POST /auth/login, GET /me, POST /me/pin, POST /kyc, GET /kyc, /transactions/cash-in, /transactions/send, /transactions/cash-out, POST /transactions/merchant-payment, POST /transactions/:id/refund, GET /transactions, GET /transactions/:id, GET /transactions/:id/timeline, POST /admin/users/:id/status

---

**Tasniya Khan (011221522):** I tested GET /wallet across customer, agent and merchant accounts in each KYC and usage state, plus the admin and no-token cases, and every status code matched what I expected. For GET /wallet/statement, I covered the sort and filter options, the invalid parameter cases and the access rules for each role.

Endpoints: GET /wallet, GET /wallet/statement

---

**Anjon Biswas(0112230365):** I was responsible for testing the Admin module of the Wallet-Lite API. I worked on KYC submission listing, approval and rejection, agent float management, user suspension and reactivation, and transaction reversal. I configured the Postman environment, managed JWT tokens for different user roles, and performed positive and negative testing to verify authorization, input validation, HTTP status codes, and expected responses. I also worked on test case documentation, response verification, and recording request IDs for defect reporting.

Endpoints: GET /admin/kyc, POST /admin/kyc/:userId/approve, POST /admin/kyc/:userId/reject, POST /admin/agents/:id/float, POST /admin/users/:id/status, POST /admin/transactions/:id/reverse.

---

**Md. Reza (011221420):**  I worked on the Payment and Disputes module of the Wallet-Lite API.

Endpoints: POST /payment-requests, GET /payment-requests, GET /payment-requests/:id, POST /payment-requests/:id/accept, POST /payment-requests/:id/decline, POST /disputes, GET /disputes, GET /disputes/:id
