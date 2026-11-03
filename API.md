The page will explain how the API works and which endpoints exist in Project Next.

Generate an API key at `/admin/api-keys`. Remember to copy the API key when you generate the key since the key cannot be shown again. When the key is generated, give the key the permission it needs. 

# Authorization
To Authorize requests add the key to the `Authorization` header in the request, like this:
```
Authorization: id=1&key=deve74a7dc1d7479db2ddc42c7df79575b6912cfcc9b4aec8cfaafa7832a8
```

All endpoints are versioned under `/api/v1/`. Bodies are JSON, sent with `Content-Type: application/json`. Amounts of money are in øre, so `2000` is 20 kr. Dates are ISO 8601 strings in UTC.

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
A request that succeeds answers with status `200` and the result as JSON. A request that fails answers with the error's HTTP status and a body of this form:

```typescript
{
    errorCode: string,
    errors: {
        path?: (string | number)[],
        message: string
    }[]
}
```

Branch on `errorCode` rather than the status code, since several codes share a status. The messages are in Norwegian and can be shown to the user as they are. `errors` is usually one message, can be several for `BAD DATA`, and can be empty.

| `errorCode` | Status | Meaning |
|---|---|---|
| `BAD PARAMETERS` | 400 | A query or URL parameter is missing or invalid. |
| `BAD DATA` | 400 | The JSON body is invalid. Each entry in `errors` has the `path` of the field it is about. |
| `INVALID API KEY` | 401 | The `Authorization` header is missing or wrong, or the key is expired or deactivated. |
| `UNAUTHORIZED` | 403 | The API key, or the user the request acts for, lacks the permission. |
| `NOT FOUND` | 404 | E.g. no user has the student card, or the shop sells no product with the barcode. |
| `DUPLICATE` | 409 | E.g. a user with the username or email already exists. |
| `INSUFFICIENT FUNDS` | 422 | The user does not have enough money on their account. |
| `ACCOUNT FROZEN` | 422 | The user's or the shop's account is frozen. |
| `SERVER ERROR`, `UNKNOWN ERROR` | 500 | Something is wrong on the server. |

## Examples of errors

The user does not have enough money for the purchase:
```http
HTTP/1.1 422 Unprocessable Content
Content-Type: application/json

{
    "errorCode": "INSUFFICIENT FUNDS",
    "errors": [
        { "message": "Ikke nok midler for å utføre transaksjonen." }
    ]
}
```

The body has invalid fields. `path` points into the body, here at `products[0].quantity` and `shopId`:
```http
HTTP/1.1 400 Bad Request
Content-Type: application/json

{
    "errorCode": "BAD DATA",
    "errors": [
        { "path": ["shopId"], "message": "Required" },
        { "path": ["products", 0, "quantity"], "message": "Number must be greater than or equal to 1" }
    ]
}
```

The body is not valid JSON:
```http
HTTP/1.1 400 Bad Request
Content-Type: application/json

{
    "errorCode": "BAD DATA",
    "errors": [
        { "message": "The API only accepts valid json data." }
    ]
}
```

No user has the scanned student card:
```http
HTTP/1.1 404 Not Found
Content-Type: application/json

{
    "errorCode": "NOT FOUND",
    "errors": [
        { "message": "Ingen brukere er koblet til studentkortet." }
    ]
}
```

The API key lacks the permission the endpoint needs:
```http
HTTP/1.1 403 Forbidden
Content-Type: application/json

{
    "errorCode": "UNAUTHORIZED",
    "errors": [
        { "message": "Du trenger tillatelse 'PURCHASE_ADMIN' for å få tilgang" }
    ]
}
```

The API key is wrong:
```http
HTTP/1.1 401 Unauthorized
Content-Type: application/json

{
    "errorCode": "INVALID API KEY",
    "errors": [
        { "message": "API-nøkkelen er ugyldig" }
    ]
}
```

# Endpoints

