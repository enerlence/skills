---
name: billing-comparison
description: "API pública de comparativas de facturación de Suntropy (servicio billing). Úsala para comparar la factura actual de luz o gas de un cliente contra las tarifas de una o varias comercializadoras, calcular el ahorro, guardar la comparativa y generar el enlace público de la propuesta."
---

# Comparativas de facturación — API pública de Suntropy (billing)

El servicio `billing` expone una API pública pensada para agentes: con **una sola llamada** evalúa la
factura actual del cliente contra N tarifas de comercializadoras y devuelve el ahorro de cada una,
opcionalmente persistida y con enlace público a la propuesta.

Ruta base del servicio: `<server>/billing/api`.

## Cuándo usar esta skill

- "Compara la factura de este cliente con las tarifas de X"
- "¿Cuánto ahorraría este cliente cambiándose de comercializadora?"
- "Genera una propuesta comparativa de luz/gas y pásame el enlace"

No la uses para estudios solares (eso es la CLI `suntropy studies`), ni para dar de alta tarifas o
comercializadoras en el CRM (eso es `energy-crm`, aquí sólo se leen).

## Autenticación y entornos

Todos los endpoints requieren un JWT de Suntropy en la cabecera `Authorization`:

```
Authorization: Bearer <jwt>
```

Sin cabecera devuelve `401`. El token aporta `clientUID`, `userUID` y `role`; la comparativa se
guarda siempre bajo el `clientUID` del token.

| Entorno | Base URL |
|---|---|
| prod | `https://api.enerlence.com` |
| dev | `https://api-dev.suntropy.domain.eu.axebow.cloud` |

Si el usuario tiene la CLI configurada, el token está en `~/.suntropy/config.json`
(`profiles.<perfil>.token`).

## Flujo de trabajo

1. Reunir los datos de la factura actual del cliente (consumo por periodo, precios, potencia, impuestos).
2. Resolver los IDs que hacen falta: tarifa ATR, zona geográfica, comercializadoras y tarifas a comparar.
3. Lanzar `POST /billing/api/quick-comparison/{electricity|gas}`.
4. Interpretar el resultado y, si el usuario lo pide, persistir + generar el enlace público.

### Paso 1 — Datos de referencia (servicio `periods`, sin auth)

```bash
# Tarifas ATR de electricidad — el campo `nombre` es lo que va en atrTariffName
curl -s "$SERVER/periods/tarifas-atr"
# -> [{"idTarifaATR":13,"nombre":"2.0TD","periods":3,"powerPeriods":2,...}, ...]

# Tarifas ATR de gas — aquí el campo es `name`
curl -s "$SERVER/periods/tarifas-atr/gas"
# -> [{"gasTariffId":1,"name":"1.1",...}, ... "3.1", "TUR1", "RL01" ...]

# Zonas geográficas
curl -s "$SERVER/periods/zonas"
# -> [{"idZona":1,"nombre":"Peninsula"},{"idZona":2,"nombre":"Canarias"},{"idZona":3,"nombre":"Baleares"},
#     {"idZona":4,"nombre":"Ceuta"},{"idZona":5,"nombre":"Melilla"}]
```

Tarifas ATR de electricidad más habituales: `2.0TD` (3 periodos de energía, 2 de potencia,
residencial), `3.0TD` y `6.1TD` (6 y 6, comercial/industrial).

### Paso 2 — Comercializadoras y tarifas (servicio `energy-crm`, requiere auth)

