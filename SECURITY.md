# Security policy

## Supported versions

The latest published minor release receives fixes. Older versions are not patched retroactively; upgrading is the fix.

## Reporting a vulnerability

Please do not open a public issue for anything exploitable. Instead:

1. Use GitHub's private vulnerability reporting on this repository ("Report a vulnerability" under the Security tab), or
2. Contact the maintainer directly: [github.com/nirholas](https://github.com/nirholas).

Include reproduction steps and impact. You will get an acknowledgment, and a fix or a documented decision, as fast as the maintainer can reasonably move.

## Threat model notes for operators

- **The bot token is the only secret.** It lives in `.env` or your process manager's environment, is never logged, and never appears in `doctor` output. Rotate it via @BotFather if it leaks.
- **The bot holds no funds and signs nothing.** It is read-only against the chain: it sends no transactions and has no keys. The worst case of a compromised deployment is spam from your bot, not lost assets.
- **Token names are hostile input.** Anything read from the chain (symbols, names) is HTML-escaped before rendering into Telegram cards; a token named `<script>` stays text.
- **Alert content is informational only.** Cards report on-chain facts; nothing in this project executes trades on anyone's behalf.

## Dependency advisories

`npm audit` findings against the published package are triaged for real-world reachability, not just suppressed. Advisories that cannot be fixed downstream (they originate in a dependency's own pinned dependencies) are documented rather than hidden.

<!-- pq-crypto:start -->
## Cryptography and post-quantum readiness

Reviewed 2026-12-10 against NIST FIPS 203 (ML-KEM), FIPS 204 (ML-DSA) and FIPS 205 (SLH-DSA), NIST IR 8547 and NSA CNSA 2.0.

| Area | What this repository uses | Quantum status |
|---|---|---|
| Transport (Node.js) | TLS comes from the OpenSSL bundled with Node. `engines.node` is `^22.20.0 \|\| >=24.5.0`. | Node 22.20+ and 24.5+ bundle OpenSSL 3.5, which offers the hybrid X25519MLKEM768 key exchange (X25519 plus ML-KEM-768, FIPS 203) by default. Node 18 and 20 are end of life and bundle OpenSSL 3.0, which cannot negotiate it. |
| EVM keys | EVM accounts and transactions are signed with secp256k1 ECDSA. | Quantum-vulnerable, on the same IR 8547 dates as ECDSA. Only an Ethereum protocol change (for example account abstraction with a post-quantum verifier) can move account keys. |

Dates that apply: NIST IR 8547 (final, October 2026) deprecates quantum-vulnerable signatures and key establishment (RSA, ECDSA, EdDSA, ECDH) after 2030 and disallows them after 2035, and disallows 112-bit symmetric ciphers in 2030. CNSA 2.0 requires quantum-resistant algorithms in new US National Security System acquisitions from 2027-01-01. AES-256 and SHA-256 or stronger keep their security margin against quantum search.

Report a weakness in this section the same way as any other vulnerability. To re-run the scan: `node scripts/pq-scan.mjs <path-to-this-repo>` from [nirholas/three.ws](https://github.com/nirholas/three.ws).
<!-- pq-crypto:end -->
