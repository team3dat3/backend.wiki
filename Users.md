# User Controller API Documentation

**Description:** This API allows users to manage user data.

## Base URL
All endpoints in this API are relative to the following base URL:  
`/v1/users`

## Endpoints

### Get All Users
GET `/`
Returns a list of all users in the system.

**Request Parameters:**

None

### Get a User by ID
GET `/{id}`
Returns a single user with the given ID.

**Request Parameters:**

| Parameter | Type   | Required | Description       |
|-----------|--------|----------|-------------------|
| id        | int    | Yes      | The ID of the user to retrieve. |

### Create a New User
POST `/`
Creates a new user.

**Request Parameters:**

| Parameter         | Type   | Required | Description              |
|--------------------|--------|----------|--------------------------|
| id                 | int    | Yes      | The ID of the user.       |
| username           | string | Yes      | The username of the user. |
| email              | string | Yes      | The email of the user.    |
| phoneNumber        | string | Yes      | The phone number of the user. |
| achievements       | array  | No       | An array of achievements of the user. |
| reservations       | array  | No       | An array of reservations made by the user. |
| coupons            | array  | No       | An array of coupons of the user. |

### Update an Existing User
PATCH `/`
Updates an existing user.

**Request Parameters:**

| Parameter         | Type   | Required | Description              |
|--------------------|--------|----------|--------------------------|
| id                 | int    | Yes      | The ID of the user.       |
| username           | string | No       | The updated username of the user. |
| email              | string | No       | The updated email of the user.    |
| phoneNumber        | string | No       | The updated phone number of the user. |
| achievements       | array  | No       | An array of updated achievements of the user. |
| reservations       | array  | No       | An array of updated reservations made by the user. |
| coupons            | array  | No       | An array of updated coupons of the user. |

### Delete an Existing User
DELETE `/`
Deletes an existing user.

**Request Parameters:**

| Parameter | Type   | Required | Description       |
|-----------|--------|----------|-------------------|
| id        | int    | Yes      | The ID of the user to delete. |