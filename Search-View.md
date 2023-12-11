## General Info on Endpoint
```
Endpoint URL: /api/v1/search/?q=query+parameters&index=index
HTTP Methods Allowed: GET
```
View dedicated to search both the `Profile` as well as the `Post` indexes.

By accessing this endpoint with query parameters, the server will send a request for the [Algolia](https://algolia.com) application, returning the search results (if any).

***

## Requests

### GET Request example using Python 3.10

Please note that the address "http://localhost:8000/" represents the base URL for local Django projects and it should be replaced by the final URL provided by the host after the application is deployed.

```Python
import json
import requests

def search(query_params):
    endpoint = f"http://localhost:8000/api/v1/search/?q={query_params}"
    response = requests.get(endpoint)

    if response.status_code == 200:
        json_response = get_response.json()
        print(json_response)

params_inp = input("What are you looking for?")

search(params_inp)
```

***

### Example valid response

```JSON
[
    {
        "username": "john_doe",
        "pfp": "http://localhost:8000/uploads/profile_pictures/default_pfp.jpg",
        "endpoint": "/api/v1/profile/john_doe/",
        "get_full_name": "John Doe"
    }
]
```

***

### Example invalid response

```JSON
{
    "detail": "Sorry, we couldn't find any matches."
}
```