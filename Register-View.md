## General Info on Endpoint
```
Endpoint URL: /api/v1/register/
HTTP Methods Allowed: POST, OPTIONS
```
View dedicated to the registration of new users.

By reaching this endpoint with a valid POST request, the application will respond with an okay status.

***

## Requests

### Required fields for creation

The following list contains all the **required** fields that need to be submitted to the backend uppon creation:

- `username`: the username chosen by the user (unique);
- `email`: the email chosen by the user;
- `password`: the password chosen by the user;
- `confirmation_password`: confirmation for password;
- `first_name`: user's first name;
- `last_name`: user's last name;
- `birthday`: user's date of birth;
- `birth_place`: user's place of birth;
- `show_birthday`: hide or show birthday setting (boolean, default=True);
- `custom_slug_profile`: chosen slug for profile (not-required);
- `private_profile`: make the profile private setting (boolean; default=False).

### POST Request example using Python 3.10

Please note that the address "http://localhost:8000/" represents the base URL for local Django projects and it should be replaced by the final URL provided by the host after the application is deployed.

```Python
import json
import requests

def register_new_user():
    endpoint = "http://localhost:8000/api/v1/register/"
    data = {
        "username": "john_doe"
        "email": "john@email.com"
        "password": "aZ6821&v" # Example password, needs to have letters and numbers, as well as at least 8 characters length.
        "confirmation_password": "aZ6821&v" # Needs to match the previous field.
        "first_name": "John"
        "last_name": "Doe"
        "birthday": "1999-06-21" # YYYY-MM-DD format.
        "birth_place": "United States" # Includes validation.
        "show_birthday": True # Defaults to "True" if not present.
        "custom_slug_profile": "john-doe" # Uses a variation of username if not present.
        "private_profile": False # Defaults to "False" if not present.
    }
    response = requests.post(endpoint, data=data)

    if response.status_code == 200:
        json_response = get_response.json()
        print(get_response.message)
        print(get_response.status_code)

    else:
        print("Something went wrong")

register_new_user()
```

***

### Example valid response

A valid response will confirm the creation was successful and ask the user to login:

```JSON
{
    "detail": "Account created successfully. Please log-in."
}
```

***

### Example invalid response

```JSON
{
    "detail": "Invalid data."
}
```