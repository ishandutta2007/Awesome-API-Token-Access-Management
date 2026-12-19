![Awesome API Token & Access Management](assets/banner.svg)

# 🔐 Awesome API Token & Access Management

<p align="left">
<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<a href="https://awesome.re"><img src="https://awesome.re/badge.svg" alt="Awesome" /></a>
<a href="https://github.com/ishandutta2007/Awesome-API-Token-Access-Management/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-API-Token-Access-Management?style=social" alt="GitHub_Stars" /></a>
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

> 🌟 **Top Open-Source API Token & Access Management Tools, Secrets Managers, OAuth 2.0 / OIDC Identity Providers, API Key Gateways, and Zero Trust Frameworks** — *Star this repo if you find it useful!* 🌟

A curated, SEO-friendly directory of the best **open-source API token & access management software**, **secrets managers & dynamic credential engines** (HashiCorp Vault / Infisical / Doppler alternatives), **OAuth 2.0 / OIDC & Identity Providers** (Okta / Auth0 alternatives), **API key lifecycle & rate-limited gateway managers**, **workload identity & Zero Trust machine-to-machine (M2M) authentication frameworks**, **fine-grained authorization engines (RBAC / ReBAC / ABAC)**, **secret scanning & token leak prevention tools**, and **commercial SaaS platforms**.

---

## 📑 Contents

