<div align="center">

# AgentPKI

### Cryptographic identity for AI agents.

[![Spec v0.1](https://img.shields.io/badge/spec-v0.1-a78bfa)](https://agentpki.dev/spec/v0.1)
[![Apache 2.0](https://img.shields.io/badge/spec_license-Apache_2.0-blue)](./spec/LICENSE)
[![MIT](https://img.shields.io/badge/sdk_license-MIT-blue)](./sdk-typescript/LICENSE)
[![Try it live](https://img.shields.io/badge/try_it-live-22c55e)](https://agentpki.dev)

**An open protocol and edge-verified PKI for the agentic web.**
Stateless, sub-50&nbsp;ms, vendor-neutral, chain-agnostic — built so legitimate
AI agents pass bot-defense and the rest stay blocked.

[Read the spec](https://agentpki.dev/spec/v0.1) · [Try it live](https://agentpki.dev) · [Get access](mailto:hello@agentpki.dev)

</div>

---

## What this is

A passport-based identity system for AI agents on the public internet. Any verifier — bot-defense vendor, website, enterprise API — can cryptographically confirm "this request is a real Anthropic / OpenAI / Mistral / {builder} agent with scope X" in under 50 ms, with no shared secrets and no blockchain.

Standards-first. Apache 2.0 spec. MIT SDKs. Composes with [MCP](https://modelcontextprotocol.io), [A2A](https://google.github.io/A2A/), [Kite](https://kite.network), [SPIFFE](https://spiffe.io), and OWASP ANS.

## Repositories

| Repo | What it is | Status |
|---|---|---|
| [`spec`](https://github.com/agentpki/spec) | AgentPKI Protocol v0.1 — RFC-style specification, normative MUST/SHOULD/MAY language | published |
| [`sdk-typescript`](https://github.com/agentpki/sdk-typescript) | `@agentpki/sdk` — TypeScript SDK: PASETO v4 signing, RFC 9421 HTTP Message Signatures, `AgentPKI` client | published |
| [`sdk-python`](https://github.com/agentpki/sdk-python) | `agentpki` — Python SDK mirroring the TS surface, byte-identical wire format | published |
| [`verifier`](https://github.com/agentpki/verifier) | Reference verifier — Cloudflare Worker exposing `POST /v1/verify` at sub-50 ms p99 | deployed |
| [`demo-issuer`](https://github.com/agentpki/demo-issuer) | Public no-auth demo issuer — anyone can `curl /mint` and feed the token to the verifier | deployed at `demo.agentpki.dev` |
| [`web`](https://github.com/agentpki/web) | Marketing site at agentpki.dev — includes an interactive "Try it live" widget that runs the full pipeline in-browser | deployed |

## 30-second tour

```bash
# Mint a demo passport
curl 'https://demo.agentpki.dev/mint?sub=agent:hello/world&scope=read:articles&lifetime=600'

# Take the token from the response and verify it
curl -X POST https://verify.agentpki.dev/v1/verify \
  -H 'content-type: application/json' \
  -d '{"token":"v4.public.eyJ..."}'

# → { "verdict": "allow", "passport": {...}, "elapsed_ms": ~5 }
```

Or, if you'd rather see it visually: open [**agentpki.dev**](https://agentpki.dev) and click *"Try it live"*.

## Quickstart (SDK)

**TypeScript / JavaScript**

```bash
npm install @agentpki/sdk
```

```ts
import { signPassport, verifyPassport, generateKeyPair } from '@agentpki/sdk';

const { privateKey, publicKey } = generateKeyPair();
const now = Math.floor(Date.now() / 1000);

const token = signPassport(
  {
    v: 1, iss: 'example.com', sub: 'agent:example.com/bot-1',
    iat: now, exp: now + 3600, jti: 'a'.repeat(32), tier: 1,
    scope: ['read:articles'],
  },
  { privateKey, kid: 'example-2026-q2' },
);

const result = verifyPassport(token, publicKey);
console.log(result.valid); // true
```

**Python**

```bash
pip install agentpki
```

```python
from agentpki import generate_key_pair, sign_passport, verify_passport
import time

kp = generate_key_pair()
now = int(time.time())

token = sign_passport(
    {"v": 1, "iss": "example.com", "sub": "agent:example.com/bot-1",
     "iat": now, "exp": now + 3600, "jti": "a" * 32, "tier": 1,
     "scope": ["read:articles"]},
    private_key=kp.private_key, kid="example-2026-q2",
)

result = verify_passport(token, kp.public_key)
assert result.valid
```

## Standards we build on

- **[PASETO v4](https://github.com/paseto-standard/paseto-spec)** — token envelope (no JWT algorithm-confusion footgun)
- **[Ed25519 / RFC 8032](https://datatracker.ietf.org/doc/html/rfc8032)** — signature algorithm
- **[RFC 9421](https://datatracker.ietf.org/doc/html/rfc9421)** — HTTP Message Signatures (Mode B)
- **[RFC 8410](https://datatracker.ietf.org/doc/html/rfc8410)** — Ed25519 SubjectPublicKeyInfo
- **W3C VC compatibility** — credential-envelope abstraction is built into the spec for a future verifiable-credentials mode

## Status

v0.1 draft. Breaking changes possible before v1.0. Pin to exact versions.

- Spec: [v0.1](https://agentpki.dev/spec/v0.1) (Apache 2.0)
- SDKs: `0.1.0-alpha.1` (MIT)
- Verifier: deployed (MIT)

## Contributing

We're at the "spec is published, looking for design partners" stage. Best ways to help:

- **Try it live** at [agentpki.dev](https://agentpki.dev) and tell us what's confusing
- **Open an issue** on the [`spec`](https://github.com/agentpki/spec) repo if a section is unclear or missing
- **PR an integration** for an agent framework (LangChain, Mastra, Vercel AI SDK, Cloudflare Agents) — adding AgentPKI as an outbound auth option

## Talk to us

Email [hello@agentpki.dev](mailto:hello@agentpki.dev). We respond personally within 48 hours.

We are particularly interested in talking to:

- **Bot-defense vendors** (Cloudflare, DataDome, hCaptcha, Arkose, Castle, Kasada, F5, Akamai, …) about adding AgentPKI as a trust signal in your decision pipeline
- **Agent platforms** (Anthropic, OpenAI, Mistral, Mastra, Vercel, etc.) about minting passports for your fleet
- **Enterprise security teams** running internal agents at scale and considering identity infrastructure for them

---

<sub>AgentPKI · 2026 · Spec under Apache 2.0 · SDKs under MIT · Chain-agnostic by design</sub>
