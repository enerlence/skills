# La clave

El servidor usa una sola clave, con un solo permiso: **`monitoring:read`**. No puede cambiar nada en las
plantas ni en Suntropy, pero lee todas las de la cuenta. No añadas `monitoring:write` por si acaso.

## Login por navegador

No pidas contraseñas ni que peguen la clave en el chat.

```bash
API=https://api.suntropy.ai
curl -s -X POST "$API/api-gateway/device/code" -H 'Content-Type: application/json' -d '{
  "client_id": "suntropy-cli",
  "device_name": "App de clientes de <empresa>",
  "scopes": ["monitoring:read"]
}'
# → { device_code, user_code, verification_uri_complete, expires_in: 600, interval: 5 }
```

Enseña `verification_uri_complete` y `user_code`. Lo aprueba una persona **administradora** de la
cuenta. Mientras, pregunta cada `interval` segundos:

```bash
curl -s -X POST "$API/api-gateway/device/token" -H 'Content-Type: application/json' -d '{
  "grant_type": "urn:ietf:params:oauth:grant-type:device_code",
  "device_code": "<device_code>", "client_id": "suntropy-cli"
}'
# pendiente → { "error": "authorization_pending" } · aprobado → { "api_key": "sun_…", "scopes": [...] }
```

Escribe la clave directamente en los secretos del servidor, sin imprimirla. `GET /v2/me` la comprueba
y es gratis: tiene que devolver `["monitoring:read"]` y nada más.

**A mano:** Suntropy › Configuración › Automatizaciones › API pública. Que el instalador la pegue en el
panel de secretos de su hosting, no en la conversación.

**Sin cuenta:**
`https://app.suntropy.ai/signup?utm_source=skill-customer-app&utm_medium=agente&utm_campaign=app-cliente-connect`
