# System Testing Report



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


| Choice 1 | Choice 2 | Preconditions | Expected Response | Expected Status |
|---|---|---|---|---|
| Role: customer, valid phone (013), other fields valid | Name, email, phone, password, PIN all valid | None | Registered successfully | 201 |
| Role: admin | Other fields valid | None | role must be one of customer, agent, merchant | 400 |
| Phone: 0121…, 10 digits, 12 digits | Other fields valid | Phone not in use | phone must be a valid 11-digit Bangladeshi mobile number | 400 |
| Password: 5 characters | Other fields valid | None | Password must be at least 6 characters long | 400 |
| PIN: 4 digits, 6 digits, letters, number type | Other fields valid | None | PIN must be exactly 5 digits | 400 |
| Phone or email already in use | Other fields valid | Existing fixture user | Phone/Email already in use | 409 |

---
### 1.2 POST /auth/login

Choices and representative values:

| Choice | Values |
|---|---|
| Email | customer email , admin email, unknown email, missing |
| Password | correct for that account, wrong, missing |
| Account status | active, suspended (customers only, admins can't suspended) |

Before CIT there are 24 combinations (4 × 3 × 2). After CIT there are 12. Admin accounts can't be suspended, so the admin case is removed, leaving 11 cases.

| Choice 1 | Choice 2 | Preconditions | Expected Response | Expected Status |
|---|---|---|---|---|
| Customer, correct password | Active or suspended | Customer exists | Token returned | 200 |
| Admin, correct password | Active | Seeded admin exists | Token returned | 200 |
| Unknown email | Correct password | None | Invalid credentials | 401 |
| Customer, wrong password | Active | Customer exists | Invalid credentials | 401 |
| Email or password missing | Other field valid | None | email and password are required | 400 |
| Customer email with admin password | None | Customer and admin exist | Invalid credentials | 401 |

---
### 1.3 GET /me

Choices and representative values:

| Choice | Values |
|---|---|
| Token | none, active customer, admin, suspended customer, malformed |
| Account role | customer, admin |
| Account status | active, suspended |


| Choice 1 | Choice 2 | Preconditions | Expected Response | Expected Status |
|---|---|---|---|---|
| Active customer token | Role customer, status active | Customer logged in | User object for the customer | 200 |
| Admin token | Role admin, status active | Admin logged in | User object for the admin | 200 |
| Suspended customer token | Role customer, status suspended | Customer suspended | User object for the customer | 200 |
| No Authorization header | None | None | Missing token | 401 |
| Malformed token | None | None | invalid token | 401 |

---

### 1.4 POST /me/pin

Choices and representative values:

| Choice | Values |
|---|---|
| Token | none, customer, agent, merchant, admin |
| currentPin | correct, wrong, missing |
| newPin | valid, 4 digits, contains letters, missing, same as currentPin |
| Lockout counter | 0, 1, 2 wrong attempts, locked (3 consecutive wrong attempts) |



| Choice 1 | Choice 2 | Preconditions | Expected Response | Expected Status |
|---|---|---|---|---|
| Customer, agent or merchant token, correct currentPin, valid newPin | Counter 0 | Dedicated user with known PIN | PIN changed | 200 |
| No token | Other fields valid | None | Missing token | 401 |
| Admin token | Other fields valid | Seeded admin | Admin accounts do not have a PIN | 403 |
| currentPin or newPin missing | Other field valid | None | currentPin and newPin are required | 400 |
| newPin is 4 digits, or contains letters | Other fields valid | None | PIN must be exactly 5 digits | 400 |
| newPin equals currentPin | Other fields valid | None | New PIN must be different from the current PIN | 400 |
| Wrong currentPin | Counter 0 to 3 | Dedicated user | Wrong PIN gives 401. Third wrong attempt locks. | 401, then 403 when locked |
| Correct currentPin while locked | Counter locked | Locked user | PIN is locked | 403 |
| Correct currentPin after a wrong attempt | Counter 1 or 2 | Dedicated user | Counter clears, PIN changed | 200 |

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

| Choice 1 | Choice 2 | Preconditions | Expected Response | Expected Status |
|---|---|---|---|---|
| Unverified or rejected customer, valid details (fullName 2 to 100 characters, NID 10, 13 or 17 digits, DOB valid and at least 18) | Other fields valid | Customer exists | Submitted | 201 |
| No token, merchant, admin | Valid body | None | Only customer accounts can submit KYC / Missing token | 401 or 403 |
| Suspended customer | Valid body | Customer suspended | Your account is suspended | 403 |
| Submitted customer, verified customer | Valid body | KYC already submitted or verified | Already submitted or verified | 409 |
| fullName missing, 1 character, 101 characters | Other fields valid | None | fullName, nidNumber and dateOfBirth are required / not defined in spec | 400 |
| nidNumber with 9, 11, 18 digits, letters, missing | Other fields valid | None | nidNumber must be 10, 13 or 17 digits / required | 400 |
| NID used by a submitted account | Other fields valid | Another account has submitted that NID | NID is already registered to another account | 409 |
| dateOfBirth wrong format, impossible date, one day under 18, missing | Other fields valid | None | Matching date or age message | 400 |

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
| 22b453 | Suspended customer | POST /transactions/merchant-payment | Customer suspended | Send valid body with suspended token | Rejected, status to confirm with instructor | 403 Forbidden, Your account is suspended | Pass (status) |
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
| 8ca329 | Wrong PIN | POST /transactions/merchant-payment | Customer PIN 12345 | Send with pin 99999 | 401 or 403, to confirm with instructor | 401 Unauthorized, Incorrect PIN | Pass (status) |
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

## 4. Individual Reflections

**Arman Kabir (0112230478): POST /auth/register** accepts invalid phone numbers, 5-character passwords and case-sensitive emails POST /auth/login** I used CIT to reduce 24 combinations to 11 cases. All 11 passed, GET /me**, POST /me/pin**, POST /kyc**, GET /kyc**, /transactions/cash-in**, /transactions/send**, /transactions/cash-out**, POST /transactions/merchant-payment, POST /transactions/:id/refund**

