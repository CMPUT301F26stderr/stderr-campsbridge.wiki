Accepted UML class diagrams for Part 3. The [shared draw.io document](https://drive.google.com/file/d/18iuiRlERX8_84ta_s8cR4LOujFr72Gfo/view?usp=drive_link) is the editable source; sign in with your **`@ualberta.ca` Google account** and edit only your own package page(s).

[Package assignments and submission instructions](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/UML-Packages) · [UML notation and drawing style](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/UML-Notation).

## U1 Accounts, onboarding and session

Prepared by [by-justin](https://github.com/by-justin) for [U1 #58](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/58). Editable U1 pages are in the [shared Drive document](https://drive.google.com/file/d/18iuiRlERX8_84ta_s8cR4LOujFr72Gfo/view?usp=drive_link).

US 01.09.01 · US 01.07.03 · US 01.11.01

### A. Domain and persistence

Account identity, roles, embedded preferences/settings, profile updates, and the account repository contract. The Firestore implementation owns document access; installation-local setup and workspace selection are separate.

![U1 A: Account domain and persistence](https://raw.githubusercontent.com/wiki/CMPUT301F26stderr/stderr-campsbridge/U1-A-Domain-and-Persistence.svg)

[Open the full-size SVG](https://raw.githubusercontent.com/wiki/CMPUT301F26stderr/stderr-campsbridge/U1-A-Domain-and-Persistence.svg).

### B. UI and control

Startup, onboarding, and profile controllers with their state, drafts, and service relationships. Workspace selection never grants a role; profile edits and photo saves are explicit actions. Existing [onboarding and account illustrations](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/02-Onboarding-and-Account) provide the UI references.

![U1 B: Session, onboarding and profile control](https://raw.githubusercontent.com/wiki/CMPUT301F26stderr/stderr-campsbridge/U1-B-UI-and-Control.svg)

[Open the full-size SVG](https://raw.githubusercontent.com/wiki/CMPUT301F26stderr/stderr-campsbridge/U1-B-UI-and-Control.svg).
