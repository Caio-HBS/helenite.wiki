## General Info on Endpoint
```
Endpoint URL: /api/v1/login/
HTTP Methods Allowed: POST, OPTIONS
```
View dedicated to providing a token for authentication.

By reaching this endpoint with a valid POST request, the application will respond with a valid token that should be hidden from external sources as it might compromise your account. Please consider using [environment variables](https://en.wikipedia.org/wiki/Environment_variable).


***

## Requests

### POST Request example using Python 3.10

Please note that the address "http://localhost:8000/" represents the base URL for local Django projects and it should be replaced by the final URL provided by the host after the application is deployed.

```Python
import json
import requests

def obtain_auth_token(username, password):
    endpoint = "http://localhost:8000/api/v1/login/"
    data = {"username": username, "password": password}
    response = requests.post(endpoint, data=data)

    if response.status_code == 200:
        json_response = get_response.json()
        token = json_response['token']
        print(f"Token: {token}")

    else:
        print(
            f"Authentication failed while obtaining Token. Status code: {response.status_code}"
        )

username_inp = input("What is your username?")
password_inp = input("What is your password?")

obtain_auth_token(username_inp, password_inp)
```

***

### Example valid response

A valid response is simply a `.json` with a token key and the actual token (generated randomly) as a value:

```JSON
{
    "token": "cdd49f671382ab55290756057e3f85c7626d21a6"
}
```

* Please note that tokens have a lifespan of 7 days, after that, they become invalid and will not be accepted by the application;

* Upon logging-out and logging-in, your token will be deleted and then recreated again (also resetting the token lifespan).

***

### Example invalid response (invalid credentials)

```JSON
{
    "non_field_errors": [
        "Unable to log in with provided credentials."
    ]
}
```