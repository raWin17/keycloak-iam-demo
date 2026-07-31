# Keycloak IAM Demo Project Plan

This document is intended for an agent or developer to build a small, runnable demo showing Keycloak-based IAM for two microservices that can be started with Podman.

## Goal

Create a local demo with:
- One Keycloak container running in Podman
- Two simple REST microservices:
  - auth-service: issues tokens from Keycloak and validates them
  - resource-service: validates bearer tokens and enforces protected actions (e.g., POST /add-user)
- A Podman Compose setup so everything starts with one command


## Suggested Architecture \& Auth Flow (OAuth2/OIDC)

The system operates via a rigorous multi-step **Client Credentials Grant Flow** which dictates service interaction:

1.  **Token Acquisition:** The client must first obtain an Access Token from Keycloak's token endpoint using the service's `client_credentials` grant type.
2.  **Request Authorization:** This acquired Bearer token is then attached to all subsequent requests directed at protected resources hosted by Service 2 (Resource Server).
3.  **Validation Layer:** The resource server handles a local validation process: decoding, verifying the JWT signature (using cached JWKS), and checking claims (expiration, scope, roles) before passing control to the business logic.

This flow ensures that no service trusts any incoming request without verifiable cryptographic proof of authentication from Keycloak.


```mermaid
sequenceDiagram
    autonumber
    actor Trigger as Admin / System Trigger
    participant S1 as Service 1 (Client)
    participant KC as Keycloak (Authorization Server)
    participant S2 as Service 2 (Resource Server)

    Trigger->>S1: Initiate task / action
    
    Note over S1: Client Credentials Grant Flow
    S1->>+KC: POST /protocol/openid-connect/token<br/>Content-Type: application/x-www-form-urlencoded<br/>grant_type=client_credentials&client_id=...&client_secret=...
    KC-->>-S1: 200 OK (access_token, token_type, expires_in)
    
    S1->>+S2: POST /add-user<br/>Authorization: Bearer <access_token>
    
    Note over S2: Local JWT Validation:<br/>1. Decode Header & Payload<br/>2. Verify Signature against cached JWKS<br/>3. Check expiration & scopes/roles
    
    alt Token is Valid
        S2-->>S2: Process resource request
        S2-->>S1: 201 Created / Success Response
        S1-->>Trigger: Task Complete Notification (Success)
    else Token is Invalid / Expired
        S2-->>-S1: 401 Unauthorized / 403 Forbidden
        S1-->>Trigger: Task Failed Notification (Auth Error)
    end
```

- Podman
- Podman Compose
- Keycloak 24.x
- Java 25 + Spring Boot 4.x for the two services
- Spring Security OAuth2 Resource Server for token validation
- No external cloud dependencies required

## Project structure

```text
iam-demo/
  compose.yaml
  AGENT.md
  keycloak/
    realm.json
  services/
    auth-service/
      pom.xml
      src/main/java/com/example/auth/AuthServiceApplication.java
      src/main/resources/application.yml
    resource-service/
      pom.xml
      src/main/java/com/example/resource/ResourceServiceApplication.java
      src/main/resources/application.yml
```

## Compose setup

Create a Podman Compose file named `compose.yaml` with these services:

```yaml
services:
  keycloak:
    image: quay.io/keycloak/keycloak:26.7.0
    container_name: keycloak-demo
    command: ["start-dev", "--import-realm"]
    ports:
      - "8080:8080"
    environment:
      KC_HOSTNAME: localhost
      KC_HTTP_PORT: 8080
      KC_HEALTH_ENABLED: "true"
      KEYCLOAK_ADMIN: admin
      KEYCLOAK_ADMIN_PASSWORD: admin
    volumes:
      - ./keycloak/realm.json:/opt/keycloak/data/import/realm.json:ro
    healthcheck:
      test: ["CMD-SHELL", "exec 3<>/dev/tcp/127.0.0.1/8080; echo -e 'GET /health/ready HTTP/1.1\r\nHost: localhost\r\nConnection: close\r\n\r\n' >&3; cat <&3 | grep -q '200'" ]
      interval: 10s
      timeout: 5s
      retries: 15

  auth-service:
    build: ./services/auth-service
    container_name: auth-service
    ports:
      - "3001:3001"
    environment:
      PORT: 3001
      KEYCLOAK_URL: http://keycloak:8080
      REALM: iam-demo
      CLIENT_ID: demo-client
      CLIENT_SECRET: demo-client-secret
    depends_on:
      keycloak:
        condition: service_healthy

  resource-service:
    build: ./services/resource-service
    container_name: resource-service
    ports:
      - "3002:3002"
    environment:
      PORT: 3002
      KEYCLOAK_URL: http://keycloak:8080
      REALM: iam-demo
      CLIENT_ID: demo-client
      CLIENT_SECRET: demo-client-secret
    depends_on:
      keycloak:
        condition: service_healthy
```

