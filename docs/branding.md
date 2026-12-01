# Branding release — approved artwork 45

Uses Application Branding Standard v1.0 (see [standard](Application-Branding-Standard-v1.md)) and exact prepared assets from Application-Branding-Master-v1. The asset ledger pins every consumed derivative by SHA-256. Original full-resolution artwork is permanently retained in the master archive.

Versioned brand-v1 URLs replace favicon, Apple touch and manifest icon references. Ordinary and maskable icons are separate. Manifest identity (including absence of an explicit id), URL, launch settings, colors and scope are preserved. Old asset URLs remain available. Windows PWAs use the manifest; no native installer exists in this repository.

Installation branding and favicons only. No internal logo is added. Application source and sync/offline implementation are unchanged, including local recovery copies and pending journals.

## Verification and updates

Check build, existing regression suite, desktop/tablet/phone layout, standalone metadata and offline/local storage preservation before release. Verify deployed asset hashes, dimensions and MIME types. Existing shortcuts may retain old artwork until the browser/OS refreshes metadata. Test fresh and existing Windows/Android/Apple installations where physical devices are available. Do not uninstall or clear app storage to refresh artwork: local documents, lists or offline changes could be lost. No database, authentication, permission or notification subscription change is part of this release.

## Pre-release evidence — 28 November 2026

Production source and existing Vercel domain/branch were reverified before changes. Build passed; 12 existing regression checks passed (sync, revision conflicts, offline journals and recovery). Three additional desktop/tablet/phone branding checks passed: no page overflow, valid manifest, no Chromium installability errors and local storage retained on reload. Small-size and mask previews reviewed. Physical-device installation and existing shortcut icon refresh remain manual checks.

## Production rollout — 30 November 2026

The verified production baseline remained `a5b0c6e70cfecc809105321fa57fa2490791a797`. The exact retained image-45 assets were published through the authorized repository API without changing application source, synchronization, offline journals, recovery behavior or stored shopping data. The existing manifest URL, name, short name, start URL, display mode and colors remain unchanged; only versioned icon references and the separate maskable entry are added. The original icon URLs remain available for rollback compatibility.

Android Chrome may retain a substantially different installed launcher icon because WebAPK treats it as an application-identity change. A fresh installation receives the approved artwork. Before reinstalling ShoppingList, confirm that automatic synchronization reports **Up to date** and that no offline-only or recovery copy is still needed. Do not add a service worker, change manifest identity or clear application storage merely to force an icon refresh.