The examples leave out the `Authorization` header, which every request must have. Responses marked `jsonc` are shortened where they say `// ...`.

## Get all shops
- URL: `/api/v1/shops`
- METHOD: `GET`
- PERMISSION: `SHOP_ADMIN`, or the shops whose visibility the key passes
- RETURN: Array of the shops the key can see

Example request:
```http
GET /api/v1/shops HTTP/1.1
```

Example response:
```http
HTTP/1.1 200 OK
Content-Type: application/json

[
    {
        "id": 1,
        "name": "Kiogeskabet",
        "description": "Kiosken på Lophtet",
        "createdAt": "2026-09-22T10:00:00.000Z",
        "ledgerAccountId": 4,
        "visibilityAdminId": 12,
        "visibilityRegularId": 13
    }
]
```

## Get product by barcode
- URL: `/api/v1/products`
- METHOD: `GET`
- PERMISSION: `PURCHASE_ADMIN`
- RETURN: Product with price and image

QUERY PARAMETERS:
```typescript
{
    shopId: number,
    barcode: string,
}
```

This method returns a product with its price in the shop. A product the shop does not sell, or has taken off sale, gives `NOT FOUND`.

The product's `image` is its image as it is shown on the website. `image.image` is `null` while no photo has been uploaded. Otherwise `image.image.processedFiles` holds the file names of the photo in several sizes, `fsLocationMicroSize` up to `fsLocationHugeSize`, each with its width and height. Only `fsLocationTinySize` is always set. `processedFiles` is `null` while the photo is being processed, and always for an SVG, which is used as `fsLocationOriginal`. The file is fetched without authorization from `/store/images/<file name>`, e.g. `http://localhost/store/images/9c1f8e2a-medium.webp`.

Example request:
```http
GET /api/v1/products?shopId=1&barcode=7038010009457 HTTP/1.1
```

Example response:
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
    "id": 7,
    "name": "Melkesjokolade",
    "description": "",
    "barcode": "7038010009457",
    "imageId": 31,
    "suggestedPrice": 2000,
    "createdAt": "2026-09-22T10:00:00.000Z",
    "updatedAt": "2026-10-01T12:30:00.000Z",
    "price": 2000,
    "active": true,
    "image": {
        "id": 31,
        "name": "cm1x2y3z40000abcd",
        "imageId": 52,
        "createdAt": "2026-09-22T10:00:00.000Z",
        "updatedAt": "2026-10-01T12:30:00.000Z",
        "articleSectionId": null,
        "special": null,
        "image": {
            "id": 52,
            "type": "RASTER",
            "name": "Melkesjokolade",
            "alt": "Melkesjokolade",
            "fsLocationOriginal": "9c1f8e2a.jpg",
            "extOriginal": "jpg",
            "placeholderDataUrl": "data:image/webp;base64,UklGRk...",
            "processingStartedAt": null,
            "processingAttempts": 1,
            "processingError": null,
            "collectionId": 3,
            "credit": null,
            "licenseName": null,
            "licenseLink": null,
            "createdAt": "2026-10-01T12:30:00.000Z",
            "updatedAt": "2026-10-01T12:30:05.000Z",
            "processedFiles": {
                "id": 52,
                "imageId": 52,
                "fsLocationMicroSize": "9c1f8e2a-micro.webp",
                "widthMicroSize": 32,
                "heightMicroSize": 32,
                "fsLocationTinySize": "9c1f8e2a-tiny.webp",
                "widthTinySize": 64,
                "heightTinySize": 64,
                "fsLocationSmallSize": "9c1f8e2a-small.webp",
                "widthSmallSize": 256,
                "heightSmallSize": 256,
                "fsLocationMediumSize": "9c1f8e2a-medium.webp",
                "widthMediumSize": 512,
                "heightMediumSize": 512,
                "fsLocationLargeSize": null,
                "widthLargeSize": null,
                "heightLargeSize": null,
                "fsLocationHugeSize": null,
                "widthHugeSize": null,
                "heightHugeSize": null,
                "createdAt": "2026-10-01T12:30:05.000Z"
            }
        }
    }
}
```

## Create purchase
- URL: `/api/v1/purchases`
- METHOD: `POST`
- PERMISSION: `PURCHASE_ADMIN`
- RETURN: The buyer's remaining balance, the buyer, and what was charged for each product

BODY:
```typescript
{
    shopId: number,
    studentCard: string,
    products: {
        id: number,
        quantity: number
    }[]
}
```

The method will transfer money from the user to the shop account. A product can only be listed once, so buying several of it is done with `quantity`. A list with duplicates gives `BAD DATA`. The purchase fails with `NOT FOUND` when no user has the card, `UNAUTHORIZED` when the card's owner may not shop there, `BAD PARAMETERS` when the shop does not sell one of the products, and `INSUFFICIENT FUNDS` or `ACCOUNT FROZEN` when the money cannot be moved. A failed purchase charges nothing. `price` in `productList` is the unit price.

Example request:
```http
POST /api/v1/purchases HTTP/1.1
Content-Type: application/json

