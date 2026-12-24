# AERIAL X — Secure Release Centre

Permanent public-facing catalogue for AERIAL X applications and versions.

Website URL (when GitHub Pages deployment is enabled):
https://stevenkalale26-art.github.io/AERIAL_X_LINK_DOWNLOAD/

## Repository boundary

This repository contains the release catalogue website only. It must not contain:
- APKs, checksums, signing keys, certificates or release files
- AERIAL X account records, session tokens, payment records or entitlement data
- Supabase service-role keys, JWT signing keys, database passwords or other secrets

The Android application source remains in the separate private `AERIAL_X_LINK` repository. The application source repository must remain private.

## Release access policy

The catalogue URL is public. The APK and checksum are not public assets.

A download must be denied unless all conditions pass:
1. A current, server-issued, short-lived, single-use QR grant is presented.
2. The user authenticates against the existing AERIAL X account authority.
3. The account is verified and belongs to the correct tenant.
4. A normal account has an active paid subscription and the LINK entitlement.
5. A Founder account has the Founder free entitlement.
6. The requested application version is published and the device passes its compatibility policy.
7. The grant is atomically consumed before the protected file is streamed.

A page URL, guessed release URL, stale QR, reused QR, direct Storage path, unauthenticated request or unentitled account must never return APK or checksum bytes.

Do not put release files in this repository's Pages artefact, a public GitHub Release, or a public Storage bucket. The PC-hosted release gateway must stream the file from private storage after authorization. Store no service-role key, signing key, or database credential in browser JavaScript.

## AERIAL X LINK 1.1.0 compatibility policy

- App version: 1.1.0 (version code 101).
- Minimum Android version declared by the APK: Android 8.0 / API 26.
- AERIAL X product policy: 6 GB physical RAM minimum.
- At least 800 MB free storage for the optional CHASE on-device model download.
- Current package type: debug/test build. A production release requires a separately signed build and verified release evidence.

A normal mobile webpage cannot reliably read exact physical RAM. Browser memory hints are coarse and must not be treated as device proof. The private release gate must fail closed if it cannot validate the device requirement. The Android app must also re-check device compatibility before loading the on-device CHASE model.

## Required release architecture

- Public page: static catalogue and release notes only.
- PC: self-hosted Supabase Auth/Postgres/Storage/Edge Functions, or a deliberately reduced self-hosted stack with a documented capacity check.
- Stage 2: remains authoritative for AERIAL X identity and Founder status.
- Entitlements: normal users need current paid LINK entitlement; Founder is free.
- Storage: private bucket only.
- QR grant: high-entropy opaque nonce, account/version/expiry binding, one-time atomic redemption, rate limits, audit trail without secrets.
- Download response: short-lived stream after the server has consumed the grant; no reusable public file URL.
- Network: HTTPS only; no public Postgres, Docker API, Studio, or admin ports. Expose only the reverse-proxied release endpoint with explicit firewall allow rules.

Self-hosting Supabase is a PC deployment, not a managed Supabase project. Do not deploy secrets to hosted GitHub Pages or GitHub Actions. The PC deployment and public URL must be connected and tested before downloads are enabled.

## Current deployment status

The catalogue source has been changed to remove direct APK and checksum links. The page intentionally shows downloads as locked while the PC-hosted release gateway is not deployed and tested. This is a fail-closed state, not a claim that authenticated downloads are already working.

The Pages workflow deploys the `site/` directory from `main`. Verify the resulting Pages deployment and URL before distributing a QR code.
