# Nexply website prototype

## What's included
- Responsive Nexply landing page using the supplied logo.
- Demo login screen with Google option and phone-number option.
- Demo OTP screen (test code: `123456`).
- Multi-step onboarding: name/email, job-search timeline, work locations, resume selection, experience, role, and expected salary.
- Sample job-matching dashboard with Jobs, Matches, Tracker, and Profile navigation.

## Run locally
Open `index.html` in a modern browser. No build tools are required.

## Publish on GitHub Pages
1. Extract this ZIP.
2. Upload `index.html` and the `assets` folder to the root of your GitHub repository.
3. Commit the changes.
4. Wait for GitHub Pages to redeploy, then refresh the published website.

## Important prototype limitations
This is a front-end demonstration. It does NOT send SMS, authenticate with Google, create secure accounts, store profiles, upload resumes, or retrieve live job listings. The OTP `123456` is a local demo code only. Do not enter real passwords or sensitive personal information.
For production authentication, connect a trusted identity provider and configure server-side OTP delivery, rate limits, secure sessions, privacy controls, and a database. A Google sign-in flow is handled by Google's OAuth consent flow; users should not be asked for a separate Nexply password after successful Google sign-in unless Nexply deliberately adds a separate password system.
