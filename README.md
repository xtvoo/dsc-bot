# Roblox Shirt Ownership Checker Discord Bot

A Discord.js v14 bot that checks if a Roblox user owns a specific shirt using the Roblox Inventory API. Includes robust error handling, optional asset details (name & thumbnail), and is ready for hosting on platforms like Discloud, Heroku, Replit, or a VPS.

## Features
- Slash command `/check userid:<int> shirtid:<int>`
- Uses Roblox Inventory API to verify ownership
- Optional asset details (name and thumbnail) using Catalog and Thumbnails APIs
- Input validation, retry/backoff on rate limits, and user-friendly errors
- Environment variables via `.env` (dotenv)
- Command registration script (global or per-guild)
- Discloud-ready configuration

---

## Prerequisites
- Node.js 18+ (Discord.js v14 compatible)
- A Discord Bot Token and Application Client ID
- (Optional) A testing Guild ID for faster command registration
- (Optional) roproxy domains if you face Roblox API rate limits

---

## Setup

1) Clone and install:
```bash
npm install
```

2) Configure environment:
- Copy `.env.example` to `.env` and fill in values:
  - `DISCORD_TOKEN`, `DISCORD_CLIENT_ID`
  - Optionally `DISCORD_GUILD_ID` to register to a single test server
  - Optional Roblox base URLs (switch to roproxy if needed)
  - `SHOW_ASSET_DETAILS=true` to include asset name and thumbnail

3) Register slash commands:
- For a single guild (fast updates):
```bash
# Ensure DISCORD_GUILD_ID is set in .env
npm run register
```

- For global registration (slower propagation, up to 1 hour):
```bash
# Remove or unset DISCORD_GUILD_ID in .env
npm run register
```

4) Run the bot locally:
```bash
npm start
```

Invite your bot to your server and use:
```
/check userid:123456 shirtid:987654321
```

---

## Environment Variables

See `.env.example` for all options.

- Discord:
  - `DISCORD_TOKEN` - Your bot token
  - `DISCORD_CLIENT_ID` - Application ID
  - `DISCORD_GUILD_ID` - Optional; register commands to a single guild

- Roblox:
  - `ROBLOX_INVENTORY_BASE_URL` - Default: https://inventory.roblox.com
  - `ROBLOX_CATALOG_BASE_URL` - Default: https://catalog.roblox.com
  - `ROBLOX_THUMBNAIL_BASE_URL` - Default: https://thumbnails.roblox.com
  - Swap the domains to `*.roproxy.com` if you encounter rate limiting (e.g., `https://inventory.roproxy.com`).

- Behavior:
  - `SHOW_ASSET_DETAILS=true|false` - Include asset name and thumbnail
  - `HTTP_TIMEOUT_MS` - Default 10000
  - `MAX_RETRIES` - Default 2 (retries on 429/503/transient network errors)

---

## Error Handling

- Validates that `userid` and `shirtid` are positive integers
- Handles private inventories (403), invalid IDs (400/404), rate limits (429), and network timeouts
- Retries with exponential backoff for transient errors
- Provides clear response messages to users

---

## Notes on Roblox API and Rate Limits

- The Inventory API endpoint used:
  - `GET /v1/users/{userId}/items/Asset/{assetId}`
- If a user's inventory is private (403), ownership cannot be verified
- You can reduce rate-limit issues by switching to roproxy domains:
  - `https://inventory.roproxy.com`, `https://catalog.roproxy.com`, `https://thumbnails.roproxy.com`
- Always comply with Roblox API Terms of Service

---

## Discloud Hosting

This repo includes a `discloud.config` and `.discloudignore` preconfigured for Discloud.

1) Install Discloud CLI and login (refer to Discloud docs).
2) Ensure `.env` is NOT uploaded. Use Discloud environment variables/secrets instead.
   - Example (CLI): `discloud app env set DISCORD_TOKEN=...`
   - Set all required environment variables via the panel or CLI.
3) Deploy:
```bash
discloud app create
# or update:
discloud app upload
```
Discloud will run `npm install` and `node index.js`.

Adjust RAM and metadata in `discloud.config` based on your plan.

---

## Heroku / Replit / VPS

- Heroku:
  - Set environment variables in dashboard
  - Use a `Procfile` (e.g., `worker: node index.js`) if preferred
- Replit:
  - Add environment variables in the Secrets tab
  - Ensure a `start` command is configured
- VPS:
  - Use `pm2` or a systemd service to keep the bot running

---

## Optional Enhancements
- Show who the shirt is created by (additional Catalog API call)
- Cache results to reduce API calls
- Add command rate-limiting per user to avoid abuse
- Localize response messages

---

## Security
- Never commit your `.env` or tokens
- `.discloudignore` prevents `.env` from being uploaded
- Use the Discord permissions system and least-privilege bot scopes

---