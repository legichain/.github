<div align="center">

# Legichain

### Identity, address & financial-crime compliance for the modern stack.

**KYC verification · address proof · AML / sanctions / PEP / adverse-media screening · crypto wallet risk — one API, one credit balance, every endpoint.**

[![Website](https://img.shields.io/badge/website-legichain.com-0a0f16?style=for-the-badge&labelColor=BCFF4A&color=05080C)](https://legichain.com)
[![Dashboard](https://img.shields.io/badge/dashboard-panel.legichain.com-0a0f16?style=for-the-badge&labelColor=0095FF&color=05080C)](https://panel.legichain.com)
[![Docs](https://img.shields.io/badge/docs-API%20%2B%20OpenAPI-0a0f16?style=for-the-badge&labelColor=ffffff&color=05080C)](https://github.com/legichain/legichain/tree/main/docs/api-public)
[![Status](https://img.shields.io/badge/status-operational-0a0f16?style=for-the-badge&labelColor=22C55E&color=05080C)](https://panel.legichain.com/healthz)

</div>

---

## What we ship

| Capability | Endpoint family | What you get |
|---|---|---|
| **KYC identity verification** | `/v1/kyc/applications` | TR ID, passports (any country), EU national IDs, UK passports, driver licenses. OCR + MRZ + NFC chip (eMRTD ICAO 9303) + selfie face-match + active & passive liveness. Returns approve / reject / manual-review with full audit trail. |
| **Address verification** | `/v1/address-verifications` | Proof-of-address OCR + TR address parser + issuer allow-list + fuzzy match against claimed address. PDF / image / scan. |
| **AML screening** | `/v1/screen/person` `/v1/screen/company` | OpenSanctions ingest of OFAC SDN, UN, EU consolidated, UK HMT/OFSI, DFAT, SECO, Canada GAC/SEMA, Japan METI, Ukraine NSDC. PEP, wanted, crime, adverse media on top. Diacritic-folded matching (`Öcalan` ≡ `Ocalan`). |
| **Crypto wallet risk** | `/v1/screen/crypto` | 23+ chains — BTC, ETH, TRX, BSC, Polygon, Arbitrum, Base, OP, Avalanche, Solana, XRP, LTC, DOGE, ADA, Gnosis, etc. Cluster reasoning + sanctioned-address feeds. |
| **PDF compliance reports** | `/v1/reports/person` | Tax-compliant wallet / person / company reports for audit & regulator filing. Cached + cacheable; included in any per-operation credit cost (no surcharge). |
| **Personas + timeline** | `/v1/personas` | Persistent subject identity bundling KYC, AV and screening attestations across time. The compliance object regulators ask for. |

One bearer key (`lc_live_…sk_live_…`) unlocks everything. Credits are uniform — `1` for AML, `3` for wallet, `5` for KYC, `1` for AV, `10` for the bundled full-onboarding fast-path.

---

## SDKs — pick a runtime

We ship first-party SDKs in every popular runtime. All are open-source, all share the same API surface.

### Mobile

| Platform | Repository | Install |
|---|---|---|
| iOS (native) | [legichain-ios](https://github.com/legichain/legichain-ios) | `.package(url: "https://github.com/legichain/legichain-ios.git", from: "1.0.0")` or `pod 'LegichainKYC'` |
| Android (native) | [legichain-android](https://github.com/legichain/legichain-android) | `implementation("com.github.legichain:legichain-android:v1.0.0")` (JitPack) |
| Flutter | [legichain-flutter](https://github.com/legichain/legichain-flutter) [![pub.dev](https://img.shields.io/pub/v/legichain_sdk.svg)](https://pub.dev/packages/legichain_sdk) | `flutter pub add legichain_sdk` |
| React Native | [legichain-react-native](https://github.com/legichain/legichain-react-native) [![npm](https://img.shields.io/npm/v/@legichain/sdk.svg)](https://www.npmjs.com/package/@legichain/sdk) | `npm install @legichain/sdk` |

### Server-side

| Language | Repository | Install |
|---|---|---|
| Python | [legichain-python](https://github.com/legichain/legichain-python) [![PyPI](https://img.shields.io/pypi/v/legichain.svg)](https://pypi.org/project/legichain/) | `pip install legichain` |
| Node.js / TypeScript | [legichain-node](https://github.com/legichain/legichain-node) | `npm install legichain` |
| Go | [legichain-go](https://github.com/legichain/legichain-go) [![Go Reference](https://pkg.go.dev/badge/github.com/legichain/legichain-go.svg)](https://pkg.go.dev/github.com/legichain/legichain-go) | `go get github.com/legichain/legichain-go@latest` |
| Java | [legichain-java](https://github.com/legichain/legichain-java) | `<dependency><groupId>com.legichain</groupId><artifactId>legichain</artifactId></dependency>` |
| .NET / C# | [legichain-dotnet](https://github.com/legichain/legichain-dotnet) [![NuGet](https://img.shields.io/nuget/v/Legichain.svg)](https://www.nuget.org/packages/Legichain/) | `dotnet add package Legichain` |

---

## Quick start (60 seconds)

```bash
# 1. Sign up
open https://legichain.com   # Free plan: 1 RPS, 1 000 one-time credits

# 2. Generate a key
open https://panel.legichain.com   # API keys → New key

# 3. Hit the API
curl https://panel.legichain.com/v1/screen/person \
  -H "Authorization: Bearer lc_live_xxx.sk_live_yyy" \
  -H "Content-Type: application/json" \
  -d '{"name": "Abdullah Öcalan", "country": "TR"}'
```

…or the Python equivalent:

```python
from legichain import Legichain

lc = Legichain(api_key="lc_live_xxx.sk_live_yyy")
hit = lc.screen.person(name="Abdullah Öcalan", country="TR")
print(hit.summary.recommendation)   # → "review"
```

Full walkthroughs per surface: see the [public API guide](https://github.com/legichain/legichain/tree/main/docs/api-public).

---

## Documentation

| Resource | Where |
|---|---|
| Marketing site | [legichain.com](https://legichain.com) |
| Tenant dashboard | [panel.legichain.com](https://panel.legichain.com) |
| Interactive API explorer | [panel.legichain.com/docs](https://panel.legichain.com/docs) (FastAPI Swagger) |
| Public API guide (MD) | [legichain/docs/api-public/PUBLIC-API-GUIDE.md](https://github.com/legichain/legichain/blob/main/docs/api-public/PUBLIC-API-GUIDE.md) |
| OpenAPI spec | [legichain/docs/api-public/openapi/legichain-public.yaml](https://github.com/legichain/legichain/blob/main/docs/api-public/openapi/legichain-public.yaml) |
| Postman collection | [legichain/docs/api-public/postman/](https://github.com/legichain/legichain/tree/main/docs/api-public/postman) |
| Web tester (no install) | [tester.legichain.com](https://tester.legichain.com) |
| Status / uptime | [panel.legichain.com/healthz](https://panel.legichain.com/healthz) |

---

## Plans

| Plan | Monthly | Included credits | Full onboardings / mo | Rate limit |
|---|---:|---:|---:|---:|
| **Free** | $0 | 1 000 (one-time) | 100 | 1 RPS |
| **Growth** | $499 | 10 000 / mo | 1 000 | 10 RPS |
| **Business** | $1 999 | 100 000 / mo | 10 000 | 50 RPS |
| **Enterprise** | custom | 1 000 000 + / mo | 100 000 + | 100 RPS + |

Annual plans save ≈ 16 %. Extra credit packs (`10K → 500K`) are one-time top-ups that never expire. Stripe-billed, Stripe-invoiced. See pricing on [legichain.com](https://legichain.com) or [contact sales](https://legichain.com/contact) for Enterprise.

---

## Coverage & compliance

- **Watchlists ingested:** OFAC SDN, UN Security Council, EU Consolidated, UK HMT (OFSI), Australia DFAT, Switzerland SECO, Canada GAC/SEMA, Japan METI, Ukraine NSDC, plus PEP and adverse-media feeds via OpenSanctions.
- **Document coverage:** TR Cumhuriyeti Kimlik Kartı (front + back + NFC), ICAO 9303 ePassports (any country), EU national IDs (DE, FR, IT, ES, NL, …), UK passports, driver licenses.
- **NFC eMRTD:** Passive Authentication via on-device CSCA trust store, plus optional Active Authentication when the chip supports it.
- **Data residency:** Default EU; BYOC S3-compatible bucket support for tenants needing in-jurisdiction storage.
- **Audit & retention:** Every mutation in `admin_audit_log`; configurable retention (30 / 90 / 365 / 2 555 days by plan).
- **Tax / VAT:** Stripe Tax + VAT-ID collection at checkout (Grumpio LTD, UK).

---

## Architecture

```
┌──────────────────────────┐                  ┌──────────────────────────────┐
│  Your app / mobile SDK   │  HTTPS + Bearer  │  panel.legichain.com         │
│  iOS · Android · Web     │ ───────────────► │  FastAPI + asyncpg + Redis   │
│  Flutter · RN · Server   │                  │  OpenSearch · MinIO/S3       │
└──────────────────────────┘                  │  ARQ worker pool             │
                                              │  Stripe Checkout + Webhooks  │
                                              └──────────────────────────────┘
```

The platform monorepo lives in [`legichain/legichain`](https://github.com/legichain/legichain) — Python 3.12 + FastAPI 0.115, SQLAlchemy 2.0 async, OpenSearch 2.18 for matching, MinIO / BYOC S3 for KYC blobs, ARQ for the worker pool, WeasyPrint for PDFs, PaddleOCR PP-OCRv5 for document extraction, MediaPipe + onnxruntime for liveness + face quality, asn1crypto + cryptography for the eMRTD trust chain.

---

## Get in touch

- **Sales / Enterprise:** [legichain.com/contact](https://legichain.com/contact)
- **Email:** [contact@legichain.com](mailto:contact@legichain.com)
- **Security disclosures:** [security@legichain.com](mailto:security@legichain.com) (PGP key in [`legichain/.well-known/security.txt`](https://github.com/legichain/legichain))
- **Bugs in any SDK:** open an issue on the relevant repo above
- **Twitter / X:** [@legichain](https://x.com/legichain)

---

<sub>© Grumpio LTD · United Kingdom · Legichain is a registered trademark.</sub>
