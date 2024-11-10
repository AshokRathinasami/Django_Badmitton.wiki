
### Request

```http
GET http://localhost:8000/api/venues/ HTTP/1.1
```

### Response

```json
{
    "count": 20,
    "prev": null,
    "next": "http://localhost:8000/api/venues/?page=2",
    "results": [
        {
            "id": 1,
            "name": "Kavins badmitton",
            "address_line_1": "No. 27, Kannappan street",
            "address_line_2": null,
            "area": "pudur, ambattur",
            "city": "chennai",
            "state": "tamil nadu"
        }
    ]
}
```

### Implementation notes

1. Endpoint is protected i.e., Only logged-in users can access.
2. Use the standard page number pagination from Django-Rest-Framework.
