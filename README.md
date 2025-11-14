GoLang + MongoDB + Redis RESTful Application Starter
----------------------------------------------------

Features
--------

- Gin
- JWT Authentication
- DotEnv with Viper
- Request Validation with Ozzo Validation
- MongoDB ODM (mgm)
- Redis Cache
- Docker support
- Swagger with gin-swagger

Prerequisites
-------------
- MongoDB
- Redis 6.2.X

The application starts at port 8080:

- `GET /v1/ping` Health check endpoint, returns 'pong' message

---

- `POST /v1/auth/register` Creates a user and tokens
- `POST /v1/auth/refresh` Refresh expired tokens
- `POST /v1/auth/login` Login a user

---

- `POST /v1/notes` Create a new note
- `GET /v1/notes` Get paginated list of notes
- `GET /v1/notes/:id` Get a one note details
- `PUT /v1/notes/:id` Update a note
- `DELETE /v1/notes/:id` Delete a note

---

- `GET /swagger/*` Auto created swagger endpoint
