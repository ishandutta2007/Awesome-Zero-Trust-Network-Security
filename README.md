# Awesome-Zero-Trust-Network-Security

# Awesome-Zero-Trust-Network-Security

## Top Zero Trust Network Security Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on SASE, ZTNA, Identity Security & Microsegmentation*  

**Last updated: March 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Zero Trust Network Security**. These tools enforce least-privilege access by continuously verifying identity, device posture, and context for every request—eliminating implicit trust based on network location and replacing legacy VPNs and perimeter firewalls.



**Examples** include Oracle Zero Trust Packet Routing, Zscaler, Cloudflare One, Palo Alto Prisma Access, Okta, CrowdStrike, Tailscale, Twingate, Cato Networks, Netskope, and their open-source equivalents (the category leaders and notable projects).



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting zero trust overlays, identity-aware proxies, and cryptographic microsegmentation—ideal for security teams, homelab operators, and developers building vendor-neutral access control without per-seat SaaS pricing or proprietary control planes.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saas-hosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms



- **[Oracle Zero Trust Packet Routing (ZPR)](https://docs.oracle.com/en-us/iaas/Content/zero-trust-packet-routing/overview.htm)**  

  OCI-native L4 security layer that enforces intent-based policies using security attributes on resources; blocks traffic at the network level even when routing exists, at no additional cost for supported OCI services .



- **[Zscaler Zero Trust Exchange](https://www.zscaler.com/)**  

  Cloud-native SASE platform combining ZIA (internet security) and ZPA (private app access) with per-user subscription pricing; modules are bundled into editions, and user count is the single largest cost lever .



- **[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)**  

  SASE platform unifying Access (identity-aware proxy), Tunnel (outbound-only ingress), SWG, CASB, DLP, and browser isolation; free tier supports up to 50 users, then $7/user/month pay-as-you-go .



- **[Palo Alto Prisma Access](https://docs.paloaltonetworks.com/prisma-access/administration/ztna-connector-in-prisma-access)**  

  Cloud-delivered security with ZTNA Connector that auto-tunnels private apps without manual IPSec setup; denies all access by default and enforces policy via User-ID, App-ID, and Device-ID .



- **[Okta](https://www.okta.com/)**  

  Identity and access management platform serving as the identity control plane for Zero Trust; detected and blocked over 3.9 billion identity-based attacks per month using ThreatInsight .



- **[CrowdStrike Falcon](https://www.crowdstrike.com/)**  

  Cloud-native endpoint protection enforcing Zero Trust at device and identity layers; Falcon Go starts at $7.99/device/month, with conditional access integrated via partners like JumpCloud .



- **[Tailscale](https://tailscale.com/)**  

  WireGuard-based mesh VPN with identity-provider authentication and default-deny ACLs; Personal plan free up to 6 users, Standard at $8/user/month, Premium at $18/user/month .



- **[Twingate](https://www.twingate.com/)**  

  Zero trust access platform with peer-to-peer connections and no open inbound ports; Teams plan at $5/user/month (annual), Business at $10/user/month, free Starter tier available .



- **[Cato Networks](https://www.catonetworks.com/)**  

  Converged SASE platform on a global private backbone with single-pass inspection and one policy engine; named a Leader in the 2026 Gartner Magic Quadrant for SASE Platforms for the third year running .



- **[Netskope One](https://www.netskope.com/)**  

  SSE platform with Converged Gateway unifying SD-WAN and security services; Zero Trust Engine shares real-time risk insights across users, devices, and apps for adaptive policy enforcement .



## Open-Source GitHub Projects



- **[OpenZiti](https://github.com/openziti/ziti)**  

  Fully open-source zero trust networking platform (Apache 2.0, including control plane); cryptographic identity for every user, service, and device; "dark services" with zero listening ports; embeddable SDKs for app-embedded zero trust.



- **[Octelium](https://github.com/octelium/octelium)**  

  Self-hosted unified zero trust platform functioning as modern VPN, ZTNA/BeyondCorp implementation, and secure tunnel alternative to ngrok; fully open source with no proprietary cloud control plane or hidden limits .



- **[Pomerium](https://github.com/pomerium/pomerium)**  

  Identity and context-aware reverse proxy (Apache 2.0) providing clientless access to internal web apps; per-request authorization against OIDC/SAML with fine-grained policy evaluation.



- **[Authelia](https://github.com/authelia/authelia)**  

  Open-source authentication and authorization server with FIDO2 WebAuthn, TOTP, and OpenID Connect 1.0 certification; companion for reverse proxies like Traefik and Caddy.



- **[Keycloak](https://github.com/keycloak/keycloak)**  

  Open-source identity and access management with SSO, identity brokering, LDAP/AD federation, and fine-grained authorization; supports OIDC, OAuth 2.0, and SAML.



- **[NetBird](https://github.com/netbirdio/netbird)**  

  WireGuard-based overlay network with SSO, MFA, and granular access controls; self-hostable control plane positioned as an open alternative to Tailscale and Twingate.



- **[Headscale](https://github.com/juanfont/headscale)**  

  Open-source, self-hosted implementation of the Tailscale control server; enables WireGuard mesh networking with ACLs without relying on Tailscale's hosted coordination plane.



- **[Teleport Community](https://github.com/gravitational/teleport)**  

  Open-source access plane for SSH, Kubernetes, databases, and web apps using short-lived certificates; Community edition supports GitHub SSO, with session recording and audit.



### Additional Strong Open-Source Options



- **HashiCorp Boundary** — Identity-based access management for human-to-machine access with just-in-time credentials and session brokering.

- **Ory Hydra / Kratos** — Open-source OAuth2/OIDC and identity management components for building custom zero trust identity stacks.

- **WireGuard** — The transport primitive underlying many mesh-based zero trust tools; not a policy engine itself but a foundational layer.



**Frameworks for building custom systems**: Combine **OpenZiti** for protocol-agnostic, app-embedded zero trust, **Octelium** for a fully self-hosted BeyondCorp-style platform with both client-based and clientless access, **Pomerium** or **Authelia** for web application fronting with OIDC, and **Keycloak** as the identity provider. For infrastructure access, **Teleport Community** handles SSH/Kubernetes with audit trails.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- Zero Trust tools must be evaluated against your organization's compliance requirements (FedRAMP, SOC 2, HIPAA, etc.); self-hosted solutions require you to assume responsibility for security audits and patching.

- SaaS pricing varies significantly: Cloudflare Access starts at $7/user/month, Tailscale at $8/user/month, Twingate at $5/user/month, while Zscaler and Prisma Access are quote-only and often bundled into larger platform contracts .

- Oracle ZPR is free for OCI configuration but only applies to OCI VCN traffic routed through LPGs and DRGs; it does not enforce policy on internet or on-premises traffic .

- WireGuard-based mesh tools require careful key management and ACL review; default configurations may not suit all threat models.



---



**Made for security engineers, platform teams, homelab operators, and developers building identity-aware access without per-seat SaaS lock-in.**  

Let's make zero trust network security more open, auditable, and self-hostable.

## Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Zero-Trust-Network-Security&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Zero-Trust-Network-Security_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Zero-Trust-Network-Security_growth.svg">
  </picture>
</a>