```bash
# Comercializadoras del tenant
curl -s -H "Authorization: Bearer $TOKEN" "$SERVER/energy-crm/energyMarketer"
# -> [{"idEnergyMarketer":687,"name":"Naturgy",...}]

# Comercializadoras con sus tarifas
curl -s -H "Authorization: Bearer $TOKEN" \
  "$SERVER/energy-crm/energyMarketer?withTariffs=true&utilityType=electricity"

# Comercializadoras con tarifas y precios ya filtrados por tarifa ATR
curl -s -H "Authorization: Bearer $TOKEN" \
  "$SERVER/energy-crm/energyMarketer/electricity/withTariffsAndATRPriceFilter?atrTariff=2.0TD&omitDisabled=true"
# variante gas: /energy-crm/energyMarketer/gas/withTariffsAndATRPriceFilter?atrTariff=3.1&omitDisabled=true

# Tarifas de una comercializadora concreta
curl -s -H "Authorization: Bearer $TOKEN" \
  "$SERVER/energy-crm/energyMarketer/tariffs?energyMarketerId=687&utilityType=electricity"

# Detalle de una tarifa con precios
curl -s -H "Authorization: Bearer $TOKEN" \
  "$SERVER/energy-crm/energyMarketer/tariffs/123?relations=energyPrices&relations=powerPrices&includeInactive=false&atrTariff=2.0TD"
```

No hace falta traer los precios: basta con pasar `idEnergyMarketer` (y opcionalmente `idTariff`) a
la comparativa; billing resuelve los precios contra `energy-crm` por su cuenta usando el
`atrTariffName` de la petición.

### Paso 3 — Lanzar la comparativa

```
POST /billing/api/quick-comparison/{utilityType}          utilityType = electricity | gas
POST /billing/api/quick-comparison/summary/{utilityType}  alias con summary=true forzado
```

Parámetros de query:

| Parámetro | Valores | Default | Efecto |
|---|---|---|---|
| `maxTariffs` | entero | `10` | Máximo de tarifas devueltas, ordenadas por ahorro descendente |
| `persist` | `true`/`false` | `false` | Guarda la comparativa en MongoDB y devuelve el `_id` |
| `summary` | `true`/`false` | `false` | Respuesta reducida y con diccionario `description` |
| `createShareable` | `true`/`false` | `false` | Genera el enlace público. **Sólo con `persist=true` y sólo en electricidad** |

#### Cuerpo — electricidad

```jsonc
{
  // --- obligatorios ---
  "atrTariffName": "2.0TD",                 // `nombre` de /periods/tarifas-atr
  "startDate": "2025-01-01",                // YYYY-MM-DD, inicio del periodo facturado
  "endDate": "2025-12-31",                  // YYYY-MM-DD, fin del periodo facturado
  "periodConsumptionDictionary": {          // consumo acumulado por periodo, en kWh
    "p1": 2000, "p2": 1500, "p3": 1500
  },
  "initialTariffData": {                    // la factura actual del cliente
    "energyPrices":    { "p1": 0.18, "p2": 0.15, "p3": 0.11 },   // €/kWh
    "powerPrices":     { "p1": 0.11, "p2": 0.03 },               // €/kW·día
    "contractedPower": { "p1": 5.5,  "p2": 5.5 },                // kW
    "economicFields": {
      "ivaPercentage": 21,                  // obligatorio
      "electricTaxPercentage": 5.11,        // obligatorio, % impuesto eléctrico
      "reactiveEnergyCost": 0,              // € del periodo
      "devicesRentalCost": 12,              // € alquiler de equipos del periodo
      "includeDevicesRentalCostOnTaxes": true,
      "shouldIncludeOtherCostInProposal": false,
      "gasMaxAddedCost": 0                  // € extra (dual luz+gas), opcional
    },
    // descuentos opcionales, siempre en % (ver gotchas)
    "energyDiscount": { "value": 5, "magnitude": "percentage" },
    "powerDiscount":  { "value": 0, "magnitude": "percentage" }
  },
  "includedTariffs": [                      // qué se compara; `tariffs` debe existir aunque sea []
    { "energyMarketer": { "idEnergyMarketer": 687 }, "tariffs": [] },               // todas sus tarifas
    { "energyMarketer": { "idEnergyMarketer": 42 },  "tariffs": [{ "idTariff": 913 }] } // sólo esa
  ],

  // --- opcionales ---
  "cups": "ES0000000000000000AB",
  "clientInfo": {
    "name": "Ana", "firstSurname": "García", "secondSurname": "López",
    "email": "ana@example.com", "phoneNumber": "600000000", "dniOrCif": "00000000T",
    "address": "Calle Falsa 1", "fiscalAddress": null,
    "city": "Madrid", "addressCode": "28001", "region": "Madrid"
  },
  "geographicalZone": { "idZona": 1, "nombre": "Peninsula" }   // default Peninsula
}
```

