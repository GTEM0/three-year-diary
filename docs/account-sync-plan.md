# v0.10 — Optional accounts and local-first sync

- Guest mode remains fully functional offline, with local diary/photos and manual backup/restore.
- Optional Supabase authentication: email first; Apple and Google sign-in after provider setup.
- Existing guest records must be preserved and merged only with explicit user approval. Never silently overwrite conflicts.
- Local writes remain available offline; sync queued changes on reconnect. Account-scoped local storage, explicit sign-out handling, deletion tombstones and conflict recovery required.
- Database row-level security and private photo storage restricted to authenticated owners. Never embed service-role keys. Test cross-account isolation before deployment.
- Backup and sync are distinct: retain manual export, plan recovery/versioning and account deletion. No claim of end-to-end encryption until implemented.
- Photos: retain economy/high/original modes. Native app roadmap: optional gallery reference with retained thumbnail and broken-reference handling; independent storage remains available.
- Stages: provision Supabase; schema/security; auth UI; guest migration; offline sync; photo sync; recovery and privacy tests. Existing v0.9.1 remains unchanged until tested.
- Cost: begin on free tier subject to provider limits; monitor storage/egress before public beta.

## Native app release direction
- Excel is a comparison only; no Excel integration required.
- Package the existing UI with Capacitor for iOS and Android; bundle assets locally, not a remote website wrapper.
- Migrate local persistence to native SQLite and private app files, preserving import of existing JSON backups.
- Guest use works without network or account, including first launch. Optional authentication and sync must not block local writes.
- Native gallery reference and biometric lock follow core recovery tests.
- Use cloud CI for builds; iOS signing and store enrollment require owner authorization. No paid services without approval.
- Keep production PWA unchanged until native and sync tests pass.

## Desktop release scope
- Add independently installable Windows and macOS applications; evaluate Tauri as preferred desktop shell, sharing bundled UI and domain logic with Capacitor mobile apps.
- Desktop first launch and diary/photo editing must work offline without login; native local persistence, JSON import/export and optional account sync share the mobile data model.
- Responsive desktop layout, keyboard shortcuts and file drag/drop are desktop-specific candidates.
- Test cross-platform sync, conflict recovery and account isolation across Windows, macOS, iOS/iPadOS and Android. Cloud CI builds; signing/notarization and distribution requirements must be verified before release. No paid signing or distribution services without approval.

## Release priority (owner decision)
- First release: iPadOS, iOS and Android phones/tablets, including Galaxy phones and Galaxy Tab.
- Validate on iPad first, then iPhone and Android. Share Capacitor application code and local-first data model.
- Windows and macOS are deferred until mobile release is stable; no desktop build work in the initial release.

## Owner-approved release gates
1. Build mobile apps.
2. Install on owner device (iPad first).
3. Owner real-use testing.
4. Share beta installation links with trusted testers.
5. Fix issues and incorporate feedback.
6. Final offline, recovery, security and cross-device tests.
7. Public store release.
Defer paid developer enrollment until necessary; iOS native device installation and TestFlight distribution may require signing/enrollment before public release. Obtain explicit approval before any cost. Android APK sideloading may be used for private testing. Desktop follows stable mobile release.

## Updated release priority — Android first (supersedes iPad-first)
- Build and privately distribute Android APK for Galaxy phones and Galaxy Tab first; validate offline first launch, native storage, backup, optional account sync and recovery.
- Owner testing requires access to an Android device or trusted tester; owner currently uses iPad. Retain PWA for interim iPad use.
- iOS/iPadOS native builds follow Android validation; desktop remains deferred. No paid enrollment without approval.

## Android preview feedback — account priority
Prioritize optional account authentication, automatic text sync, opt-in photo sync, and verified recovery on a second device before external beta distribution. Keep guest offline use and independent export. Preserve existing preview data; do not uninstall or silently migrate/overwrite. Account isolation and recovery tests are release gates.

## Authentication smoke test — 2026-11-29
User verified email/password login and cloud test record retrieval on iPad Safari. Test page uses reserved date 1900-01-01; exclude it from diary sync. Next gate: isolated account-local diary storage, explicit guest import, revision-based conflict detection, offline queue, logout isolation and cross-account tests before enabling production sync. Photo sync remains disabled until private storage policies and recovery are verified.

## Development priorities and security responsibilities
Prioritize functionality and design during private prototype development. Maintain baseline security throughout: owner-only RLS, no privileged client keys, account-local isolation, revision-checked writes, safe rendering, explicit migration and recoverable backups. Developer assistant owns code review and feasible automated security tests; owner focuses on device usability and product decisions. Before external beta, require cross-account authorization and concurrency tests, logout isolation, private photo storage, and recovery verification. Advanced controls including MFA, CAPTCHA, abuse monitoring and E2EE feasibility/recovery design are evaluated before public release. Do not claim independent penetration testing or complete security without evidence.

## Iterative development workflow
For each feature: implement, run feasible automated checks, fix failures, rerun checks, then proceed to the next feature without waiting for owner approval unless a product decision, cost, credential, or physical device test is required. Batch owner-facing device tests at coherent milestones. Record actual test evidence and distinguish untested behavior from passing checks. Never bypass mandatory security release gates.

## Android integrated preview v0.3 acceptance gates
Before packaging: verify offline restart behavior, account-scoped photo storage and restore, integrated diary UI, native photo zoom and backup, and stable update signing. Preserve existing preview installations and guest records. Do not uninstall prior builds to upgrade. Verify CI build and distinguish build success from device test success. No paid infrastructure or signing enrollment without owner approval.

## Private photo storage prototype
Created private bucket diary-photos-private with 5 MiB per object and JPEG/PNG/WebP/HEIC/HEIF allowlist. Authenticated SELECT and INSERT restricted to first path segment matching auth.uid(); no update/delete policy yet. Verified bucket configuration and policy definitions via SQL. Actual cross-account API access, upload/download, quota enforcement, deletion lifecycle, and recovery remain unverified. Do not enable automatic photo upload until those gates are met.

## Local-only fallback on cloud capacity exhaustion (owner requirement)
Always commit text and photos locally first. If cloud capacity is exhausted, stop automatic uploads for affected records, retain local originals and pending metadata, and show a persistent local-only badge and backup warning with a direct backup action. Distinguish confirmed quota errors from network/auth failures and per-file size limits. Never claim local save or backup success until verified. Allow manual retry after capacity is available; do not silently discard or overwrite pending data. Full backup must include photos and text, with restore validation. If local storage also fails, show a separate urgent warning and preserve unsaved input where possible. No automatic paid upgrade.

## Built-in emoticons
Use stable semantic emotion IDs independent of artwork. Support inline insertion and optional daily mood, offline assets, backup and sync. Owner requests Pepe artwork for testing only; do not commit unlicensed artwork to the public repository or public APK. Use locally supplied test assets or authorized artwork, and replace the test pack with original/licensed art before public release. Preserve emotion IDs and existing entries when replacing packs.
