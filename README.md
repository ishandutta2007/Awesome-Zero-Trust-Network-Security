<p align="center">
  <img src="assets/banner.svg" alt="Awesome Zero Trust Network Security Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome Zero Trust Network Security

## 🌐 Top Zero Trust Network Security Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on SASE, ZTNA, Identity Security & Microsegmentation*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Zero Trust Network Security**. These tools enforce least-privilege access by continuously verifying identity, device posture, and context for every request—eliminating implicit trust based on network location and replacing legacy VPNs and perimeter firewalls.

**Open-source emphasis**: This section is heavily expanded with major active projects for self-hosting zero trust overlays, identity-aware proxies, and cryptographic microsegmentation—ideal for security teams, homelab operators, and developers building vendor-neutral access control without per-seat SaaS pricing or proprietary control planes.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The standalone Zero Trust Network Access (ZTNA) market is estimated at **$1.62B–$2.40B in 2026** (growing at ~22–24% CAGR), while the broader Secure Access Service Edge (SASE) market is estimated at **$19.2B+ in 2026**. Historically fragmented across single-point VPN-replacement startups, the sector is rapidly consolidating into a **concentrated, platform-driven oligopoly** led by unified SASE/SSE incumbents (such as Palo Alto Networks, Zscaler, Cloudflare, and Cisco).

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Starting Pricing | Free Tier / Trial Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Oracle Zero Trust Packet Routing (ZPR)](https://docs.oracle.com/en-us/iaas/Content/zero-trust-packet-routing/overview.htm)** | OCI-native L4 security layer enforcing intent-based policies using security attributes on resources; blocks traffic at the network level even when routing exists. | **$0** (included at no additional cost for supported OCI services) | **Free forever** across OCI Always Free, Free Tier, and paid tenancies | **$67.36B** (FY26 annual revenue) |
| **[Palo Alto Prisma Access](https://docs.paloaltonetworks.com/prisma-access/administration/ztna-connector-in-prisma-access)** | Cloud-delivered SASE with ZTNA Connector that auto-tunnels private apps; denies all access by default and enforces policy via User-ID, App-ID, and Device-ID. | **$110/user/year** (SWG Edition); **$120/user/year** (ZTNA Edition); **$175–$200/user/year** (Enterprise) | **Guided PoC trial** via sales/partners (no self-serve free tier; limited-scope evaluation for mobile users/branches) | **$11.5B+** (annual revenue) |
| **[CrowdStrike Falcon](https://www.crowdstrike.com/)** | Cloud-native endpoint protection enforcing Zero Trust at device and identity layers, with conditional access integrated via partners like JumpCloud. | **$7.99/device/month** (Falcon Go) | **15-day free trial** (no credit card required; includes Falcon Prevent & Device Control) | **$4.81B** (FY26 annual revenue) |
| **[Zscaler Zero Trust Exchange](https://www.zscaler.com/)** | Cloud-native SASE platform combining ZIA (internet security) and ZPA (private app access) with per-user subscription pricing. | **$72/user/year** (ZPA Essentials); **$72–$90/user/year** (ZIA Essentials) | **30–60 day PoC trial** via sales (no self-serve free tier) | **$3.35B** (FY26 annual revenue) |
| **[Okta](https://www.okta.com/)** | Identity and access management platform serving as the identity control plane for Zero Trust; blocks billions of identity-based attacks monthly. | **$6/user/month** (Workforce Starter, billed annually; $1,500 annual minimum) | **30-day free trial** for Workforce Identity; **Integrator Free Plan** capped at **10 MAUs** | **$2.92B** (FY26 annual revenue) |
| **[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)** | SASE platform unifying Access (identity-aware proxy), Tunnel (outbound-only ingress), SWG, CASB, DLP, and browser isolation. | **$7/user/month** (pay-as-you-go) | **Free forever** up to **50 users** | **$2.17B** (FY25 annual revenue; ~$2.73B TTM) |
| **[Netskope One](https://www.netskope.com/)** | SSE platform with Converged Gateway unifying SD-WAN and security services; Zero Trust Engine shares real-time risk insights for adaptive policy enforcement. | **$50–$125/user/year** (enterprise SSE tiers, varies by volume & modules) | **Guided PoC trial** via sales (no self-serve free tier) | **$709M** (FY revenue; $811M+ ARR; ~$8B–$9B market cap) |
| **[Cato Networks](https://www.catonetworks.com/)** | Converged SASE platform on a global private backbone with single-pass inspection and one policy engine; 2026 Gartner Magic Quadrant Leader. | **$1/user/year** nominal directory baseline (blended per-socket + per-user + bandwidth pricing) | **30-day PoC trial** via sales/partners (no self-serve free tier) | **$350M–$415M ARR** ($4.8B valuation) |
| **[Tailscale](https://tailscale.com/)** | WireGuard-based mesh VPN with identity-provider authentication and default-deny ACLs. | **$8/user/month** (Standard); **$18/user/month** (Premium) | **Free forever** (Personal plan) up to **6 users** | **$40M–$45.2M ARR** ($1.5B valuation) |
| **[Twingate](https://www.twingate.com/)** | Zero trust access platform with peer-to-peer connections and no open inbound ports. | **$5/user/month** (Teams, annual); **$10/user/month** (Business) | **Free forever** (Starter) up to **5 users**, 1 admin, 10 remote networks | **$12M–$13M ARR** ($59M+ venture funding) |

## 🛠️ Open-Source GitHub Projects

- **[Headscale](https://github.com/juanfont/headscale)** [![GitHub_Stars](https://img.shields.io/github/stars/juanfont/headscale?style=social&color=white)](https://github.com/juanfont/headscale/stargazers)  
  Open-source, self-hosted implementation of the Tailscale control server; enables WireGuard mesh networking with ACLs without relying on Tailscale's hosted coordination plane.

- **[Keycloak](https://github.com/keycloak/keycloak)** [![GitHub_Stars](https://img.shields.io/github/stars/keycloak/keycloak?style=social&color=white)](https://github.com/keycloak/keycloak/stargazers)  
  Open-source identity and access management with SSO, identity brokering, LDAP/AD federation, and fine-grained authorization; supports OIDC, OAuth 2.0, and SAML.

- **[NetBird](https://github.com/netbirdio/netbird)** [![GitHub_Stars](https://img.shields.io/github/stars/netbirdio/netbird?style=social&color=white)](https://github.com/netbirdio/netbird/stargazers)  
  WireGuard-based overlay network with SSO, MFA, and granular access controls; self-hostable control plane positioned as an open alternative to Tailscale and Twingate.

- **[Authelia](https://github.com/authelia/authelia)** [![GitHub_Stars](https://img.shields.io/github/stars/authelia/authelia?style=social&color=white)](https://github.com/authelia/authelia/stargazers)  
  Open-source authentication and authorization server with FIDO2 WebAuthn, TOTP, and OpenID Connect 1.0 certification; companion for reverse proxies like Traefik and Caddy.

- **[Cilium](https://github.com/cilium/cilium)** [![GitHub_Stars](https://img.shields.io/github/stars/cilium/cilium?style=social&color=white)](https://github.com/cilium/cilium/stargazers)  
  eBPF-based networking, observability, and security for cloud-native workloads with identity-based microsegmentation and transparent encryption.

- **[Pangolin](https://github.com/fosrl/pangolin)** [![GitHub_Stars](https://img.shields.io/github/stars/fosrl/pangolin?style=social&color=white)](https://github.com/fosrl/pangolin/stargazers)  
  Tunneled reverse proxy with identity and access control, enabling secure self-hosted exposure of private services without opening inbound firewall ports.

- **[Teleport Community](https://github.com/gravitational/teleport)** [![GitHub_Stars](https://img.shields.io/github/stars/gravitational/teleport?style=social&color=white)](https://github.com/gravitational/teleport/stargazers)  
  Open-source access plane for SSH, Kubernetes, databases, and web apps using short-lived certificates; Community edition supports GitHub SSO, with session recording and audit.

- **[Nebula](https://github.com/slackhq/nebula)** [![GitHub_Stars](https://img.shields.io/github/stars/slackhq/nebula?style=social&color=white)](https://github.com/slackhq/nebula/stargazers)  
  Scalable overlay networking tool with a focus on performance, simplicity, and security using mutual cryptographic certificates and firewall rules.

- **[Ory Hydra](https://github.com/ory/hydra)** [![GitHub_Stars](https://img.shields.io/github/stars/ory/hydra?style=social&color=white)](https://github.com/ory/hydra/stargazers)  
  Open-source OAuth 2.0 and OpenID Connect 1.0 server designed for building custom zero trust identity and API authorization stacks.

- **[Ory Kratos](https://github.com/ory/kratos)** [![GitHub_Stars](https://img.shields.io/github/stars/ory/kratos?style=social&color=white)](https://github.com/ory/kratos/stargazers)  
  Cloud-native identity and user management system providing headless authentication, MFA, and session management for zero trust architectures.

- **[Pomerium](https://github.com/pomerium/pomerium)** [![GitHub_Stars](https://img.shields.io/github/stars/pomerium/pomerium?style=social&color=white)](https://github.com/pomerium/pomerium/stargazers)  
  Identity and context-aware reverse proxy (Apache 2.0) providing clientless access to internal web apps; per-request authorization against OIDC/SAML with fine-grained policy evaluation.

- **[OpenZiti](https://github.com/openziti/ziti)** [![GitHub_Stars](https://img.shields.io/github/stars/openziti/ziti?style=social&color=white)](https://github.com/openziti/ziti/stargazers)  
  Fully open-source zero trust networking platform (Apache 2.0, including control plane); cryptographic identity for every user, service, and device; "dark services" with zero listening ports; embeddable SDKs for app-embedded zero trust.

- **[Octelium](https://github.com/octelium/octelium)** [![GitHub_Stars](https://img.shields.io/github/stars/octelium/octelium?style=social&color=white)](https://github.com/octelium/octelium/stargazers)  
  Self-hosted unified zero trust platform functioning as modern VPN, ZTNA/BeyondCorp implementation, and secure tunnel alternative to ngrok; fully open source with no proprietary cloud control plane or hidden limits.

- **[HashiCorp Boundary](https://github.com/hashicorp/boundary)** [![GitHub_Stars](https://img.shields.io/github/stars/hashicorp/boundary?style=social&color=white)](https://github.com/hashicorp/boundary/stargazers)  
  Identity-based access management for human-to-machine access with just-in-time credentials and session brokering.

- **[SPIRE](https://github.com/spiffe/spire)** [![GitHub_Stars](https://img.shields.io/github/stars/spiffe/spire?style=social&color=white)](https://github.com/spiffe/spire/stargazers)  
  SPIFFE Runtime Environment providing automated workload attestation and short-lived cryptographic identities across heterogeneous infrastructure.

**Frameworks for building custom systems**: Combine **OpenZiti** for protocol-agnostic, app-embedded zero trust, **Octelium** for a fully self-hosted BeyondCorp-style platform with both client-based and clientless access, **Pomerium** or **Authelia** for web application fronting with OIDC, and **Keycloak** as the identity provider. For infrastructure access, **Teleport Community** handles SSH/Kubernetes with audit trails.

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful! ⭐

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Zero Trust tools must be evaluated against your organization's compliance requirements (FedRAMP, SOC 2, HIPAA, etc.); self-hosted solutions require you to assume responsibility for security audits and patching.
- SaaS pricing varies significantly: Cloudflare Access starts at $7/user/month, Tailscale at $8/user/month, Twingate at $5/user/month, while Zscaler and Prisma Access are quote-only and often bundled into larger platform contracts.
- Oracle ZPR is free for OCI configuration but only applies to OCI VCN traffic routed through LPGs and DRGs; it does not enforce policy on internet or on-premises traffic.
- WireGuard-based mesh tools require careful key management and ACL review; default configurations may not suit all threat models.

---

**Made for security engineers, platform teams, homelab operators, and developers building identity-aware access without per-seat SaaS lock-in.** 🚀  
Let's make zero trust network security more open, auditable, and self-hostable.

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Zero-Trust-Network-Security&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Zero-Trust-Network-Security&type=date&legend=top-left)

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Zero-Trust-Network-Security&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Zero-Trust-Network-Security&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Zero Trust Network Security**! 🙏  
If you found this curated list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new projects
- 📢 **Sharing** it with your security & platform engineering community

☕ **Buy me a coffee** or sponsor my open-source work via the **[GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)**.

## Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Zero-Trust-Network-Security&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Zero-Trust-Network-Security_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Zero-Trust-Network-Security_growth.svg">
  </picture>
</a>
