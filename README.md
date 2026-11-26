# CASO Wine Cooler — Home Assistant Integration

[![hacs_badge](https://img.shields.io/badge/HACS-Default-blue.svg)](https://github.com/hacs/integration)

> **Disclaimer:** This integration was generated with the assistance of AI (Claude by Anthropic). Use at your own risk.

Integrates CASO coolers into Home Assistant via the [CASO Smart Kitchen API](https://publickitchenapi.casoapp.com/swagger/index.html). Supports both **wine coolers** (one or two zones) and the smaller **BBQ cooler**; the device type is detected automatically during setup.

## Features

**Wine cooler:**
- Current temperature per zone (sensor)
- Target temperature per zone (sensor)
- Interior light control — all zones at once or individually (light)
- Power state per zone (binary sensor)
- Automatic single-zone / two-zone detection

**BBQ cooler:**
- Current temperature (sensor)
- Light control (light)
- Power state (binary sensor)

Both also expose the last device report timestamp (sensor).

> **Note:** The CASO API does not provide a temperature set endpoint. Target temperature is read-only.

## Installation

### Requirements

- [HACS](https://hacs.xyz) installed
- A CASO API key — get one at [casoapp.com/apikey](https://www.casoapp.com/apikey)

### Install via HACS

This integration is in the default HACS store:

1. Open **HACS** and search for **CASO Wine Cooler**.
2. Select it, click **Download**, and restart Home Assistant.

<details>
<summary>Not listed yet? Add it as a custom repository</summary>

The default store can take a little while to sync. In the meantime:

1. **HACS → ⋮ → Custom repositories**
2. URL: `https://github.com/skolodziej/ha-caso_winecooler`
3. Category: **Integration** → **Add**
4. Download **CASO Wine Cooler** and restart Home Assistant

</details>

### Setup

1. **Settings → Integrations → + Add → CASO Wine Cooler**
2. Enter your API key
3. Select your device
4. Optionally adjust the polling interval (default: 600 s / 10 min)

## Updating

1. **HACS → Integrations → CASO Wine Cooler → Update**
2. Restart Home Assistant

## Rate limiting

The CASO API has an undocumented rate limit and throttles bursts aggressively. The integration enforces a minimum of 15 seconds between requests and defaults to polling every 10 minutes. Light commands consume one request but update state immediately from the API response without an additional poll.

If the API briefly returns `429 (rate limit exceeded)` — most likely while adding the integration, when several requests happen close together — the integration automatically retries with a short backoff, so setup resolves on its own without any error to act on.

If the API key is rejected (HTTP 401), Home Assistant prompts you to re-enter it via the built-in re-authentication flow.
