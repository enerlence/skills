# Errores y qué hacer con cada uno

Registra siempre en el servidor `status`, `error.code` y `requestId` (la referencia para soporte).
Al navegador, un mensaje útil en su idioma; nunca el JSON de la API.

| Estado / `code` | Causa | En la calculadora |
| --- | --- | --- |
| `400 UNKNOWN_FIELD`, `READ_ONLY_FIELD`, `INVALID_BODY`, `UNKNOWN_PARAMETER`, `INVALID_PARAMETER` | Error de tu código: campo o parámetro que no existe o mal tipado | Arréglalo en desarrollo. En producción: «No hemos podido calcular» + contacto |
| `401 INVALID_KEY`, `API_KEY_REQUIRED` | Clave ausente, revocada o caducada | Mensaje genérico + contacto; avisa al instalador (log/alerta) |
| `403 INSUFFICIENT_SCOPE` | La clave no tiene `solar-form:write` | Configuración: nueva clave (ver `claves.md`) |
| `404 NOT_FOUND` (public-view) | La cuenta no tiene SolarForm | `preparar-cuenta.md` |
| `402 PAYMENT_REQUIRED` | Sin saldo, límite de gasto, factura pendiente o cuenta pausada (`details.reason`) | «La calculadora no está disponible ahora», recoge el contacto por otra vía, avisa al instalador |
| `422 STUDY_INCOMPLETE` | No se pudo calcular: sin kits activos en la categoría, consumo 0, modo no admitido | Revisa el cuerpo (consumo mensual > 0, `consumptionPatterns`, `locationOnly`). Si persiste, la cuenta no tiene kits activos → `preparar-cuenta.md` |
| `422 NOT_ENOUGH_CREDITS` (con `save=true`) | La cuenta no tiene créditos de estudio: el lead **no** se guardó y no se envió ningún correo | No digas «enviado»: recoge el contacto por otra vía y avisa al instalador |
| `422 LEAD_NOT_SAVED` | El lead no se pudo guardar por otro motivo (va en el mensaje) | Igual que el anterior |
| `409 NOT_A_BATTERY_CALCULATOR`, `422 NO_BATTERY_OPTIONS` | Ruta de solo baterías en una calculadora que no lo es, o sin opciones | `baterias.md` |
| `422 NO_STUDY_STATE` | La cuenta no tiene estados de estudio (al guardar), o el cálculo no dio resultado con `save=true` | Avisa al instalador; prueba antes sin `save` para distinguirlo |
| `422 RECIPIENT_NOT_IN_TENANT` | `assignedUserUID` no es de la cuenta | Quita el campo o corrige el usuario |
| `422 REGION_NOT_FOUND` / `SUBREGION_NOT_FOUND` (simple) | Nombre de región/provincia no reconocido | Usa `/estimates` con dirección |
| `429 RATE_LIMITED` | Límite por minuto de la cuenta | Respeta `Retry-After`; «Inténtalo en un momento». Si pasa a menudo, falta caché o límite por IP |
| `502`, `503`, `504` | Servicio no disponible o lento | Un reintento como máximo; después mensaje + contacto |

Un `422` cuenta como petición (se cobra). Un cuerpo mal formado que tu servidor rechaza antes de
llamar, no: valida primero.
