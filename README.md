# MILK LAB

Raw milk analysis and dairy laboratory educational web application (single-page site).

## Files
- `index.html` : the whole website (HTML, CSS and JavaScript). Keep this exact name for GitHub Pages.
- `firestore.rules` : the Firestore security rules. Paste them in Firebase Console > Firestore Database > Rules, then Publish.

## One-time Firebase setup
1. Authentication > Sign-in method: enable **Email/Password**.
2. Authentication > Users > Add user: email `admin@milklab.app` and a strong password (keep it private).
3. Authentication > Settings > Authorized domains: add `YOUR-NAME.github.io`.
4. Authentication > Settings > User actions: untick **Enable create (sign-up)** if the option is shown.
5. Firestore Database: create the database, then publish `firestore.rules`.

Administrators sign in with the username `admin` (or the part before `@milklab.app`) and their password.
To add an administrator: create the user in Authentication and add the email to the list in `firestore.rules`.

## GitHub Pages
Repository Settings > Pages > Deploy from a branch > `main` / `(root)`.
Site address: `https://YOUR-NAME.github.io/REPOSITORY-NAME/`

## Notes
- Never commit passwords or service-account keys. The Firebase web config inside `index.html` is public by design; security comes from the rules.
- Built-in experiments live in the code. Experiments added and text edits made by administrators are stored in the Firestore collection `experiments`.
- Educational tool only. It does not replace validated laboratory methods or official regulations.
