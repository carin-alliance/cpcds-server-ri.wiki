Welcome to the cpcds-server-ri wiki!

## Getting Started (Code Developer)

This repo is built onto of the HAPI FHIR JPA server. It then adds a couple of additional features:

1. SMART on FHIR Authorization server
1. SMART on FHIR PatientAuthorizationInterceptor
1. SMART on FHIR .well-known/smart-configuration file
1. ReadOnlyInterceptor
1. SearchInterceptor
1. Debug endpoints

### SMART on FHIR Authorization server

The `ca.uhn.fhir.jpa.starter.authorization` package contains a very basic OAuth server. It includes functionality for token introspection, client registration, user registration, and OAuth 2.0 `authorization_code` grant flow (token and authorize endpoints). You can learn more about the endpoints [here](https://github.com/carin-alliance/cpcds-server-ri/wiki/Authorization) and more about the OAuth flow [here](https://github.com/carin-alliance/cpcds-server-ri/wiki/Authorization-&-Launch-Sequence) or from the [SMART on FHIR IG](http://www.hl7.org/fhir/smart-app-launch/)

### SMART on FHIR PatientAuthorizationInterceptor
### SMART on FHIR .well-known/smart-configuration file
### ReadOnlyInterceptor
### SearchInterceptor
### Debug endpoints