#### Cuerpo — gas

```jsonc
{
  "atrTariffName": "3.1",                   // `name` de /periods/tarifas-atr/gas
  "startDate": "2025-01-01",
  "endDate": "2025-12-31",
  "consumption": {                          // kWh por año -> mes (1-12), NO por periodo
    "2025": { "1": 900, "2": 800, "3": 700, "4": 500, "5": 350, "6": 250,
              "7": 200, "8": 200, "9": 300, "10": 500, "11": 700, "12": 850 }
  },
  "initialTariffData": {
    "fixedPrice": 0.16,                     // €/día, término fijo
    "variablePrice": 0.065,                 // €/kWh, término variable
    "economicFields": {
      "ivaPercentage": 21,                  // obligatorio
      "gasTaxPercentage": 0.00234,          // obligatorio — OJO: es €/kWh, no un %
      "devicesRentalCost": 10,
      "includeDevicesRentalCostOnTaxes": true,
      "shouldIncludeOtherCostInProposal": false
    },
    "fixedDiscount":    { "value": 0, "magnitude": "percentage" },
    "variableDiscount": { "value": 0, "magnitude": "percentage" }
  },
  "includedTariffs": [
    { "energyMarketer": { "idEnergyMarketer": 687 }, "tariffs": [] }
  ],
  "cups": "ES0000000000000000AB",
  "clientInfo": { "name": "Ana", "email": "ana@example.com" }
}
```

En las tarifas candidatas de gas, el término fijo se lee de `powerPrices[0].p1` y el variable de
`energyPrices[0].p1`.

## Interpretación del resultado

Devuelve un **array con un elemento por cada tarifa evaluada** (no uno por comercializadora), ya
recortado a `maxTariffs` y ordenado por ahorro. Cada elemento es una comparativa completa:

| Campo | Contenido |
|---|---|
| `initialTariffData` | Eco de la factura actual enviada |
| `initialTariffEconomicResults` | Simulación económica de la tarifa **actual** |
| `selectedComparisonResult.energyMarketer` | Comercializadora (nombre, id, logo) |
| `selectedComparisonResult.tariff` | Tarifa candidata |
| `selectedComparisonResult.result.tariffResults` | Simulación económica con la tarifa **candidata** |
| `selectedComparisonResult.result.tariffComparison` | Diferencia actual − candidata |
| `atrTariff`, `clientInfo`, `clientUID`, `utilityType`, `proposalDate` | Sólo si `summary=false` |
| `_id`, `creationTimestamp` | Sólo si `persist=true` |
| `shareableUrl` | Sólo si `persist=true` + `createShareable=true` (electricidad) |

Dentro de `tariffResults` / `initialTariffEconomicResults` (electricidad):

- `contractedPowerCost` / `energyCost`: coste por periodo (€)
- `totalContractedPowerCost`, `totalEnergyCost`: totales de término de potencia y de energía
- `otherEconomicFieldsTotalCost`: impuesto eléctrico + reactiva + alquiler (si tributa) + extras
- `rawCost`: base imponible · `tax`: IVA · `finalCost`: total factura del periodo

En gas: `fixedCost`, `variableCost`, `totalEnergyCost`, `otherEconomicFieldsTotalCost`, `rawCost`,
`tax`, `finalCost`.

**El ahorro es `tariffComparison.finalCost` (== `tariffComparison.savings`), en euros del periodo
facturado. Positivo = el cliente ahorra; negativo = pagaría más.**

