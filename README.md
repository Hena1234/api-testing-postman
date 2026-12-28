# API Testing Practice Portfolio (Postman + Newman)

Manual and automated API tests for two public demo APIs, written against practice specs.
Each collection has its own spec in the Overview, test cases grouped by feature, assertions in scripts, and a bug report in the Docs of every request that failed.

| Collection | Test server | Requests | Pass | Defect | Spec-server difference |
| --- | --- | --- | --- | --- | --- |
| [Hotel Booking API](collections/hotel-booking-api.postman_collection.json) | [Restful Booker](https://restful-booker.herokuapp.com) | 26 | 7 | 8 | 11 |
| [Pet Store API](collections/pet-store-api.postman_collection.json) | [Swagger Petstore](https://petstore.swagger.io/v2) | 21 | 10 | 9 | 2 |

Fails are sorted into three types: **Defect**, **Spec-server difference** (the server works but answers differently from the spec, to confirm with the spec owner) and **Test issue**.

## Repository layout

```
collections/
  hotel-booking-api.postman_collection.json   Postman Collection v2.1
  pet-store-api.postman_collection.json       Postman Collection v2.1
data/
  bookings-50.csv                             50 bookings for the data-driven folder
```

## How the tests are built

- **Expected status in the name:** every request name ends in the expected code, for example `TC-06 Name 51 characters [400]`.
- **Collection-level test script** runs after every request and checks:
  - the status code matches the `[code]` in the request name
  - the response arrives within 2 seconds
  - the response is JSON
- **Request-level scripts** check the body (for example, the returned order matches what was sent) and save ids (`bookingid`, `orderId`, `token`) in collection variables so later requests can use them.
- **Hotel Booking pre-request script** builds dates relative to today (yesterday, tomorrow, +1/+30/+31 nights) and 50/51-character names, so boundary tests never go stale.
- **Bug reports** live in each failing request's Docs: type, title, severity, related rule, steps to reproduce, expected and actual result, impact.

## 1. Hotel Booking API

Practice spec "Hotel Booking Management API v1", tested on Restful Booker.

**Functional requirements**

| ID | Feature | Expected |
| --- | --- | --- |
| FR-1 | Admin login, `POST /auth` | 200 + token |
| FR-2 | Create booking, `POST /booking` | 201 + bookingid |
| FR-3 | Get booking, `GET /booking/{id}` | 200 |
| FR-4 | Update booking, `PUT` / `PATCH /booking/{id}` (token in Cookie) | 200 |
| FR-5 | Cancel booking, `DELETE /booking/{id}` (token in Cookie) | 204 |

**Business rules:** BR-1 first/last name required, 1–50 characters, not spaces only · BR-2 totalprice integer 0–1,000,000 · BR-3 stay of 1–30 nights · BR-4 checkin not in the past · BR-5 dates in YYYY-MM-DD · BR-6 depositpaid is true/false. Invalid input returns 400, no token 401, invalid token 403, unknown booking 404. All responses JSON, within 2 seconds.

**Folders:** 01 Login · 02 Create · 03 Name · 04 Price · 05 Dates · 06 Read · 07 Update · 08 Cancel · 09 Bulk Create and Read (data-driven, 50 CSV rows)

**Defects**

| TC | Title | Severity |
| --- | --- | --- |
| TC-04 | Missing firstname returns 500 instead of 400 | Major |
| TC-06 | Booking created with a 51-character name | Not set |
| TC-07 | Booking created with a spaces-only name | Not set |
| TC-09 | Booking created with price 1,000,001 | Not set |
| TC-12 | Booking created for a 31-night stay | Not set |
| TC-13 | Booking created with checkout before checkin | Critical |
| TC-14 | Booking created with a past checkin date | Major |
| TC-15 | Booking created with date format YYYY/MM/DD | Not set |

**Spec-server differences:** successful creates return 200 instead of 201 (TC-03, 05, 08, 11, 16, 22, 23, 26); error responses are text/plain instead of JSON (TC-17); a missing token returns 403 instead of 401 (TC-19); a successful cancel returns 201 instead of 204 (TC-20).

**Pattern:** the server validates almost no input, so most negative tests create a booking instead of returning 400.

**Data-driven run (folder 09):** 50 iterations, 100 requests, 350 of 400 assertions passed. All 50 failures are the known 200-vs-201 difference on create; all 50 read-backs match the CSV. A single 404 in the first run did not reproduce and was classified as a shared-server issue.

## 2. Pet Store API

Practice spec "Pet Store Order API v1", tested on Swagger Petstore.

**Functional requirements**

| ID | Feature | Expected |
| --- | --- | --- |
| FR-1 | Login, `GET /user/login` | 200; wrong credentials 400 |
| FR-2 | Create order, `POST /store/order` | 200 + created order |
| FR-3 | Get order, `GET /store/order/{orderId}` | 200; unknown order 404 |
| FR-4 | Update order (re-POST with the same id) | 200 |
| FR-5 | Cancel order, `DELETE /store/order/{orderId}` | 200; unknown order 404 |
| FR-6 | Get inventory, `GET /store/inventory` with `api_key` header | 200; without key 401 |

**Business rules:** BR-1 only orderId 1–10 can be read, otherwise 400 · BR-2 quantity integer 1–10 · BR-3 petId positive and required · BR-4 status is placed, approved or delivered · BR-5 shipDate in ISO 8601 · BR-6 complete is true/false. All responses JSON, within 2 seconds.

**Folders:** 01 Login · 02 Create Order · 03 Get Order · 04 Update Order · 05 Cancel Order · 06 Get Inventory

**Defects**

| TC | Title | Severity |
| --- | --- | --- |
| TC-02 | Login succeeds with a wrong password and with a non-existent account | Critical |
| TC-04 | Order created with petId 0 when petId is missing | Major |
| TC-05 | Order created with quantity 0 | Major |
| TC-08 | Order created with quantity 11 | Minor |
| TC-09 | Order created with an invalid status | Minor |
| TC-10 | Invalid shipDate format returns 500 instead of 400 | Major |
| TC-11 | Text value for complete returns 500 instead of 400 | Major |
| TC-14 | orderId 11 returns an order instead of 400 | Major |
| TC-21 | Inventory returned without an api_key header | Critical |

**Spec-server differences:** orderId 0 and -1 return 404 instead of 400 (TC-13, TC-15).

## Run with Newman

```bash
npm install -g newman newman-reporter-htmlextra

# Pet Store: whole collection, in order
newman run collections/pet-store-api.postman_collection.json

# Hotel Booking: folders 01-08
newman run collections/hotel-booking-api.postman_collection.json \
  --folder "01. Login" --folder "02. Create" --folder "03. Name" --folder "04. Price" \
  --folder "05. Dates" --folder "06. Read" --folder "07. Update" --folder "08. Cancel"

# Hotel Booking: folder 09, data-driven with the CSV, HTML report
newman run collections/hotel-booking-api.postman_collection.json \
  --folder "09. Bulk Create and Read" \
  -d data/bookings-50.csv --delay-request 200 \
  -r cli,htmlextra --reporter-htmlextra-export reports/bulk-report.html
```

Both servers are shared public demos, and Restful Booker resets its data every few minutes. Requests that read, update or cancel depend on an id created earlier in the same run, so run the folders in order.

Credentials in the collections are the demo servers' published test values (Restful Booker `admin` / `password123`, Petstore `api_key: special-key`) and a practice Petstore account. None are real accounts.

## CI

A local Jenkins Freestyle job runs Newman on folder 09 and publishes the htmlextra report with the HTML Publisher plugin. The Jenkins configuration is not included in this repository.

## Tools

Postman · Newman · newman-reporter-htmlextra · Jenkins

## About this project

Built with AI assistance (Claude) for scripting and writing. The test design, test cases, result judgments and defect severities are my own.

## Related

- [playwright-portfolio](https://github.com/Hena1234/playwright-portfolio): UI test automation with Playwright and TypeScript
