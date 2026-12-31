# AERIAL X Web — Secure Release Centre

Public-facing AERIAL X release catalogue.

Website:
https://stevenkalale26-art.github.io/AERIAL_X_LINK_DOWNLOAD/

## Repository boundary

This repository contains the static public catalogue only. It must never contain:
- APKs, checksums, signing keys, certificates or release files
- Customer records, session tokens, payment records or entitlement data
- Service-role keys, JWT signing keys, database passwords or other secrets

The Android application source remains in its separate private repository.

## Customer download policy

The catalogue is public. Installation files are not public assets.

A download is allowed only after the private release service validates:
1. A current, server-issued, short-lived, single-use QR grant.
2. A verified AERIAL X Customer Account.
3. The account's current access entitlement.
4. The requested published version and device compatibility policy.
5. Atomic one-time grant redemption before the protected file is streamed.

A page address, guessed release URL, stale QR, reused QR, direct storage path or unauthenticated request must never return APK or checksum bytes.

Do not put release files in this repository's Pages artifact, a public GitHub Release, or a public storage bucket. The private release service must stream the file from protected storage after authorization. Never place service credentials or signing keys in browser JavaScript.

## AERIAL X LINK 1.1.0 compatibility policy

- App version: 1.1.0 (version code 101).
- Minimum Android version declared by the current app build configuration: Android 10 / API 29.
- AERIAL X LINK phone profile: 4 GB RAM minimum guidance. CHASE Core v1 is optional and recommends a 6 GB+ phone, with a 1–2 GB active model RAM target.
- At least 800 MB free storage for the optional CHASE on-device model download.
- Current package type: debug/test build. A production release requires a separately signed build and verified release evidence.

A normal mobile webpage cannot reliably read exact physical RAM. Browser memory hints are coarse and must not be treated as device proof. The private release service must fail closed if it cannot validate the device requirement. The Android app must also re-check device compatibility before loading the optional CHASE Core v1 model.

## Release architecture

- Public page: static catalogue and release information only.
- Private service: customer authentication, entitlement checks, compatibility checks, QR grant issuance and redemption, rate limits and audit records.
- Storage: protected private storage only.
- QR grant: high-entropy opaque nonce, bound to the customer, version and expiry; one-time atomic redemption.
- Download response: short-lived stream after the server has consumed the grant.
- Network: HTTPS only; do not expose database, container, admin or storage management ports publicly.

Never deploy secrets to hosted GitHub Pages or GitHub Actions. Connect and test the private release service before enabling downloads.

## Companion QR purposes

Installation, phone pairing, file transfer and Wi-Fi connection use separate QR flows and separate validation. Transfer and Wi-Fi QR codes are generated in Companion Workspace, not by this public catalogue.

## Current deployment status

The catalogue intentionally shows downloads as unavailable while the private release service is not connected and tested. No APK or checksum is published here. This is a fail-closed state, not a claim that protected downloads are already operational.
