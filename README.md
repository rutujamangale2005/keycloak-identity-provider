# Centralized Identity Provider With Keycloak

## Overview
Self-hosted Identity Provider using Keycloak for Zero Trust Architecture.

## Details
- Realm: college-app
- Client: my-web-app
- Users: rutuja (admin), rahul (student)

## How to Run
docker run -p 8080:8080 -e KEYCLOAK_ADMIN=admin -e KEYCLOAK_ADMIN_PASSWORD=admin123 quay.io/keycloak/keycloak:latest start-dev

Login: http://localhost:8080/realms/college-app/account/
