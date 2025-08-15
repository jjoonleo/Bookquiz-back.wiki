Payments Endpoints (Detailed)

Base: `/api/payments`

Confirm Payment (Toss)
- Method: POST `/api/payments/confirm`
- Request
```json
{
  "paymentKey": "string",
  "orderId": "string",
  "amount": 1000
}
```
- Response
```json
{
  "paymentKey": "string",
  "orderId": "string",
  "amount": 1000,
  "status": "CONFIRMED"
}
```

Notes
- The response fields map to your `TossPayment` entity/status; extend the DTO as needed.


