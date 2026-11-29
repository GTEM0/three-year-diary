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
