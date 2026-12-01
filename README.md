# Shuttle Split

A phone app (PWA) for splitting badminton shuttle costs in doubles. Each shuttle is shared by 4 players, so each owes ¼ shuttle; a box of 10 is paid for by one player (the buyer), and everyone else pays the buyer back.

- No sign-in. Anyone with the link can view and add data.
- Installable: open the link, then "Add to Home Screen" (iPhone: Share > Add to Home Screen; Android Chrome: menu > Install app).
- Works with a weak signal at the court: changes are saved on the phone and sync when it's back online.
- Data lives in a Firebase Firestore database (free plan).

## Files
| File | What it is |
|---|---|
| `index.html` | The app: Dashboard, Log, Payments, Setup |
| `db.js` | Connects the app to Firestore |
| `config.js` | Your Firebase settings (paste them here) |
| `firestore.rules` | Database rules to paste into the Firebase console |
| `manifest.webmanifest`, `sw.js`, `icons/` | What makes it installable and work offline |

## One-time setup
1. **Firebase** (free, no card needed)
   1. Go to https://console.firebase.google.com and click **Create a project**. Name it e.g. `shuttle-split`. Turn Google Analytics off.
   2. Left menu: **Build > Firestore Database > Create database**. Pick location **asia-south1 (Mumbai)** (or the closest to you), start in **production mode**.
   3. Open the **Rules** tab, replace everything with the contents of `firestore.rules`, and click **Publish**.
   4. Click the gear icon > **Project settings**. Under **Your apps**, click the web icon `</>`, give it a nickname, leave Hosting unticked, and click **Register app**.
   5. Copy the `firebaseConfig = { ... }` block it shows into `config.js`.
2. **Hosting on GitHub Pages** (free)
   1. Put these files in a public GitHub repository.
   2. Repository **Settings > Pages**: Source **Deploy from a branch**, branch `main`, folder `/ (root)`.
   3. The app will be at `https://<your-username>.github.io/<repo-name>/`.
3. **Load existing data**: open the app, go to **Setup > Backup > Load backup file**, and pick the backup `.json` file.

## Good to know
- "No restrictions" means anyone who has the link can change or delete data. Keep the link within the group, and use **Setup > Backup > Save backup file** now and then.
- The Firebase settings in `config.js` are meant to be public; the rules decide what can be written.

**Moved (2026-12-01):** this app now lives at https://3apes.club/shuttle/ (source: dckumar/3apes-home, folder `shuttle/`), so one sign-in covers every club app. This repo only serves a redirect for old links and home-screen icons.