{
    "shopId": 1,
    "studentCard": "1234567890",
    "products": [
        { "id": 7, "quantity": 2 },
        { "id": 9, "quantity": 1 }
    ]
}
```

Example response:
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
    "remainingBalance": 15500,
    "user": {
        "id": 42,
        "username": "harambe",
        "firstname": "Harambe",
        "lastname": "Gorilla"
    },
    "productList": [
        { "productId": 7, "quantity": 2, "price": 2000 },
        { "productId": 9, "quantity": 1, "price": 1500 }
    ]
}
```

## Read user with balance
- URL: `/api/v1/users`
- METHOD: `GET`
- PERMISSION: `LEDGER_ADMIN`
- RETURN: The user's balance and the user, with their profile image

QUERY PARAMETERS:
```typescript
{
    studentCard: string
}
```

A card no user has gives `NOT FOUND`. A user without a profile image gets the default one.

Example request:
```http
GET /api/v1/users?studentCard=1234567890 HTTP/1.1
```

Example response:
```jsonc
// HTTP/1.1 200 OK
{
    "balance": 20500,
    "user": {
        "id": 42,
        "username": "harambe",
        "firstname": "Harambe",
        "lastname": "Gorilla",
        "image": {
            "id": 88,
            "type": "RASTER",
            "fsLocationOriginal": "5b7d0c1e.jpg",
            "processedFiles": {
                "fsLocationTinySize": "5b7d0c1e-tiny.webp",
                "fsLocationSmallSize": "5b7d0c1e-small.webp"
                // ... the same fields as the product image above
            }
            // ... the same fields as the product image above
        }
    }
}
```

## Create user
- URL: `/api/v1/users`
- METHOD: `POST`
- PERMISSION: `USERS_ADMIN`
- RETURN: The created user

BODY:
```typescript
{
    username: string,
    email: string,
    firstname: string,
    lastname: string,
    emailVerified?: string | null, // ISO 8601 date
}
```

The user gets an invitation by email. A username or email that is taken gives `DUPLICATE`.

Example request:
```http
POST /api/v1/users HTTP/1.1
Content-Type: application/json

{
    "username": "harambe",
    "email": "harambe@omega.ntnu.no",
    "firstname": "Harambe",
    "lastname": "Gorilla"
}
```

