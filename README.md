# Awesome-Single-Sign-On-SSO

# Top Single Sign-On (SSO) Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Identity Providers (IdP), SAML 2.0, OAuth 2.1 / OpenID Connect (OIDC), Passkeys / WebAuthn, Identity-Aware Proxies & LDAP/Directory Federation*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Single Sign-On (SSO)**. These systems centralize user authentication and identity federation across web apps, internal tools, APIs, and infrastructure—supporting SAML 2.0, OpenID Connect (OIDC), OAuth 2.1, LDAP, Multi-Factor Authentication (MFA), Passkeys/WebAuthn, and SCIM provisioning.

**Examples** include Dynatrace Single Sign-On (SSO), Okta, Auth0, Microsoft Entra ID, OneLogin, Ping Identity, JumpCloud, WorkOS, Duo Security, and Clerk (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for enterprise open-source Identity Providers (IdPs), developer-first OAuth2/OIDC servers, zero-trust forward-auth SSO proxies, self-hosted LDAP/directory servers, and multi-language authentication SDKs — ideal for security architects, platform engineers, DevOps teams, and application developers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Dynatrace Single Sign-On (SSO)](https://dynatrace.com)**  
  Enterprise SAML 2.0 and OIDC single sign-on integration uniting centralized corporate identity providers with fine-grained RBAC across Dynatrace observability environments.

- **[Okta](https://okta.com)**  
  Enterprise Workforce and Customer Identity Cloud providing universal SSO, adaptive MFA, Universal Directory, Lifecycle Management (SCIM), and API access management.

- **[Auth0 (by Okta)](https://auth0.com)**  
  Developer-centric identity platform offering drop-in Universal Login, enterprise SAML/OIDC federation, social logins, passkeys, and extensible Actions pipelines.

- **[Microsoft Entra ID (formerly Azure AD)](https://microsoft.com)**  
  Cloud identity and access management service powering enterprise SSO, Conditional Access policies, Microsoft 365 integration, and hybrid Active Directory sync.

- **[OneLogin](https://onelogin.com)**  
  Unified Access Management (UAM) cloud platform delivering one-click SAML/OIDC SSO portals, SmartFactor authentication, and automated user provisioning.

- **[Ping Identity (PingOne)](https://pingidentity.com)**  
  Enterprise identity security platform specializing in complex hybrid SSO federation, OAuth/OIDC authorization, passwordless authentication, and dynamic authorization.

- **[JumpCloud](https://jumpcloud.com)**  
  Open directory platform combining cloud RADIUS, LDAP, SAML/OIDC SSO, MFA, and cross-platform device management from a single console.

- **[WorkOS](https://workos.com)**  
  Developer-first API platform built for B2B SaaS apps to integrate enterprise SAML/OIDC SSO, Directory Sync (SCIM), and Admin Portals in minutes.

- **[Cisco Duo Security](https://duo.com)**  
  User-centric zero-trust security platform offering phishing-resistant MFA, Duo Single Sign-On, device trust posture checks, and adaptive access policies.

- **[Clerk](https://clerk.com)**  
  Modern developer-focused authentication and user management suite featuring pre-built UI components, B2B multi-tenant organizations, SAML SSO, and passkeys.

## Open-Source GitHub Projects

- **[Keycloak](https://github.com)**  
  CNCF incubating industry-standard open-source Identity and Access Management (IAM) server supporting SAML 2.0, OIDC, OAuth 2.0, LDAP federation, social login, and fine-grained RBAC.

- **[authentik](https://github.com)**  
  Modern, flexible open-source Identity Provider emphasizing simplicity and security with native SAML, OAuth2/OIDC, LDAP, RADIUS, forward-auth proxy, and visual policy flows.

- **[ZITADEL](https://github.com)**  
  Cloud-native, multi-tenant open-source identity infrastructure written in Go featuring event-sourced audit trails, OIDC, SAML 2.0, Passkeys/WebAuthn, and B2B organizations.

- **[Ory Hydra & Ory Kratos](https://github.com)**  
  High-scale, cloud-native open-source OAuth 2.0 / OpenID Connect provider (Hydra) and headless identity management system (Kratos) engineered for zero-trust microservices.

- **[Authelia](https://github.com)**  
  Lightweight, high-performance open-source authentication and authorization server providing 2FA/WebAuthn and OpenID Connect SSO via reverse proxies (Traefik, NGINX, Caddy).

- **[Casdoor](https://github.com)**  
  UI-first open-source Identity and Access Management (IAM) and SSO platform written in Go supporting OAuth 2.0, OIDC, SAML, CAS, LDAP, WebAuthn, and 50+ social providers.

- **[Logto](https://github.com)**  
  Modern open-source Auth0/Clerk alternative offering polished sign-in UIs, multi-tenant B2B organizations, enterprise SAML/OIDC SSO, RBAC, and multi-language SDKs.

- **[SuperTokens](https://github.com)**  
  Developer-friendly open-source user authentication solution providing session management, social/email-password login, MFA, and multi-tenant SAML/OIDC SSO.

- **[Dex](https://github.com)**  
  CNCF federated OpenID Connect (OIDC) provider that acts as a lightweight connector bridging upstream SAML, LDAP, GitHub, and Google identities to Kubernetes and internal apps.

- **[Pomerium](https://github.com)**  
  Open-source identity-aware access proxy enforcing zero-trust SSO authentication and context-aware authorization in front of internal web apps without a VPN.

- **[OAuth2 Proxy](https://github.com)**  
  Ubiquitous open-source reverse proxy and static file server providing OAuth2/OIDC authentication (Google, GitHub, Keycloak, Okta, Entra ID) for apps lacking native SSO.

- **[LLDAP](https://github.com)**  
  Lightweight, opinionated open-source LDAP authentication server with a clean web UI designed specifically to back self-hosted SSO providers like Authelia and Keycloak.

- **[FreeIPA](https://github.com)**  
  Enterprise-grade open-source integrated identity and authentication solution for Linux/UNIX environments combining LDAP, Kerberos, DNS, PKI, and OTP/2FA.

- **[Samba Active Directory (Samba AD DC)](https://github.com)**  
  Open-source implementation of Active Directory Domain Controller protocols supporting Kerberos, LDAP, group policies, and enterprise Windows/Linux SSO.

- **[Gluu / Janssen Project](https://github.com)**  
  Linux Foundation cloud-native open-source IAM and digital identity platform built for high-throughput OAuth 2.0, OIDC, FAPI, and SAML federation.

- **[Shibboleth Identity Provider](https://shibboleth.net)**  
  Standards-based, open-source SAML 2.0 and OIDC Identity Provider widely deployed across universities, research federations (eduGAIN), and government agencies.

- **[Apereo CAS (Central Authentication Service)](https://github.com)**  
  Enterprise multilingual open-source Single Sign-On framework supporting CAS, SAML 2.0, OAuth 2.0, OIDC, WS-Federation, and dozens of MFA providers.

- **[Kanidm](https://github.com)**  
  Modern, security-hardened open-source identity management server written in Rust featuring passkey-first authentication, OAuth2/OIDC, LDAP, and POSIX/SSH integration.

- **[Pocket ID](https://github.com)**  
  Minimalist, self-hosted open-source OIDC provider engineered exclusively around passwordless Passkeys (WebAuthn) for fast, phishing-resistant homelab and team SSO.

- **[Better Auth](https://github.com)**  
  Comprehensive, framework-agnostic TypeScript authentication and authorization library featuring built-in OAuth, SAML SSO, passkeys, 2FA, and multi-tenant organizations.

### Additional Strong Open-Source Options

- **[NextAuth.js / Auth.js](https://github.com)** for an open-source authentication library integrating OAuth, OIDC, and email/passkey sign-in into Next.js, SvelteKit, and Node.js apps.
- **[BoxyHQ SAML Jackson](https://github.com)** for an open-source enterprise SAML/OIDC SSO service (WorkOS alternative) turning SAML providers into standard OAuth 2.0 flows.
- **[FusionAuth (Community Edition)](https://github.com)** for a single-tenant, developer-focused CIAM platform offering OAuth2/OIDC, SAML, MFA, and rich localization.
- **[Passport.js](https://github.com)** for the classic, modular Node.js authentication middleware supporting 500+ OAuth, OIDC, and SAML strategies.
- **[OpenFGA](https://github.com)** for fine-grained, Zanzibar-inspired relationship-based authorization (ReBAC) complementing SSO identity providers.

**Frameworks for building custom systems**: Combine **Keycloak** or **authentik** (enterprise SAML 2.0 & OIDC Identity Provider), **LLDAP** or **Kanidm** (lightweight user directory), **Pomerium** or **OAuth2 Proxy** (zero-trust SSO reverse proxy for internal tools), and **BoxyHQ SAML Jackson** or **Better Auth** (B2B SaaS application SSO integration) for a complete open-source Single Sign-On (SSO) stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.
