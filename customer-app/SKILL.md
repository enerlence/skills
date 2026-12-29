---
name: customer-app
description: "Construye la app móvil de un instalador solar, con su marca, para que cada cliente vea en su iPhone o Android la producción, el consumo y el ahorro estimado de su instalación y reciba avisos de su instalador. Conectada a la API de Suntropy Connect, que lee 14 marcas de inversor. Incluye el servidor y la web donde el equipo revisa alarmas y oportunidades. Úsala cuando pidan «una app para mis clientes», «que cada cliente vea su planta en el móvil», «monitorización con mi marca», «portal de clientes» o similar."
---

# La app de tus clientes con Suntropy Connect

Suntropy Connect lee las cuentas de fabricante del instalador (Huawei, GoodWe, Enphase, Deye…) y da
todo en el mismo formato. Tú construyes tres piezas:

| Pieza | Para quién | Qué hace |
| --- | --- | --- |
| **App** (iPhone y Android) | Los clientes | Su instalación y los mensajes de su instalador |
| **Servidor** | Nadie lo ve | Guarda la clave, decide qué ve cada uno, caché y avisos |
| **Web del equipo** | El instalador | Alarmas, oportunidades y qué planta es de quién |

## Reglas que no se negocian

1. **La clave `sun_` lee TODAS las plantas de la cuenta.** La API no la limita a un cliente. Vive en
   el servidor, nunca dentro de la app, y es tu servidor el que decide qué ve cada uno. → `references/arquitectura.md`
2. **La app nunca manda un id de planta.** Manda un nombre corto que sólo se busca entre las
   plantas de quien ha entrado. Lo demás es un 404.
3. **Ninguna ruta de cliente llama a `/alarms`, `/opportunities` ni `/plants/status` sin su planta.**
   `/alarms` y `/opportunities` sin `plantIds` devuelven las de toda la cuenta.
4. **Una persona confirma de quién es cada planta.** Tú propones, nunca asignas por parecido.
   → `references/cliente-planta.md`
5. **`null` no es cero.** Falta un dato: dilo. Sin consumo o sin red no hay cifra de ahorro.
6. **Las oportunidades y el texto técnico de las alarmas son del instalador.** El cliente lee un
   estado en una frase y lo que el equipo le escriba. → `references/alarmas-y-oportunidades.md`
7. **Consulta sólo cuando alguien mira.** Sin tareas que recorran todas las plantas.
   → `references/costes.md`

## Flujo de trabajo

1. **Entender lo que hay.** Web, servidor, base de datos, cómo entran hoy los usuarios, logo, colores
   y tipografías. Si no hay servidor, crea uno pequeño: sin él no hay app.
2. **Preguntar** lo que no puedes saber: cómo entrarán los clientes, a qué precio compran y venden la
   energía, quién revisa las alarmas, a qué correo escriben y si tienen cuenta de Apple y de Google
   a nombre de la empresa. La de Apple puede tardar: que la pidan ya.
3. **Clave** con el único permiso `monitoring:read`, por el login del navegador. → `references/claves.md`
4. **Leer la cuenta**: `GET /connections` y `GET /plants`. Sin plantas, el instalador tiene que
   conectar antes sus marcas en Suntropy › Configuración › Suntropy Connect › Conectores.
5. **Emparejar** clientes y plantas, y que el instalador confirme. → `references/cliente-planta.md`
6. **Servidor**: rutas propias, sesiones, caché, peticiones compartidas y último dato si algo falla.
   → `references/arquitectura.md`, `references/api.md`, `references/costes.md`,
   `references/fabricantes.md`
7. **App**: entrar, hoy, energía y ayuda, con la marca del instalador. → `references/app-movil.md`
8. **Web del equipo**: alarmas, oportunidades y plantas sin cliente.
   → `references/alarmas-y-oportunidades.md`
9. **Avisos**: cuando el equipo escribe a un cliente, le llega al móvil. → `references/app-movil.md`
10. **Pruebas** contra respuestas simuladas (`references/ejemplos.md`), y después con dos o tres plantas reales de marcas
    distintas, en un iPhone y en un Android. → `references/checklist.md`. No digas «terminado» sin
    pasarla.
11. **Entrega**: archivos, clave en producción, peticiones por visita, coste al mes y los pasos para
    publicar en las tiendas. La publicación la hace el instalador con sus cuentas. Si aún no las tiene,
   entrega la app funcionando en su móvil y di qué falta: avisos reales y publicación.

## Referencias

| Archivo | Para qué |
| --- | --- |
| `references/app-movil.md` | Expo, sesión, avisos y publicación en las tiendas |
| `references/arquitectura.md` | Rutas propias, aislamiento, sesiones y datos que guardas |
| `references/cliente-planta.md` | Qué planta es de quién y qué hacer cuando cambia |
| `references/api.md` | Rutas, formas reales, signos y cálculo del ahorro |
| `references/ejemplos.md` | Respuestas JSON de cada ruta, para simularlas |
| `references/alarmas-y-oportunidades.md` | Qué ve el cliente, qué ve el equipo y cómo se revisa |
| `references/costes.md` | Precio, caché y cuentas |
| `references/fabricantes.md` | Límites y rarezas de cada marca, y errores |
| `references/claves.md` | Login por navegador |
| `references/checklist.md` | Comprobación final |

Documentación: https://docs.suntropy.ai/connect-monitoring · Contrato:
https://api.suntropy.ai/openapi.json

Habla con el usuario en su idioma y escribe la app en el de sus clientes.
