# Doc-Portal

A centralized documentation portfolio hub by **Sulagna Sasmal** — Technical Writer & Documentation Engineer.

**Live:** `sulagnasasmal.github.io/doc-portal/`

---

## What it is

Doc-Portal is a polished, GitHub Pages–hosted hub that presents all documentation portfolio projects in one place.

## Projects included

18 documentation projects. Projects marked as a fictional product document an invented product.

| Project | Type | Industry | Note |
|---|---|---|---|
| [PayPlus Payments API](https://sulagnasasmal.github.io/payments-api-guide/) | API Reference | FinTech | Fictional product |
| [CaseForge AML API](https://sulagnasasmal.github.io/caseforge-api-docs/) | API Reference | Compliance | Fictional product |
| [VaultPay API Docs](https://sulagnasasmal.github.io/vaultpay-api-docs/) | API Reference | FinTech | Fictional product |
| [PayPlus Admin Guide](https://sulagnasasmal.github.io/payplus-admin-guide/) | Admin Guide | FinTech | Fictional product |
| [CaseForge SDK Docs](https://sulagnasasmal.github.io/caseforge-sdk-docs/) | SDK Docs | Compliance | Fictional product |
| [NexaFlow SDK Docs](https://sulagnasasmal.github.io/nexaflow-sdk-docs/) | SDK Docs | Developer Tools | Fictional product |
| [CaseForge Onboarding](https://sulagnasasmal.github.io/caseforge-onboarding/) | Onboarding | Compliance | Fictional product |
| [Developer Onboarding](https://sulagnasasmal.github.io/developer-onboarding/) | Onboarding | FinTech | Fictional product |
| [FinTech Learning Academy](https://sulagnasasmal.github.io/fintech-learning-academy/) | Tutorial | FinTech |  |
| [Payments Developer Tutorials](https://sulagnasasmal.github.io/payments-tutorial-series/) | Tutorial | FinTech | Fictional product |
| [Docs-as-Code Guide](https://sulagnasasmal.github.io/docs-as-code-portal/) | Tutorial | Developer Tools |  |
| [BSA / AML Compliance Training](https://sulagnasasmal.github.io/aml-compliance-training/) | Training | Compliance |  |
| [US Payments Hub](https://sulagnasasmal.github.io/us-payments-hub/) | Knowledge Base | FinTech |  |
| [US ACH Processing Docs](https://sulagnasasmal.github.io/us-ach-payment-processing-docs/) | Knowledge Base | FinTech |  |
| [SunBridge Asset Atrium](https://sulagnasasmal.github.io/enterprise-investment-management-platform-docs/) | Enterprise Docs | Enterprise | Fictional product |
| [Compliance & Regulatory Hub](https://sulagnasasmal.github.io/compliance-regulatory-hub/) | Enterprise Docs | Compliance | Fictional product |
| [FraudShield AI Engine](https://sulagnasasmal.github.io/fraudshield-docs/) | Enterprise Docs | Compliance | Fictional product |
| [Docs Content Strategy](https://sulagnasasmal.github.io/docs-content-strategy/) | Content Strategy | Developer Tools |  |

The six AI tools are listed on the [AI tools page](https://sulagnasasmal.github.io/ai-doc-tools/).

## Features

- **Filterable project grid** — filter by doc type and industry
- **Search** — matches words in the title, description and topics
- **Dark / light mode** — persisted in `localStorage`
- **Responsive** — 3-column → 2-column → 1-column at breakpoints
- **Zero build step** — pure HTML/CSS/JS, GitHub Pages ready

## Design

Matches portfolio at [sulagnasasmal.com](https://sulagnasasmal.com):
- **Fonts:** Atkinson Hyperlegible Next and Mono, served from `assets/fonts`
- **Colours:** the same purple, pastel and dark-mode tokens as the portfolio

## Stack

- HTML5 + CSS Custom Properties (design tokens)
- Vanilla JavaScript (no framework, no build step)
- GitHub Pages

## Structure

```
doc-portal/
├── index.html          The whole portal
├── projects.html       Redirect for old links
├── assets/
│   ├── css/
│   │   ├── tokens.css
│   │   ├── layout.css
│   │   └── components.css
│   └── js/
│       └── theme.js
└── data/
    └── projects.json   Project manifest
```

## Deployment

This site deploys automatically to GitHub Pages from the `master` branch.

To deploy manually: push to `master` → GitHub Pages picks it up from `/` root.

Optional custom domain: add a `CNAME` file containing `docs.sulagnasasmal.com`.

---

*Part of the technical writing portfolio at [sulagnasasmal.com](https://sulagnasasmal.com)*
