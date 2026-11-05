# Fieldhouse — Chandigarh College Sports League

A responsive, local-first demonstration project for a college sports league management platform.

## Requirements
- Node.js 20.19+ or 22.12+
- npm
- Internet access for OpenStreetMap tiles and Google Fonts (the app itself runs locally)

## Run locally
```bash
npm install
npm run dev
```
Open the local URL printed by Vite, usually http://localhost:5173.

## Production build
```bash
npm run build
npm run preview
```

## Demo roles
Use the role selector at the top of the sidebar to switch between:
- League management
- College athletics department
- Student / fan

No account or API key is required for this local demonstration.

## Working features
- Role-specific navigation and dashboards
- Chandigarh institution directory with map coordinates and OpenStreetMap links
- Interactive Leaflet map showing scheduled demo fixtures
- Create and delete fixtures
- Register and delete athlete records
- Create training sessions
- Merchandise product listing and local basket acknowledgement
- Local ticket reservation records
- Rule-based fixture conflict review
- Browser-local persistence using localStorage
- Responsive layout for desktop and mobile screens

## Important limitations — read before presenting
This is a functional local prototype, not a production multi-user service.
- Records are stored in the current browser's localStorage. They are not centralized, synchronized, backed up or shared between users.
- The role selector is a demonstration control, not authentication or authorization. Do not use real personal data.
- Fixture dates, match pairings, athlete names, product listings and reservations are illustrative demo records. They are not official league schedules, actual participants, real inventory or real ticket sales.
- The colleges are real institutions, but their inclusion does not imply consent, league participation or endorsement.
- The media page records a selected filename locally. It does not upload video bytes to a server or make the video available to other users.
- Merchandise basket actions do not create orders or collect payment.
- Ticket reservations are local records only. There is no seat inventory, venue capacity enforcement, payment or ticket issuance.
- The scheduling assistant is deterministic rule-based conflict checking, not a connected LLM or autonomous agent.
- The data activity page is a local record inventory, not a data lake.
- No WhatsApp, phone, laptop, investor or fundraising integration is implemented.
- The map requires internet access to load OpenStreetMap tiles.

## Before any real deployment
Implement server-side authentication, database persistence, row-level access policies, secure object storage, audit trails, input validation, rate limiting, backups, monitoring, privacy notices, consent workflows and tests. Obtain permission before representing any institution as a league participant. Verify institutional addresses and match venues. Do not claim the demo is Play Store-ready or production-ready.

## Data reset
Use **Reset demo data** in the sidebar to clear this application's localStorage records and reload the seeded demo dataset.

## Confidentiality
Keep this assignment private. Do not publish the repository, screenshots, deployment, or derived materials without the assignment owner's written permission.
