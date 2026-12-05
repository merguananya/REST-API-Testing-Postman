# API Test Design and Execution Notes

## Test Approach
The Postman collection is designed to validate REST API behavior using HTTP methods, status codes, JSON response structure, response-time checks, and collection variables.

## Coverage
- GET: retrieve resources
- POST: create bookings and authenticate
- PUT: replace booking details
- PATCH: modify selected booking fields
- DELETE: remove a booking
- Positive and negative scenarios
- Authentication and authorization checks

## Execution Sequence
Run requests in collection order. The create-booking request stores the returned booking ID. The authentication request stores the returned token. Later update and delete requests use those collection variables.

## Important
This is a prepared test design and importable collection. No live API execution has been performed for this portfolio. Update execution statuses and record actual responses only after running the requests in Postman.

## Known Dependencies
The public demo API may be rate-limited, temporarily unavailable, or return environment-dependent responses. The API's behavior should be checked at execution time.
