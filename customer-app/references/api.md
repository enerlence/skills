# La API que usa el servidor

Base `https://api.suntropy.ai/v2/connect/monitoring`. Cabecera `Authorization: Bearer sun_…`.
Hay una respuesta de cada ruta en `ejemplos.md`.
Respuesta: `{ data, requestId }` o `{ error: { code, message, details } }`.

| Ruta | Vista | Para qué |
| --- | --- | --- |
| `GET /plants/status?plantIds=<id>` | Cliente | Estado, energía de hoy y potencia |
| `GET /alarms?plantIds=<id>&state=open&limit=200` | Cliente | Si hay un aviso serio o un mensaje. Filtra la gravedad en tu servidor: el equipo puede escribir sobre una leve |
| `GET /plants/{id}/energy` | Cliente | Producción, consumo y red por periodos |
| `GET /plants?limit=100` | Equipo | Lista; sigue `nextOffset` hasta que falte |
| `GET /summary` | Equipo | Cuántas van bien, con avería o sin conexión |
| `GET /alarms?state=open&limit=200` | Equipo | Todas; sigue `nextCursor` |
| `GET /opportunities?state=open&undismissedOnly=true` | Equipo | Oportunidades de venta |
| `GET /plants/{id}/devices` | Alta | Números de serie |
| `GET /connections` | Alta | Marcas conectadas |
| `GET /quotas` | Diagnóstico | Qué fabricante ha cortado y hasta cuándo |

## Estado

```jsonc
{ "statuses": [{
  "plantId": "goodwe:…", "health": "healthy",       // healthy | faulty | disconnected | unknown
  "powerKw": 2.1, "energyTodayKwh": 8.4,             // cualquiera puede ser null
  "flow": { "pvKw": 2.1, "consumptionKw": 0.9, "gridKw": 0.4, "batteryKw": -0.8, "socPct": 63, "at": null }
}], "issues": [], "freshness": { "ageSeconds": 40 } }
```

- `gridKw` positivo **exporta**; `batteryKw` positivo **descarga**.
- `flow` puede faltar o ser `null`: enseña entonces la energía de hoy.
- **Con `disconnected` no enseñes `flow`**: algunas marcas repiten la última potencia que tuvieron.
- `stale: true` quiere decir que la última lectura tiene más de una hora. De noche es normal.
- `unknownPlantIds`: ids que la cuenta ya no reconoce. Avisa al equipo, no al cliente.
- En `/summary`, los recuentos están en `totals.health`.

## Energía

`GET /plants/{id}/energy?granularity=day&from=2026-12-01&to=2026-12-29&metrics=pv_yield,consumption,grid_import,grid_export,self_sufficiency`

Pide **todas las métricas en una llamada**. Llega `periods` una vez y `series.<métrica>` con `unit`,
`total` y `values` alineados. `self_sufficiency` trae `overall` en vez de `total`.

| Vista | `granularity` | Desde |
| --- | --- | --- |
| Hoy | `hour` | hoy |
| Este mes | `day` | día 1 |
| Este año | `month` | 1 de enero |

- Las fechas son las de la planta. Calcula «hoy» con su zona horaria, no con la del servidor.
- Sin datos, `values` viene vacío o con `null` y `total` no aparece. **Decide por `values`**: sin ningún
  número, es «sin datos», nunca cero.
- `available: false` con `note`: esa planta no mide eso. No lo vuelvas a pedir.
- `plant.metering.consumption` (Enphase): `measured`, `meter_disabled` o `no_meter`.
- Huawei no da el consumo de hoy por horas. Sí lo da por días.
- Máximo 744 periodos por respuesta y 2.232 valores entre todas las métricas.

## Ahorro estimado

```
(consumo − compra a la red) × precio de compra + vertido × precio de venta
```

Con los precios de cada cliente. Suma sólo los periodos que tienen los tres datos y, si falta alguno,
di que el total está incompleto. Si el resultado es negativo, enseña cero: recorta el total, no cada hora. Es una estimación: no aplica
impuestos, potencia ni el tope mensual de la compensación en España. Escribe «estimado» al lado.
