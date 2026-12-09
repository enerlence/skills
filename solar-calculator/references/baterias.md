# Calculadoras con baterías

> **Estado (diciembre de 2026):** en despliegue. Antes de prometer nada, comprueba en
> `public-view` si existe `advancedSolarFormConfig.calculatorType`. Si no existe, la cuenta solo
> tiene calculadora fotovoltaica.

`calculatorType` (configurado por el instalador en su SolarForm):

| Valor | Qué hace la calculadora |
| --- | --- |
| `solar` (o ausente) | Solo fotovoltaica. Si el kit elegido trae batería, la respuesta incluye `data.batteryStorage` (energía que devuelve, ciclos, autoconsumo con y sin batería, ahorro que aporta) |
| `solarWithBatteries` | Fotovoltaica y, en resultados, opciones de batería para elegir |
| `batteriesOnly` | Solo baterías (con o sin fotovoltaica existente) |

## Fotovoltaica con baterías (`solarWithBatteries`)

La estimación normal (`POST /v2/solar-form/estimates`) devuelve además
`data.batteryProposal = { baseline, recommendedKey, options: [{ key, price, description, imageUrl, … }] }`:
cada opción con su ahorro, retorno y autoconsumo, y la recomendada en `recommendedKey`. Píntalas
como tarjetas para comparar, con la recomendada destacada; las opciones salen de la configuración
del instalador (`batteryOptions`: batería + precio instalada).

Guardar el lead **con la batería elegida** aún no está disponible por la v2: guarda el lead normal
(`save=true`) y añade la opción elegida en `comments` (p. ej. «Batería elegida: <description>»).

## Solo baterías (`batteriesOnly`)

Por la v2, hoy solo se puede **calcular**, no guardar el lead:
`POST /v2/calculations/battery-proposal` (permiso `calculations:write`, que la clave de calculadora
no tiene). Si el usuario lo necesita ya, explícale la limitación y ofrécele recoger el lead con el
formulario de contacto de la web hasta que esté disponible. Revisa https://docs.suntropy.ai/baterias
por si ya hay ruta de guardado.
