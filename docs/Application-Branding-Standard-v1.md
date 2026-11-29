# Application Branding Standard

**Version:** 1.0, accepted 28 November 2026. **Authority:** accepted reusable branding standard for current and future applications. Existing application governance, data ownership and release agreements retain their authority.

## Design conventions

The family uses realistic tactile three-dimensional objects, matte or satin materials, soft natural lighting, restrained detail, clear object silhouettes and consistent rounded-square backgrounds. Favor useful product metaphors and calm contrast over small ornamental objects. Future artwork should be judged at actual small sizes and alongside the whole family.

The 13 approved selections are fixed originals. Asset preparation may resample or add an explicitly documented technical surround; it may not regenerate, redraw, recolor, stretch, distort, extract objects, change text within an image or substitute a neighboring variant. Preserve the whole square and its original background unless a separately approved crop is supplied. Never treat an AI trace or an SVG recreation as the original. A necessary platform derivative that changes the appearance requires review.

## Canonical assets and organization

Use one folder per stable application slug. Keep the untouched source in original/, normal PNGs in png/, installation assets in pwa/, Apple icons in apple/, native ICO in windows/, favicons in favicon/ and platform previews in previews/. Each app has a README, approved reference number and source SHA-256. The central library owns approval provenance; each consuming repository gets a pinned copy so applications do not depend on one another at runtime.

Name derivatives `<slug>-<purpose>-<size>.png`, for example `sku-locator-maskable-512.png`. Keep a revision or content hash in deployed icon URLs when changing art, while preserving the application's existing manifest URL and installation identity. Keep old asset URLs available during transition where practical. A source filename may be normalized for filesystem compatibility; record the original filename unchanged in provenance.

| Purpose | Required deliverable | Notes |
| --- | --- | --- |
| Master | Original full-resolution file, provenance and hash | Current recovered originals are all 1254x1254 PNG. Preserve those bytes; a1024 export is a derivative |
| General PNG | 16,32,48,64,128,256,1024 | No upscaling beyond original resolution needed for this family |
| Ordinary PWA | PNG192x192 and512x512, purpose any | Opaque full approved image, no platform corner baked on top |
| Maskable PWA | PNG192x192 and512x512, purpose maskable | Separate file with safe area; do not reuse a tight ordinary icon |
| Apple touch | PNG180x180, plus167 and152 where needed | Link the appropriate PNG; preserve full artwork and opaque backing |
| Windows native icon | ICO frames16,24,32,48,64,128,256 | Relevant to native EXE/window/tray/shortcuts; a PWA uses its manifest assets |
| Browser favicon | PNG16,32,48 and ICO16/32/48 | Review actual-size legibility. Avoid an older SVG/ICO competing with the new art |
| Notification image | Existing supported icon size, commonly192 PNG | Reuse approved color artwork; notification icon and monochrome badge are distinct |
| Reference/QA | Labeled family sheet; safe-area and platform-mask previews | Keep numeric approval mapping visible |

