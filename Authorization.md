# Overview

This server requires a Smart launch using the OAuth workflow. The Authorization server is included in the `ca.uhn.fhir.jpa.starter.authorization` package. More details on preloaded data and debugging below.

## Preloaded Users and Clients

The server will automatically include the following Users and Clients when it starts up.

### Users

| ID         | Username   | Password    | Description                                                |
| ---------- | ---------- | ----------- | ---------------------------------------------------------- |
| Patient1   | Patient1   | password    | Account for `Patient/Patient1` from IG Examples            |
| PatientEx1 | PatientEx1 | password    | Account for `Patient/PatientEx1` from IG Examples          |
| admin      | admin      | password    | Admin account which can access all resources on the server |

http://cpcds-ri.org:8080/cpcds-server/debug/Users

### Clients

| ID                                   | RedirectURI                                 | Secret                                                                                                                                                                                                                                                           |
| ------------------------------------ | ------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| b0c46635-c0b4-448c-a8b9-9bd282d2e05a | http://localhost:4000/login                 | bUYbEj5wpazS8Xv1jyruFKpuXa24OGn9MHuZ3ygKexaI5mhKUIzVEBvbv2uggVf1<br/>cW6kYD3cgTbCIGK3kjiMcmJq3OG9bn85Fh2x7JKYgy7Jwagdzs0qufgkhPGDvEo<br/>VpImpA4clIhfwn58qoTrfHx86ooWLWJeQh4s0StEMqoxLqboywr8u11qmMHd1xwB<br/>LehGXUbqpEBlkelBHDWaiCjkhwZeRe4nVu4o8wSAbPQIECQcTjqYBUrBjHlMx5vXU |
| 6cfecf41-e364-44ab-a06f-77f8b0c56c2b | https://cpcds-client-ri.herokuapp.com/login | XHNdbHQlOrWXQ8eeXHvZal1EDjI3n2ISlqhtP30Zc89Ad2NuzreoorWQ5P8dPrxtk<br/>267SJ23mbxlMzjriAGgkaTnm6Y9f1cOas4Z6xhWXxG43bkIKHhawMR6gGDXAuEW<br/>c8wXUHteZIi4YCX6E1qAvGdsXS1KBhkUf1CLcGmauhbCMd73CjMugT527mpLnIeb<br/>uTp4LYDiJag0usCE6B6fYuTWV21AbvydLnLsMsk83T7aobE4p9R0upL2Ph3OFTE1 |

http://cpcds-ri.org:8080/cpcds-server/debug/Clients

## Debug

There are a few debug endpoints to help with debugging issues related to authorization.

| Endpoint | Description |
| -------- | ----------- |
| `/debug/Clients` | Full view of the authorization Clients table |
| `/debug/Users` | Full view of the authorization Users table |
| `/debug/Log` | Server log |

The following is an admin access token for the http://cpcds-ri.org:8080/cpcds-server (valid until May 2026):
> eyJraWQiOiJOalZCUmpZNU1EbENNVUl3TnpVNFJUQTJRelpGTURRNFF6UTJNREF5UWpWRE5qazFSVE0yUWciLCJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiJ9.eyJhdWQiOiJodHRwOi8vY3BjZHMtcmkub3JnOjgwODAvY3BjZHMtc2VydmVyL2ZoaXIiLCJwYXRpZW50X2lkIjoiYWRtaW4iLCJpc3MiOiJodHRwOi8vY3BjZHMtcmkub3JnOjgwODAvY3BjZHMtc2VydmVyL2ZoaXIiLCJleHAiOjE3NzgwNzkwMzAsImlhdCI6MTYwNTI3OTAzMCwiY2xpZW50X2lkIjoiYjBjNDY2MzUtYzBiNC00NDhjLWE4YjktOWJkMjgyZDJlMDVhIiwianRpIjoiYTUzYzMwNzktMGVkNi00MmFjLWEyMmEtMTFhY2Q4ZmVhMzY0In0.L41Nx2Mqq-eE3bVYCK47Il48smed0J6dou31UnCJ4OoiVyqzfawfW67iplK6oVt8-dmdniuyKVPjVqC5wPdZGg

The JWT Token Structure is below. A helpful tool for debugging the tokens is [jwt.io](https://jwt.io/).

## JWT Token Structure

JWT tokens are used throughout this process to digitally sign the Authorization Code and the Access Token. All JWT tokens in this reference implementation utilize the HS256 algorithm. The structure of the payload for the two types of tokens are shown below:

### Authorization Code Payload Structure

```
{
  "aud": "http://localhost:8080/cpcds-server", // Audience is the this server
  "iss": "http://localhost:8080/cpcds-server", // Issued by this server URL
  "redirect_uri": "http://localhost:4000/client", // redirect_uri param from request
  "exp": 1583853744, // Time of expiration (120s after iat)
  "iat": 1583853624, // Issued at time
  "username": "Patient1", // The login username for this client
  "client_id": "0oa41ji88gUjAKHiE4x6" // The client requesting the authorization
}
```

### Access Token Payload Structure

```
{
  "aud": "http://localhost:8080/cpcds-server/fhir", // Audience is the protected CPCDS server
  "iss": "http://localhost:8080/cpcds-server/fhir", // Issued by this server URL
  "exp": 1583856862, // Time of expiration (3600s after iat)
  "iat": 1583853262, // Issued at time
  "patient_id": "Patient1", // Patient ID for this user
  "client_id": "0oa41ji88gUjAKHiE4x6", // The client requesting the authorization
  "jti": "7f9971da-ea43-4554-b9f7-3157a796175d" // Unique identifier for this token
}
```

