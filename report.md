# System Testing Report



# Auth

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
| Suspended customer token | Role customer, status suspended | Customer suspended | Not defined in spec, record actual result | Not defined |
| No Authorization header | None | None | Missing token | 401 |
| Malformed token | None | None | Not defined in spec, record actual result | Not defined |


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
| 8312a7 | Suspended customer token | GET /me | Customer suspended after login | Send GET /me with the suspended customer token | Not defined in spec, record actual result | 200 OK | Recorded |
| 1147b9 | No token | GET /me | None | Send GET /me with no Authorization header | 401, Missing token | 401 Unauthorized | Pass |
| 5e27ff | Malformed token | GET /me | None | Send GET /me with token abc.def.ghi | Not defined in spec, assumed 401 | 401 Unauthorized | Recorded |

---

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


## 4. Individual Reflections

**Arman Kabir (0112230478): POST /auth/register** accepts invalid phone numbers, 5-character passwords and case-sensitive emails
                            POST /auth/login** I used CIT to reduce 24 combinations to 11 cases. All 11 passed,
                            GET /me

