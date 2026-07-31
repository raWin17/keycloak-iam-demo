# Keycloak IAM Demo Project Plan (keycloak-iam-demo)

A complete, runnable demonstration of a secure Identity and Access Management (IAM) system built around **Keycloak's OAuth2/OpenID Connect (OIDC)** protocol. This project showcases how two independent microservices (`auth-service` and `resource-service`) validate user identity passing through JWT Bearer tokens, simulating modern distributed security architecture in a containerised environment.

---
**Tech Stack:**
*   🔧 **Container Orchestration:** Podman Compose
*   🛡️ **Identity Provider (IdP):** Keycloak 26.7.0
*   🖥️ **Services:** Two Spring Boot 4.x REST Microservices (Java 25)
*   🧱 **Protocol:** Client Credentials Grant Flow (OAuth2/OIDC)

## 💡 Project Goal & Concepts

This system achieves secure service-to-service communication by eliminating implicit trust. Every API call must carry verifiable cryptographic proof (`JWT`) that traces back to Keycloak—the single source of truth for identity.

### ✨ Core Functionality
*   **Token Issuance:** The `auth-service` can exchange basic user credentials with Keycloak's centralised token endpoint.
*   **Security Layer:** Both services enforce security using Spring Security OAuth2 Resource Server, requiring a valid Bearer JWT header.
*   **Resource Protection:** The `resource-service` provides protected endpoints (`GET /resource`) that only grant access to authenticated and authorised clients.

## 🚀 Quick Start Guide (One Command Setup)

These steps assume you have **Podman** installed and configured.

### 1. Spin Up The Entire Stack
This command pulls all necessary images and builds both the `auth-service` and `resource-service` containers, ensuring dependency checks pass before starting runtime.

```bash
podman compose up --build -d
```

> 💡 **Tip:** Check the status of all services using:
> ```bash
> podman compose ps
> ```

### 2. Test the Full Authorization Flow (cURL Examples)
Once all containers show a `State` of `running`, you can verify the entire flow using `curl`. **Remember to replace `<access_token>` with the actual token received in Step A.**

**A. Obtain an Access Token (Source: `auth-service`):**
This uses a simple username/password exchange to get a Bearer token for 'alice'.

```bash
curl -X POST http://localhost:3001/token \
  -H 'Content-Type: application/json' \
  -d '{"username":"alice","password":"Alice123!"}'
# ✅ EXPECTED OUTPUT: JSON containing access_token and refresh_token. Save one!
```

**B. Validate the Token (Source: `auth-service`):**
Use the token to check its validity and decoded claims.

```bash
curl http://localhost:3001/validate \
  -H 'Authorization: Bearer <access_token>'
# ✅ EXPECTED OUTPUT: { valid: true, user: ..., roles: [...] }
```

**C. Access Protected Resource (Source: `resource-service`):**
Use the same token to prove access to a protected resource. This must pass the service's internal security checks.

```bash
curl http://localhost:3002/resource \
  -H 'Authorization: Bearer <access_token>'
# ✅ EXPECTED OUTPUT: Protected data payload confirming successful authentication and role checks.
```

## 📂 Project Structure & Implementation Details (The Source of Truth)

The project is structured logically to support microservice principles. All services are run from the root directory using `compose.yaml`.

```text
iam-demo/
├── compose.yaml             # Defines all containers (Keycloak, auth-service, resource-service) and their network dependencies.
├── AGENT.md                # High-level plan and technical requirements documentation.
├── keycloak/ 
│   └── realm.json          # JSON definition for the 'iam-demo' realm configuration.
└── services/
    ├── auth-service/       # Handles token lifecycle management: Exchanging credentials and validating JWTs.
    └── resource-service/   # Contains core protected business logic; requires a valid JWT to function.
```

### 🏛️ Key Modules and Responsibilities (High-Level Architecture)

| Component | Primary Role | Mechanism / Tech | Dependence |
| :--- | :--- | :--- | :--- |
| **Keycloak** (Port: 8080) | Identity Provider (IdP). Authority for JWT signatures, user state. | OAuth2/OIDC, Keycloak Realm Service | None |
| **`auth-service`** (Port: 3001) | Token Management API. Exposes predictable endpoints for token acquiring and validation checks, abstracting direct keycloak calls from the client. | Spring Boot, `http://keycloak:8080/...` | Keycloak Service |
| **`resource-service`** (Port: 3002) | Protected Resource API. Execution of business logic *after* validating token claims and signature. | Spring Security OAuth2 Resource Server | Keycloak Service |

## 🛠️ Technical Implementation Deep Dive

### Token Validation (Service Level Requirement)
Both services must use **Spring Boot OAuth2 Resource Server** for robust configuration:
1.  The `issuer-uri` points to the Keycloak realm, establishing trust boundaries.
2.  The `jwk-set-uri` directs Spring Security to fetch public keys from Keycloak's standard token endpoint (`/protocol/openid-connect/certs`) for cryptographic signature verification.

### ⚙️ Core Configuration Example (`application.yml`)
This configuration structure ensures services correctly use the Identity Provider:

```yaml
server:
  port: ${PORT} # Use environment variable defined in compose.yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: http://keycloak:8080/realms/iam-demo
          jwk-set-uri: http://keycloak:8080/realms/iam-demo/protocol/openid-connect/certs
```

## 📚 Further Reading & Next Steps
*   **Keycloak Documentation:** For the latest OAuth2 specifications, always refer to [https://www.keycloak.org/docs/](https://www.keycloak.org/docs/)
*   **Resource Server Guide:** Review Spring Boot's official guide on implementing resource servers for detailed setup instructions.

---

```mermaid
sequenceDiagram
    autonumber
    actor Trigger as Admin / System Trigger
    participant S1 as Service 1 (Client)
    participant KC as Keycloak (Authorization Server)
    participant S2 as Service 2 (Resource Server)
    
    Trigger->>S1: Initiate task / action
    
    Note over S1: Client Credentials Grant Flow
    S1->>+KC: POST /protocol/openid-connect/token<br/>grant_type=client_credentials&client_id=...&client_secret=...
    KC-->>-S1: 200 OK (access_token, token_type, expires_in)
    
    S1->>+S2: POST /add-user<br/>Authorization: Bearer <access_token>
    
    Note over S2: Local JWT Validation:<br/>1. Decode Header & Payload<br/>2. Verify Signature against cached JWKS<br/>3. Check expiration & scopes/roles
    
    alt Token is Valid
        S2-->>S2: Process resource request
        S2-->>S1: 201 Created / Success Response
        S1-->>Trigger: Task Complete Notification (Success)
    else Token is Invalid / Expired
        S2-->>-S1: 401 Unauthorised / 403 Forbidden
        S1-->>Trigger: Task Failed Notification (Auth Error)
    end
```
