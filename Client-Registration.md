## Client Registration

The authorization sequence relies on a valid client and user being registered with the system. In the image of this server on docker hub a few users and clients are already loaded. A web interface is provided at `/oauth/register/client` a new client. This interface uses the underlying POST requests described in the next section to complete the registration process.

http://cpcds-ri.c3ib.org/cpcds-server/fhir/oauth/register/client

### POST /fhir/oauth/register/client

Before the authorization sequence can begin the client must be registered with the system. The endpoint for this is `/fhir/oauth/register/client` and the query parameters are:
| Parameter | Value |
|-----------|-------|
| `redirect_uri` | The redirect URI the client will use

Example:

```
POST HTTP/1.1
http://localhost:8080/cpcds-server/fhir/oauth/register/client?redirect_uri=http://localhost:4000/login
```

The response to the post is 201 CREATED on success with the json body:

```json
{
  "id": "a12c5a8a-0288-4502-9190-5ddf79145938",
  "secret": "N3MXICwdkqIbbkhociXxtZJ8HGu4EpHKT7X7IA6M08P1m3px7aIfBDnfdStUfjArJGqQIoWtH4my5XtkZJso9SHSuOlkhcnIqfB8zj6PqVoXbqjt6svPaCtmDR0qiCZq0g8FfqAikI5DbUkKY2LomIwLjx3Qhe7nzuOZgeap4rDU959tHqYpaD11Yvgjk2SfRXZpdkcEURMhsLVvX7AXgsbylaVyy52iwsF8nSNfjtMXenDQhj1Jxr0WlZHisQNQ",
  "redirect": "http://localhost:4000/login"
}
```

### GET /fhir/oauth/register/client

A web interface is available to register a new client.