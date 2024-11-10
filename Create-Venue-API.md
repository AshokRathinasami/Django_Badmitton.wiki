### Request

```http
POST http://localhost:8000/api/venues/ HTTP/1.1
Authorization: Basic username:password
Content-Type: application/json

{
    "name": "Kavins badmitton",
    "address_line_1": "No. 27, Kannappan street",
    "address_line_2": null,
    "area": "pudur, ambattur",
    "city": "chennai",
    "state": "tamil nadu"
}
```

### Response

```json
{
    
     "id": 1,
     "name": "Kavins badmitton",
     "address_line_1": "No. 27, Kannappan street",
     "address_line_2": null,
     "area": "pudur, ambattur",
     "city": "chennai",
     "state": "tamil nadu",
     "owner": 1
}
```

### Implementation notes

1. Endpoint is protected i.e., Only logged-in users can access.
2. The POST data does NOT include the `owner` field. Use the currently logged in user as `owner` automatically.
