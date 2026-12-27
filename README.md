# retirement-auth-modernization-lab
Goal: Showcase IAM background alongside full-stack front-end (React) specification and Agile story-writing skills.
# Retirement Auth Modernization Lab

## Problem Statement & Scope
Legacy retirement participant portals often rely on static passwords, server-side session cookies, and manual helpdesk password-reset workflows. This creates three primary risks:
1. **Security Exposure:** Susceptibility to credential stuffing, phishing, and stale shared secrets without enforced MFA.
2. **Operational Bottleneck:** High call-center volume and slow participant recovery during lockouts and resets.
3. **Architecture Friction:** Tightly coupled session state that limits modern SPA (React) scaling and zero-trust API enforcement.

This lab documents the target modernization from a legacy password + helpdesk flow to **SSO / OAuth 2.0 Authorization Code Flow with PKCE and MFA**, paired with a React UI specification, WCAG 2.1 AA accessibility matrix, and Agile/BDD delivery backlog.

---

## 1. As-Is vs. To-Be Architecture (Flowchart)

```mermaid
flowchart LR
    subgraph AsIs["As-Is: Legacy Password & Helpdesk Reset"]
        direction TB
        U1[Participant] --> L1[Legacy Login Form]
        L1 --> P1{Password Valid?}
        P1 -- Yes --> S1[Stateful Server Session]
        P1 -- No --> F1[Account Lockout]
        F1 --> H1[Call Helpdesk Queue]
        H1 --> R1[Manual Identity Check & Temp Password]
        R1 --> L1
    end

    subgraph ToBe["To-Be: OAuth 2.0 + PKCE + MFA"]
        direction TB
        U2[Participant] --> L2[React SPA]
        L2 --> I2[IdP Auth Server / SSO]
        I2 --> M2{MFA / Passkey Challenge}
        M2 -- Verified --> T2[Auth Code -> PKCE Token Exchange]
        T2 --> G2[API Gateway & JWT Validation]
        G2 --> B2[Spring Boot Microservice]
        M2 -- Failed / Reset --> SR2[Self-Service MFA Recovery]
    end

    AsIs -.->|"Modernize"| ToBe

```

## 2. OAuth 2.0 + PKCE Sequence Diagram
```mermaid

sequenceDiagram
    autonumber
    actor User
    participant SPA as React SPA
    participant GW as API Gateway
    participant IdP as Auth Server (IdP)
    participant API as Spring Boot Service
    participant DB as Database

    User->>SPA: Clicks "Sign In"
    SPA->>SPA: Generate code_verifier & SHA-256 code_challenge
    SPA->>IdP: GET /authorize (response_type=code, client_id, code_challenge, code_challenge_method=S256, state)
    IdP-->>User: Render SSO / MFA Prompt
    User->>IdP: Submit Credentials + MFA (TOTP / WebAuthn)
    IdP->>IdP: Verify Identity & MFA Factor
    IdP-->>SPA: 302 Redirect with authorization_code & state

    SPA->>SPA: Validate returned state matches session state
    SPA->>IdP: POST /token (grant_type=authorization_code, code, code_verifier, redirect_uri)
    IdP->>IdP: Hash code_verifier == stored code_challenge
    IdP-->>SPA: 200 OK (access_token [JWT], id_token, expires_in)

    SPA->>GW: GET /api/v1/retirement/accounts (Authorization: Bearer JWT)
    GW->>API: Forward Request + JWT
    API->>IdP: Fetch JWKS (cached) / Validate Signature, iss, aud, exp, scope
    API->>DB: Query Participant Account Balance
    DB-->>API: Account Data
    API-->>GW: 200 OK (JSON Payload)
    GW-->>SPA: 200 OK (Render Dashboard)

```
## 3. React UI Wireframe & Component State Matrix

## React UI Wireframe Matrix
![Login MFA wireframe](wireframes/login-mfa-wireframe.jpeg)

