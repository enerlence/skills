# Claves: cómo conseguirlas sin pedir contraseñas

La calculadora usa **dos claves distintas**. No las mezcles.

| Clave | Permisos | Dónde vive | Para qué |
| --- | --- | --- | --- |
| **De la web** | `solar-form:write` | Variable de entorno del servidor de la web | Leer la configuración pública y estimar (y guardar el lead). Nada más |
| **De preparación** (opcional) | `settings:read`, `settings:write`, `inventory:read`, `inventory:write` | Solo en la sesión del agente, nunca en la web ni en el repo | Configurar la cuenta (SolarForm, kits, catálogo) si aún no lo está. Ver `preparar-cuenta.md` |

`solar-form:write` no puede leer ni modificar estudios, inventario ni ajustes: si la clave de la
web se filtra, el daño se limita a estimaciones y leads. Por eso la de preparación va aparte y se
revoca al terminar.

## Login por navegador (recomendado)

Nunca pidas la contraseña de Suntropy ni que te peguen una clave en el chat si puedes evitarlo.
Usa el *device flow*: tú pides un código, una persona **administradora** de la cuenta lo aprueba
en su navegador y recibes la clave.

```bash
API=https://api.suntropy.ai

# 1. Pedir código (client_id fijo de esta skill)
curl -s -X POST "$API/api-gateway/device/code" -H 'Content-Type: application/json' -d '{
  "client_id": "suntropy-solar-calculator",
  "device_name": "Calculadora web de <dominio>",
  "scopes": ["solar-form:write"]
}'
# → { device_code, user_code: "BCDF-GHJK", verification_uri_complete, expires_in: 600, interval: 5 }
```

2. Enseña al usuario `verification_uri_complete` y `user_code`, y dile: «Abre este enlace con tu
   sesión de Suntropy (tiene que ser una cuenta administradora), comprueba que el código es
   BCDF-GHJK y pulsa Aprobar».

```bash
# 3. Preguntar cada `interval` segundos hasta que lo aprueben (máx. 10 minutos)
curl -s -X POST "$API/api-gateway/device/token" -H 'Content-Type: application/json' -d '{
  "grant_type": "urn:ietf:params:oauth:grant-type:device_code",
  "device_code": "<device_code>",
  "client_id": "suntropy-solar-calculator"
}'
# pendiente → 400 { "error": "authorization_pending" }
# aprobado  → { "api_key": "sun_…", "scopes": ["solar-form:write"], … }
```

| `error` | Qué hacer |
| --- | --- |
| `authorization_pending` | Esperar `interval` s y repetir |
| `slow_down` | Sumar 5 s al intervalo |
| `access_denied` | Lo han denegado: para y pregunta al usuario |
| `expired_token` | Pasaron 10 min: pide un código nuevo |
| `invalid_client` / `invalid_scope` | El servidor aún no conoce este `client_id` o permiso: usa `client_id: "suntropy-cli"` y, si sigue fallando, pide `["studies:write", "settings:read"]` y avisa al usuario de que esa clave tiene más permisos de los necesarios |

4. Guarda la clave **directamente** en el sitio de secretos de la web (`.env.local`, secreto del
   hosting, `wp-config.php`…). No la imprimas entera en la conversación ni la escribas en archivos
   versionados. Para producción, dile al usuario cómo ponerla en su hosting (panel de Vercel/Netlify,
   `wrangler secret put`, etc.).

5. Comprueba que funciona sin gastar nada: `GET /v2/me` no cuenta como uso.
```bash
curl -s "$API/v2/me" -H "Authorization: Bearer $SUNTROPY_API_KEY"
# → { data: { clientUID, keyId, label, scopes: ["solar-form:write"], expiresAt } }
```

## Si el usuario no tiene cuenta

Necesita una cuenta de Suntropy (el plan gratuito sirve para empezar). Mándale a
`https://app.suntropy.ai/signup?utm_source=skill-solar-calculator&utm_medium=agente&utm_campaign=calculadora-api` y espera a que termine antes de pedir el código.

## Alternativa manual

Un administrador también puede crear la clave en **Configuración → Automatizaciones → API pública**,
marcando solo «Calculadora solar en tu web (SolarForm)». Si te la pega en el chat, guárdala en los
secretos y recomiéndale rotarla después.

## Clave de preparación

Igual que arriba, con `"device_name": "Preparar calculadora de <dominio>"` y
`"scopes": ["settings:read", "settings:write", "inventory:read", "inventory:write"]`. Guárdala solo
en una variable de la sesión (no en archivos). Al terminar, pide al usuario que la revoque en
**Configuración → Automatizaciones → API pública** (aparece como `CLI · Preparar calculadora…`).
