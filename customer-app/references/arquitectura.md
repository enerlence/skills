# Arquitectura y aislamiento

```
App del cliente ──token───┐
                          ├─> Tu servidor ──clave sun_──> api.suntropy.ai
Web del equipo ──cookie───┘    │ quién ha entrado y qué plantas tiene
                               │ caché
                               └─> servicio de avisos ──> móvil del cliente
```

## Rutas propias

| Ruta | Quién | Qué hace |
| --- | --- | --- |
| `POST /api/app/login` | App | Devuelve el token de la sesión |
| `POST /api/app/logout` | App | Anula la sesión y olvida ese móvil |
| `POST /api/app/push` | App | Guarda el móvil que recibirá los avisos |
| `GET /api/me` | Cliente | Su nombre y sus instalaciones, sin ids |
| `GET /api/plants/:slug/now` | Cliente | Estado, mensaje del equipo y potencia |
| `GET /api/plants/:slug/energy/:view` | Cliente | `day`, `month` o `year` |
| `POST /api/team/login` y `/logout` | Equipo | Entrar y salir de la web |
| `GET /api/team` | Equipo | Resumen, alarmas, oportunidades y plantas sin cliente |
| `POST /api/team/alarms/:id` | Equipo | Mensaje al cliente, con aviso a su móvil, o descartar |
| `POST /api/team/customers` | Equipo | Crea un cliente y le manda la invitación |
| `POST /api/team/customers/:id/disable` | Equipo | Baja: cierra sus parejas y anula sus sesiones |
| `POST /api/team/pairs` y `/pairs/:id/close` | Equipo | Confirma o cierra una pareja |

No hagas un proxy genérico (`/api/connect/*`): bastaría cambiar la dirección para leer otra planta.

## El aislamiento cabe en una función

```js
function plantOf(client, slug) {
  const plant = client.plants.find((p) => p.slug === slug)
  if (!plant) throw new HttpError(404)
  return plant
}
```

- Toda ruta de cliente pasa por ella **antes** de llamar a Suntropy.
- 404 y no 403: un 403 confirma que esa instalación existe.
- Comprueba también la vuelta: descarta cualquier fila cuyo `plantId` no sea el pedido.
- Separa en el código lo que lee la cuenta entera (vista del equipo) de lo que lee una planta. Que
  una ruta de cliente no pueda llamar a lo primero por descuido.
- La clave de caché lleva el id de la planta. Nunca el nombre corto: dos clientes pueden tener «casa».
- Respuestas de `/api/*` con `Cache-Control: no-store`, para que un CDN no sirva a uno lo de otro.

## Entrar

- Si la web ya tiene usuarios, usa su login y su sesión.
- Si no, un enlace por correo o correo y contraseña. Contraseñas con `scrypt` o `argon2`, límite de
  intentos y la misma respuesta para «no existe» y «no coincide».
- El cliente recibe por correo un enlace de un solo uso para poner su contraseña, que caduca en 48
  horas. El mismo enlace sirve para recuperarla. El equipo nunca ve contraseñas.
- App: token en el llavero del teléfono (`app-movil.md`).
- Web del equipo: cookie `HttpOnly`, `Secure`, `SameSite=Lax`. Comprueba `Origin` en cada POST.
- El papel (cliente o equipo) sale de tu base de datos, nunca de lo que mande la app.

## Qué guardas

| Tabla | Campos |
| --- | --- |
| `customers` | correo, nombre, acceso, papel |
| `customer_plants` | cliente, `plant_id`, nombre corto, nombre visible, precio de compra y de venta, zona horaria, número de serie, quién lo confirmó y cuándo, `desde`, `hasta` |
| `sessions` | huella del token, cliente, caducidad, identificador del móvil para avisos |
| `alarm_reviews` | `alarm_id`, decisión, mensaje, quién y cuándo |

No copies las curvas de energía: Suntropy ya las guarda y las da por periodo.