Example response:
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
    "id": 42,
    "username": "harambe",
    "firstname": "Harambe",
    "lastname": "Gorilla",
    "flairs": [],
    "email": "harambe@omega.ntnu.no",
    "sex": null,
    "relationshipStatus": "NOT_SPECIFIED",
    "relationshipStatusText": "",
    "theme": "STANDARD",
    "mobile": null,
    "emailVerified": null,
    "acceptedTerms": null,
    "allergies": null,
    "studentCard": null,
    "imageConsent": false,
    "createdAt": "2026-11-03T18:00:00.000Z",
    "updatedAt": "2026-11-03T18:00:00.000Z"
}
```

## Read user profile
- URL: `/api/v1/users/[username]`
- METHOD: `GET`
- PERMISSION: `USERS_USE` (or the requesting user's own username)
- RETURN: The user's profile, groups, class and membership level

PARAMETERS: Just the `username` in the URL.

Example request:
```http
GET /api/v1/users/harambe HTTP/1.1
```

Example response:
```jsonc
// HTTP/1.1 200 OK
{
    "user": {
        "id": 42,
        "username": "harambe",
        "firstname": "Harambe",
        "lastname": "Gorilla",
        "email": "harambe@omega.ntnu.no",
        "sex": null,
        "relationshipStatus": "NOT_SPECIFIED",
        "relationshipStatusText": "",
        "flairs": [],
        "bioParagraph": {
            "id": 120,
            "contentMd": "Hei!",
            "contentHtml": "<p>Hei!</p>"
            // ...
        },
        "image": {
            "id": 88
            // ... the same fields as the product image above
        }
    },
    "groups": {
        "committeeMemberships": {
            "active": [
                { "title": "Medlem", "order": 105, "active": true, "committee": { "name": "Vev Comiteen", "shortName": "vevcom" } }
            ],
            "historical": []
        },
        "activeStudyProgrammes": [
            { "groupId": 17, "order": 105, "studyProgramme": { "id": 2, "name": "Elektronisk systemdesign og innovasjon", "code": "MTELSYS" } }
        ],
        "activeInterestGroups": []
    },
    "class": { "level": "THREE", "order": 105 },
    "omegaMembership": { "level": "SYSKEN", "order": 105 }
}
```

## Update user
- URL: `/api/v1/users/[username]`
- METHOD: `PATCH`
- PERMISSION: `USERS_ADMIN`
- RETURN: The updated user

BODY: Only the fields to change.
```typescript
{
    username?: string,
    firstname?: string,
    lastname?: string,
    mobile?: string,
    allergies?: string | null,
    sex?: 'FEMALE' | 'MALE' | 'OTHER' | null,
    imageConsent?: boolean,
    relationshipStatus?: 'NOT_SPECIFIED' | 'SINGLE' | 'TAKEN' | 'ITS_COMPLICATED',
    relationshipStatusText?: string,
}
```

Example request:
```http
PATCH /api/v1/users/harambe HTTP/1.1
Content-Type: application/json

{
    "mobile": "+4712345678",
    "allergies": "Nøtter"
}
```

Example response:
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
    "id": 42,
    "username": "harambe",
    "email": "harambe@omega.ntnu.no",
    "firstname": "Harambe",
    "lastname": "Gorilla",
    "relationshipStatus": "NOT_SPECIFIED",
    "theme": "STANDARD",
    "relationshipStatusText": "",
    "archived": false,
    "acceptedTerms": null,
    "imageConsent": false,
    "sex": null,
    "allergies": "Nøtter",
    "mobile": "+4712345678",
    "emailVerified": null,
    "createdByFeideLoginOnOmegawebNext": false,
    "sessionEpoch": 0,
    "imageId": null,
    "studentCard": null,
    "bioParagraphId": 120,
    "createdAt": "2026-11-03T18:00:00.000Z",
    "updatedAt": "2026-11-03T18:05:00.000Z",
    "ledgerAccountId": 57
}
```

> Note: connecting and disconnecting a student card is only done on the website, not through the API. A user connects a card by following the link the kiosk shows after scanning an unknown card, and disconnects it on their account page.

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
    error = response.json()
    if error["errorCode"] == "INSUFFICIENT FUNDS":
        print("Not enough money on the account")
    else:
        print(error["errors"])
```
