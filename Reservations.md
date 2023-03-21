# Reservation Controller API Documentation

**Author:** Nicolai Berg Andersen  
**Description:** This API allows users to manage reservations.  

## Base URL
All endpoints in this API are relative to the following base URL:  
`/v1/reservations`

## Endpoints

### Get All Reservations
GET `/`
Returns a list of all reservations in the system.

**Request Parameters:**

None

### Get a Reservation by ID
GET `/{id}`
Returns a single reservation with the given ID.

**Request Parameters:**

| Parameter | Type   | Required | Description       |
|-----------|--------|----------|-------------------|
| id        | int    | Yes      | The ID of the reservation to retrieve. |

### Create a New Reservation
POST `/`
Creates a new reservation.

**Request Parameters:**

| Parameter         | Type    | Required | Description                            |
|-------------------|---------|----------|----------------------------------------|
| checkedIn         | boolean | No       | Determines if the reservation is checked in |

### Update an Existing Reservation
PATCH `/`
Updates an existing reservation.

**Request Parameters:**

| Parameter         | Type    | Required | Description                            |
|-------------------|---------|----------|----------------------------------------|
| id                | int     | Yes      | The ID of the reservation to update.   |
| checkedIn         | boolean | No       | Determines if the reservation is checked in |

### Delete an Existing Reservation
DELETE `/`
Deletes an existing reservation.

**Request Parameters:**

| Parameter | Type   | Required | Description       |
|-----------|--------|----------|-------------------|
| id        | int    | Yes      | The ID of the reservation to delete. |
