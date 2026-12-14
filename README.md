# User Management API Testing – Postman

## Overview
Beginner-friendly API testing portfolio project using Postman and JSONPlaceholder.

## Requests
| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/users/1` | Fetch user details |
| GET | `/users/999999` | Validate unknown user response |
| POST | `/users` | Simulate creating a user |
| PUT | `/users/1` | Simulate replacing user details |
| PATCH | `/users/1` | Simulate updating selected details |
| DELETE | `/users/1` | Simulate deleting a user |

## Import and execute
1. Open Postman and click **Import**.
2. Select `01_Postman_Collection/User_Management_API_Testing.postman_collection.json`.
3. Open the collection and send each request.
4. Check the **Test Results** tab.
5. Record actual response codes and results in the Excel workbooks.
6. Save your own screenshots in `05_Test_Evidence/`.

## Important limitation
JSONPlaceholder is a fake REST API. POST, PUT, PATCH and DELETE return simulated responses; changes are **not permanently stored** on the server. This is expected behaviour, not a defect.

## Portfolio honesty
Execute requests yourself before marking them Pass. Do not invent bugs. Record actual response times; 3000 ms is a practice threshold, not a universal SLA.

## Suggested GitHub repository
`User-Management-API-Testing-Postman`