The maskable guaranteed region is a centered circle of radius 40% of image width for square icons. The prepared files fit the entire approved image at 55% canvas width inside that circle, surrounded by an opaque field sampled from its top-left pixel. This is deliberately conservative and preserves the complete tile. It may look smaller than a tightly composed native adaptive icon; approve its appearance before use. Do not enlarge it by clipping approved objects or reconstructing their background. [Specification: https://www.w3.org/TR/appmanifest/ ]

A monochrome Android notification badge cannot be made by silently substituting an unrelated glyph. If an app requires one, review a separately authorized technical silhouette derived from approved artwork, or assess omitting the badge while keeping the normal notification image. This package supplies no invented badge or monochrome themed icon.

## Installation and PWA requirements

Serve HTTPS, a valid discoverable manifest, actual reachable icon files with correct dimensions/types, a supported standalone display mode and a deliberate launch/background color. Preserve existing manifest id, origin, manifest URL, scope and start_url unless an independent navigation or identity change is explicitly approved. When id is absent, do not add a guessed value without checking the browser's existing inferred identity. Icon replacement must not create a second installation or change where the app opens.

Provide documented installation paths for supported Windows/Android browsers and supported Apple web-app flows. Installation eligibility and full offline operation are different capabilities. A service worker is not a branding requirement; add one only for an approved offline/update function. SKU Locator's existing online-only installation should remain online-only. Never cache inventory, authentication responses or user-specific API data as an incidental icon change.

The OS controls installed launch presentation and may choose different assets or masks. Do not promise an identical full-screen splash on every platform. Apple touch links remain useful even when a manifest exists. The icon image should not be pre-rounded again or have platform-specific shine added. [Apple documentation: https://developer.apple.com/library/archive/documentation/AppleApplications/Reference/SafariWebContent/ConfiguringWebApplications/ConfiguringWebApplications.html ]

## Internal placement and sizing

Prefer one visible product identity per active application shell. Replace an existing brand mark in place. Typical sizes:24-36 CSSpx in compact phone headers,32-44px in desktop headers or sidebars,48-72px on sign-in, and96-128px on initial loading. These are layout recommendations, not a mandate to enlarge existing chrome. Keep roughly8px or one-quarter-icon-width clear space where practical. Use at least a44px interaction target if the mark is clickable, even when the image is smaller.

Keep the product name as accessible text. When adjacent text identifies the app, use an empty image alt or aria-hidden decorative treatment to avoid repeated announcements. A standalone linked icon needs an accessible name. Preserve keyboard focus, hit targets, mobile back, sticky headers and compact content density. A Settings/About panel needs no duplicate icon merely because it exists.

Do not replace functional interface symbols, resource icons, business logos, customer/vendor art or user document content. Do not add an app icon to every navigation row, empty state, printed page or form. For content-first apps such as Talk Doc and ShoppingList, preserve reading/list space. For TaskDesk, use the native icon pipeline rather than redesigning the window as a web app.

## Light and dark themes

Keep the approved source pixels unchanged in both themes. Use surrounding UI colors and spacing to provide contrast; no CSS inversion, filters, tinting or forced recoloring. Preserve existing user theme preferences. The approved image's own background remains part of its appearance. Test the full tile against light and dark surfaces, browser/OS masks and actual16-48px output. Review alpha/opaque output explicitly; all maskable canvases must be opaque.

## Loading conventions

Product-only fallback should render as early as the application can safely deliver it, independent of protected data and optional fonts. It must be tied to genuine pending state, with no fabricated progress, minimum time or staged animation. Ready content becomes interactive immediately; an optional brief fade respects reduced motion and adds no waiting gate.

Keep valid session restoration, permission checks and password/recovery routing intact. Never show protected screen content behind the fallback. Error states replace indefinite loading with a clear message and safe retry. A timeout may offer troubleshooting while work is still pending; it must not falsely mark the application ready. Background data refresh and routine actions use local status rather than a full-screen brand takeover. App loading UI and the OS PWA splash are separate systems.

## Reliable updates

Keep manifest URL and application identity stable. Revalidate manifests and unversioned HTML so clients can discover changes; use content-versioned static files where supported. Update every favicon, touch, manifest, notification and explicit precache reference together. Do not leave an old SVG preferred over new PNG art. Verify deployed Content-Type, dimensions, cache headers and referenced URLs.

Installed icon updates depend on browser/OS refresh policy and may lag the deployment. Do not promise immediate propagation. Test an existing installation and a fresh one. Reopening may help discovery but does not guarantee immediate launcher refresh. Uninstalling, clearing storage or resetting a PWA is not the default fix: it can destroy Talk Doc documents, ShoppingList offline changes, Dog Training progress or other local records. Preserve sessions, subscriptions, local edits and queued writes.

If a service worker already exists, inspect its scope, revision, asset list, activation and fetch exclusions. Avoid forced reloads while editing. Prefer an update-available prompt or safe next-launch activation where compatible with the app. Do not change caches belonging to another app or clear all origin storage indiscriminately. Broad legacy caching problems should be documented and scoped independently unless they prevent the approved release. [Chrome update guidance: https://web.dev/articles/manifest-updates ]

## Business branding and output

The app icon identifies the software. The business name/logo identifies the business producing an invoice, quote, delivery document or customer communication. Keep their ownership and placement separate. A product mark may be small on an internal report when already established, but must not replace business contact information, customer/vendor logos or document titles. Do not add large textured icons to dense shop PDFs or user-authored Talk Doc exports. Preserve sender identity, email recipients, generic private notification content and template access boundaries.

Shared Supabase Auth templates require a separate cross-application review; they cannot be rebranded for one app without considering every app using that provider. Branding changes must not alter permissions, RLS, tenant selection, invitation flows or session storage keys.

## Testing and release acceptance

Validate file dimensions, formats, ICO frames, source hashes, opacity and mask-safe placement automatically. Inspect ordinary/maskable/Apple/favicon output visually at actual size and against light/dark UI. Confirm all runtime references return image bytes, not a login redirect or HTML404.

Before release, test supported desktop/tablet/phone widths, existing and fresh installations, standalone display, session restoration, sign-in/recovery where applicable, safe updates and relevant outputs. Keep unit/source checks, mocked browser checks, real-backend checks and physical-device verification separate in reports. Use the app's established test commands and risk-proportionate regressions; do not write production business records to test icons.

Record exact repo, actual production source, configured release branch, target project/domain, approved asset revision and tested build. A default branch or Ready deployment label does not prove the correct application version. Preserve rollback to the previous approved deployment and art assets. Deploy only under explicit application-specific authorization, verify the existing domain after release and update the relevant living docs in the same task.

## Incorporation into existing agreements

Reviewed: App_Development_Working_Agreement.md v1.0 (31 October 2026, marked Proposed for approval and adoption), DoorGo AGENTS.md, DOORGO_BRAND_AND_UI.md, DOORGO_TESTING_AND_RELEASE.md, architecture index, Yard governance/deployment docs and SKU PWA release notes. A distinct current global application-standards document was not located in accessible material; do not claim it was amended or superseded.

Use this accepted standard as a concise branding addendum linked from the working agreement and application entry points. Each app's existing entry point should link to it and list local exceptions. Keep project-specific names, deployment identities and data boundaries in that app's documentation rather than duplicating them across thirteen copies of the global policy.

Accepted branding addendum text: 'Application identity assets must come from the approved master icon library, with provenance and a pinned asset revision. Preserve existing application identity, authentication, data ownership, business branding and release controls. Record applicable icon placements, installation/update behavior and verification in the application's maintained documentation. Branding standards do not independently authorize deployment or migrations.'

For DoorGo, update brand/UI and architecture/auth/testing references only when the approved implementation changes documented behavior. For SKU Locator, extend existing PWA notes with the selected art revision and verification. For native TaskDesk, document embedded-ICO and installer behavior as an explicit platform exception. Do not silently replace authority order, business rules or established deployment approval requirements.

## Phase 2 implementation boundary

The user accepted the Phase 1 direction, exact icon collection and this standard on 28 November 2026. Phase 2 authorizes independent implementation, testing and deployment for the 12 named verified applications, beginning with SKU Locator. DoorGo is expressly excluded from application changes; its image 16 remains in the master library. Unresolved applications stay deferred until current source and production identity are verified. No migrations, data/authentication/permission changes, redesigns or unrelated features are authorized. Per-application release records must distinguish prepared, tested, committed, deployed and production-verified states. Authenticator or provider verification must use the supported secure flow and never be bypassed.

