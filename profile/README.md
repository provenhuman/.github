<p align="center">
  <a href="https://provenhuman.fyi">
    <img src="https://raw.githubusercontent.com/provenhuman/.github/main/assets/provenhuman-banner.jpg" alt="ProvenHuman" width="760">
  </a>
</p>

<h2 align="center">Cryptographic AI Perimeter &amp; Human Authenticity Engineering</h2>

<p align="center">
  <a href="https://provenhuman.fyi"><img src="https://img.shields.io/badge/live%20demo-provenhuman.fyi-22c55e.svg" alt="Live Demo"></a>
  <a href="https://github.com/provenhuman/ai-guardkit"><img src="https://img.shields.io/badge/flagship-ai--guardkit-38bdf8.svg" alt="AI GuardKit"></a>
  <a href="https://github.com/provenhuman/ai-guardkit/security/advisories"><img src="https://img.shields.io/badge/security-advisories-0ea5e9.svg" alt="Security Advisories"></a>
</p>

---

**ProvenHuman** builds lightweight, self-hosted Rust infrastructure for separating human visitors from autonomous scrapers, cryptographically verifying legitimate AI agents, securing MCP servers, and enabling machine-readable content licensing &amp; monetization — without cloud vendor lock-in.

### Flagship Project

| Repository | Description | Production Reference |
|---|---|---|
| [**`ai-guardkit`**](https://github.com/provenhuman/ai-guardkit) | Single-binary self-hosted Rust AI &amp; MCP Security Gateway: FoxIO JA4 TLS 1.3 + HTTP/2 fingerprinting, ingress anti-smuggling, Dual-Channel Consent (AIPREF / TDMRep / Content Signals), RFC 9421 Web Bot Auth, Ed25519 Mandates, HTTP 402 / x402 monetization, OWASP MCP protection, PoW, streaming watermarking, AI labyrinth &amp; `guardkit doctor`. | [`provenhuman.fyi`](https://provenhuman.fyi) |

### Production Reference Perimeter

[`https://provenhuman.fyi`](https://provenhuman.fyi) operates live behind `ai-guardkit` (~12–15 MB RSS):

- **TLS / JA4 Inspector:** [`https://provenhuman.fyi/inspector`](https://provenhuman.fyi/inspector)
- **Deployment Scenarios (Consent, Watermark, x402, MCP):** [`https://provenhuman.fyi/scenarios`](https://provenhuman.fyi/scenarios)
- **Documentation:** [`https://provenhuman.fyi/docs`](https://provenhuman.fyi/docs)

### Responsible Disclosure

Found a security vulnerability or bypass? Please report it privately via [GitHub Security Advisories](https://github.com/provenhuman/ai-guardkit/security/advisories) (see [`/.well-known/security.txt`](https://provenhuman.fyi/.well-known/security.txt)).
