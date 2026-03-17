# Wix Contact Sync HubSpot Project

## Overview
This project integrates Wix and HubSpot, enabling synchronization of contact data between the two platforms. It is designed to run as a HubSpot app, leveraging HubSpot's extension and webhook capabilities.

## Project Structure
- `hubspot.config.yml`: HubSpot app configuration file.
- `package.json`: Project dependencies and scripts.
- `wix-contact-sync/`: Main module directory
  - `hsproject.json`: HubSpot project metadata.
  - `README.md`: Module-specific documentation.
  - `src/app/`: Application source files
    - `local.json.sample`: Sample local configuration.
    - `public-app.json`: Public app configuration for HubSpot.
    - `extensions/`: HubSpot UI extensions
      - `example-card.json`: Example extension configuration.
      - `ExampleCard.jsx`: Example React component for extension.
      - `package.json`: Extension dependencies.
      - `assets/`: Static assets for extensions.
    - `webhooks/`: Webhook definitions
      - `webhooks.json`: Webhook configuration for HubSpot events.

## Features
- **Contact Synchronization**: Syncs contacts between Wix and HubSpot.
- **HubSpot Extensions**: Custom UI cards and components for HubSpot CRM.
- **Webhooks**: Handles HubSpot events for real-time updates.

## Setup
1. Clone the repository:
   ```bash
   git clone <repo-url>
   cd hubspot-project
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Configure HubSpot app:
   - Update `hubspot.config.yml` and `public-app.json` with your app credentials.
   - Copy `local.json.sample` to `local.json` and fill in your local settings.
4. Deploy or run locally as needed.

## Usage
- Extensions are defined in `src/app/extensions/` and can be customized for your HubSpot CRM.
- Webhooks are managed in `src/app/webhooks/webhooks.json`.
- Refer to `wix-contact-sync/README.md` for module-specific instructions.

