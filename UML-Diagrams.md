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

Startup, onboarding, and profile controllers with their state, drafts, and service relationships. Workspace selection never grants a role; profile edits and photo saves are explicit actions. Existing [onboarding and account illustrations](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Prototypes#onboarding) provide the UI references.

![U1 B: Session, onboarding and profile control](https://raw.githubusercontent.com/wiki/CMPUT301F26stderr/stderr-campsbridge/U1-B-UI-and-Control.svg)

[Open the full-size SVG](https://raw.githubusercontent.com/wiki/CMPUT301F26stderr/stderr-campsbridge/U1-B-UI-and-Control.svg).

## U6 Notifications, Inbox and administration

Prepared by [Jixin521](https://github.com/Jixin521) and accepted for [U6 #63](https://github.com/CMPUT301F26stderr/stderr-campsbridge/issues/63). Editable pages `U6 A - Data and storage` and `U6 B - Jixin` are in the [shared Drive document](https://drive.google.com/file/d/18iuiRlERX8_84ta_s8cR4LOujFr72Gfo/view?usp=drive_link).

US 01.03.01 · US 01.03.02 · US 01.05.01 · US 01.05.02 · US 01.10.01 · US 03.04.01 · US 03.05.01 · US 03.06.01 · US 03.08.01

### A. Data and storage

Notifications contain shared immutable content and embedded subject/announcement values. Accounts own their Inbox receipts and read acknowledgements; removing a receipt does not own or delete the shared event. Subject IDs resolve independently managed records. Recorded audience results use existing delivery/receipt facts and do not prove Android alert display.

![U6 A: Notifications, Inbox receipts and persistence](https://raw.githubusercontent.com/wiki/CMPUT301F26stderr/stderr-campsbridge/U6-A-Data-and-Storage.svg)

[Open the full-size SVG](https://raw.githubusercontent.com/wiki/CMPUT301F26stderr/stderr-campsbridge/U6-A-Data-and-Storage.svg) · [Download the draw.io snapshot](https://raw.githubusercontent.com/wiki/CMPUT301F26stderr/stderr-campsbridge/U6-A-Data-and-Storage.drawio).

### B. UI and control

Inbox controllers expose presentation state and resolve event content through shared repository contracts. Only Inbox actions acknowledge read state; administrator browsing, logs and audience inspection remain read-only. The separate screen sketch shows navigation without treating screens as model classes. See the existing [Inbox](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Prototypes#inbox--conversations) and [administration illustrations](https://github.com/CMPUT301F26stderr/stderr-campsbridge/wiki/Prototypes#administration).

![U6 B: Inbox and administration screens and controllers](https://raw.githubusercontent.com/wiki/CMPUT301F26stderr/stderr-campsbridge/U6-B-UI-and-Control.svg)

[Open the full-size SVG](https://raw.githubusercontent.com/wiki/CMPUT301F26stderr/stderr-campsbridge/U6-B-UI-and-Control.svg) · [Download the draw.io snapshot](https://raw.githubusercontent.com/wiki/CMPUT301F26stderr/stderr-campsbridge/U6-B-UI-and-Control.drawio).

B9 types and operations retain their planned labels until that baseline is accepted; messaging remains Final. Diagram acceptance does not establish implementation completion. Final comparison with accepted source remains part of R1.
