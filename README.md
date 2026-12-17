# Combined Yachting — Daily Work Tracker V1.1

## V1.1: Executive EOD PDF design

- New charcoal/red header, color-coded KPI cards and task completion progress bar.
- Completed tasks in green, in-progress tasks in amber, pending tasks in gray.
- Bold task titles and separate notes, plus a matching live preview.
- Longer PDF reports automatically continue on new pages with section headers and page numbers. Previously saved EOD reports can be downloaded in the new design from History.
- Existing local storage keys, report data format, Firebase configuration, Firestore rules, invoice PDF generator, and other functions are unchanged.

### Update your existing GitHub Pages app

1. Open the current app and use **Settings → Export JSON backup** before updating.
2. Extract this ZIP and replace only the root `index.html` in your existing `ebedigital/My-Tracker-app` repository's `main` branch.
3. Commit and wait for the existing GitHub Pages deployment to finish.
4. Open the same app URL and refresh (Ctrl+F5 on Windows if needed). Do not clear browser data. The existing data should remain available on the same browser and origin; the backup is a precaution.
5. Open EOD Reports or History and download a fresh PDF to see the redesigned output.

No new Firebase configuration or rules deployment is required for this visual update. Existing downloaded PDFs will not change automatically.

A standalone, local-first personal work tracker. No build process, account, or network connection is required for core functions. The application is a single self-contained `index.html` with JavaScript and CSS.

## Quick start

1. Extract the ZIP. Open `index.html` in Chrome, Edge, or another modern browser. For reliable browser storage, preferably serve the file at a stable URL (e.g., GitHub Pages or `python -m http.server 8000`).
2. The California date uses `America/Los_Angeles` automatically. Select another work date as needed. The first workday includes six example task titles in Pending status; none are assumed completed. Edit or delete them as appropriate.
3. Add tasks, status, job/vessel, vendor, amount, priority and notes. Recurring task defaults are loaded for a new current California workday; you can also load them manually or copy unfinished tasks to the next workday. The suggested next workday is a weekday, but you can choose any later date.
4. Record time manually or with the work timer. The timer continues until stopped; recorded duration is rounded to the nearest minute. Reconcile actual billable hours against JobTread before invoicing. There is no JobTread integration.
5. Open EOD Reports, review/edit the generated text, save it to History, download the PDF, or copy the email/WhatsApp message. Downloading does not itself save a report to History.
6. In Invoices, choose the billing period, use tracked hours or enter verified hours, review the invoice preview, check the verification box, save and download PDF. Copy the email or WhatsApp message and send it manually. Saved invoice status can be edited, including the actual payment date when Paid.
7. Earnings counts Paid invoices by payment date and displays sent/overdue invoice value separately. The optional PHP estimate uses your manually supplied USD/PHP exchange rate; it is not live.

## Invoice defaults

The default profile is Elino Escultura, Freelance Virtual Assistant / JobTread Support, Combined Yachting, $6/hour, Office Administration. The PDF layout follows the fields and wording of the December 1–15, 2026 invoice INV-2026-007; numbering begins at INV-2026-008. Previous invoices are not imported. A new calendar year starts a new sequence. Change the sequence starting year/number in Settings if needed. The app prevents duplicate numbers among its saved invoices; avoid reusing a number if older invoices are not in the app.

The PDF generator uses standard embedded-by-reference Helvetica fonts with Western European character support; common English punctuation is supported. Unsupported characters may appear as `?` in PDF only. Report text in the app remains Unicode. PDFs are actual downloadable files, including multipage EOD reports, not screenshots or browser-print-only output.

## Deploy on GitHub Pages

1. Create a separate repository (e.g., `cy-daily-work-tracker`) or use a dedicated directory; do not overwrite the inspection app.
2. Upload `index.html` at the root. Keep personal backups, exports, PDFs, credentials, and actual work data out of any repository.
3. In repository Settings → Pages, choose the branch and root folder, then deploy. Open the generated Pages URL.
4. GitHub Pages hosts the application code. Data remains in each browser unless Firebase is configured. Public hosting does not itself provide a login gate or encrypt local records. Do not use a shared or untrusted device.

## Optional Firebase cloud sync (configuration required)

Create a separate Firebase project for this personal app, enable Authentication → Email/Password and create a user for yourself. Create Cloud Firestore in production mode. Add the deployed site's hostname to Firebase Authentication authorized domains if needed. In the Firestore Rules tab publish the bundled `firestore.rules`. If integrating into an existing project, merge only the `match /cyWorkTracker/{uid}` block; never replace your existing inspection-app security rules.

Register a Web App in the Firebase project and copy the Web SDK config values: API key, project ID, auth domain, app ID. Enter these in the tracker's Settings → Firebase cloud sync, together with your Firebase account email/password. Configuration is stored locally; password is not stored and authentication is in-memory only. Sign in again after refreshing or reopening. Never put a password, service-account credential, or private key in GitHub.

The Firebase modular browser SDK is loaded only when connecting. When connecting a device with existing remote data, choose **Pull cloud copy** to load it or explicitly **Upload local copy** to replace it. For a new cloud account, press **Sync now** for the first upload. After connection, subsequent local changes are automatically submitted while signed in; Firebase writes use a revision check to pause on conflicts. Another device's changes trigger a conflict warning: export any local changes first, then choose which whole copy to keep. Use one active editor at a time. Disconnecting leaves the local copy on that device. Firebase rules isolate each user ID, but browser local storage is not encrypted or login-gated; do not assume the Firebase login secures the local copy. Use a trusted device.

The V1 cloud store uses one document per user with an explicit approximate 830 KB payload cap; if the limit is reached, export backups and plan a collection-based V2 migration. Firebase sync requires a real project and network; it has not been live-tested with an account in this delivery. Test the rules and login on both devices before relying on it for production work. Core offline functionality can be used without configuring Firebase.

## Data safety

Settings → Export JSON backup is the portable backup. Keep the backup private and save it periodically. Restore replaces local data after confirmation. Clearing browser storage removes local records. The app does not send email, WhatsApp messages, upload to JobTread, or modify Firebase until you explicitly connect. Never commit your actual reports or invoices to a public GitHub repository.
