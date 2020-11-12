# Overview
A version of this reference implementation is hosted on AWS at http://ec2-18-222-137-58.us-east-2.compute.amazonaws.com:8080/cpcds-server
- The fhir endpoint is http://ec2-18-222-137-58.us-east-2.compute.amazonaws.com:8080/cpcds-server/fhir
- The oauth endpoint is http://ec2-18-222-137-58.us-east-2.compute.amazonaws.com:8080/cpcds-server/oauth
- The debug endpoint is http://ec2-18-222-137-58.us-east-2.compute.amazonaws.com:8080/cpcds-server/debug

## Endpoints

Using the base url http://ec2-18-222-137-58.us-east-2.compute.amazonaws.com:8080/cpcds-server the following endpoints are available:
| Endpoint | Method | Description |
| -------- | ------ | ----------- |
| `oauth/register/client` | `GET` | Webpage to register a new client |
| `oauth/authorization` | `GET` | Webpage for user to login and obtain an access code as part of OAuth flow |
| `oauth/token` | `POST` | OAuth token endpoint to exchange an access code for an access token |
| `debug/Log` | `GET` | Server log |
| `debug/Clients` | `GET` | Webpage for viewing the Clients table |
| `debug/Users` | `GET` | Webpage for viewing the Users table |
| `fhir/metadata` | `GET` | Capability statement for the fhir server |
| `.well-known/smart-configuration` | `GET` | Smart Configuration JSON object |


## Updating AWS

1. Create a new EC2 instance: t3.large running Ubuntu 18.04 with security group "Port 8080"
1. SSH into the instance with `ssh -i {pem file} ubuntu@{ipv6}
1. Install docker
```
$ sudo apt update -y
$ sudo snap install docker
```
1. Pull the latest image: `sudo docker pull blangley/cpcds-server-ri`
1. Run the container: `sudo docker run -d -p 8080:8080 blangley/cpcds-server-ri`

Note: everytime the AWS url changes you will need to update `server_address` in `src/main/resources/hapi.properties`

