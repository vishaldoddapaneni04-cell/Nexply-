NEXPLY — GITHUB PAGES PACKAGE

FILES
- index.html: complete front-end prototype
- assets/nexply-logo.webp: supplied Nexply logo

UPLOAD TO GITHUB PAGES
1. Extract this ZIP file on your computer.
2. Open your GitHub repository: Nexply-.
3. Upload index.html and the assets folder to the repository root.
   The assets folder must remain beside index.html.
4. If GitHub asks, replace the existing index.html and logo asset.
5. Commit the changes to the main branch.
6. Open the published GitHub Pages URL and hard-refresh (Ctrl + F5).

PROTOTYPE NOTES
- Phone OTP is simulated. Use 123456; no SMS is sent.
- Google sign-in is a visual demo; it does not authenticate a Google account.
- Real OTP and Google sign-in require a secure authentication provider/backend.
- Job listings are sample data, not live vacancies.
- Resume selection is local to the browser preview; files are not uploaded to a server.
- Onboarding answers work in the current page session. Persistent accounts/storage are not connected.

ONBOARDING VALIDATION
- Timeline: one option required.
- Work locations: at least one option required; multiple allowed.
- Resume: optional; Skip for now is available.
- Experience: at least one and up to two options required.
- Role: one main role required; specializations optional.
- Salary: user must move the slider before continuing.
- Back/Next preserves answers while moving between steps.
