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
