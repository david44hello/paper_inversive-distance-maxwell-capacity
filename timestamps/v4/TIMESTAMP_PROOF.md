# Cryptographic Timestamp Proof — paper_inversive-distance-maxwell-capacity (v4)

This document certifies the exact cryptographic SHA-256 fingerprint(s) of the artifact(s) listed below
at the stated UTC time(s), using zero-trust, independently verifiable third-party timestamping protocols.
Only 32-byte SHA-256 hashes left the author's workstation to obtain these proofs.

## Timestamp Status at a Glance
- **Certified Artifact / Version:** `paper_inversive-distance-maxwell-capacity (v4)`
- **Proof Package Generated:** `2026-12-23 20:55:20 UTC`
- **Manifest (`SHA256SUMS.txt`) SHA-256:** `8717871ec099e28ece4b8abfe907c8a56c744c5eabb9881deb40c3c5ead31a8a`
- **RFC 3161 Trusted Timestamp (Instant UTC):** **VERIFIED — 2026-12-23 20:55:18 UTC** (signed by DigiCert, serial `0xA19C9E2876F6E82B98F9B9782EAAAF31`; verified locally with OpenSSL against system CA root bundle)
- **OpenTimestamps (Bitcoin Blockchain):** **Pending Bitcoin confirmation — submitted 2026-12-23 20:55 UTC** (4 public Bitcoin calendar(s) committed; Bitcoin block inclusion typically completes in 1–2 hours; not yet Bitcoin-confirmed)

## Certified Files & Exact SHA-256 Fingerprints
| File | Size (bytes) | SHA-256 |
|---|---:|---|
| `inversive_distance_maxwell_capacity_v4.pdf` | 1,037,062 | `80796a5ae5567d69a19c683f596a771dea811466219992d8e5d77a856661a649` |
| `inversive_distance_maxwell_capacity_v4.tex` | 177,969 | `2fc694d1bf035d9189672971460fb02ef846615330e2bc5d5e3d7df8a28612ee` |
| `inversive_distance_maxwell_capacity_v4_source.zip` | 57,435 | `b441c07552ba8642622f58ff130566b67cfdf75f87809f5b1af459840ce48853` |

## Cryptographic Proof Files in This Folder
- **RFC 3161 (`.tsr`):** `SHA256SUMS.txt.tsr` certifies `SHA256SUMS.txt` (SHA-256 `8717871ec099e28ece4b8abfe907c8a56c744c5eabb9881deb40c3c5ead31a8a`) at **`2026-12-23 20:55:18 UTC`** via DigiCert (`http://timestamp.digicert.com`), status: **VERIFIED**.
- **RFC 3161 (`.tsr`):** `inversive_distance_maxwell_capacity_v4.pdf.tsr` certifies `inversive_distance_maxwell_capacity_v4.pdf` (SHA-256 `80796a5ae5567d69a19c683f596a771dea811466219992d8e5d77a856661a649`) at **`2026-12-23 20:55:18 UTC`** via DigiCert (`http://timestamp.digicert.com`), status: **VERIFIED**.
- **OpenTimestamps (`.ots`):** `SHA256SUMS.txt.ots` certifies `SHA256SUMS.txt` (SHA-256 `8717871ec099e28ece4b8abfe907c8a56c744c5eabb9881deb40c3c5ead31a8a`) — **Pending Bitcoin confirmation — submitted 2026-12-23 20:55 UTC** (calendars: `https://alice.btc.calendar.opentimestamps.org`, `https://bob.btc.calendar.opentimestamps.org`, `https://btc.calendar.catallaxy.com`, `https://finney.calendar.eternitywall.com`).
- **OpenTimestamps (`.ots`):** `inversive_distance_maxwell_capacity_v4.pdf.ots` certifies `inversive_distance_maxwell_capacity_v4.pdf` (SHA-256 `80796a5ae5567d69a19c683f596a771dea811466219992d8e5d77a856661a649`) — **Pending Bitcoin confirmation — submitted 2026-12-23 20:55 UTC** (calendars: `https://alice.btc.calendar.opentimestamps.org`, `https://bob.btc.calendar.opentimestamps.org`, `https://btc.calendar.catallaxy.com`, `https://finney.calendar.eternitywall.com`).

## Public Links & Third-Party Web Archives
- **Zenodo:** https://doi.org/10.5281/zenodo.25567422
- **GitHub:** https://github.com/david44hello/paper_inversive-distance-maxwell-capacity/tree/v4
- **Wayback Machine** (`https://doi.org/10.5281/zenodo.25567422`): `http_520` (Best-effort ping returned HTTP 520 (non-fatal))
- **Wayback Machine** (`https://github.com/david44hello/paper_inversive-distance-maxwell-capacity/tree/v4`): `http_520` (Best-effort ping returned HTTP 520 (non-fatal))
- **Software Heritage** (`https://github.com/david44hello/paper_inversive-distance-maxwell-capacity`): `accepted` -> https://archive.softwareheritage.org/browse/origin/directory/?origin_url=https%3A%2F%2Fgithub.com%2Fdavid44hello%2Fpaper_inversive-distance-maxwell-capacity (Save request status: accepted)

## How Anyone Can Independently Verify This Proof

1. **Check that the artifact files match the signed manifest:**
   ```bash
   sha256sum -c SHA256SUMS.txt
   ```
2. **Verify the OpenTimestamps Bitcoin proof (no installation required):**
   - Drag and drop `SHA256SUMS.txt` and `SHA256SUMS.txt.ots` onto **https://opentimestamps.org**
   - Or drag and drop `inversive_distance_maxwell_capacity_v4.pdf` and `inversive_distance_maxwell_capacity_v4.pdf.ots` directly onto **https://opentimestamps.org**
   - Or from the command line (`opentimestamps-client`):
     ```bash
     ots verify SHA256SUMS.txt.ots
     ```
3. **Verify the instant RFC 3161 UTC timestamp with standard OpenSSL:**
   ```bash
   openssl ts -verify -in SHA256SUMS.txt.tsr -data SHA256SUMS.txt -CAfile /etc/ssl/certs/ca-certificates.crt
   openssl ts -reply -in SHA256SUMS.txt.tsr -text
   ```
