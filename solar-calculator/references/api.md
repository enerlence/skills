# Contrato de la API para la calculadora

Base: `https://api.suntropy.ai`. Cabecera `Authorization: Bearer sun_…` (desde el servidor).
Respuestas: éxito `{ data, requestId }`; error `{ error: { code, message, details? }, requestId }`.
Validación estricta: un campo que no está en la lista da `400 UNKNOWN_FIELD`. No copies cuerpos de
otras calculadoras.

## 1. `GET /v2/settings/solar-form/public-view`

Configuración de la calculadora de la cuenta. `404` si la cuenta no tiene SolarForm
(→ `preparar-cuenta.md`). **Cachéala en el servidor** y **no la reenvíes entera al navegador**:
contiene campos internos (correo de notificaciones, scripts de seguimiento). Extrae solo lo que use
el formulario (ver `formulario.md`) y **nunca ejecutes** sus scripts (`onAddressButtonClick`,
`onSendButtonClick`, `customTrackingHTML`).

## 2. `POST /v2/solar-form/estimates` (el que debes usar)

Query: solo `save` (`true`/`false`) y `email`. Cualquier otro parámetro da `400`.

### Cuerpo

| Campo | Valor | Notas |
| --- | --- | --- |
| `center` | `{ "lat": 37.38, "lng": -5.98 }` | **Obligatorio** |
| `locationMode` | `"locationOnly"` | **Obligatorio**. Usa siempre este valor (`fullSurface` exige dibujar superficies) |
| `consumptionMode` | `"consumptionPatterns"` | **Obligatorio**. Los otros valores del enum no calculan por la v2 |
| `consumptionQuantityIntroductionMode` | `"monthlySpending"` (€/mes) o `"monthlyConsumption"` (kWh/mes) | **Mándalo siempre**: si falta, el consumo vale 0 sin error |
| `consumptionQuantity` | número > 0 | **MENSUAL**, en € o kWh según el campo anterior. Nunca el anual |
| `selectedConsumptionPattern` | `Domestic`, `Balance`, `Nightly`, `Morning`, `Afternoon`, `Commercial` | `Community` y `REE` no se admiten. En España `Domestic` → 2.0TD; el resto → 3.0TD |
| `market` | `es`, `pt`, `it`, `fr`, `de`, `co`, `mx` (minúsculas) | País de la dirección. Por defecto `es` |
| `completeAddress` | componentes de dirección **en formato Google snake_case** | Muy recomendable: de aquí sale la provincia y la zona solar. Ver abajo |
| `clientDetails` | `{ identifier, surname, email, phoneNumber, phonePrefix, … }` | `identifier` es el nombre. Sin él, el lead se guarda como «undefined» |
| `customFieldsValues` | `{ "<group.apiName \| otros>": { "<field.apiName>": valor } }` | Los campos personalizados de `public-view`. El servidor no valida los obligatorios: valídalos tú |
| `surfaces` | `[{ surfaceId, area, polygonPath, inclination, orientation, panelPosition }]` | Solo si la web pregunta el tipo de tejado (ver abajo) |
| `kitCategory` | `{ "idKitCategory": 12 }` | Opcional; por defecto la categoría por defecto de la calculadora |
| `contractedPower` | `{ "p1": 4.6, "p2": 4.6 }` (kW) | Opcional |
| `comments`, `referenceId` | texto | Se guardan en el estudio. Pon en `referenceId` algo que identifique la web (p. ej. `web:<dominio>`) |

Hay otros campos admitidos que el servidor ignora o recalcula (`atrTariff`, `energyPrices`, …): no los mandes.

### Cuerpo probado en dev con una cuenta configurada en España («dirección + gasto mensual»)

```json
{
  "center": { "lat": 37.3891, "lng": -5.9845 },
  "locationMode": "locationOnly",
  "consumptionMode": "consumptionPatterns",
  "selectedConsumptionPattern": "Domestic",
  "consumptionQuantityIntroductionMode": "monthlySpending",
  "consumptionQuantity": 90,
  "market": "es",
  "completeAddress": [
    { "long_name": "Calle Sierpes", "short_name": "C. Sierpes", "types": ["route"] },
    { "long_name": "12", "short_name": "12", "types": ["street_number"] },
    { "long_name": "Sevilla", "short_name": "Sevilla", "types": ["locality", "political"] },
    { "long_name": "Sevilla", "short_name": "SE", "types": ["administrative_area_level_2", "political"] },
    { "long_name": "España", "short_name": "ES", "types": ["country", "political"] },
    { "long_name": "41004", "short_name": "41004", "types": ["postal_code"] }
  ]
}
```

### Tipo de tejado

Sin `surfaces` se calcula sobre cubierta plana. Si la configuración pide inclinación/orientación,
manda una superficie ficticia grande (para que no limite el kit):

