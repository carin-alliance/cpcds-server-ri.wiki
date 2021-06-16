# Overview
A version of this reference implementation is hosted on AWS at http://cpcds-ri.org/cpcds-server
- The fhir endpoint is http://cpcds-ri.org/cpcds-server/fhir
- The oauth endpoint is http://cpcds-ri.org/cpcds-server/oauth
- The debug endpoint is http://cpcds-ri.org/cpcds-server/debug
- To register a new client go to http://cpcds-ri.org/cpcds-server/oauth/register/client

Note: a STU2 version is running at http://cpcds-ri.org:8080/cpcds-server. The authorization server is not shared between these two. It is an entirely new docker container running on the same host.

## Endpoints

Using the base url http://cpcds-ri.org/cpcds-server the following endpoints are available:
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


## Setting Up AWS

1. Create a new EC2 instance: t3.large running Ubuntu 18.04 with security group "Port 80"
1. SSH into the instance with `ssh -i {pem file} ubuntu@{ipv6}`
1. Install docker
```
$ sudo apt update -y
$ sudo snap install docker
```
1. Pull the latest image: `sudo docker pull {image name from dockerhub}`
1. Run the container: `sudo docker run -d -p 80:8080 {image name}`

Note: everytime the AWS url changes you will need to update `server_address` in `src/main/resources/hapi.properties`

## Updating AWS

1. Build the latest image: `./build-docker-image.sh`
1. Push the latest image: `docker push {your dockerhub username}/cpcds-server-ri`
1. SSH into the instance with `ssh -i {pem file} ubuntu@{ipv6}`
1. Pull the latest image: `sudo docker pull {your dockerhub username}/cpcds-server-ri`
1. Stop the current image: `sudo docker stop {container name}`
1. Run the container: `sudo docker run -d -p 80:8080 -e ADMIN_TOKEN=admin -e SERVER_ADDRESS=http://cpcds-ri.org/cpcds-server/fhir/ {your dockerhub username}/cpcds-server-ri`

