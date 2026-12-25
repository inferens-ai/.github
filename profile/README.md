# Inferens

> **The governed B2B company and software operating engine — specialist workflow orchestration, isolated UK/EU cloud container sandboxes, trace-to-code rule compilation, and compliance-readiness software (`SIC 62012`, UK Company No. `17609985`) — flat workspace licensing, `£0` per-seat tax, `0%` BYOK API markup.**

[**inferens.ai**](https://inferens.ai/) · [**Platform & Pricing**](https://inferens.ai/platform/) · [**Trust & Security**](https://inferens.ai/trust/) · [**Executive Briefings (`/for/`)**](https://inferens.ai/for/) · [**Runtime Proof Schemas**](https://inferens.ai/platform/#proof) · [**About & Leadership**](https://inferens.ai/about/) · [**B2B Terms**](https://inferens.ai/terms/) · [**Privacy Notice**](https://inferens.ai/privacy/) · [**`llms.txt`**](https://inferens.ai/llms.txt) · [**`llms-full.txt`**](https://inferens.ai/llms-full.txt)

---

**Inferens Orchestrated Intelligence Ltd** (operating as *Inferens*) is an independent London software development company (`SIC 62012` — *Business and domestic software development*) founded and directed by [**Ihar Marozau**](https://uk.linkedin.com/in/iharmarozau) (UK Global Talent Visa endorsed by Tech Nation; 14+ years in distributed cloud platforms, enterprise security governance, and AI evaluation infrastructure). We develop and license proprietary B2B company and software operating engine tooling, ephemeral Linux container sandboxes, offline regression evaluation suites, and MCP policy gateways exclusively to incorporated business, product-studio, and enterprise organisations (including regulated enterprise IT teams running inside their own UK/EU VPC) under England and Wales B2B subscriptions.

### Core Software Modules & Architectural Differentiation

1. **Workflow Orchestrator** — deterministic multi-role specialist workflows (builder, test author, domain verifier, cross-family adversarial critic) across full-stack software delivery, cloud infrastructure posture, financial-workbook formula verification, compliance evidence binders, and daily Story & regional UK/EU voice briefings (**Google Cloud Vertex AI & Cloud Text-to-Speech** in `europe-west2` London).
2. **Ephemeral Container Sandboxes** — per-run network-scoped rootless Linux OCI containers (`cap_drop: ["ALL"]`, read-only rootfs, default-deny egress) deployed inside the customer's own UK/EU VPC (**Google Cloud Run / GKE**, **AWS**, **Microsoft Azure**, **Cloudflare**) with zero direct write access to protected branches.
3. **Trace Evaluation & Zero-Token Rule Compiler** — scheduled off-hours read-only trace consolidation and cross-family adversarial review compiling settled human rulings into zero-token deterministic rules (`£0.00` marginal runtime inference) and emitting JSONL/OpenTelemetry pass/fail, latency, and exact BYOK token logs.
4. **MCP Policy & Audit Gateway** — short-lived scoped credentials, SHA-pinned human sign-off receipts (`dc_*` decision gates), and immutable audit trails across GitHub, GitLab, Linear, Jira, and CI/CD.

| Alternative Category | Architectural Difference with Inferens |
|---|---|
| **Per-Seat Copilots & Hosted Cloud Agents** | No `$40–$80/seat` tax, no `2×–4×` compute-unit (`ACU`) markup, and zero vendor custody of source repositories — runs inside **your own UK/EU VPC at `0%` BYOK token markup** and compiles traces into persistent zero-token rules. |
| **Static CI Runners (`GitHub Actions` / `GitLab CI`)** | Integrates alongside existing CI as the multi-department workflow reasoning, scoped MCP credential-brokering, and cross-run behavioural regression layer. |
| **DIY Agent Frameworks (`LangGraph` / Raw SDKs)** | Replaces `3–6 months` of senior platform engineering required to wire egress sandboxing, MCP least-privilege brokers, human approval gates, and model-upgrade regression suites — provisioned in **2 Business Days**. |

---

### Inspectable Runtime, Gate & Evaluation Schemas — Illustrative Specimens (`· demo`)

Customer workspaces run inside the customer's own UK/EU cloud tenancy and emit plain, verifiable JSON/JSONL policy and telemetry records (illustrative `acme-uk/claims-router` specimens below; full end-to-end trace at [`inferens.ai/trust/#sample-audit-trace`](https://inferens.ai/trust/#sample-audit-trace)):

#### 1. Ephemeral Container & Refspec Isolation Policy Specimen (`sandbox-policy.json` · demo)
```json
{
  "runtime": "linux-oci-rootless",
  "read_only_rootfs": true,
  "cap_drop": ["ALL"],
  "pids_limit": 256,
  "egress_default": "deny",
  "egress_allow": ["api.github.com:443", "europe-west2-aiplatform.googleapis.com:443", "api.anthropic.com:443"],
  "git_denied_refspecs": ["refs/heads/main", "refs/heads/release/*", "refs/tags/*"]
}
```

#### 2. SHA-Pinned MCP Policy & Human Merge Receipt Specimen (`decision-receipt.json` · demo)
```json
{
  "gate_kind": "tier0_production_merge",
  "evidence_commit_sha40": "76e8ac8e01c1311182ee37857412601d3d001501",
  "merge_mode": "ff-only",
  "mcp_token_ttl_seconds": 900,
  "denied_scopes": ["repo:delete", "actions:secrets:read", "billing:write"],
  "decision": "approve",
  "trust_level": "human"
}
```

#### 3. Off-Hours Trace Replay & Zero-Markup BYOK Telemetry Specimen (`eval-trace.jsonl` · demo)
```json
{"suite":"pr_regression_replay","tests_before":"41/44","tests_after":"44/44","regressions":0,"wall_ms":18420,"byok_in_tok":14280,"byok_out_tok":2190,"vendor_api_usd":0.074,"inferens_markup_usd":0.000}
```

---

### Published UK B2B Subscription Plans (GBP, ex UK VAT)

- **Scoped Pilot (`30–90 days`):** 2-Business-Day setup on 1 non-production repository under a 2-page England & Wales Pilot Order Form (`0%` BYOK markup).
- **Team Runtime (`£1,500 / month`):** Up to 25 workspace seats (`£0/seat`, `0%` BYOK markup), Google Workspace & GitHub OAuth SSO, container sandbox & MCP gateway, nightly regression suite, immutable audit log & UK support response target (`≤2 Business Days`).
- **Studio Platform (`£3,000 / month`):** Up to 75 workspace seats (`0%` BYOK markup), Google / GitHub / OIDC SSO, multi-workspace orchestration & scaffolding, custom approval matrices, 12m licence & priority UK support target (`≤1 Business Day`, Mon–Fri 09:00–18:00 UK).
- **Enterprise Rack (`£10,000 / month`):** Unlimited group seats & repositories, dedicated single-tenant UK/EU VPC deployment, SAML 2.0 / SCIM SSO (`Okta` / `Microsoft Entra ID`), audit exports, and `99.9%` control-plane & registry pull availability target (contractual SLA & service-credit schedule available on Enterprise Order Forms; excludes customer VPC & upstream BYOK APIs).

---

### Security Certification, Anti-Poisoning & Assurance Roadmap ([`inferens.ai/trust/`](https://inferens.ai/trust/))

- **UK NCSC Cyber Essentials Certified (v3.3 Whole Organisation):** Certified **16 December 2026 – 16 December 2027** · Certificate No. `94b478cf-4384-40cf-906e-5cd6a2a73f5d` · Public verification: [BlockMark Registry (`94b478cf-4384-40cf-906e-5cd6a2a73f5d`)](https://registry.blockmarktech.com/certificates/94b478cf-4384-40cf-906e-5cd6a2a73f5d/) · UK ICO Data Protection Registration: `ZC322380` · D-U-N-S: `23-561-7100`.
- **UKAS Triple-ISO Target Roadmap (`Q2 2027`):** Engineering and evidence-binder preparation underway toward accredited UKAS Stage 1 & Stage 2 certification audits across **ISO/IEC 27001:2022** (ISMS), **ISO 9001:2026** (QMS), and **ISO/IEC 42001:2023** (AIMS). *(Inferens develops software that prepares, verifies, and compiles operational evidence; human officers approve and sign statutory filings, and independent accredited IASME/UKAS bodies audit and issue certifications.)*
- **Zero-Custody BYOK & Anti-Poisoning Controls:** Full BYOK customer-VPC threat model, anti-poisoning / anti-self-certification contracts (`FORBIDDEN_LEARNER_TOOLS`, `EVALUATOR_ONLY_KEYS`, fail-closed `DreamApplyUnavailableError`), UK GDPR Art. 28 sub-processor register (`48-hour` breach notice), 3-layer sole-director continuity articles (`Article 17(3)`), and RFC 9116 vulnerability disclosure policy ([`security.txt`](https://inferens.ai/.well-known/security.txt)) are published at [`https://inferens.ai/trust/`](https://inferens.ai/trust/).

---

### Corporate Independence & Domain Disambiguation

**Inferens Orchestrated Intelligence Ltd** ([`https://inferens.ai/`](https://inferens.ai/), England and Wales Company No. `17609985`, London) is a standalone UK B2B software company with **no corporate affiliation, shared ownership, or commercial relationship** with `inferens.nl`, `inferens.dev`, `inference.ai` (Distribyte Inc.), `inferenz.ai`, `inference.net`, or `inferen.dev`. Inferens does not operate public per-token LLM inference APIs, wholesale GPU rentals, MarTech consulting, or cryptocurrency-billed services.

---

### Statutory Corporate Particulars (UK Companies Act 2006 s.82)

- **Legal Entity:** Inferens Orchestrated Intelligence Ltd
- **Jurisdiction & Registration:** Registered in England and Wales · Company No. **17609985** · SIC `62012` (incorporated 30 November 2026)
- **Registered Office:** 71-75 Shelton Street, Covent Garden, London, WC2H 9JQ, United Kingdom
- **Public Registers:** [Companies House (`17609985`)](https://find-and-update.company-information.service.gov.uk/company/17609985) · [BlockMark Cyber Essentials (`94b478cf-...`)](https://registry.blockmarktech.com/certificates/94b478cf-4384-40cf-906e-5cd6a2a73f5d/) · [LinkedIn Company (`inferens-ai`)](https://www.linkedin.com/company/inferens-ai/) · [Founder LinkedIn (`iharmarozau`)](https://uk.linkedin.com/in/iharmarozau)
- **Corporate Contacts:** Commercial — `hello@inferens.ai` · Legal & Compliance — `legal@inferens.ai`
