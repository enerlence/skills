---
name: solar-calculator
description: "Construye una calculadora solar (autoconsumo fotovoltaico, con baterías o solo baterías) dentro de la web de un instalador, integrada en su código, su tecnología y su diseño, conectada a la API v2 de Suntropy: cálculo de la instalación con los kits y precios de la cuenta, catálogo de equipos y leads que entran en Suntropy. Úsala cuando pidan «añade una calculadora solar a mi web», «calculadora de ahorro con placas», «simulador fotovoltaico conectado a Suntropy» o similar."
---

# Calculadora solar en tu web con la API de Suntropy

Suntropy calcula (producción, autoconsumo, ahorro, kit recomendado, precio, retorno, baterías) con
la configuración de SolarForm de la cuenta del instalador y guarda cada lead como un estudio en
Suntropy. Tú construyes el formulario **dentro de la web existente**, con su tecnología y su diseño
(sin iframe), y un endpoint en su servidor que habla con la API.

## Reglas que no se negocian

1. **La clave `sun_` nunca llega al navegador.** Vive en el servidor de la web; el formulario solo
   llama a rutas propias. → `references/arquitectura.md`
2. **Clave mínima:** solo `solar-form:write`, obtenida con el login por navegador. No pidas
   contraseñas. → `references/claves.md`
3. **Solo las peticiones de uso completadas con HTTP 2xx consumen saldo.** Configuración cacheada, estimación solo al pulsar
   «Calcular», captcha, límite por IP, `save=true` una sola vez. → `references/costes-y-abuso.md`
4. **En la estimación fotovoltaica pide consumo mensual**, y siempre con su unidad (`monthlySpending` en € o
   `monthlyConsumption` en kWh). → `references/api.md`
5. **Nada inventado:** precios, kits y textos legales salen de la cuenta o del instalador. Pregunta.

## Flujo de trabajo

1. **Entender la web.** Lee el repositorio: framework, dónde viven las rutas de servidor (si hay),
   hosting, sistema de diseño, idioma(s), cómo gestiona secretos. Si no tiene servidor, decide la
   función serverless de su hosting (`arquitectura.md`). Confirma con el usuario la página donde irá
   la calculadora y el tipo (fotovoltaica, con baterías, solo baterías).
2. **Clave de la web** con el login por navegador (`claves.md`) y guárdala en los secretos del
   servidor. Comprueba con `GET /v2/me`.
3. **¿La cuenta está lista?** `GET /v2/settings/solar-form/public-view`. Si `404` o sin kits, sigue
   `references/preparar-cuenta.md` (lo hace el instalador en la app, o tú con una clave de
   preparación y su confirmación de cada dato).
4. **Endpoint de servidor**: `config` (cacheado y reducido), `estimate` (sin `save`), `lead`
   (`save=true&email=`). Valida en el servidor, captcha, límite por IP, reduce la respuesta
   (`api.md` § Respuesta). → `arquitectura.md`, `api.md`, `costes-y-abuso.md`
5. **Formulario** con los componentes de la web, guiado por `public-view`:
   dirección → consumidor → tejado → consumo → calcular → resultados → contacto → envío.
   → `references/formulario.md` (y `references/baterias.md` si aplica)
6. **Prueba real** con una dirección del país del instalador y un consumo típico; muestra los
   resultados al usuario. Guarda un lead de prueba solo con un correo del instalador y avísale.
7. **Comprobación final** completa: `references/checklist.md`. No digas «terminado» sin pasarla.
8. **Entrega**: archivos tocados, cómo poner la clave en producción, coste por visita, dónde ver el
   uso y que kits, precios y textos se cambian en Suntropy, no en el código.

## Referencias

| Archivo | Para qué |
| --- | --- |
| `references/arquitectura.md` | Proxy en el servidor y recetas por tecnología (Next, Astro, Nuxt, SvelteKit, WordPress, estáticas, Webflow/Wix…) |
| `references/claves.md` | Login por navegador, clave de la web y clave de preparación |
| `references/api.md` | Contrato exacto: cuerpo, `save=true`, respuesta y cómo calcular lo que se muestra |
| `references/formulario.md` | Pasos, campos de `public-view` que los condicionan, resultados y contacto |
| `references/costes-y-abuso.md` | Precio, caché, captcha, límites, `402` |
| `references/errores.md` | Cada error y cómo tratarlo |
| `references/preparar-cuenta.md` | Cuenta sin SolarForm: kits desde el catálogo de equipos y configuración |
| `references/baterias.md` | Calculadoras con baterías |
| `references/checklist.md` | Comprobación final |

Documentación completa de la API: https://docs.suntropy.ai · Referencia OpenAPI:
https://api.suntropy.ai/api-gateway/openapi.json

Habla con el usuario en su idioma; escribe los textos de la calculadora en el idioma de la web.
