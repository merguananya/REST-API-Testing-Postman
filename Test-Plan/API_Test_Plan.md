
# REST API Testing – Test Plan

## 1. Project Overview
This project focuses on testing REST API endpoints using Postman. The Restful Booker API is used as the application under test.

## 2. Objective
- Validate API functionality.
- Verify HTTP response status codes.
- Validate JSON response structure.
- Test CRUD operations.
- Verify authentication and authorization.
- Identify invalid input handling.

## 3. Application Under Test
Name: Restful Booker API

Base URL: https://restful-booker.herokuapp.com/

## 4. Scope of Testing

### In Scope
- GET booking records
- POST new booking
- GET booking by ID
- POST authentication
- PUT booking update
- PATCH partial booking update
- DELETE booking
- Negative testing
- Response validation

### Out of Scope
- Performance benchmarking
- Security penetration testing
- Production database testing

## 5. Testing Methodology
1. Understand API documentation.
2. Identify API endpoints.
3. Prepare test scenarios.
4. Create Postman requests.
5. Validate response codes.
6. Validate response body.
7. Document actual results.
8. Record reproducible defects.

## 6. Testing Types
- Functional API Testing
- Positive Testing
- Negative Testing
- CRUD Testing
- Authentication Testing
- Response Validation

## 7. Tools and Technologies
- Postman
- REST API
- JavaScript
- JSON
- GitHub

## 8. Entry Criteria
- API endpoint is available.
- Test scenarios are prepared.
- Postman collection is created.

## 9. Exit Criteria
- Planned test cases are executed.
- Actual results are documented.
- Defects are recorded where applicable.

## 10. Risks
- API downtime
- Network failures
- Rate limiting
- Authentication token expiration

## 11. Deliverables
- API Test Plan
- API Test Cases
- Postman Collection
- Test Execution Report
- Defect Report

## 12. Current Project Status
Test design and documentation have been prepared. Actual API execution is pending.