```json
"surfaces": [{ "surfaceId": "s1", "area": 1000000, "polygonPath": [{ "lat": 37.3891, "lng": -5.9845 }],
               "inclination": 15, "orientation": 0, "panelPosition": "horizontal" }]
```

`inclination` en grados (plano 0, inclinado `inclinedRoofInclination` o 15, muy inclinado 30);
`orientation` en grados respecto al sur (0 = sur).

### Dirección → `center` y `completeAddress`

Dos opciones:
- **Google Places Autocomplete en el navegador** (si la web ya tiene clave de Google Maps):
  `center = place.geometry.location`, `completeAddress = place.address_components` (ya viene en snake_case).
- **`GET /v2/reference/geocode?address=…&country=es`** desde el servidor (necesita añadir
  `reference:read` a la clave y cuesta una petición). Devuelve los componentes en **camelCase**
  (`longName`, `shortName`): **conviértelos** a `long_name`, `short_name`, `types`. Si no, la provincia
  no se reconoce, sin error, y la zona solar sale mal (grave en Canarias y Baleares).

El tipo principal de cada componente debe ir primero en `types`.

## 3. `save=true`: guardar el lead

La misma llamada con `?save=true&email=<correo>`:
- crea un estudio solar en Suntropy marcado como lead de SolarForm (ese estudio **es** el lead);
- el estudio fotovoltaico se crea con cero soles y se puede consultar y actualizar por API. Para editarlo en la aplicación, el usuario confirma el desbloqueo por **1 sol** una sola vez por estudio para toda la cuenta;
- envía los correos configurados (aviso al instalador; al cliente, el enlace a su propuesta o la
  confirmación), **solo si el email va en la query**.

Reglas:
- **Una sola vez por lead.** No es idempotente: repetir crea otro estudio y puede volver a activar las notificaciones.
- Manda `email` solo junto con `save=true` (sin guardar, la API no envía ningún correo).
- Si el lead no se puede guardar, trata la respuesta de error (por ejemplo `422 LEAD_NOT_SAVED`) como un envío fallido. Muestra la vía
  de contacto alternativa y avisa al instalador. Con éxito, `data.solarStudyMetadataId` trae el id.
- Si viene `data.shareableUrl`, enséñala («Ver tu propuesta»).
- El lead dispara el evento «nuevo SolarForm»: los webhooks y automatizaciones del instalador (su CRM)
  lo reciben como los de su calculadora oficial.

## 4. Respuesta: qué mostrar

`data` es el estudio calculado (pesado: lleva curvas horarias de un año). **En el servidor, reduce la
respuesta** a lo que pinta el formulario antes de mandarla al navegador.

| Dato | Cálculo | Unidad |
| --- | --- | --- |
| Paneles | `solarKit.panelNumber` | uds. |
| Potencia | `solarKit.panelNumber × solarKit.kitSolarPanel.peakPower / 1000` | kWp (`peakPower` del panel va en W) |
| Producción anual | `results.totalProduction` | kWh/año |
| Autoconsumo | `(totalProduction − results.totalExcesses) / totalProduction × 100` | % |
| Cobertura | `results.totalConsumptionCoverage` | % |
| Ahorro anual | `results.totalSavings + (economicResults.excessesCompensation ?? 0)`; con batería, `batteriesResults.totalSavings` | €/año |
| Precio final | `pricing.finalPrice` (margen, impuestos y descuentos ya aplicados) | € |
| Retorno | `pricing.finalPrice` / ahorro anual | años |
| Ahorro en la vida útil | Σ `economicResults.yearlyEconomicBalance[].savings` | € |
| Kit | `solarKit.identifier`, `solarKit.imageUrl` | |

**El precio:** usa `data.pricing` (`finalPrice`, `priceBeforeDiscounts`, `discounts`,
`taxesIncluded`, `taxesPercentage`, `peakPowerKwp`): es el mismo precio que enseña la calculadora
oficial. **No** uses `economicResults.totalCost`, que no lleva margen ni impuestos. Si
`taxesIncluded` es `false`, di «+ IVA». Si `hideFinalProjectPrice` está activo en `public-view`, no
muestres precio.

**Gráfico mensual (opcional):** `consumption`, `surfaces[].production`, `results.excessesCurve`
son curvas horarias `{ days: [{ date, valuesList: { "1": kWh, …, "24": kWh } }] }`: agrúpalas por
mes en el servidor.

## 5. `POST /v2/solar-form/estimates/simple` (solo para casos muy simples)

Cuerpo: `region`, `subRegion` (nombres del servicio de periodos, `GET /v2/reference/regions`),
`consumptionQuantity`, `consumptionQuantityIntroductionMode`, `selectedConsumptionPattern`,
`roofType` (`flat`, `inclined`, `veryInclined`). **Calcula siempre como España**, no admite datos
de contacto ni campos personalizados y guarda leads sin nombre. **Para una calculadora con lead,
usa `/estimates`.**
