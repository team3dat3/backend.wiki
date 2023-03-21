# Movie Controller API Documentation

**Description:** This API allows you to perform CRUD operations on movies.

## Base URL
All endpoints in this API are relative to the following base URL:  
`/v1/movies`

## Endpoints

### Get All Movies
`GET /`

Returns a list of all movies.

**Request Parameters:**

None

### Get Movies by Genre
`GET /genre/{genre}`

Returns a list of movies filtered by the specified genre.

**Request Parameters:**

| Parameter | Type   | Required | Description                      |
|-----------|--------|----------|----------------------------------|
| genre     | string | Yes      | The genre to filter the movies by. |

### Get a Movie by Title
`GET /{title}`

Returns a single movie with the given title.

**Request Parameters:**

| Parameter | Type   | Required | Description             |
|-----------|--------|----------|-------------------------|
| title     | string | Yes      | The title of the movie. |

### Add a Movie
`POST /`

Adds a new movie.

**Request Body:**

| Field       | Type   | Required | Description                                      |
|-------------|--------|----------|--------------------------------------------------|
| title       | string | Yes      | The title of the movie.                          |
| director    | string | Yes      | The director of the movie.                       |
| actors      | string | Yes      | The actors in the movie.                         |
| prodYear    | int    | Yes      | The production year of the movie.                |
| ageLimit    | int    | Yes      | The age limit for the movie.                      |
| description | string | Yes      | The description of the movie.                    |
| genre       | string | Yes      | The genre of the movie.                           |
| runtime     | string | Yes      | The runtime of the movie in minutes (e.g. "120"). |

### Edit a Movie
`PATCH /`

Edits an existing movie.

**Request Body:**

| Field       | Type   | Required | Description                                      |
|-------------|--------|----------|--------------------------------------------------|
| title       | string | Yes      | The title of the movie.                          |
| director    | string | Yes      | The director of the movie.                       |
| actors      | string | Yes      | The actors in the movie.                         |
| prodYear    | int    | Yes      | The production year of the movie.                |
| ageLimit    | int    | Yes      | The age limit for the movie.                      |
| description | string | Yes      | The description of the movie.                    |
| genre       | string | Yes      | The genre of the movie.                           |
| runtime     | string | Yes      | The runtime of the movie in minutes (e.g. "120"). |

### Delete a Movie
`DELETE /`

Deletes a movie.

**Request Body:**

| Field  | Type   | Required | Description      |
|--------|--------|----------|------------------|
| title  | string | Yes      | The title of the movie to delete. |
