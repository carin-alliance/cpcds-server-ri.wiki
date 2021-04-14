# Overview

This page is a step by step guide for connecting to this reference implementation. All the details needed to get started are on this page. If you run into any issues please reach out to Benjamin Langley on Zulip.

# Important URLs

| Title | URL |
| ----- | --- |
| FHIR Base | http://cpcds-load-balancer-1134720331.us-east-1.elb.amazonaws.com/cpcds-server/fhir |
| Metadata | http://cpcds-load-balancer-1134720331.us-east-1.elb.amazonaws.com/cpcds-server/fhir/metadata |
| Smart Configuration | http://cpcds-load-balancer-1134720331.us-east-1.elb.amazonaws.com/cpcds-server/.well-known/smart-configuration |
| Debug log | http://cpcds-load-balancer-1134720331.us-east-1.elb.amazonaws.com/cpcds-server/debug/Log |
| Registered Clients | http://cpcds-load-balancer-1134720331.us-east-1.elb.amazonaws.com/cpcds-server/debug/Clients |

# Connecting

## Client Registration

You can register your client [here](http://cpcds-load-balancer-1134720331.us-east-1.elb.amazonaws.com/cpcds-server/oauth/register/client). Submit your redirect uri and you will be assigned a client id and client secret. Please note this table is purged everytime an update to the server is pushed (which can happen at anytime - especially during Connectathons). Before using the server please check your client is still registered. You can see a list of all clients currently registered [here](http://cpcds-load-balancer-1134720331.us-east-1.elb.amazonaws.com/cpcds-server/debug/Clients).

## Authorization

This server requires an access token. If your client does not implement the SMART on FHIR workflow use the admin token `admin`.

The authorization and token endpoints can be found on the [Capability Statement](http://cpcds-load-balancer-1134720331.us-east-1.elb.amazonaws.com/cpcds-server/fhir/metadata) and [Smart Configuration](http://cpcds-load-balancer-1134720331.us-east-1.elb.amazonaws.com/cpcds-server/.well-known/smart-configuration) files. 

When sending a GET request to the authorization endpoint you will be prompted to log in. A full list of users and their passwords can be found on the [Authorization wiki page](https://github.com/carin-alliance/cpcds-server-ri/wiki/Authorization#users).

# Known Issues

The following are known issues which are currently being sorted:
- Server does not have an SSL certificate
- Some of the `_include` search parameters for EOB do not work