## Keycloak realm configuration

Create a realm file at `keycloak/realm.json` that imports on startup.

### Realm name
- `iam-demo`

### Client
- Client ID: `demo-client`
- Client secret: `demo-client-secret`
- Standard flow enabled: true
- Direct access grants enabled: true
- Service accounts enabled: true
- Redirect URIs:
  - `http://localhost:3001/*`
  - `http://localhost:3002/*`

### Roles
- `user`
- `admin`

### Users
- Username: `alice`
  - Password: `Alice123!`
  - Role: `user`
- Username: `bob`
  - Password: `Bob123!`
  - Role: `admin`

## Service implementation requirements

### auth-service 

Implement these endpoints for token lifecycle management (Client Credentials Flow):

- `POST /token`
 - Accepts JSON body:`{ "username": "alice", "password": "Alice123!" }` 
 - Exchanges credentials with Keycloak's token endpoint: `http://localhost:8080/realms/iam-demo/protocol/openid-connect/token`
 - Returns both the access token and refresh token from Keycloak.

- `GET /validate`
 - Reads `Authorization: Bearer <token>` header provided by the client.
 - Validates the token using Keycloak JWKS or introspection to confirm its validity and claims.
 - Returns a payload detailing validity:`{ valid: true, user: "...", roles: [...] }`

### resource-service

Implement these endpoints for protected actions that require token validation:

- `POST /add-user (as per Mermaid diagram)`
  - Accepts the Bearer token via header.
  - The endpoint logic must replicate three steps shown in the diagram overline: Read Token -> Validate Token Using JWKS -> Execute Business Logic and return a protected payload confirming the action took place.

## Example implementation notes

### auth-service structure

Create a Spring Boot service with:
- `POST /token` that exchanges username/password with Keycloak's token endpoint
- `GET /validate` that reads `Authorization: Bearer <token>` and returns the decoded claims

Suggested dependencies in `pom.xml`:
- `spring-boot-starter-web`
- `spring-boot-starter-security`
- `spring-boot-starter-oauth2-resource-server`
- `spring-boot-starter-validation`
- `spring-boot-starter-test`

### resource-service structure

Must implement a protected POST endpoint for critical operations, e.g., 
- `POST /add-user` protected by Spring Security
- Token validation must use robust methods like the Spring Boot OAuth2 resource server configuration to verify authorization before proceeding. The payload should confirm the action was successfully executed.

### Example Spring Boot application properties

```yaml
server:
  port: 3001

spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: http://keycloak:8080/realms/iam-demo
          jwk-set-uri: http://keycloak:8080/realms/iam-demo/protocol/openid-connect/certs
```

## Podman commands

Run the full stack:

```bash
podman compose up --build -d
```

Check status:

```bash
podman compose ps
```

View logs:

```bash
podman compose logs -f keycloak auth-service resource-service
```

## Manual test flow

### 1. Start everything

```bash
podman compose up --build -d
```

### 2. Get a token from auth-service

```bash
curl -X POST http://localhost:3001/token \
  -H 'Content-Type: application/json' \
  -d '{"username":"alice","password":"Alice123!"}'
```

### 3. Validate the token

```bash
curl http://localhost:3001/validate \
  -H 'Authorization: Bearer <access_token>'
```

### 4. Call the protected action (POST /add-user)

```bash
curl -X POST http://localhost:3002/add-user \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <access_token>'
```

## Expected outcome

When the demo is running:
- Keycloak is available at `http://localhost:8080`
- auth-service runs at `http://localhost:3001`
- resource-service runs at `http://localhost:3002`
- A user can authenticate via Keycloak, receive a token, and use it to access protected endpoints in both services

## Notes for the agent

- Keep the implementation intentionally simple and demo-friendly
- Prefer clear, readable code over enterprise complexity
- Use hard-coded demo credentials and local URLs for ease of setup
- Make sure the services can run without any cloud dependency
- If Keycloak import fails, fall back to creating the realm manually in the admin UI
