# Awesome-Single-Sign-On-SSO

![Awesome SSO Banner](./assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

## 📊 Sector Overview & Market Dynamics

The **Identity & Access Management (IAM) / Single Sign-On market** is estimated at **$25–30B+ annually (2024)** and growing at **12–15% CAGR**, driven by zero-trust adoption, regulatory compliance (GDPR, SOC2, HIPAA), and the shift to hybrid/cloud-native architectures. The sector is **moderately concentrated at the enterprise tier** (Microsoft Entra ID, Okta, Ping Identity capture ~60% of enterprise spend) but **highly fragmented in the mid-market and developer-first segments**, where WorkOS, Clerk, Auth0, and open-source alternatives (Keycloak, authentik, ZITADEL) compete aggressively on developer experience, pricing transparency, and self-hostability. No single vendor "wins" all layers — enterprises standardize on one IdP, while SaaS builders often embed a different auth stack.

---

## 🏢 SaaS/Hosted Platforms

| **Provider** | **Starting Price (USD/mo)** | **Free Tier / Trial Limits** | **Company Valuation / ARR** | **Key Protocols** | **Best For** |
|---|---|---|---|---|---|
| **[Microsoft Entra ID](https://microsoft.com)** (formerly Azure AD) | **$6/user/mo** (Entra ID P1)<br>$9/user/mo (P2) | **Free tier:** 50,000 directory objects, basic SSO, MFA, self-service password reset<br>**Trial:** 30 days for P1/P2 | **~$3T market cap** (Microsoft)<br>~$10B+ ARR (Entra ID segment) | SAML 2.0, OIDC, OAuth 2.0, WS-Fed, SCIM, Passkeys | Enterprises deeply invested in Microsoft 365 / Azure ecosystem |
| **[Cisco Duo Security](https://duo.com)** | **$3/user/mo** (MFA Edition)<br>$6/user/mo (Access)<br>$9/user/mo (Beyond) | **Free tier:** 10 users, unlimited integrations, hardware token support<br>**Trial:** 30 days for paid editions | **~$200B market cap** (Cisco)<br>~$1B+ ARR (Duo segment) | SAML 2.0, OIDC, RADIUS, WebAuthn, Push, U2F | Phishing-resistant MFA, device trust, zero-trust access |
| **[Okta](https://okta.com)** | **$2/user/mo** (SSO)<br>$5/user/mo (Adaptive MFA)<br>$8/user/mo (Lifecycle) | **Trial only:** 30 days full feature access<br>**No permanent free tier** | **~$15B market cap**<br>~$2.3B ARR (FY2024) | SAML 2.0, OIDC, OAuth 2.0, SCIM, WS-Fed, Passkeys | Large enterprises needing universal directory & lifecycle mgmt |
| **[Dynatrace Single Sign-On](https://dynatrace.com)** | **Custom / Usage-based** (contact sales)<br>~$0.002/host/hour for platform | **Trial only:** 15 days full platform access<br>**No permanent free tier** | **~$15B market cap**<br>~$1.5B ARR | SAML 2.0, OIDC, OAuth 2.0 | Observability-first orgs wanting unified IdP + monitoring |
| **[Ping Identity (PingOne)](https://pingidentity.com)** | **~$3–5/user/mo** (estimated, custom quotes)<br>PingOne Advanced Identity Cloud: custom | **Trial only:** 30 days for PingOne Cloud<br>**No permanent free tier** | **~$3B valuation** (Thoma Bravo)<br>~$500M+ ARR | SAML 2.0, OIDC, OAuth 2.0, FIDO2, SCIM, FAPI | Complex hybrid federation, banking/healthcare compliance |
| **[JumpCloud](https://jumpcloud.com)** | **$11/user/mo** (Core)<br>$15/user/mo (Premium) | **Free tier:** 10 users + 10 devices forever, SSO, MFA, RADIUS, LDAP, GPO<br>**Trial:** 30 days Premium | **~$2.5B valuation**<br>~$150M+ ARR | SAML 2.0, OIDC, LDAP, RADIUS, SCIM, WebAuthn, GPO | SMBs/Mid-market wanting AD alternative + cross-platform mgmt |
| **[OneLogin](https://onelogin.com)** (by OneLogin/Quest) | **$2/user/mo** (SSO)<br>$4/user/mo (MFA)<br>$8/user/mo (Identity) | **Trial only:** 30 days full access<br>**No permanent free tier** | **~$1B+ valuation** (acquired by Quest)<br>~$200M+ ARR | SAML 2.0, OIDC, SCIM, WS-Fed, SmartFactor MFA | Mid-market needing quick SSO portal deployment |
| **[Auth0 (by Okta)](https://auth0.com)** | **B2C:** $23/mo (1,000 MAU)<br>**B2B:** $150/mo (1,000 MAU)<br>Enterprise: custom | **Free tier:** 7,500 active users/month, 2 social providers, basic MFA<br>**Trial:** 22 days for B2B features | **$6.5B acquisition** (by Okta, 2021)<br>~$400M ARR at acquisition | SAML 2.0, OIDC, OAuth 2.0, WS-Fed, Passkeys, Actions | Developer-first apps needing extensible auth pipelines |
| **[WorkOS](https://workos.com)** | **$125/mo per connection** (SSO)<br>$125/mo (Directory Sync)<br>$125/mo (Admin Portal) | **Free tier:** 1M MAU (B2C), unlimited SSO connections for dev<br>**Trial:** 30 days all features | **~$500M valuation** (Series C, 2024)<br>~$30M+ ARR | SAML 2.0, OIDC, SCIM, DS, Admin Portal API | B2B SaaS builders adding enterprise SSO in minutes |
| **[Clerk](https://clerk.com)** | **$25/mo** (Pro: 10k MAU)<br>$150/mo (Business: 100k MAU)<br>Enterprise: custom | **Free tier:** 10,000 MAU forever, unlimited orgs, SAML, Passkeys, MFA<br>**Trial:** 30 days Business | **~$250M valuation** (Series B, 2024)<br>~$15M+ ARR | SAML 2.0, OIDC, OAuth 2.0, Passkeys, WebAuthn, Orgs | React/Next.js developers wanting pre-built auth UI |

> **Notes:** Prices are **starting/list prices** as of **Dec 2024** from public pricing pages. Enterprise tiers are custom-quoted. "MAU" = Monthly Active Users. Valuations/ARR from public filings, press releases, or reliable estimates (PitchBook, TechCrunch, Sacra). Free tiers are **permanent** unless marked "Trial only".

---

## 🌟 Open-Source GitHub Projects

| **Project** | **⭐ Stars** | **Description** | **Key Protocols** | **Language** | **License** |
|---|---|---|---|---|---|
| **[Passport.js](https://github.com/jaredhanson/passport)** | [![GitHub Repo stars](https://img.shields.io/github/stars/jaredhanson/passport?style=social)](https://github.com/jaredhanson/passport/stargazers) | Classic, modular Node.js authentication middleware supporting 500+ OAuth, OIDC, and SAML strategies | OAuth 1.0/2.0, OIDC, SAML, OpenID | JavaScript | MIT |
| **[NextAuth.js / Auth.js](https://github.com/nextauthjs/next-auth)** | [![GitHub Repo stars](https://img.shields.io/github/stars/nextauthjs/next-auth?style=social)](https://github.com/nextauthjs/next-auth/stargazers) | Open-source authentication library integrating OAuth, OIDC, email/passkey sign-in into Next.js, SvelteKit, Node.js | OAuth 2.0, OIDC, Email, Passkeys, SAML (via providers) | TypeScript | ISC |
| **[Keycloak](https://github.com/keycloak/keycloak)** | [![GitHub Repo stars](https://img.shields.io/github/stars/keycloak/keycloak?style=social)](https://github.com/keycloak/keycloak/stargazers) | CNCF incubating industry-standard IAM server supporting SAML 2.0, OIDC, OAuth 2.0, LDAP federation, social login, fine-grained RBAC | SAML 2.0, OIDC, OAuth 2.0, LDAP, Kerberos, SCIM | Java | Apache-2.0 |
| **[Ory Hydra](https://github.com/ory/hydra)** | [![GitHub Repo stars](https://img.shields.io/github/stars/ory/hydra?style=social)](https://github.com/ory/hydra/stargazers) | High-scale, cloud-native OAuth 2.0 / OpenID Connect provider engineered for zero-trust microservices | OAuth 2.0, OIDC, FAPI, JAR, PAR | Go | Apache-2.0 |
| **[Authelia](https://github.com/authelia/authelia)** | [![GitHub Repo stars](https://img.shields.io/github/stars/authelia/authelia?style=social)](https://github.com/authelia/authelia/stargazers) | Lightweight, high-performance auth & authorization server providing 2FA/WebAuthn and OIDC SSO via reverse proxies (Traefik, NGINX, Caddy) | OIDC, SAML 2.0 (via proxy), WebAuthn, TOTP, Duo | Go | Apache-2.0 |
| **[SuperTokens](https://github.com/supertokens/supertokens-core)** | [![GitHub Repo stars](https://img.shields.io/github/stars/supertokens/supertokens-core?style=social)](https://github.com/supertokens/supertokens-core/stargazers) | Developer-friendly user authentication providing session management, social/email-password login, MFA, multi-tenant SAML/OIDC SSO | OAuth 2.0, OIDC, SAML 2.0, Email/Password, Social, MFA | Java, Go, Node.js | Apache-2.0 |
| **[Better Auth](https://github.com/better-auth/better-auth)** | [![GitHub Repo stars](https://img.shields.io/github/stars/better-auth/better-auth?style=social)](https://github.com/better-auth/better-auth/stargazers) | Comprehensive, framework-agnostic TypeScript auth library featuring built-in OAuth, SAML SSO, passkeys, 2FA, multi-tenant orgs | OAuth 2.0, OIDC, SAML 2.0, Passkeys, Email/OTP, 2FA | TypeScript | MIT |
| **[Dex](https://github.com/dexidp/dex)** | [![GitHub Repo stars](https://img.shields.io/github/stars/dexidp/dex?style=social)](https://github.com/dexidp/dex/stargazers) | CNCF federated OIDC provider bridging upstream SAML, LDAP, GitHub, Google identities to Kubernetes and internal apps | OIDC, SAML 2.0, LDAP, GitHub, Google, OIDC upstream | Go | Apache-2.0 |
| **[OAuth2 Proxy](https://github.com/oauth2-proxy/oauth2-proxy)** | [![GitHub Repo stars](https://img.shields.io/github/stars/oauth2-proxy/oauth2-proxy?style=social)](https://github.com/oauth2-proxy/oauth2-proxy/stargazers) | Ubiquitous reverse proxy and static file server providing OAuth2/OIDC auth (Google, GitHub, Keycloak, Okta, Entra ID) for apps lacking native SSO | OAuth 2.0, OIDC, SAML (via IdP), Basic Auth | Go | MIT |
| **[authentik](https://github.com/goauthentik/authentik)** | [![GitHub Repo stars](https://img.shields.io/github/stars/goauthentik/authentik?style=social)](https://github.com/goauthentik/authentik/stargazers) | Modern, flexible Identity Provider emphasizing simplicity and security with native SAML, OAuth2/OIDC, LDAP, RADIUS, forward-auth proxy, visual policy flows | SAML 2.0, OIDC, OAuth 2.0, LDAP, RADIUS, SCIM, WebAuthn | Python, Go | MIT |
| **[Logto](https://github.com/logto-io/logto)** | [![GitHub Repo stars](https://img.shields.io/github/stars/logto-io/logto?style=social)](https://github.com/logto-io/logto/stargazers) | Modern Auth0/Clerk alternative offering polished sign-in UIs, multi-tenant B2B orgs, enterprise SAML/OIDC SSO, RBAC, multi-language SDKs | OIDC, OAuth 2.0, SAML 2.0, WebAuthn, Email/Phone, Social | TypeScript, Rust | MIT |
| **[ZITADEL](https://github.com/zitadel/zitadel)** | [![GitHub Repo stars](https://img.shields.io/github/stars/zitadel/zitadel?style=social)](https://github.com/zitadel/zitadel/stargazers) | Cloud-native, multi-tenant identity infrastructure with event-sourced audit trails, OIDC, SAML 2.0, Passkeys/WebAuthn, B2B organizations | OIDC, SAML 2.0, OAuth 2.0, Passkeys, SCIM, FIDO2 | Go | Apache-2.0 |
| **[Casdoor](https://github.com/casdoor/casdoor)** | [![GitHub Repo stars](https://img.shields.io/github/stars/casdoor/casdoor?style=social)](https://github.com/casdoor/casdoor/stargazers) | UI-first IAM and SSO platform supporting OAuth 2.0, OIDC, SAML, CAS, LDAP, WebAuthn, and 50+ social providers | OAuth 2.0, OIDC, SAML 2.0, CAS, LDAP, WebAuthn | Go, React | Apache-2.0 |
| **[Pomerium](https://github.com/pomerium/pomerium)** | [![GitHub Repo stars](https://img.shields.io/github/stars/pomerium/pomerium?style=social)](https://github.com/pomerium/pomerium/stargazers) | Identity-aware access proxy enforcing zero-trust SSO authentication and context-aware authorization in front of internal web apps without a VPN | OIDC, SAML 2.0, OAuth 2.0, mTLS, JWT, Context-aware | Go | Apache-2.0 |
| **[Ory Kratos](https://github.com/ory/kratos)** | [![GitHub Repo stars](https://img.shields.io/github/stars/ory/kratos?style=social)](https://github.com/ory/kratos/stargazers) | Headless identity management system for user registration, login, profile, MFA, account recovery — pairs with Hydra for full OAuth2/OIDC | OIDC, OAuth 2.0, Email/Password, Social, MFA, WebAuthn | Go | Apache-2.0 |
| **[LLDAP](https://github.com/lldap/lldap)** | [![GitHub Repo stars](https://img.shields.io/github/stars/lldap/lldap?style=social)](https://github.com/lldap/lldap/stargazers) | Lightweight, opinionated LDAP authentication server with clean web UI designed to back self-hosted SSO providers like Authelia and Keycloak | LDAP, SAML 2.0 (via proxy), OIDC (via proxy) | Rust, Go, Vue | GPL-3.0 |
| **[Apereo CAS](https://github.com/apereo/cas)** | [![GitHub Repo stars](https://img.shields.io/github/stars/apereo/cas?style=social)](https://github.com/apereo/cas/stargazers) | Enterprise multilingual SSO framework supporting CAS, SAML 2.0, OAuth 2.0, OIDC, WS-Federation, and dozens of MFA providers | CAS, SAML 2.0, OIDC, OAuth 2.0, WS-Fed, MFA | Java | Apache-2.0 |
| **[Kanidm](https://github.com/kanidm/kanidm)** | [![GitHub Repo stars](https://img.shields.io/github/stars/kanidm/kanidm?style=social)](https://github.com/kanidm/kanidm/stargazers) | Modern, security-hardened identity management server in Rust featuring passkey-first auth, OAuth2/OIDC, LDAP, POSIX/SSH integration | OIDC, OAuth 2.0, LDAP, WebAuthn, SSH, RADIUS | Rust | MIT |
| **[Pocket ID](https://github.com/pocket-id/pocket-id)** | [![GitHub Repo stars](https://img.shields.io/github/stars/pocket-id/pocket-id?style=social)](https://github.com/pocket-id/pocket-id/stargazers) | Minimalist, self-hosted OIDC provider engineered exclusively around passwordless Passkeys (WebAuthn) for fast, phishing-resistant homelab/team SSO | OIDC, Passkeys/WebAuthn only | Go, TypeScript | AGPL-3.0 |
| **[OpenFGA](https://github.com/openfga/openfga)** | [![GitHub Repo stars](https://img.shields.io/github/stars/openfga/openfga?style=social)](https://github.com/openfga/openfga/stargazers) | Fine-grained, Zanzibar-inspired relationship-based authorization (ReBAC) complementing SSO identity providers | ReBAC, Tuples, Check/Expand/ListObjects APIs | Go | Apache-2.0 |
| **[BoxyHQ SAML Jackson](https://github.com/boxyhq/jackson)** | [![GitHub Repo stars](https://img.shields.io/github/stars/boxyhq/jackson?style=social)](https://github.com/boxyhq/jackson/stargazers) | Enterprise SAML/OIDC SSO service (WorkOS alternative) turning SAML providers into standard OAuth 2.0 flows | SAML 2.0, OIDC, OAuth 2.0, Directory Sync | TypeScript | Apache-2.0 |
| **[FusionAuth Community Edition](https://github.com/FusionAuth/fusionauth)** | [![GitHub Repo stars](https://img.shields.io/github/stars/FusionAuth/fusionauth?style=social)](https://github.com/FusionAuth/fusionauth/stargazers) | Single-tenant, developer-focused CIAM platform offering OAuth2/OIDC, SAML, MFA, rich localization, breach detection | OAuth 2.0, OIDC, SAML 2.0, MFA, WebAuthn, Lambda | Java | Apache-2.0 |
| **[FreeIPA](https://github.com/freeipa/freeipa)** | [![GitHub Repo stars](https://img.shields.io/github/stars/freeipa/freeipa?style=social)](https://github.com/freeipa/freeipa/stargazers) | Enterprise-grade integrated identity & auth for Linux/UNIX combining LDAP, Kerberos, DNS, PKI, OTP/2FA | LDAP, Kerberos, DNS, PKI, OTP, SAML (via modules) | Python, Java | GPL-3.0 |
| **[Samba Active Directory](https://github.com/samba-team/samba)** | [![GitHub Repo stars](https://img.shields.io/github/stars/samba-team/samba?style=social)](https://github.com/samba-team/samba/stargazers) | Open-source AD DC implementation supporting Kerberos, LDAP, group policies, enterprise Windows/Linux SSO | LDAP, Kerberos, DNS, GPO, SMB | C, Python | GPL-3.0 |
| **[Gluu / Janssen Project](https://github.com/JanssenProject/jans)** | [![GitHub Repo stars](https://img.shields.io/github/stars/JanssenProject/jans?style=social)](https://github.com/JanssenProject/jans/stargazers) | Linux Foundation cloud-native IAM & digital identity platform for high-throughput OAuth 2.0, OIDC, FAPI, SAML federation | OAuth 2.0, OIDC, FAPI, SAML 2.0, SCIM, CIBA | Java, Go | Apache-2.0 |
| **[Shibboleth IdP](https://github.com/shibboleth/shibboleth-identity-provider)** | [![GitHub Repo stars](https://img.shields.io/github/stars/shibboleth/shibboleth-identity-provider?style=social)](https://github.com/shibboleth/shibboleth-identity-provider/stargazers) | Standards-based SAML 2.0 and OIDC IdP widely deployed across universities, research federations (eduGAIN), government agencies | SAML 2.0, OIDC, CAS, WS-Fed, MFA | Java | BSD-3-Clause |

> **Stars_Badges** use `style=social` and link directly to each repo's stargazers page. Table sorted by **GitHub_Stars (descending)** as of Dec 2024.

---

## 🛠️ Frameworks for Building Custom SSO Stacks

Combine these building blocks for a complete **open-source Single Sign-On (SSO) stack**:

| Layer | Recommended Projects | Purpose |
|---|---|---|
| **Identity Provider (IdP)** | **Keycloak** • **authentik** • **ZITADEL** • **Casdoor** | Enterprise SAML 2.0 & OIDC IdP with user federation, MFA, RBAC |
| **User Directory / LDAP** | **LLDAP** • **Kanidm** • **FreeIPA** | Lightweight or full-featured LDAP/AD backends for user storage |
| **Zero-Trust Reverse Proxy** | **Pomerium** • **OAuth2 Proxy** • **Authelia** | Forward-auth / identity-aware proxy for internal apps without native SSO |
| **B2B SaaS App Integration** | **BoxyHQ SAML Jackson** • **Better Auth** • **WorkOS (API)** | Turn SAML IdPs into OAuth flows; embed enterprise SSO in your SaaS |
| **Authorization (Fine-Grained)** | **OpenFGA** • **Ory Keto** | Relationship-based (ReBAC) / Zanzibar-style authorization layer |
| **Authentication Library (App-level)** | **NextAuth.js / Auth.js** • **Passport.js** • **Better Auth** | Drop-in auth for Next.js, Express, Fastify, Hono, etc. |

---

## 🤝 How to Contribute

1. **Fork** the repo.
2. **Add/edit entries** in `README.md` (follow existing table format).
3. **Include**: name, official link, 1–2 sentence description, pricing/free tier (SaaS) or stars/badge (OSS), protocols, language, license.
4. **Submit PR** with a short explanation.

---

## 💖 Support

If you find this curated list helpful, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing improvements
- 📢 **Sharing** with your team or network
- ☕ **Buying a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support keeps this resource updated and growing! 🙏

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Single-Sign-On-SSO&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Single-Sign-On-SSO&type=date&legend=top-left)

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Single-Sign-On-SSO&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Single-Sign-On-SSO&type=date&legend=top-left)

---

## ⚠️ Disclaimer

This list is curated for informational purposes. Pricing, features, and free-tier limits change frequently — always verify on the vendor's official website before making decisions. Inclusion does not imply endorsement. Open-source project GitHub_Stars and valuations are approximate as of **December 2024**.

---

*Last updated: December 2026*

## Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Single-Sign-On-SSO&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Single-Sign-On-SSO_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Single-Sign-On-SSO_growth.svg">
  </picture>
</a>
