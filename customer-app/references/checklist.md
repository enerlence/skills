# Comprobación final

Ejecuta cada punto. Si uno falla, arréglalo y repite la lista.

## Aislamiento
- [ ] Una prueba automática entra como el cliente A y pide todas las rutas con el nombre corto y con el id de la planta de B. Siempre 404, y **ninguna** petición a Suntropy.
- [ ] Dos clientes con una instalación llamada «casa» ven cada uno la suya, también con la caché llena.
- [ ] Sin sesión, 401. Un cliente que abre la vista del equipo recibe 404.
- [ ] Ninguna llamada a `/alarms`, `/opportunities` o `/plants/status` sale de una ruta de cliente sin planta.
- [ ] Las respuestas que recibe la app no llevan ids de planta.
- [ ] La app sólo llama a tu servidor. Expórtala (`npx expo export`) y busca `sun_` y `api.suntropy.ai` en el resultado: no están.
- [ ] No hay ninguna clave real en el repositorio ni en su historial.
- [ ] `GET /v2/me` devuelve sólo `["monitoring:read"]`.

## Parejas
- [ ] El instalador ha confirmado cada pareja. Las dudosas están sin asignar.
- [ ] Una planta que desaparece sale en la vista del equipo, salvo que `issues` diga que falta una cuenta.

## Datos
- [ ] Probado con plantas reales de al menos dos marcas. El instalador compara una con la aplicación del fabricante.
- [ ] Sin contador de consumo: «no se mide», sin ceros y sin ahorro.
- [ ] Planta sin conexión: lo dice, y no enseña una potencia «de ahora».
- [ ] «Hoy» cambia a la medianoche de la planta, también con el estado en caché.
- [ ] El ahorro dice «estimado» y usa los precios del cliente.

## Alarmas
- [ ] Un mensaje del equipo llega al cliente de esa planta y a nadie más.
- [ ] Un mensaje recién escrito se ve al tocar el aviso, también sobre una alarma leve y con la caché llena.
- [ ] Descartar una alarma no esconde otra. Descartarlas todas devuelve «Todo funciona».
- [ ] Las oportunidades no aparecen en ninguna respuesta de las rutas de cliente.

## App
- [ ] Probada en un iPhone y en un Android, con letra grande y con VoiceOver o TalkBack en las pantallas principales.
- [ ] Cerrarla y abrirla no pide la contraseña. Anular la sesión en el servidor la echa.
- [ ] Sin internet: mensaje y botón, sin cerrar la sesión.
- [ ] El aviso llega sólo a los móviles de ese cliente, no cuenta de qué va y abre su instalación.
- [ ] Al salir, ese móvil deja de recibir avisos.
- [ ] `npx expo-doctor` sin problemas.

## Coste y fallos
- [ ] Diez visitas a la vez hacen una petición por dato.
- [ ] Con un 429 simulado se ve el último dato con su hora y no hay reintentos en bucle.
- [ ] Con la app en segundo plano no se consulta nada.

## Entrega
- [ ] Peticiones por visita y coste al mes, con las plantas del instalador.
- [ ] Cómo poner la clave en producción y cómo revocarla.
- [ ] Pasos para las tiendas: cuentas de la empresa, cuenta de prueba para el revisor y ficha de privacidad.
- [ ] Cómo dar de alta y de baja a un cliente, y qué hacer si se vuelve a conectar una cuenta.
- [ ] Recordado: HTTPS, política de privacidad y borrar el acceso al acabar la relación.
