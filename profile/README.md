# Zaits

**AI-Powered Document Processing & Identity Verification**

[zaits.net](https://zaits.net) · [API Docs](https://zaits.gitbook.io/api) · [support@zaits.net](mailto:support@zaits.net)

---

We build infrastructure for identity. Zaits gives developers and product teams a single API to verify who someone is — through document OCR, biometric face recognition, and government record lookups — without building or maintaining any AI infrastructure themselves.

Our goal is to make identity verification as straightforward as a single HTTP request.

## What We Build

**Document OCR**
Extract structured data from passports, national IDs, utility bills, and more. Our pipeline combines local Tesseract processing with Google Cloud Document AI and applies intelligent preprocessing per document type.

**Biometric Verification**
1:1 face matching, liveness detection, age and gender estimation, emotion analysis, and fingerprint comparison — all via REST.

**Identity Verification**
Government ID validation with fraud detection, MRZ parsing, CURP validation, and direct integration with Mexican government registries (INE, RENAPO).

**White-Label Onboarding**
Deploy fully branded verification flows for your end users, complete with document signing, webhook events, and audit trails.

## Repositories

| Repository | Description |
|---|---|
| `platform` | Core platform — React dashboard, API servers, Face API, OCR microservice |
| `docs` | Public API documentation (also published to [zaits.gitbook.io/api](https://zaits.gitbook.io/api)) |

## Quick Start

```bash
# Extract text from a document
curl -X POST https://api.zaits.net/v1/ocr/extract \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -F "image=@document.jpg"

# Verify two faces match
curl -X POST https://api.zaits.net/v1/face/verify \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"image1": "<base64>", "image2": "<base64>"}'
```

Get your API key at [zaits.net](https://zaits.net) — the Free plan requires no credit card.

## Pricing

| Plan | Monthly | Requests |
|---|---|---|
| Free | $0 | 20 |
| Basic | $39 | 2,500 |
| Pro | $149 | 20,000 |
| Enterprise | $499 | On Demand |

## Get in Touch

| | |
|---|---|
| General | support@zaits.net |
| Enterprise | enterprise@zaits.net |
| Bug reports | [GitHub Issues](https://github.com/zaits-llc/platform/issues) |

---

*© 2024 Zaits, LLC.*
