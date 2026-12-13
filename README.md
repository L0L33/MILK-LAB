# MILK LAB

**Your Digital Laboratory for Raw Milk Analysis**

MILK LAB is an educational web application for raw milk analysis. It brings laboratory procedures, calculations and result interpretation together in one place, for veterinary and dairy science students and laboratory users.

Live site: https://l0l33.github.io/MILK-LAB/

> MILK LAB is an educational and laboratory-support tool. It does not certify milk as safe, authentic or compliant, and it does not replace validated laboratory procedures, professional judgment or official regulatory requirements.

## Features
- Welcome screen with name entry, then a dashboard with a search bar (search by experiment name, test name or scientific term).
- 23 experiments in 6 categories. Each page shows the purpose, principle, equipment and chemicals, procedure, input fields, the calculated result, and an interpretation against a reference range.
- Reference ranges fill in automatically from the animal species, product type and selected standard. You can edit them.
- Standards page (characteristics of normal milk and specifications), References page and About page.
- Side menu, back button, responsive layout, light animations (reduced-motion friendly).
- Administrator tools (Add New Experiment, Edit Experiments, delete) protected by Firebase Authentication and Firestore security rules.

## Experiments
| Category | Experiments |
|---|---|
| Fat Determination | Gerber method, Gravimetric (Roese-Gottlieb / Soxhlet), Infrared analyzer |
| Protein Determination | Kjeldahl method, Casein determination, Formol method |
| Freezing Point | Hortvet cryoscope (% added water) |
| Acidity | Clot on boiling, Alcohol precipitation test, Titratable acidity |
| Microbiological Hygiene | Standard plate count, Methylene blue, Resazurin, CAMP, Catalase |
| Chemical Tests | Milk reaction (pH), Strip cup, California mastitis test, White side test, Chloride content, Koestler number, Casein number, Total bacterial count (Skar) |

## Project files
| File | Purpose |
|---|---|
| `index.html` | The whole website (HTML, CSS and JavaScript). Keep this name for GitHub Pages. |
| `firestore.rules` | Firestore security rules. Everyone can read, only listed administrators can write. |
| `LICENSE` | All rights reserved notice. |
| `README.md` | This file. |

## Setup
### 1. GitHub Pages
Repository Settings > Pages > Deploy from a branch > `main` / `(root)`.

### 2. Firebase (one time)
1. Authentication > Sign-in method: enable **Email/Password**.
2. Authentication > Users > Add user: email `admin@milklab.app` and a strong password. Keep the password private.
3. Authentication > Settings > Authorized domains: add `l0l33.github.io` (the domain only, no repository name).
4. Authentication > Settings > User actions: untick **Enable create (sign-up)** if the option is shown.
5. Firestore Database: create the database, then paste `firestore.rules` in the Rules tab and Publish.

Sign in from the Add or Edit page with the username `admin` (or the part before `@milklab.app`) and the password.

### Adding an administrator
Create the user in Authentication, then add the email to the list in `firestore.rules` and Publish. Remove an administrator by deleting the user and removing the email from the list.

### Opening the site locally
Administrator sign-in does not work from a local file. Open the site from its web address.

## Data
- The 23 built-in experiments and their formulas are in `index.html`.
- Experiments added by administrators, and text edits to built-in experiments, are stored in the Firestore collection `experiments`. The Edit page can reset a built-in experiment to its original text.

## Security notes
- Never commit passwords or service-account keys. The Firebase web configuration inside `index.html` is public by design. Security comes from the rules and the administrator password.
- Test the rules in the Firebase Rules Playground: reading without signing in must work, and writing without signing in must be denied.

## Known limitations
- Some method pages (Roese-Gottlieb, infrared fat and standard plate count) still contain general text and are waiting for laboratory notes.
- Reference ranges for buffalo, goat and sheep that are marked "approximate typical" are not from a standard. Confirm them against your reference.
- The user name entered on the welcome screen is kept only while the page is open.

## Copyright
Copyright (c) 2026 MOHAMED S.M. All rights reserved. See the [LICENSE](LICENSE) file. Third-party content, standards and software are excluded, as stated in the license.

Contact for permission requests: mo454mo454@gmail.com