Con `summary=true` la respuesta incluye además un diccionario `description` que explica cada bloque,
y se omiten `clientInfo`, `clientUID`, `atrTariff`, `utilityType`, `proposalDate` y los
`numDaysByPeriod`.

## Persistir y compartir

```bash
# guarda + genera enlace público de la propuesta (sólo electricidad)
POST .../quick-comparison/electricity?maxTariffs=3&persist=true&createShareable=true&summary=true
```

- Se guarda **un documento por cada tarifa** del resultado (con `maxTariffs=5` se crean 5).
- El shareable se crea vía servicio `sharing` con plantilla `billComparisonResult`, privacidad
  pública, nombre `Estudio_comparativo_<cups>_<fecha>` y **caducidad a 15 días**.
- `daysOfValidity` de la propuesta se fija siempre a `10` y `proposalDate` a la fecha de hoy.

Gestión posterior de las comparativas guardadas (servicio billing, fuera de `/api`):

```bash
GET    $SERVER/billing/comparison/<id>              # una comparativa de luz
GET    $SERVER/billing/comparison/gas/<id>          # una comparativa de gas
POST   $SERVER/billing/comparison/findWithPaginationAndFilters?offset=0&limit=20&order=desc
POST   $SERVER/billing/comparison/all/findWithPaginationAndFilters?offset=0&limit=20
DELETE $SERVER/billing/comparison/<id>
DELETE $SERVER/billing/comparison/gas/<id>
```

Los `findWithPagination*` aceptan en el body filtros por `cups`, `clientInfo`, `commercial`,
`creationTimestamp`, `utilityType` (`{}` para no filtrar).

## Errores

| Respuesta | Causa |
|---|---|
| `401` | Falta la cabecera `Authorization` |
| `{"error":"INVALID_UTILITY_TYPE"}` | `utilityType` distinto de `electricity` / `gas` |
| `{"error":"MISSING_FIELDS","missingFields":[...]}` | Faltan obligatorios; la lista trae el JSON-path exacto |
| `{"energyMarketer":..., "error":"ENERGY_MARKETER_HAS_NO_TARIFFS"}` | La comercializadora no tiene tarifas |
| `... "error":"ERROR_GETTING_ENERGY_MARKETER_TARIFFS"` | Fallo al consultar `energy-crm` |
| `... "result":{"error":"TARIFF_HAS_NO_PRICES"}` | La tarifa no tiene precios para esa ATR (se descarta si hay `maxTariffs`) |
| `500` | Ver gotchas: `maxTariffs` no numérico |

## Gotchas verificados

1. **`includedTariffs[].tariffs` debe estar presente**, aunque sea `[]` (= comparar todas las
   tarifas de esa comercializadora). Si falta o es `null` → `MISSING_FIELDS`.
2. **`maxTariffs` no numérico devuelve `500`** (`?maxTariffs=abc`). `maxTariffs=0` devuelve `[]`.
   Para "todas", pasa un número alto (`9999`).
3. **`ivaPercentage: 0` no funciona**: un 0 se interpreta como ausente y se aplica **21 %**. Mismo
   patrón en el resto de campos con default por `||`.
4. **`gasTaxPercentage` no es un porcentaje**: se multiplica directamente por los kWh
   (`otherEconomicFieldsTotalCost = otherFields + consumo · gasTaxPercentage`). El impuesto especial
   de hidrocarburos va en €/kWh (p. ej. `0.00234`).
5. **`otherFields` se ignora en modo quick**: se fuerza a `0` antes de calcular. No lo uses para
   meter costes adicionales; usa `reactiveEnergyCost` o `gasMaxAddedCost`.
6. **En `tariffComparison` sólo son fiables `finalCost`/`savings`, `rawCost`, `tax` y los desgloses
   por periodo `energyCost`/`contractedPowerCost`.** Los campos `totalEnergyCost`,
   `totalContractedPowerCost` y `otherEconomicFieldsTotalCost` de ese bloque **no** contienen la
   diferencia: por una precedencia de operadores (`a || 0 - b`) devuelven el valor de la tarifa
   actual. Si necesitas esos deltas, réstalos en cliente a partir de `initialTariffEconomicResults`
   y `tariffResults`.
