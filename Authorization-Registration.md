## User and Client Registration

The authorization sequence relies on a valid client and user being registered with the system. In the image of this server on docker hub a few users and clients are already loaded. A web interface is provided at `/register/user` and `/register/client` to register a new user and client respectively. These two interfaces use the underlying POST requests described in the next section to complete the registration process.

### POST /register/user

Before the authorization sequence can begin the user must register with the system. The endpoint for this is `/register/user` and the JSON body parameters are:
| Parameter | Value |
| ----------|-------|
| `username`| User created unique identifier for the system |
| `password`| User created password to authenticate |
| `id` | The id of the patient associated with this user

Example:

```
POST HTTP/1.1
http://localhost:8180/register/user
Content-Type: application/json
{
      "username": "user1",
      "password": "password1",
      "patientId": "1"
}
```

The response to the POST is 201 CREATED on success.

### GET /register/user

A web interface is available to register a new user.

### POST /register/client

Before the authorization sequence can begin the client must be registered with the system. The endpoint for this is `/register/client` and the query parameters are:
| Parameter | Value |
|-----------|-------|
| `redirect_uri` | The redirect URI the client will use

Example:

```
POST HTTP/1.1
http://localhost:8180/register/client?redirect_uri=http://localhost:4000/login
```

The response to the post is 201 CREATED on success with the json body:

```json
{
  "id": "a12c5a8a-0288-4502-9190-5ddf79145938",
  "secret": "N3MXICwdkqIbbkhociXxtZJ8HGu4EpHKT7X7IA6M08P1m3px7aIfBDnfdStUfjArJGqQIoWtH4my5XtkZJso9SHSuOlkhcnIqfB8zj6PqVoXbqjt6svPaCtmDR0qiCZq0g8FfqAikI5DbUkKY2LomIwLjx3Qhe7nzuOZgeap4rDU959tHqYpaD11Yvgjk2SfRXZpdkcEURMhsLVvX7AXgsbylaVyy52iwsF8nSNfjtMXenDQhj1Jxr0WlZHisQNQ",
  "redirect": "http://localhost:4000/login"
}
```

### GET /register/client

A web interface is available to register a new client.