# Awesome-API-Token-Access-Management

# Awesome API Token & Access Management [![Awesome](https://awesome.re)](https://awesome.re)



Top API Token Access Management (Opensource) 🌟 Star if you like it! 🌟



A curated list of the best open-source API token & access management software, secrets managers & dynamic credential engines (HashiCorp Vault / Infisical / Doppler alternatives), OAuth 2.0 / OIDC & Identity Providers (Okta / Auth0 alternatives), API key lifecycle & developer portal managers, workload identity & Zero Trust machine authentication frameworks, fine-grained authorization engines, and commercial SaaS platforms.



## Contents



- [Open-Source Software](#open-source-software)

  - [Secrets Management, Dynamic Credentials & API Key Vaults](#secrets-management-dynamic-credentials--api-key-vaults)

  - [Identity Providers (IdP), OAuth 2.0, OIDC & SSO Servers (Okta / Auth0 Alternatives)](#identity-providers-idp-oauth-20-oidc--sso-servers-okta--auth0-alternatives)

  - [API Key Generation, Lifecycle & Rate-Limited Gateway Managers](#api-key-generation-lifecycle--rate-limited-gateway-managers)

  - [Workload Identity, Machine-to-Machine (M2M) Auth & Secretless Brokers](#workload-identity-machine-to-machine-m2m-auth--secretless-brokers)

  - [Fine-Grained Authorization, Policy Engines (RBAC / ReBAC) & PAM](#fine-grained-authorization-policy-engines-rbac--rebac--pam)

  - [Secret Scanning, Token Leak Prevention & Password Vaults](#secret-scanning-token-leak-prevention--password-vaults)

- [SaaS / Hosted Platforms](#saas--hosted-platforms)

- [Contributing](#contributing)

- [License](#license)



---



## Open-Source Software



### Secrets Management, Dynamic Credentials & API Key Vaults



* [Infisical](https://infisical.com) - Modern open-source secret management platform (open-source Doppler / AWS Secrets Manager alternative) offering encrypted API key storage, dynamic secrets, secret rotation, and Kubernetes/CI/CD sync. ([Source Code](https://github.com))

* [OpenBao](https://openbao.org) - Community-driven, Linux Foundation open-source fork of HashiCorp Vault providing dynamic secrets, encryption-as-a-service, PKI, and token leasing. ([Source Code](https://github.com))

* [HashiCorp Vault (MPL / Community)](https://vaultproject.io) - Industry-standard secrets management and data protection engine generating short-lived dynamic API tokens, database credentials, and TLS certificates. ([Source Code](https://github.com))

* [Phase](https://phase.dev) - Open-source secrets management and application configuration platform with end-to-end encryption, CLI injection, and multi-environment syncing. ([Source Code](https://github.com))

* [External Secrets Operator (ESO)](https://external-secrets.io) - CNCF open-source Kubernetes operator that synchronizes API keys and credentials from external secrets managers directly into Kubernetes Secrets. ([Source Code](https://github.com))

* [Mozilla SOPS (Secrets OPerationS)](https://getsops.io) - Open-source editor of encrypted files supporting YAML, JSON, ENV, and INI formats encrypted with AWS KMS, GCP KMS, Azure Key Vault, and age/PGP. ([Source Code](https://github.com))

* [Sealed Secrets (Bitnami)](https://netlify.app) - Kubernetes controller and CLI tool enabling safe storage of encrypted API tokens and secrets inside public or private Git repositories. ([Source Code](https://github.com))



### Identity Providers (IdP), OAuth 2.0, OIDC & SSO Servers (Okta / Auth0 Alternatives)



* [Keycloak](https://keycloak.org) - Comprehensive open-source Identity and Access Management (IAM) platform providing OAuth 2.0, OpenID Connect (OIDC), SAML 2.0, Personal Access Tokens, and fine-grained API security. ([Source Code](https://github.com))

* [Ory Hydra](https://ory.sh) - Cloud-native, certified OAuth 2.0 and OpenID Connect server written in Go capable of issuing high-throughput access, refresh, and ID tokens. ([Source Code](https://github.com))

* [Authentik](https://goauthentik.io) - Open-source Identity Provider emphasizing flexibility and versatility with built-in API token management, OAuth2/OIDC, SAML, and SCIM provisioning. ([Source Code](https://github.com))

* [ZITADEL](https://zitadel.com) - Cloud-native open-source identity infrastructure offering multi-tenant B2B authentication, Personal Access Tokens (PATs), machine users, and immutable audit trails. ([Source Code](https://github.com))

* [SuperTokens](https://supertokens.com) - Open-source user authentication and session management framework featuring JWT access/refresh token rotation, MFA, and multi-tenancy. ([Source Code](https://github.com))

* [Logto](https://logto.io) - Open-source Auth0 alternative built for modern SaaS apps providing OIDC/OAuth 2.1, Machine-to-Machine (M2M) tokens, RBAC, and organization management. ([Source Code](https://github.com))



### API Key Generation, Lifecycle & Rate-Limited Gateway Managers



* [Unkey (Open Source)](https://unkey.com) - Open-source API key management platform built for developers featuring fast key verification, usage limits, scoped permissions, expiration, and analytics. ([Source Code](https://github.com))

* [Kong Gateway (OSS)](https://konghq.com) - Cloud-native API gateway with built-in plugins for Key Authentication, JWT validation, OAuth 2.0 introspection, and consumer rate limiting. ([Source Code](https://github.com))

* [Apache APISIX](https://apache.org) - High-performance open-source API gateway supporting key-auth, JWT, OpenID Connect, Casbin, and dynamic consumer credential rotation. ([Source Code](https://github.com))

* [Tyk (Open Source)](https://tyk.io) - Lightweight open-source API gateway written in Go offering API key management, quota enforcement, HMAC request signing, and OAuth token lifecycle controls. ([Source Code](https://github.com))

* [Gravitee.io](https://gravitee.io) - Open-source API Management platform providing self-service developer portals for requesting, revoking, and monitoring API keys and OAuth subscriptions. ([Source Code](https://github.com))



### Workload Identity, Machine-to-Machine (M2M) Auth & Secretless Brokers



* [SPIFFE & SPIRE](https://spiffe.io) - CNCF graduated open-source standards and runtime for cryptographic workload identity, eliminating static API keys across microservices and multi-cloud nodes. ([Source Code](https://github.com))

* [Teleport](https://goteleport.com) - Open-source identity-native infrastructure access platform issuing short-lived cryptographic certificates and Machine ID tokens for CI/CD and bots. ([Source Code](https://github.com))

* [Secretless Broker (CyberArk)](https://secretless.io) - Open-source proxy service that transparently injects API credentials and database tokens into outbound connections so apps never touch raw secrets. ([Source Code](https://github.com))

* [Conjur (Open Source - CyberArk)](https://conjur.org) - Open-source secrets management and machine identity service built to authenticate and authorize containers, CI/CD pipelines, and cloud workloads. ([Source Code](https://github.com))



### Fine-Grained Authorization, Policy Engines (RBAC / ReBAC) & PAM



* [Open Policy Agent (OPA)](https://openpolicyagent.org) - CNCF open-source policy engine for evaluating JWT claims, API token scopes, and fine-grained authorization rules across services. ([Source Code](https://github.com))

* [OpenFGA](https://openfga.dev) - High-performance open-source Relationship-Based Access Control (ReBAC) engine created by Auth0/Okta for modeling fine-grained permissions. ([Source Code](https://github.com))

* [Cerbos](https://cerbos.dev) - Open-source decoupled access control layer enabling developers to author context-aware, stateless authorization policies for APIs and tokens. ([Source Code](https://github.com))

* [Casbin](https://casbin.org) - Powerful open-source access control library supporting ACL, RBAC, and ABAC models across Go, Python, Node.js, Java, Rust, and .NET. ([Source Code](https://github.com))



### Secret Scanning, Token Leak Prevention & Password Vaults



* [Vaultwarden](https://github.com) - Lightweight, self-hosted open-source Bitwarden-compatible server for storing team API keys, credentials, and TOTP tokens.

* [Passbolt](https://passbolt.com) - Open-source, GPG-encrypted password and API credential manager designed for DevOps and engineering teams. ([Source Code](https://github.com))

* [Gitleaks](https://gitleaks.io) - Fast, open-source SAST tool for detecting hardcoded API keys, Personal Access Tokens, and secrets in Git repositories and CI/CD pipelines. ([Source Code](https://github.com))

* [TruffleHog](https://trufflesecurity.com) - Open-source secret scanner that discovers, classifies, and actively verifies live leaked API credentials across Git, Docker, S3, and filesystems. ([Source Code](https://github.com))



---



## SaaS / Hosted Platforms

| Platform | Description | Pricing | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| [Databricks Personal Access Tokens & Service Principals](https://databricks.com) | Enterprise identity and API token governance inside Databricks offering scoped Personal Access Tokens (PATs), OAuth M2M service principals, and token lifetime policies. | Starts at **$0.07 / DBU** (Model Serving) & **$0.15 / DBU** (Jobs Compute) + cloud infra | **14-day free trial** ($400 usage credits; cloud infra billed separately); **Free Edition** (forever, non-commercial, serverless only: 1 small SQL warehouse, max 5 concurrent job tasks, 1 active pipeline) | **$190B valuation** ($7B+ ARR run-rate) |
| [Okta (Workforce & Customer Identity)](https://okta.com) | Enterprise Identity and Access Management platform providing OAuth 2.0/OIDC API access management, token lifecycle policies, adaptive MFA, and SCIM provisioning. | Starts at **$6 / user / month** (Starter Plan, billed annually; **$1,500/yr** minimum contract) | **30-day free trial** (no credit card required; standard platform capabilities, advanced enterprise add-ons restricted) | **$36B market cap** ($2.91B FY26 revenue) |