## React UI Component State Matrix

| State Name | Trigger Condition | UI Display Behavior | API Response Trigger | Accessibility (WCAG 2.1 AA) Note |
| :--- | :--- | :--- | :--- | :--- |
| **Loading** | Initial auth redirect, PKCE token exchange, or MFA verification request is in flight. | Primary button disables and shows spinner; inputs become `readOnly`; subtle status text displays "Verifying securely...". | Pending Promise (`POST /token` or `POST /mfa/verify`). | Button uses `aria-busy="true"` and `aria-disabled="true"`; status announced via `role="status"` / `aria-live="polite"`. |
| **Empty** | Initial render of login or MFA input view before user interaction. | Clean inputs with visible persistent `<label>` elements, placeholder hints, and primary CTA enabled or awaiting valid format. | None (client-side initial state). | Minimum 4.5:1 text contrast on labels and borders (3:1 for UI components); logical tab order from email/SSO button to help link. |
| **Populated** | User enters valid email/username or 6-digit MFA code prior to submission. | Clear input text, subtle focus ring on active field, primary CTA visually active. | None (local controlled state). | Visible focus indicator (`outline: 2px solid` with ≥ 3:1 contrast against background); no color-only cues. |
| **Validation Error** | User submits empty field, malformed email, or incomplete/invalid MFA code. | Red border on invalid field, inline error message directly below input, shake/highlight omitted for reduced-motion preference. | Client-side validation OR `400 Bad Request` / `401 Unauthorized`. | Error linked via `aria-invalid="true"` and `aria-describedby="error-id"`; announced with `aria-live="polite"`; icon + text (not color alone). |
| **MFA Challenge** | IdP requires step-up authentication (TOTP, SMS, or WebAuthn passkey). | Centered modal/drawer overlay dims background; displays 6-digit OTP input, "Resend code" timer, and "Verify" button. | `200 OK` from IdP with `mfa_required: true` and `challenge_id`. | Strict keyboard **focus trap** inside modal (`Escape` or Cancel returns focus to trigger); `role="dialog"`, `aria-modal="true"`, `aria-labelledby`. |
| **500 Server Fallback** | IdP unreachable, JWKS/token exchange fails, or API gateway times out. | Friendly, non-technical error banner with correlation/reference ID, "Try Again" button, and self-service status/support link. | `500 Internal Server Error`, `502`, `503`, or network timeout. | Error alert uses `role="alert"` for immediate screen-reader announcement; reference ID is selectable plain text; high-contrast CTA. |


### Jira Artifacts & Delivery Evidence

#### 1. Product Backlog Board (Epic & UI/API Stories)
![Jira Backlog Board](./jira-artifacts/backlog-board.png)
*Full Scrum backlog view showing the parent Epic (`Modernize Participant Authentication`) linked to all 7 child Stories split across front-end (`ui`) and back-end (`api`) layers, structured for sprint planning and delivery tracking.*

---

#### 2. Story Detail Card — UI Layer (`Accessible MFA Challenge Modal`)
![Story Detail Card: Accessible MFA Challenge Modal](./jira-artifacts/story-ui-mfa-modal.png)
*Detailed Jira card illustrating user-story format (`As a / I want / So that`), WCAG 2.1 AA accessibility requirements (keyboard focus trap, `aria-modal="true"`, `aria-live="polite"`), and testable BDD (`Given / When / Then`) acceptance criteria for the React MFA modal.*

---

#### 3. Story Detail Card — API Layer (`Stateless JWT Validation Filter in Spring Boot`)
![Story Detail Card: Stateless JWT Validation Filter in Spring Boot](./jira-artifacts/story-api-jwt-validation.png)
*Detailed Jira card capturing back-end security specifications for Spring Security OAuth2 Resource Server validation against cached JWKS endpoints, covering signature, issuer, audience, expiration, scope checks, and standardized `401`/`403` error responses.*
