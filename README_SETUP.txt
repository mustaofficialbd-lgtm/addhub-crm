ADDHUB CRM — FREE PWA STARTER
Files: index.html, manifest.json, sw.js, firestore.rules

IMPORTANT:
- This is a starter app. It is NOT connected until you complete Firebase setup and paste your Firebase web config into index.html.
- Never put passwords, service-account keys, or private admin secrets in GitHub.
- Firebase web config is intended to be public; Firestore Security Rules protect the data.
- GitHub repository is public. GitHub Pages site and source files are public. Do not store client confidential docs in this repository.
- Keep Firebase on the Spark plan; do not add a billing account. Free quotas and platform policies can change. No provider can promise lifetime free.

SETUP OVERVIEW:
1. Create Firebase project at https://console.firebase.google.com/ and stay on Spark (no-cost) plan.
2. Create a Web App in Project Overview > Add app > Web. Copy firebaseConfig.
3. In Authentication > Sign-in method, enable Email/Password.
4. In Authentication > Users, manually add the three team email/password accounts. Do not enable public sign-up.
5. In Firestore Database, create database in production mode.
6. Open Rules and paste firestore.rules after replacing the three email placeholders with exact team emails. Publish rules.
7. In index.html, replace the six PASTE_* values in firebaseConfig with the web app config values. Do not paste any service account key.
8. Upload index.html, manifest.json, sw.js and firestore.rules to the root of the existing public GitHub repo `addhub-crm`.
9. GitHub repo > Settings > Pages > Build and deployment > Deploy from a branch > main > /(root) > Save.
10. Wait for GitHub Pages deployment. Site URL: https://YOUR-GITHUB-USERNAME.github.io/addhub-crm/
11. Open site on Android Chrome > menu > Add to Home screen / Install app. On PC open the same URL.
12. Test with all three accounts. Add one test lead, verify it appears on other devices, then delete test lead.

FIRESTORE RULES:
The rules file restricts all database access to the three exact email addresses you enter. Make sure emails match exactly. Anyone else, even if they create a Firebase account, cannot read/write the CRM.

FREE PLAN NOTE:
Firebase Spark has no-cost quotas. If a quota is exceeded, some service requests can stop until the quota resets; do not upgrade to Blaze if you want to avoid charges. Free plans and limits may change. GitHub Pages on GitHub Free requires a public repository. GitHub Pages content is publicly accessible, so app authentication protects Firestore data, not the public source files.
