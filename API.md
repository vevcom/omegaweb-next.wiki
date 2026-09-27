The page will explain how the API works and which endpoints exist in Project Next.

Generate an API key at `/admin/api-keys`. Remember to copy the API key when you generate the key since the key cannot be shown again. When the key is generated, give the key the permission it needs. 

# Authorization
To Authorize requests add the key to the `Authorization` header in the request, like this:
```
Authorization: id=1&key=deve74a7dc1d7479db2ddc42c7df79575b6912cfcc9b4aec8cfaafa7832a8
```

All endpoints are versioned under `/api/v1/`.

Here is a full example in python:
```python
import requests

READ_SHOPS_URL = "http://localhost/api/v1/shops"
API_KEY = "id=1&key=deve74a7dc1d7479db2ddc42c7df79575b6912cfcc9b4aec8cfaafa7832a8"

headers = {
    "Authorization": API_KEY
}

response = requests.get(READ_SHOPS_URL, headers=headers)

if (response.status_code == 200):
    print("Success")
    print(response.json())
else:
    print("Failure")
    print(response.json())
```

# Error handling
At every endpoint, the status code must be checked. If these codes are unfamiliar, read more [here](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes). If an error occurs an error status code will be set and errors will most likely be in this form:

```typescript
{
    errorCode: string,
    errors: {
        message: string
    }[]
}
```
Sometimes the object can contain other fields with useful information about what is wrong. These cases will most likely only happen during development.

# Endpoints

## Get all shops
- URL: `/api/v1/shops`
- METHOD: `GET`
- PERMISSION: `SHOP_READ`
- RETURN: Array of all shops

## Get product by barcode
- URL: `/api/v1/products`
- METHOD: `GET`
- PERMISSION: `PRODUCT_READ`
- RETURN: Product with price

QUERY PARAMETERS:
```typescript
{
    shopId: number,
    barcode: string,
}
```
e.g. `/api/v1/products?shopId=1&barcode=123456789`

This method returns a product with price by its barcode.

## Create purchase
- URL: `/api/v1/purchases`
- METHOD: `POST`
- PERMISSION: `PURCHASE_CREATE_ONBEHALF`
- RETURN: Remaining balance with a user object

PARAMETERS:
```typescript
{
    shopId: number,
    studentCard: string,
    products: {
        id: number,
        quanity: number
    }[]
}
```

The method will transfer money from the user to the shop account. In the parameter there can be no duplicate entries of a product. If there are duplicated the quantity mush be changed.

## Create user
- URL: `/api/v1/users`
- METHOD: `POST`
- PERMISSION: `USERS_CREATE`
- RETURN: The created user

## Read user profile
- URL: `/api/v1/users/[username]`
- METHOD: `GET`
- PERMISSION: `USERS_READ` (or the requesting user's own username)
- RETURN: The user's profile

PARAMETERS: Just the `username` in the URL.

## Update user
- URL: `/api/v1/users/[username]`
- METHOD: `PATCH`
- PERMISSION: `USERS_UPDATE`
- RETURN: The updated user

## Read user with balance
- URL: `/api/v1/users`
- METHOD: `GET`
- PERMISSION: `USERS_READ`
- RETURN: Object with remaining balance and a user object.

QUERY PARAMETERS:
```typescript
{
    studentCard: string
}
```
e.g. `/api/v1/users?studentCard=harambeCard`

> Note: connecting a student card to a user (`connectStudentCard`) is only available as a Server Action from the website itself, not as an API endpoint.

# Examples

Create a purchase

```python
import requests

PURCHASE_URL = "http://localhost/api/v1/purchases"
API_KEY = "id=1&key=deve74a7dc1d7479db2ddc42c7df79575b6912cfcc9b4aec8cfaafa7832a8"

data = {
    "shopId": 1,
    "studentCard": "harambeCard",
    "products": [
        {"id": 1, "quantity": 2},
        {"id": 2, "quantity": 5}
    ]
}

headers = {
    "Authorization": API_KEY
}

response = requests.post(PURCHASE_URL, json=data, headers=headers)

if (response.status_code == 200):
    print(response.json())
else:
    print(response.json())
```