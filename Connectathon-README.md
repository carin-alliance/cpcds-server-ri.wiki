# Overview

This page is a step by step guide for connecting to this reference implementation. All the details needed to get started are on this page. If you run into any issues please reach out to Benjamin Langley on Zulip.

# Important URLs

| Title | URL |
| ----- | --- |
| FHIR Base | http://cpcds-ri.org:8080/cpcds-server/fhir |
| Metadata | http://cpcds-ri.org:8080/cpcds-server/fhir/metadata |
| Smart Configuration | http://cpcds-ri.org:8080/cpcds-server/.well-known/smart-configuration |
| Debug log | http://cpcds-ri.org:8080/cpcds-server/debug/Log |
| Registered Clients | http://cpcds-ri.org:8080/cpcds-server/debug/Clients |

# Connecting

## Client Registration

You can register your client [here](http://cpcds-ri.org:8080/cpcds-server/oauth/register/client). Submit your redirect uri and you will be assigned a client id and client secret. Please note this table is purged everytime an update to the server is pushed. You can see a list of all clients currently registered [here](http://cpcds-ri.org:8080/cpcds-server/debug/Clients).

Note (11/18/20): This is currently broken. To register your client please send your redirect uri to Benjamin Langley on Zulip.

## Authorization

This server requires an access token. If your client does not implement the SMART on FHIR workflow use this admin token
> eyJraWQiOiJOalZCUmpZNU1EbENNVUl3TnpVNFJUQTJRelpGTURRNFF6UTJNREF5UWpWRE5qazFSVE0yUWciLCJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiJ9.eyJhdWQiOiJodHRwOi8vY3BjZHMtcmkub3JnOjgwODAvY3BjZHMtc2VydmVyL2ZoaXIiLCJwYXRpZW50X2lkIjoiYWRtaW4iLCJpc3MiOiJodHRwOi8vY3BjZHMtcmkub3JnOjgwODAvY3BjZHMtc2VydmVyL2ZoaXIiLCJleHAiOjE3NzgwNzkwMzAsImlhdCI6MTYwNTI3OTAzMCwiY2xpZW50X2lkIjoiYjBjNDY2MzUtYzBiNC00NDhjLWE4YjktOWJkMjgyZDJlMDVhIiwianRpIjoiYTUzYzMwNzktMGVkNi00MmFjLWEyMmEtMTFhY2Q4ZmVhMzY0In0.L41Nx2Mqq-eE3bVYCK47Il48smed0J6dou31UnCJ4OoiVyqzfawfW67iplK6oVt8-dmdniuyKVPjVqC5wPdZGg

The authorization and token endpoints can be found on the [Capability Statement](http://cpcds-ri.org:8080/cpcds-server/fhir/metadata) and [Smart Configuration](http://cpcds-ri.org:8080/cpcds-server/.well-known/smart-configuration) files. 

When sending a GET request to the authorization endpoint you will be prompted to log in. A full list of users and their passwords can be found on the [Authorization wiki page](https://github.com/carin-alliance/cpcds-server-ri/wiki/Authorization#users).

# Known Issues

The following are known issues which are currently being sorted:
- Server does not have an SSL certificate
- `_format` parameter is rejected
- Some of the `_include` search parameters for EOB do not work





