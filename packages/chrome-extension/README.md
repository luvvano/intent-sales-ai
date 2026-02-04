# Chrome Extension

Browser extension for LinkedIn and email integration.

## Features

### LinkedIn Helper
- One-click prospect capture from profiles
- Signal overlay showing intent indicators
- Quick add to sequence
- AI message generation in-context

### Email Helper
- Gmail/Outlook integration
- Template insertion
- Tracking pixel injection
- Activity logging to CRM

## Tech Stack

- **Manifest V3** — Chrome extension platform
- **React** — UI components
- **TypeScript** — Type safety
- **Tailwind CSS** — Styling
- **Vite** — Build tool

## Getting Started

```bash
# Install dependencies
pnpm install

# Start dev mode
pnpm dev

# Build for production
pnpm build

# Package for Chrome Web Store
pnpm package
```

## Project Structure

```
src/
├── background/     # Service worker
├── content/        # Content scripts
│   ├── linkedin/   # LinkedIn integration
│   └── gmail/      # Gmail integration
├── popup/          # Extension popup
├── options/        # Settings page
├── components/     # Shared components
└── lib/            # Utilities
```

## Loading in Chrome

1. Build the extension: `pnpm build`
2. Open `chrome://extensions`
3. Enable "Developer mode"
4. Click "Load unpacked"
5. Select the `dist` folder

## Permissions

```json
{
  "permissions": [
    "storage",
    "activeTab",
    "cookies"
  ],
  "host_permissions": [
    "https://www.linkedin.com/*",
    "https://mail.google.com/*",
    "https://outlook.office.com/*"
  ]
}
```