7. **Los descuentos sólo se aplican en porcentaje**: `magnitude: "absoluteValue"` no está
   implementado, siempre se calcula `1 − value/100`. Además, los descuentos declarados en
   `initialTariffData` se aplican **también** a las tarifas candidatas.
8. **En gas, la comparación usa el comparador de electricidad**: `tariffComparison` trae
   `totalContractedPowerCost: null` y los desgloses por periodo vacíos. Usa `finalCost`.
9. **`createShareable` sólo está implementado para electricidad**; en gas se ignora silenciosamente.
10. **Potencia contratada incompleta**: si una tarifa tiene precio de potencia en un periodo sin
    `contractedPower`, se usa la potencia contratada máxima para ese periodo.
11. **Días facturados**: `numDays = endDate − startDate + 1`. Un año natural completo son 365 días.
12. **Filtro por grupos de usuario**: si el token no es `admin` y el tenant tiene configurado acceso
    a comercializadoras por grupo, se descartan silenciosamente las comercializadoras no permitidas.
13. Con `persist=true` cada tarifa genera un documento distinto; borra con
    `DELETE /billing/comparison/<id>` si era una prueba.

## Ejemplo completo (verificado en dev)

```bash
SERVER=https://api-dev.suntropy.domain.eu.axebow.cloud
TOKEN=$(jq -r '.profiles.dev.token' ~/.suntropy/config.json)

cat > /tmp/comparison.json <<'EOF'
{
  "clientInfo": { "name": "Ana", "firstSurname": "García", "email": "ana@example.com" },
  "cups": "ES0000000000000000AB",
  "atrTariffName": "2.0TD",
  "startDate": "2025-01-01",
  "endDate": "2025-12-31",
  "geographicalZone": { "idZona": 1, "nombre": "Peninsula" },
  "periodConsumptionDictionary": { "p1": 2000, "p2": 1500, "p3": 1500 },
  "initialTariffData": {
    "energyPrices": { "p1": 0.18, "p2": 0.15, "p3": 0.11 },
    "powerPrices": { "p1": 0.11, "p2": 0.03 },
    "contractedPower": { "p1": 5.5, "p2": 5.5 },
    "economicFields": {
      "reactiveEnergyCost": 0, "devicesRentalCost": 12,
      "electricTaxPercentage": 5.11, "otherFields": 0, "ivaPercentage": 21,
      "shouldIncludeOtherCostInProposal": false, "includeDevicesRentalCostOnTaxes": true
    }
  },
  "includedTariffs": [
    { "energyMarketer": { "idEnergyMarketer": 687 }, "tariffs": [] }
  ]
}
EOF

curl -s -X POST \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d @/tmp/comparison.json \
  "$SERVER/billing/api/quick-comparison/electricity?maxTariffs=5&summary=true"
```

Lectura del resultado:

```
Factura actual (initialTariffEconomicResults.finalCost):   1.325,84 €/año
Mejor tarifa  (tariffResults.finalCost):                     988,52 €/año
Ahorro        (tariffComparison.finalCost):                  337,32 €/año  (25,4 %)
```

## Presentación al usuario

Tras ejecutar la comparativa, resume así:

```
COMPARATIVA <ELECTRICIDAD|GAS> — <cliente> (<cups>)
Periodo: <startDate> a <endDate> (<numDays> días) · Tarifa ATR: <atrTariffName>

Factura actual: <initialTariffEconomicResults.finalCost> €

  #  Comercializadora   Tarifa            Coste        Ahorro       %
  1  <name>             <tariff.name>     <finalCost>  <savings>    <savings/actual>
  2  ...

Propuesta online: <shareableUrl>   (si se generó)
```

Indica siempre que el ahorro corresponde al periodo facturado indicado, no necesariamente a un año.
