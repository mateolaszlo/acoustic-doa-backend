# Postman API Showcase Guide

Ready-to-import Postman suite for demonstrating and automatically testing the Acoustic DOA Backend API across both gateways:

- **Device HTTP Gateway:** `http://localhost:3000` (`PORT_HTTP=3000`)
- **Management & Dashboard HTTPS Gateway:** `https://localhost:8443` (`PORT_HTTPS=8443`)

## Files

| File | Purpose |
|---|---|
| `Acoustic_DOA_API.postman_collection.json` | 8-folder Postman v2.1 collection with automated `pm.test()` assertions (positive + negative security/validation cases) |
| `Acoustic_DOA_Local.postman_environment.json` | Local environment pre-configured for `:3000` and `:8443` |
| `sample_batch.bin` | 76-byte binary fixture (`12B header + 3 × 20B records + 4B IEEE 802.3 CRC32`) using `CLOCK_FLAG_MONOTONIC_UPTIME` (`0x0004`) |

## Quick Setup in Postman

1. **Start the backend:** Ensure `npm run dev` (or `npm start`) is running on `PORT_HTTP=3000` and `PORT_HTTPS=8443`.
2. **Import into Postman:** Click **Import** and select both `Acoustic_DOA_API.postman_collection.json` and `Acoustic_DOA_Local.postman_environment.json`.
3. **Select the Environment:** Choose **Acoustic DOA - Local (HTTP :3000 / HTTPS :8443)** in Postman's top-right environment dropdown.
4. **Trust or skip self-signed TLS:** Because `https://localhost:8443` uses a self-signed certificate (`certs/server.cert`), either:
   - Toggle **OFF** *Settings → General → SSL certificate verification*, **or**
   - Add `certs/server.cert` under *Settings → Certificates → CA Certificates*.
5. **Check credentials:** If your `.env` overrides `DEFAULT_ADMIN_*`, `DEFAULT_VIEWER_*`, or `DEFAULT_DEVICE_API_KEY`, update those values in the imported Postman environment.
6. **Attach the binary fixture (one-time):** Open **03 - ESP32 Hardware Ingestion → POST Binary Measurement Batch (Valid CRC32)** → **Body** tab (`binary`) → click **Select File** and choose `postman/sample_batch.bin` (or set Postman's Working Directory to `acoustic-doa-backend/`).

## Running the Showcase

### Automated Full Suite (Collection Runner)
1. Click **Run** on **Acoustic DOA Backend API Showcase**.
2. **Uncheck Folder `08 - [Manual] Real-Time SSE Stream`** (SSE connections stay open indefinitely).
3. Click **Run Acoustic DOA Backend API Showcase**.
   - Folders `01`–`07` run sequentially, chain JWT tokens automatically, verify RBAC (`401`/`403`), CRC32 binary validation (`400`/`200`), Kalman tracking, spatial wrap-around zones, PTZ director config, and clean up temporary demo nodes/users before finishing.
   - Note: `/api/v1/auth/login` and `/api/v1/auth/register` are rate-limited (`AUTH_RATE_LIMIT_MAX=25` per 15 minutes). Each full run uses 4 auth calls (~6 full runs per 15-minute window).

### Live Streaming Showcase (Folder `08`)
1. Run `POST Login (Admin)` in Folder `02` so `admin_token` is populated.
2. Open **08 - [Manual] Real-Time SSE Stream → GET Live SSE Event Stream** and click **Send**.
3. While the stream is open, send `POST Binary Measurement Batch` from Folder `03` (or run `npm run simulate` in a terminal) to show live `measurement_batch` and `heartbeat` events arriving in real time.
