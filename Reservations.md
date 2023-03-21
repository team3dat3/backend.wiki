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

### Get a Reservation by ID
GET `/{id}`
Returns a single reservation with the given ID.

### Create a New Reservation
POST `/`
Creates a new reservation.

### Update an Existing Reservation
PATCH `/`
Updates an existing reservation.

### Delete an Existing Reservation
DELETE `/`
Deletes an existing reservation.

