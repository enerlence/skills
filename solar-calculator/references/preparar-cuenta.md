# Preparar la cuenta de Suntropy (si aún no tiene calculadora)

La calculadora calcula con la **configuración de SolarForm** de la cuenta: qué kits ofrece, sus
precios, márgenes, impuestos, tarifa de referencia, campos que pide al cliente y correos del lead.
Sin esa configuración, `GET /v2/settings/solar-form/public-view` responde `404` y no hay nada que
calcular.

Comprueba primero con la clave de la web:

```bash
curl -s "$API/v2/settings/solar-form/public-view" -H "Authorization: Bearer $SUNTROPY_API_KEY"
```

- `200` con `kitCategories` y kits activos → la cuenta está lista; sigue con el formulario.
- `404` → no tiene SolarForm. Pregunta al usuario cuál de estas dos vías prefiere.

## Vía 1 (recomendada): desde la aplicación

El instalador entra en **app.suntropy.ai → Configuración → SolarForm** y completa el asistente:
kits (o el catálogo de equipos), precios, márgenes, datos de la empresa y correos. Es la vía con
menos errores y le enseña dónde cambiar precios más adelante sin tocar código. Espera a que
termine y vuelve a comprobar `public-view`.

## Vía 2: el agente la prepara por API

Pide una **clave de preparación** (ver `claves.md`) y avanza paso a paso, **confirmando con el
usuario cada dato de negocio** (equipos, precios, márgenes, IVA). No inventes precios.

1. **Equipos desde el catálogo de fabricantes** (`inventory:read` / `inventory:write`):
   ```bash
   # Buscar (al menos un filtro: brand, model, minPower, maxPower; country opcional)
   curl -s "$API/v2/inventory/catalog/panels?brand=LONGi&minPower=430&maxPower=460" -H "Authorization: Bearer $SETUP_KEY"
   curl -s "$API/v2/inventory/catalog/inverters?brand=Huawei&minPower=3&maxPower=6" -H "Authorization: Bearer $SETUP_KEY"
   curl -s "$API/v2/inventory/catalog/batteries?brand=Huawei" -H "Authorization: Bearer $SETUP_KEY"
   # Importar como equipo de kit (devuelve idKitSolarPanel / idKitInverter; idempotente)
   curl -s -X POST "$API/v2/inventory/catalog/panels/<catalogId>/import-kit" -H "Authorization: Bearer $SETUP_KEY"
   curl -s -X POST "$API/v2/inventory/catalog/inverters/<catalogId>/import-kit" -H "Authorization: Bearer $SETUP_KEY"
   # Baterías: import normal (devuelve el id de inventario)
   curl -s -X POST "$API/v2/inventory/catalog/batteries/<catalogId>/import" -H "Authorization: Bearer $SETUP_KEY"
   ```
   Unidades: `peakPower` de paneles y de kits en **Wp**; `nominalPower` de inversores en **kW**;
   capacidad de baterías en **kWh**. Confundirlas rompe la recomendación de kits.

2. **Categoría de kits** (lo que la calculadora ofrece):
   ```bash
   curl -s -X POST "$API/v2/inventory/kit-categories" -H "Authorization: Bearer $SETUP_KEY" \
     -H 'Content-Type: application/json' -d '[{"kitCategoryTitle":"Autoconsumo vivienda"}]'
   ```

3. **Kits** (uno por tamaño que venda el instalador, p. ej. 3, 4,5, 6 y 8 kWp):
   ```bash
   curl -s -X POST "$API/v2/inventory/kits" -H "Authorization: Bearer $SETUP_KEY" -H 'Content-Type: application/json' -d '{
     "identifier": "Kit 4,5 kWp",
     "kitSolarPanelId": 101, "panelNumber": 10, "peakPower": 4500,
     "kitInverterId": 55, "inverterNumber": 1, "phaseNumber": "single_phase",
     "coplanar": true, "active": true,
     "useTotalKitCostAsPrice": true, "totalPrice": 5200,
     "kitCategoryIds": [12]
   }'
   ```
   El precio lo decide el instalador. Pregunta si es con o sin IVA y si incluye instalación.
   `coplanar: true` sirve para tejado inclinado; para cubierta plana con estructura, kits con
   `coplanar: false`.

4. **SolarForm**:
   ```bash
   # ¿Existe? (data null = no)
   curl -s "$API/v2/settings/solar-form" -H "Authorization: Bearer $SETUP_KEY"
   # Crear (uno por cuenta; 409 si ya existe)
   curl -s -X POST "$API/v2/settings/solar-form" -H "Authorization: Bearer $SETUP_KEY" -H 'Content-Type: application/json' -d '{ … }'
   # Categoría de kits por defecto y opciones avanzadas
   curl -s -X PATCH "$API/v2/settings/solar-form/advanced" -H "Authorization: Bearer $SETUP_KEY" \
     -H 'Content-Type: application/json' -d '{"kitCategories":[{"idKitCategory":12}],"defaultKitCategoryId":12}'
   # Márgenes, impuestos, criterio de dimensionado y precios de referencia
   curl -s -X PATCH "$API/v2/settings/solar-form/parameters" -H "Authorization: Bearer $SETUP_KEY" -H 'Content-Type: application/json' -d '{ … }'
   ```
   El esquema exacto de cada cuerpo está en https://docs.suntropy.ai (Referencia API → Ajustes).
   Haz siempre `GET` → cambia lo necesario → `PATCH`: los PATCH son parciales y aceptan de vuelta
   lo que devolvió el GET.

5. Comprueba otra vez `public-view` con la clave de la web y haz una estimación de prueba
   (`api.md`). Después pide al usuario que **revoque la clave de preparación**.
