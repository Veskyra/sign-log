# Veskyra Sign public log

Every document sealed by [Veskyra Sign](https://sign.veskyra.com) adds one leaf to a Merkle tree. Once a day the
tree's root is committed here as `roots/<yyyy>/<mm>/<dd>.json`. Because this history is public and append-only, a
sealed document's place in the log can't be changed or removed afterwards without it showing.

**Nothing here identifies anyone.** Leaves and roots are hashes only, with no names, emails, IP addresses,
organizations or document contents.

## Checking a document

Upload the signed PDF at https://sign.veskyra.com/verify. The PDF is hashed in your browser and only the hash is
looked up. The page returns the leaf, its inclusion proof and the root it belongs to, then checks the proof against
the root locally. You can compare that root with the file here for the same day.

## Formats

- **Leaf data:** `SHA-384("veskyra-sign leaf v3\n" + envelope id + "\n" + final digest + "\n" + chain head + "\n" + seal time)`, hex.
- **Tree:** RFC 6962 hashing on SHA-384. A leaf is `SHA-384(0x00 || data)` and a node is `SHA-384(0x01 || left || right)`.
- **Root file:** `{ "v": 2, "day": "YYYY-MM-DD", "treeSize": n, "root": "<hex>", "hash": "RFC 6962, SHA-384" }`.

Roots up to and including 2026-12-05 are `"v": 1` (SHA-256) and empty: nothing was sealed before Veskyra Sign moved
to the CNSA 2.0 algorithms. They stay, because this history is append-only.

## Seal certificates

Veskyra Sign seals with two keys of its own, both with extended key usage id-kp-documentSigning:

- **ECDSA P-384 with SHA-384**, the PDF signature that PDF readers check: [`seal-cert.pem`](seal-cert.pem).
- **ML-DSA-87**, a post-quantum countersignature over that signature, carried as an unsigned attribute that PDF
  readers ignore and https://sign.veskyra.com/verify checks: [`seal-cert-mldsa.pem`](seal-cert-mldsa.pem) (RFC 9881).

Neither is on Adobe's trusted list, so Acrobat may show the seal's validity as "unknown". That doesn't affect the
signature's legal effect.

Design: `Veskyra/veskyra-sign` `docs/crypto-design.md`, section 7.
