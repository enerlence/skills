# Calculadoras con baterías

Mira `advancedSolarFormConfig.calculatorType` en `public-view` (si no existe, la cuenta solo tiene
calculadora fotovoltaica). Lo configura el instalador en su SolarForm, junto con las opciones de
batería (`batteryOptions`: batería y precio instalada).

| Valor | Qué hace la calculadora |
| --- | --- |
| `solar` (o ausente) | Solo fotovoltaica. Si el kit elegido trae batería, la respuesta incluye `data.batteryStorage` (energía que devuelve, ciclos, autoconsumo con y sin batería, ahorro que aporta) |
| `solarWithBatteries` | Fotovoltaica y, en resultados, opciones de batería para elegir |
| `batteriesOnly` | Solo baterías (con o sin fotovoltaica existente) |

## Fotovoltaica con baterías (`solarWithBatteries`)

1. La estimación normal (`POST /v2/solar-form/estimates`, sin `save`) devuelve además
   `data.batteryProposal = { baseline, recommendedKey, options: [{ key, price, description, imageUrl, … }] }`:
   ahorro, retorno y autoconsumo de cada opción, y la recomendada en `recommendedKey`.
2. Píntalas como tarjetas para comparar, con la recomendada destacada y seleccionada por defecto.
3. Al enviar el lead, repite la estimación con `?save=true&email=…` y
   `"selectedBatteryOptionKey": "<key elegida>"`: el estudio se guarda con esa batería y su precio.

## Solo baterías (`batteriesOnly`)

`POST /v2/solar-form/battery-proposal` (misma clave `solar-form:write`):

```json
{
  "consumption": { "monthlySpending": 90 },
  "tariff": { "atrTariff": "2.0TD" },
  "selectedBatteryOptionKey": "b10",
  "clientDetails": { "identifier": "Ana", "surname": "López", "phoneNumber": "600000000" },
  "referenceId": "web:misolar.es"
}
```

- `consumption`: uno de `monthlySpending` (€/mes), `monthlyKwh` (12 valores), `byPeriodKwh`
  (`{ p1, p2, p3 }`) o `annualKwh`. Empieza por el gasto mensual: es lo que sabe todo el mundo.
- `tariff` es opcional (por defecto 2.0TD y los precios de referencia del instalador).
- Sin `save`: devuelve `baseline`, `options` (con `key`, `price`, ahorro, retorno…) y `recommendedKey`.
- Con `?save=true&email=…` y `selectedBatteryOptionKey`: crea el estudio de baterías (el lead).
  El guardado y las actualizaciones por API usan cero soles. El instalador confirma el desbloqueo por **1 sol** al abrir el editor web. En un guardado correcto comprueba `data.studyId` y `data.batteryStudyMetadataId`. Si falla, muestra un error de envío.
- `409 NOT_A_BATTERY_CALCULATOR` si la calculadora de la cuenta no es de solo baterías.

La lectura de la factura con IA de la calculadora oficial no está en la API: pide el gasto o el
consumo a mano.
