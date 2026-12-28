# NManager — Owner Setup / Migration 015

This standalone setup build verifies the Nivertia Owner account and its TOTP MFA against the existing NCloud pilot project. It is not the full NManager application.

## Deployment
1. Create a GitHub repository named NManager.
2. Upload these files directly into the repository root, not inside a nested folder.
3. In Settings > Pages, deploy from the main branch and /(root).
4. Open the published HTTPS site. Both / and /nmanager-setup.html open the same setup screen.
5. Sign in with the dedicated Nivertia Owner credentials and follow the authenticator instructions. Copy only the final test result.

Migration 015 must already be installed. No additional SQL is required for this setup test. Keep the second-organization gate closed.

## Security
This static page uses only the existing client publishable key. Never add a service-role key, password, MFA secret or session token to this repository. Do not send passwords, QR enrollment images, or MFA codes in chat. The setup page does not persist the session in browser storage.

## Validation
JavaScript and CSP script integrity checked. Login, enrollment, incorrect OTP retry, existing TOTP, owner verification, non-owner rejection and logout tested with simulated API responses. Real browser and NCloud authentication verification remain pending.
