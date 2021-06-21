# Overview

This page is a step by step guide for connecting to this reference implementation. All the details needed to get started are on this page. If you run into any issues please reach out to Corey Spears on Zulip.

# Important URLs

| Title | URL |
| ----- | --- |
| FHIR Base | http://cpcds-ri.org/cpcds-server/fhir |
| Metadata | http://cpcds-ri.org/cpcds-server/fhir/metadata |
| Smart Configuration | http://cpcds-ri.org/cpcds-server/fhir/.well-known/smart-configuration |
| Debug log | http://cpcds-ri.org/cpcds-server/debug/Log |
| Registered Clients | http://cpcds-ri.org/cpcds-server/debug/Clients |

Note: A copy of the server conformant to the STU2 version of the IG is running at http://cpcds-ri.org:8080/cpcds-server

# Connecting

## Client Registration

You can register your client [here](http://cpcds-ri.org/cpcds-server/fhir/oauth/register/client). Submit your redirect uri and you will be assigned a client id and client secret. Please note this table is purged everytime an update to the server is pushed (which can happen at anytime - especially during Connectathons). Before using the server please check your client is still registered. You can see a list of all clients currently registered [here](http://cpcds-ri.org/cpcds-server/debug/Clients).

## Authorization

This server requires an access token obtained via the SMART on FHIR Standalone Launch Sequence.

The authorization and token endpoints can be found on the [Capability Statement](http://cpcds-ri.org/cpcds-server/fhir/metadata) and [Smart Configuration](http://cpcds-ri.org/cpcds-server/.well-known/smart-configuration) files. 

When sending a GET request to the authorization endpoint you will be prompted to log in. A full list of users and their passwords can be found on the [Authorization wiki page](https://github.com/carin-alliance/cpcds-server-ri/wiki/Authorization#users).

# Known Issues

The following are known issues which are currently being sorted:
- Server does not have an SSL certificate
- Some of the `_include` search parameters for EOB do not work





