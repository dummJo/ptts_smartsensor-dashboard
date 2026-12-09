# ABB Ability Condition Monitoring — API Reference

*Last updated: 2026-04-11*

> Full Swagger UI:
> - **v1 (PowerTrain):** https://api.conditionmonitoring.motion.abb.com/swagger/index.html?urls.primaryName=Cloud+Interface+for+ABB+Ability+Condition+Monitoring+for+powertrains+v1
> - **Account:** https://api.conditionmonitoring.motion.abb.com/swagger/index.html?urls.primaryName=Cloud+Interface+for+ABB+Ability+Condition+Monitoring+for+powertrains+account

---

## Base URL

```
https://api.conditionmonitoring.motion.abb.com
```

---

## Authentication

All requests require a Bearer token obtained from the auth endpoint.

### Step 1 — Get Token

```http
POST /Auth/ConnectAccount
Content-Type: application/json

{
  "Id": "<your-client-id>",
  "Secret": "<your-client-secret>"
}
```

**Response:**
```json
{
  "data": {
    "token": "eyJ...",
    "expiresIn": 3600
  },
  "success": true
}
```

### Step 2 — Use Token

```http
GET /AssetType
Authorization: Bearer <token>
```

> **API credentials will be provided by Adam.** Do not hardcode in source — use `.env`.

```env
ABB_API_BASE_URL=https://api.conditionmonitoring.motion.abb.com
ABB_CLIENT_ID=
ABB_CLIENT_SECRET=
```

---

## Asset Types

| ID | Type | Description |
|---|---|---|
| `1` | SmartSensor | Wireless bearing sensor (temperature, vibration) |
| `2` | CMD | Condition Monitoring for Drives |
| `3` | Powertrain | Full drive + motor assembly |

---

## Known Endpoints (v1)

### Asset Type

| Method | Path | Description |
|---|---|---|
| `GET` | `/AssetType` | List all asset types |
| `GET` | `/AssetType/Details?assetTypeId={id}` | Get specific asset type details |

### Authentication

| Method | Path | Description |
|---|---|---|
| `POST` | `/Auth/ConnectAccount` | Get Bearer token |

### Black Box (Drive Diagnostics)

| Method | Path | Description |
|---|---|---|
| `POST` | `/BlackBox/EnableUpload` | Enable black box upload for NETA-21 connected drives |

### Account Management

| Method | Path | Description |
|---|---|---|
| `GET` | `/Account` | Get authenticated account info |
| `DELETE` | `/Account` | Delete account |
| `PUT` | `/Account/Onboard` | Create new account org |
| `PUT` | `/Account/Client` | Create new client credentials |
| `DELETE` | `/Account/Client` | Remove client |
| `POST` | `/Account/Secret` | Update client secret |

> **Note:** Measurement, Sensor data, Alarm, and Signal endpoints exist but were truncated in the public Swagger spec. Full endpoint list will be confirmed once API key is available and live testing can begin.

---

## Expected Data Endpoints (To Confirm with API Key)

Based on ABB Ability platform architecture, the following endpoints are expected:

```
GET /Asset                          → list all monitored assets
GET /Asset/{id}                     → single asset details
GET /Asset/{id}/Measurement         → latest measurements
GET /Asset/{id}/Measurement/History → historical data (date range)
GET /Asset/{id}/Alarm               → active alarms
GET /Asset/{id}/Signal              → signal list (temp, vib, rpm, etc.)
GET /Signal/{id}/Data               → time-series data for a signal
```

---

## Measurement Parameters (ABB SmartSensor)

| Parameter | Unit | Description |
|---|---|---|
| `temperature` | °C | Bearing/winding temperature |
| `vibration_rms` | mm/s | Vibration RMS (overall) |
| `vibration_peak` | mm/s | Peak vibration |
| `speed` | RPM | Rotation speed |
| `sound_level` | dB | Acoustic emission |
| `bearing_condition` | % | Remaining useful life estimate |
| `lubrication_condition` | index | Lubrication quality index |

## Measurement Parameters (ABB PowerTrain / CMD)

| Parameter | Unit | Description |
|---|---|---|
| `motor_temperature` | °C | Motor winding temperature |
| `drive_temperature` | °C | Drive heatsink temperature |
| `output_current` | A | Motor current (RMS) |
| `output_frequency` | Hz | Drive output frequency |
| `dc_link_voltage` | V | DC bus voltage |
| `fault_code` | — | Active drive fault code |

---

## How to Use Once API Key is Ready

1. Add credentials to `.env`:
   ```
   ABB_CLIENT_ID=your-id-here
   ABB_CLIENT_SECRET=your-secret-here
   ```

2. The planned collector must refresh the token before it expires (the example response shows 3,600 seconds). No collector is implemented in this repository yet.

3. Test authentication:
   ```bash
   curl -X POST https://api.conditionmonitoring.motion.abb.com/Auth/ConnectAccount \
     -H "Content-Type: application/json" \
     -d '{"Id": "your-id", "Secret": "your-secret"}'
   ```

4. Once token confirmed, test asset list:
   ```bash
   curl https://api.conditionmonitoring.motion.abb.com/AssetType \
     -H "Authorization: Bearer <token>"
   ```

---

## Next Steps

- [ ] Receive API key from Adam
- [ ] Confirm full endpoint list via live Swagger session
- [ ] Map signal IDs to sensor parameters
- [ ] Implement token refresh in collector service
- [ ] Document RONDS SmartSensor API (separate endpoint)
