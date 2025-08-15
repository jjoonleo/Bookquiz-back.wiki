Books Endpoints (Detailed)

Base: `/api/books`

General
- Responses wrap payloads in `ApiResponse<T>`.
- Requires Bearer token unless your security allows otherwise (see Configuration/Security).

Create Book
- Method: POST `/api/books`
- Request
```json
{
  "title": "string (<=255)",
  "subtitle": "string|null (<=500)",
  "isbn": "string (<=30)",
  "publisher": "string (<=255)",
  "quizPrice": 1000,
  "maxAttempt": 3,
  "thumbnail": "https://..." ,
  "authors": "comma-separated or text (<=2000)",
  "translators": "string (<=2000)",
  "illustrators": "string (<=2000)"
}
```
- Response `data`
```json
{
  "id": 1,
  "title": "string",
  "subtitle": "string|null",
  "isbn": "string",
  "publisher": "string",
  "quizPrice": 1000,
  "maxAttempt": 3,
  "thumbnail": "https://...",
  "authors": "string",
  "translators": "string",
  "illustrators": "string"
}
```

Create Books (Bulk)
- Method: POST `/api/books/bulk`
- Request: array of the Create Book request objects
- Response `data`: array of Book responses

Get Book
- Method: GET `/api/books/{id}`
- Response `data`: Book response

Update Book
- Method: PUT `/api/books/{id}`
- Request: same shape as Create Book
- Response `data`: Book response

Delete Book
- Method: DELETE `/api/books/{id}`
- Response `data`: null

Validation
- Title, ISBN, Publisher, Authors are required
- `quizPrice` positive; `maxAttempt` positive
- Field length limits as noted above