- [🛠️ Open-Source Software](#️-open-source-software)
  - [🔑 Secrets Management, Dynamic Credentials & API Key Vaults](#-secrets-management-dynamic-credentials--api-key-vaults)
  - [🪪 Identity Providers (IdP), OAuth 2.0, OIDC & SSO Servers](#-identity-providers-idp-oauth-20-oidc--sso-servers)
  - [🚦 API Key Generation, Lifecycle & Rate-Limited Gateway Managers](#-api-key-generation-lifecycle--rate-limited-gateway-managers)
  - [🤖 Workload Identity, Machine-to-Machine (M2M) Auth & Secretless Brokers](#-workload-identity-machine-to-machine-m2m-auth--secretless-brokers)
  - [⚖️ Fine-Grained Authorization, Policy Engines (RBAC / ReBAC) & PAM](#️-fine-grained-authorization-policy-engines-rbac--rebac--pam)
  - [🕵️ Secret Scanning, Token Leak Prevention & Password Vaults](#️-secret-scanning-token-leak-prevention--password-vaults)
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [📈 Star History](#-star-history)
- [🤝 Contributing](#-contributing)
- [💖 Support](#-support)
- [📄 License](#-license)

---

## 🛠️ Open-Source Software

*(Sorted descending by GitHub Stars_Count within each category)*

### 🔑 Secrets Management, Dynamic Credentials & API Key Vaults

* **[HashiCorp Vault](https://vaultproject.io)** [![GitHub_Stars](https://img.shields.io/github/stars/hashicorp/vault?style=social&color=white)](https://github.com/hashicorp/vault/stargazers) - Industry-standard secrets management and data protection engine generating short-lived dynamic API tokens, database credentials, and TLS certificates. ([Source Code](https://github.com/hashicorp/vault))
* **[Infisical](https://infisical.com)** [![GitHub_Stars](https://img.shields.io/github/stars/Infisical/infisical?style=social&color=white)](https://github.com/Infisical/infisical/stargazers) - Modern open-source secret management platform (Doppler / AWS Secrets Manager alternative) offering encrypted API key storage, dynamic secrets, secret rotation, and Kubernetes/CI/CD sync. ([Source Code](https://github.com/Infisical/infisical))
* **[Mozilla SOPS](https://getsops.io)** [![GitHub_Stars](https://img.shields.io/github/stars/getsops/sops?style=social&color=white)](https://github.com/getsops/sops/stargazers) - Open-source editor of encrypted files supporting YAML, JSON, ENV, and INI formats encrypted with AWS KMS, GCP KMS, Azure Key Vault, and age/PGP. ([Source Code](https://github.com/getsops/sops))
* **[Sealed Secrets (Bitnami)](https://github.com/bitnami-labs/sealed-secrets)** [![GitHub_Stars](https://img.shields.io/github/stars/bitnami-labs/sealed-secrets?style=social&color=white)](https://github.com/bitnami-labs/sealed-secrets/stargazers) - Kubernetes controller and CLI tool enabling safe storage of encrypted API tokens and secrets inside public or private Git repositories. ([Source Code](https://github.com/bitnami-labs/sealed-secrets))
* **[External Secrets Operator (ESO)](https://external-secrets.io)** [![GitHub_Stars](https://img.shields.io/github/stars/external-secrets/external-secrets?style=social&color=white)](https://github.com/external-secrets/external-secrets/stargazers) - CNCF open-source Kubernetes operator that synchronizes API keys and credentials from external secrets managers directly into Kubernetes Secrets. ([Source Code](https://github.com/external-secrets/external-secrets))
* **[OpenBao](https://openbao.org)** [![GitHub_Stars](https://img.shields.io/github/stars/openbao/openbao?style=social&color=white)](https://github.com/openbao/openbao/stargazers) - Community-driven, Linux Foundation open-source fork of HashiCorp Vault providing dynamic secrets, encryption-as-a-service, PKI, and token leasing. ([Source Code](https://github.com/openbao/openbao))
* **[Teller](https://github.com/tellerops/teller)** [![GitHub_Stars](https://img.shields.io/github/stars/tellerops/teller?style=social&color=white)](https://github.com/tellerops/teller/stargazers) - Cloud-native secrets management CLI for developers that aggregates and injects API keys from Vault, AWS, GCP, and dotenv into your environment. ([Source Code](https://github.com/tellerops/teller))
* **[Phase](https://phase.dev)** [![GitHub_Stars](https://img.shields.io/github/stars/phasehq/console?style=social&color=white)](https://github.com/phasehq/console/stargazers) - Open-source secrets management and application configuration platform with end-to-end encryption, CLI injection, and multi-environment syncing. ([Source Code](https://github.com/phasehq/console))

### 🪪 Identity Providers (IdP), OAuth 2.0, OIDC & SSO Servers

* **[Keycloak](https://keycloak.org)** [![GitHub_Stars](https://img.shields.io/github/stars/keycloak/keycloak?style=social&color=white)](https://github.com/keycloak/keycloak/stargazers) - Comprehensive open-source Identity and Access Management (IAM) platform providing OAuth 2.0, OpenID Connect (OIDC), SAML 2.0, Personal Access Tokens, and fine-grained API security. ([Source Code](https://github.com/keycloak/keycloak))
* **[Authelia](https://www.authelia.com)** [![GitHub_Stars](https://img.shields.io/github/stars/authelia/authelia?style=social&color=white)](https://github.com/authelia/authelia/stargazers) - Open-source authentication and authorization server providing 2FA, SSO, and OpenID Connect (OIDC) for modern reverse proxies and APIs. ([Source Code](https://github.com/authelia/authelia))
* **[Authentik](https://goauthentik.io)** [![GitHub_Stars](https://img.shields.io/github/stars/goauthentik/authentik?style=social&color=white)](https://github.com/goauthentik/authentik/stargazers) - Open-source Identity Provider emphasizing flexibility and versatility with built-in API token management, OAuth2/OIDC, SAML, and SCIM provisioning. ([Source Code](https://github.com/goauthentik/authentik))
* **[Ory Hydra](https://ory.sh)** [![GitHub_Stars](https://img.shields.io/github/stars/ory/hydra?style=social&color=white)](https://github.com/ory/hydra/stargazers) - Cloud-native, certified OAuth 2.0 and OpenID Connect server written in Go capable of issuing high-throughput access, refresh, and ID tokens. ([Source Code](https://github.com/ory/hydra))
* **[SuperTokens](https://supertokens.com)** [![GitHub_Stars](https://img.shields.io/github/stars/supertokens/supertokens-core?style=social&color=white)](https://github.com/supertokens/supertokens-core/stargazers) - Open-source user authentication and session management framework featuring JWT access/refresh token rotation, MFA, and multi-tenancy. ([Source Code](https://github.com/supertokens/supertokens-core))
* **[Ory Kratos](https://www.ory.sh/kratos/)** [![GitHub_Stars](https://img.shields.io/github/stars/ory/kratos?style=social&color=white)](https://github.com/ory/kratos/stargazers) - Cloud-native, headless user management and identity server supporting passwordless, MFA, and token-based flows. ([Source Code](https://github.com/ory/kratos))
* **[Dex](https://dexidp.io)** [![GitHub_Stars](https://img.shields.io/github/stars/dexidp/dex?style=social&color=white)](https://github.com/dexidp/dex/stargazers) - Federated OpenID Connect (OIDC) identity provider that acts as a portal to other identity providers through pluggable connectors. ([Source Code](https://github.com/dexidp/dex))
* **[Logto](https://logto.io)** [![GitHub_Stars](https://img.shields.io/github/stars/logto-io/logto?style=social&color=white)](https://github.com/logto-io/logto/stargazers) - Open-source Auth0 alternative built for modern SaaS apps providing OIDC/OAuth 2.1, Machine-to-Machine (M2M) tokens, RBAC, and organization management. ([Source Code](https://github.com/logto-io/logto))
* **[ZITADEL](https://zitadel.com)** [![GitHub_Stars](https://img.shields.io/github/stars/zitadel/zitadel?style=social&color=white)](https://github.com/zitadel/zitadel/stargazers) - Cloud-native open-source identity infrastructure offering multi-tenant B2B authentication, Personal Access Tokens (PATs), machine users, and immutable audit trails. ([Source Code](https://github.com/zitadel/zitadel))

### 🚦 API Key Generation, Lifecycle & Rate-Limited Gateway Managers

* **[Traefik Proxy](https://traefik.io)** [![GitHub_Stars](https://img.shields.io/github/stars/traefik/traefik?style=social&color=white)](https://github.com/traefik/traefik/stargazers) - Cloud-native application proxy and API gateway supporting JWT validation, forward auth middleware, and rate limiting. ([Source Code](https://github.com/traefik/traefik))
* **[Kong Gateway (OSS)](https://konghq.com)** [![GitHub_Stars](https://img.shields.io/github/stars/Kong/kong?style=social&color=white)](https://github.com/Kong/kong/stargazers) - Cloud-native API gateway with built-in plugins for Key Authentication, JWT validation, OAuth 2.0 introspection, and consumer rate limiting. ([Source Code](https://github.com/Kong/kong))
* **[Apache APISIX](https://apisix.apache.org)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/apisix?style=social&color=white)](https://github.com/apache/apisix/stargazers) - High-performance open-source API gateway supporting key-auth, JWT, OpenID Connect, Casbin, and dynamic consumer credential rotation. ([Source Code](https://github.com/apache/apisix))
* **[Tyk (Open Source)](https://tyk.io)** [![GitHub_Stars](https://img.shields.io/github/stars/TykTechnologies/tyk?style=social&color=white)](https://github.com/TykTechnologies/tyk/stargazers) - Lightweight open-source API gateway written in Go offering API key management, quota enforcement, HMAC request signing, and OAuth token lifecycle controls. ([Source Code](https://github.com/TykTechnologies/tyk))
* **[KrakenD](https://www.krakend.io)** [![GitHub_Stars](https://img.shields.io/github/stars/krakend/krakend-ce?style=social&color=white)](https://github.com/krakend/krakend-ce/stargazers) - Ultra-high-performance stateless API gateway with built-in JWT validation, OAuth2, and rate-limiting capabilities. ([Source Code](https://github.com/krakend/krakend-ce))
* **[Unkey (Open Source)](https://unkey.com)** [![GitHub_Stars](https://img.shields.io/github/stars/unkeyed/unkey?style=social&color=white)](https://github.com/unkeyed/unkey/stargazers) - Open-source API key management platform built for developers featuring fast key verification, usage limits, scoped permissions, expiration, and analytics. ([Source Code](https://github.com/unkeyed/unkey))
* **[Gravitee.io](https://gravitee.io)** [![GitHub_Stars](https://img.shields.io/github/stars/gravitee-io/gravitee-api-management?style=social&color=white)](https://github.com/gravitee-io/gravitee-api-management/stargazers) - Open-source API Management platform providing self-service developer portals for requesting, revoking, and monitoring API keys and OAuth subscriptions. ([Source Code](https://github.com/gravitee-io/gravitee-api-management))
* **[ai-panel](https://github.com/ai-dashboad/ai-panel)** [![GitHub_Stars](https://img.shields.io/github/stars/ai-dashboad/ai-panel?style=social&color=white)](https://github.com/ai-dashboad/ai-panel/stargazers) - MIT-licensed, self-hosted AI API gateway and token relay written in Go (Kratos) and React that issues per-user API keys, meters usage per key, enforces RPM/TPM rate limits, and settles prepaid balances, with upstream key-pool failover and OpenAI and Anthropic compatibility. ([Source Code](https://github.com/ai-dashboad/ai-panel))

### 🤖 Workload Identity, Machine-to-Machine (M2M) Auth & Secretless Brokers

* **[Teleport](https://goteleport.com)** [![GitHub_Stars](https://img.shields.io/github/stars/gravitational/teleport?style=social&color=white)](https://github.com/gravitational/teleport/stargazers) - Open-source identity-native infrastructure access platform issuing short-lived cryptographic certificates and Machine ID tokens for CI/CD and bots. ([Source Code](https://github.com/gravitational/teleport))
* **[SPIFFE & SPIRE](https://spiffe.io)** [![GitHub_Stars](https://img.shields.io/github/stars/spiffe/spire?style=social&color=white)](https://github.com/spiffe/spire/stargazers) - CNCF graduated open-source standards and runtime for cryptographic workload identity, eliminating static API keys across microservices and multi-cloud nodes. ([Source Code](https://github.com/spiffe/spire))
* **[Conjur (Open Source - CyberArk)](https://conjur.org)** [![GitHub_Stars](https://img.shields.io/github/stars/cyberark/conjur?style=social&color=white)](https://github.com/cyberark/conjur/stargazers) - Open-source secrets management and machine identity service built to authenticate and authorize containers, CI/CD pipelines, and cloud workloads. ([Source Code](https://github.com/cyberark/conjur))
* **[Secretless Broker (CyberArk)](https://secretless.io)** [![GitHub_Stars](https://img.shields.io/github/stars/cyberark/secretless-broker?style=social&color=white)](https://github.com/cyberark/secretless-broker/stargazers) - Open-source proxy service that transparently injects API credentials and database tokens into outbound connections so apps never touch raw secrets. ([Source Code](https://github.com/cyberark/secretless-broker))

### ⚖️ Fine-Grained Authorization, Policy Engines (RBAC / ReBAC) & PAM

* **[Casbin](https://casbin.org)** [![GitHub_Stars](https://img.shields.io/github/stars/casbin/casbin?style=social&color=white)](https://github.com/casbin/casbin/stargazers) - Powerful open-source access control library supporting ACL, RBAC, and ABAC models across Go, Python, Node.js, Java, Rust, and .NET. ([Source Code](https://github.com/casbin/casbin))
* **[Open Policy Agent (OPA)](https://openpolicyagent.org)** [![GitHub_Stars](https://img.shields.io/github/stars/open-policy-agent/opa?style=social&color=white)](https://github.com/open-policy-agent/opa/stargazers) - CNCF open-source policy engine for evaluating JWT claims, API token scopes, and fine-grained authorization rules across services. ([Source Code](https://github.com/open-policy-agent/opa))
* **[SpiceDB (AuthZed)](https://authzed.com/spicedb)** [![GitHub_Stars](https://img.shields.io/github/stars/authzed/spicedb?style=social&color=white)](https://github.com/authzed/spicedb/stargazers) - Open-source, Google Zanzibar-inspired database system for managing security-critical application permissions (ReBAC). ([Source Code](https://github.com/authzed/spicedb))
* **[Permify](https://permify.co)** [![GitHub_Stars](https://img.shields.io/github/stars/Permify/permify?style=social&color=white)](https://github.com/Permify/permify/stargazers) - Open-source authorization service inspired by Google Zanzibar for building fine-grained RBAC and ReBAC permission systems. ([Source Code](https://github.com/Permify/permify))
* **[Cerbos](https://cerbos.dev)** [![GitHub_Stars](https://img.shields.io/github/stars/cerbos/cerbos?style=social&color=white)](https://github.com/cerbos/cerbos/stargazers) - Open-source decoupled access control layer enabling developers to author context-aware, stateless authorization policies for APIs and tokens. ([Source Code](https://github.com/cerbos/cerbos))
* **[OpenFGA](https://openfga.dev)** [![GitHub_Stars](https://img.shields.io/github/stars/openfga/openfga?style=social&color=white)](https://github.com/openfga/openfga/stargazers) - High-performance open-source Relationship-Based Access Control (ReBAC) engine created by Auth0/Okta for modeling fine-grained permissions. ([Source Code](https://github.com/openfga/openfga))

### 🕵️ Secret Scanning, Token Leak Prevention & Password Vaults

* **[TruffleHog](https://trufflesecurity.com)** [![GitHub_Stars](https://img.shields.io/github/stars/trufflesecurity/trufflehog?style=social&color=white)](https://github.com/trufflesecurity/trufflehog/stargazers) - Open-source secret scanner that discovers, classifies, and actively verifies live leaked API credentials across Git, Docker, S3, and filesystems. ([Source Code](https://github.com/trufflesecurity/trufflehog))
* **[Gitleaks](https://gitleaks.io)** [![GitHub_Stars](https://img.shields.io/github/stars/gitleaks/gitleaks?style=social&color=white)](https://github.com/gitleaks/gitleaks/stargazers) - Fast, open-source SAST tool for detecting hardcoded API keys, Personal Access Tokens, and secrets in Git repositories and CI/CD pipelines. ([Source Code](https://github.com/gitleaks/gitleaks))
* **[Vaultwarden](https://github.com/dani-garcia/vaultwarden)** [![GitHub_Stars](https://img.shields.io/github/stars/dani-garcia/vaultwarden?style=social&color=white)](https://github.com/dani-garcia/vaultwarden/stargazers) - Lightweight, self-hosted open-source Bitwarden-compatible server for storing team API keys, credentials, and TOTP tokens. ([Source Code](https://github.com/dani-garcia/vaultwarden))
* **[Bitwarden](https://bitwarden.com)** [![GitHub_Stars](https://img.shields.io/github/stars/bitwarden/server?style=social&color=white)](https://github.com/bitwarden/server/stargazers) - Open-source password and secrets management platform for teams and enterprises, including Bitwarden Secrets Manager for API keys. ([Source Code](https://github.com/bitwarden/server))
* **[Passbolt](https://passbolt.com)** [![GitHub_Stars](https://img.shields.io/github/stars/passbolt/passbolt_api?style=social&color=white)](https://github.com/passbolt/passbolt_api/stargazers) - Open-source, GPG-encrypted password and API credential manager designed for DevOps and engineering teams. ([Source Code](https://github.com/passbolt/passbolt_api))
* **[detect-secrets (Yelp)](https://github.com/Yelp/detect-secrets)** [![GitHub_Stars](https://img.shields.io/github/stars/Yelp/detect-secrets?style=social&color=white)](https://github.com/Yelp/detect-secrets/stargazers) - Enterprise-friendly tool for detecting and preventing secrets and API tokens from entering codebases via pre-commit hooks. ([Source Code](https://github.com/Yelp/detect-secrets))

---

## 📊 Sector Overview & Market Dynamics

The global **Identity & Access Management (IAM)** market is valued at approximately **$25B–$30B in 2026** (11%–15% CAGR), while the specialized **Secrets Management & Machine Identity** segment accounts for **$4.8B–$5.3B** (13%–15% CAGR) driven by API proliferation, microservices, and Zero Trust adoption. The sector is **moderately concentrated at the enterprise core**—dominated by platform giants like Microsoft Entra ID, Okta, IBM/HashiCorp, and Palo Alto/CyberArk—while **increasingly fragmented at the developer and cloud-native edge**, where open-source, Kubernetes-native, and API-first tools compete rapidly.

---

## ☁️ SaaS / Hosted Platforms

| Platform | Description | Pricing | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| [Databricks Personal Access Tokens & Service Principals](https://databricks.com) | Enterprise identity and API token governance inside Databricks offering scoped Personal Access Tokens (PATs), OAuth M2M service principals, and token lifetime policies. | Starts at **$0.07 / DBU** (Model Serving) & **$0.15 / DBU** (Jobs Compute) + cloud infra | **14-day free trial** ($400 usage credits; cloud infra billed separately); **Free Edition** (forever, non-commercial, serverless only: 1 small SQL warehouse, max 5 concurrent job tasks, 1 active pipeline) | **$190B valuation** ($7B+ ARR run-rate) |
| [Okta (Workforce & Customer Identity)](https://okta.com) | Enterprise Identity and Access Management platform providing OAuth 2.0/OIDC API access management, token lifecycle policies, adaptive MFA, and SCIM provisioning. | Starts at **$6 / user / month** (Starter Plan, billed annually; **$1,500/yr** minimum contract) | **30-day free trial** (no credit card required; standard platform capabilities, advanced enterprise add-ons restricted) | **$36B market cap** ($2.91B FY26 revenue) |

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-API-Token-Access-Management&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-API-Token-Access-Management&type=date&legend=top-left)

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request or open an Issue to add new open-source API token managers, secrets vaults, OIDC providers, or SaaS platforms.

---

## 💖 Support

Thank you for checking out **Awesome API Token & Access Management**! 🙏

If you found this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize your own stack
- 📢 **Share** it with your team and developer community
- ☕ **Buy me a coffee / Sponsor**: [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)

---

## 📄 License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)
