Title: Add status filtering to GET /v1/orders
Type: Task

## Motivation

Support agents handling large order volumes cannot ask the API for orders in one status. Every order comes back and the client filters them itself. As the number of orders grows, the response gets bigger and the support screens get slower.

## Scope

- `GET /v1/orders` takes an optional `status` query parameter
  - Supported values: `open`, `shipped`, `cancelled`
  - With the parameter, only orders in that status are returned
  - Without it, all orders are returned, as today
  - An unknown value returns 400

## Technical Details

New optional query parameter on `GET /v1/orders`:

- `status`: string, one of `open | shipped | cancelled`

New error code for an unknown value: `INVALID_ORDER_STATUS` (HTTP 400)

## QA

1. Filter by a valid status
   - Request `GET /v1/orders?status=open`
   - Only orders with status `open` are returned

2. Filter by each supported value
   - Repeat with `shipped` and `cancelled`
   - Only matching orders are returned each time

3. No status parameter
   - Request `GET /v1/orders`
   - All orders are returned, the same as before the change

4. Unknown status value
   - Request `GET /v1/orders?status=archived`
   - Returns 400 with the `INVALID_ORDER_STATUS` error code
