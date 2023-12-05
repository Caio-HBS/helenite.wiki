## General Info on Endpoint
```
Endpoint URL: /api/v1/logout/
HTTP Methods Allowed: POST
```

View dedicated to providing a way to logout of the site, destroying the signed token on the process.

By reaching this endpoint with a valid POST request, the application will respond with a message confirming or denying the request.

***

## Requests

### POST Request example using Python 3.10

Please note that the address "http://localhost:8000/" represents the base URL for local Django projects and it should be replaced by the final URL provided by the host after the application is deployed.

```Python
import os
import json
import requests

def logout(token):
    endpoint = "http://localhost:8000/api/v1/logout/"
    headers = {"Authorization": f"Bearer {token}"}
    response = requests.post(endpoint, headers=headers)

    if response.status_code == 200:
        print("Your session was terminated, please login again if you wish to use our services again.")

    else:
        print(
            f"There was a problem while trying to logout. Status code: {response.status_code}"
        )
token = os.environ.get("TOKEN")
logout(token=token)
```

***

### Example valid response

A valid response is simply a .json containing a message confirming the logout:

```JSON
{
    "message": "Logout successfull."
}
```

***

### Example invalid response (invalid credentials)

```JSON
{
    "detail": "Invalid token."
}
```