# NCloud — Live pilot transport test (before migration 016)

Upload only ncloud-transport-test.html to the existing NManager GitHub Pages repository. Do not replace index.html or nmanager-setup.html. All content and source are in this single HTML file; no CDN or privileged API key is required.

1. Open https://sergiomarchidf.github.io/NManager/ncloud-transport-test.html after deployment.
2. Sign in as Elevator Quality Admin, then as the dedicated Nivertia Owner, and enter the existing TOTP code.
3. Confirm creation of the synthetic test fixtures and start the test. Keep the page in the foreground until complete.
4. Copy the full report. Never send passwords, authenticator setup keys, OTPs, or session tokens.
5. Do not rerun an incomplete test until its fixtures are reviewed. The diagnostic client is archived when possible; the synthetic PDF (or its reservation) remains for controlled cleanup. The report lists fixture IDs and exact object path, but no credentials. Delete the file via the Supabase Storage API/dashboard, not by deleting storage.objects rows. Review and remove only the diagnostic metadata/client afterward.

The test exercises the existing pilot REST RPCs, filtered Postgres Changes WebSocket subscription, private PDF upload/confirmation/download and denial of owner/anonymous access. No existing business records are intentionally modified. No migration or policy change is required, and no new organization is enabled. This does not certify cross-organization transport isolation; that requires a separately controlled test with two organizations.

Local validation: JavaScript syntax, CSP script hash, mock positive flow, mock owner event leak detection and mock upload failure. A real device and actual Supabase transport are needed to verify the result.
