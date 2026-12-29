# Respuestas de ejemplo

Formas reales de la API con valores inventados. Sirven para tus datos simulados. Pueden llegar más
campos: ignora los que no uses.

## `GET /plants?limit=100`

```json
{ "data": {
  "total": 2, "offset": 0, "count": 2,
  "plants": [
    { "id": "goodwe:1a2b3c4d:PS-001", "name": "Casa Ejemplo", "provider": "goodwe", "connectionLabel": "GoodWe taller",
      "address": "Calle Ejemplo 1", "capacityKwp": 5.4, "gridConnectionDate": "2025-05-10", "openUrl": null }
  ],
  "issues": [], "freshness": { "fetchedAt": "2026-12-29T10:00:00.000Z", "ageSeconds": 40, "cached": true }
}, "requestId": "req_1" }
```

`nextOffset` sólo llega si quedan más. `capacityKwp` puede ser `0` o faltar: no es una planta sin paneles.

## `GET /plants/status?plantIds=<id>`

```json
{ "data": {
  "statuses": [
    { "plantId": "goodwe:1a2b3c4d:PS-001", "plantName": "Casa Ejemplo", "health": "healthy", "powerKw": 2.1,
      "energyTodayKwh": 8.4, "energyMonthKwh": 210.5, "energyTotalKwh": 9120.3, "openUrl": null,
      "flow": { "pvKw": 2.1, "consumptionKw": 0.9, "gridKw": 0.4, "batteryKw": -0.8, "socPct": 63, "at": null } }
  ],
  "issues": [], "freshness": { "ageSeconds": 40 },
  "unknownPlantIds": ["goodwe:1a2b3c4d:PS-999"]
}, "requestId": "req_2" }
```

`unknownPlantIds` trae los ids que la cuenta ya no reconoce. No es un error: la respuesta es `200`.

## `GET /plants/{id}/energy`

```json
{ "data": {
  "granularity": "hour", "periods": ["2026-12-29T10:00", "2026-12-29T11:00"],
  "series": {
    "pv_yield": { "unit": "kWh", "total": 3.1, "values": [1.2, 1.9] },
    "consumption": { "unit": "kWh", "values": [null, null] },
    "grid_import": { "available": false, "note": "…" }
  }
}, "requestId": "req_3" }
```

Tres casos en una respuesta: con datos, sin datos (todo `null` y sin `total`) y sin contador
(`available: false`).

## `GET /plants/{id}/devices`

```json
{ "data": {
  "plant": { "id": "goodwe:1a2b3c4d:PS-001", "name": "Casa Ejemplo", "utcOffset": "+01:00" },
  "devices": [
    { "id": "dev-1", "kind": "inverter", "name": "Inversor", "serial": "EJEMPLO0001", "model": "…" },
    { "id": "dev-2", "kind": "meter", "name": "Contador", "serial": null, "model": null }
  ]
}, "requestId": "req_4" }
```

## `GET /alarms?state=open`

```json
{ "data": {
  "alarms": [
    { "id": "alm_1", "plantId": "goodwe:1a2b3c4d:PS-001", "plantName": "Casa Ejemplo", "provider": "goodwe",
      "severity": "major", "name": "Grid overvoltage", "cause": "…", "suggestion": "…", "code": "123",
      "deviceName": "Inversor", "deviceSerial": "EJEMPLO0001", "state": "open",
      "raisedAt": "2026-12-28T12:10:00.000Z", "firstSeenAt": "2026-12-28T12:20:00.000Z", "clearedAt": null }
  ],
  "total": 1,
  "issues": [
    { "provider": "deye", "connectionId": "deye:5e6f7a8b", "label": "Deye taller", "kind": "quota",
      "code": "alarm_watch_paused", "message": "…", "retryAfterSeconds": 3600, "resumesAt": "2027-01-01T00:00:00.000Z" }
  ]
}, "requestId": "req_5" }
```

`nextCursor` sólo llega si quedan más. Las del análisis llevan `"source": "analysis"` y no tienen equipo.

## `GET /opportunities`

```json
{ "data": {
  "opportunities": [
    { "id": "alm_2", "plantId": "goodwe:1a2b3c4d:PS-001", "plantName": "Casa Ejemplo", "name": "…", "cause": "…",
      "suggestion": "…", "raisedAt": "2026-12-20T00:00:00.000Z", "source": "analysis", "category": "opportunity",
      "opportunity": { "type": "battery", "reason": "export", "recommendedKwh": 10, "annualExportKwh": 4200,
        "savingsEurYear": 151, "prices": { "buyEurKwh": 0.14, "compensationEurKwh": 0.05, "reference": true } } }
  ],
  "total": 1
}, "requestId": "req_6" }
```

## `GET /summary`

```json
{ "data": {
  "totals": { "plants": 2, "capacityKwp": 9.4, "energyTodayKwh": 12.2,
    "health": { "healthy": 1, "faulty": 0, "disconnected": 1, "unknown": 0 } },
  "sources": [ { "provider": "goodwe", "label": "GoodWe taller", "status": "active", "lastError": null, "problems": [] } ],
  "issues": []
}, "requestId": "req_7" }
```

## `GET /quotas`

```json
{ "data": { "connections": [
  { "connectionId": "deye:5e6f7a8b", "provider": "deye", "label": "Deye taller", "status": "paused", "shared": true,
    "windows": [ { "window": "…", "limit": 100000, "used": 100000, "resetsAt": "2027-01-01T00:00:00.000Z" } ],
    "pause": { "until": "2027-01-01T00:00:00.000Z", "code": "monthly", "message": "…" } }
] }, "requestId": "req_8" }
```
