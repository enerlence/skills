# Límites de los fabricantes y errores

Cada fabricante limita su API. Suntropy espacia las llamadas y guarda las respuestas, pero no puede
dar un dato que el fabricante no deja leer. `GET /quotas` dice el límite, lo gastado y hasta cuándo
dura la pausa de cada cuenta. Consúltalo: las cifras cambian.

| Marca | Límite | Qué supone en la app |
| --- | --- | --- |
| Huawei | Tiempo real cada 5 min. Cupo diario por consulta, sin cifra publicada | Sin potencia de planta. Hoy, sólo producción por horas |
| GoodWe | No publicado. Si corta, pausa la cuenta unos minutos | Enseña el último dato |
| Sungrow | 2.000 a la hora y 100.000 al mes, compartido | Tiempo real cada 5 min |
| Deye | 60 por minuto y 100.000 al mes, compartido | `stale` si el registrador no envía |
| Solis | 10 por segundo | Sin complicaciones |
| Growatt | Lista de plantas y energía, 10 veces al día | La energía de hoy se mueve pocas veces |
| Enphase (cuenta de instalador) | 10.000 al mes | Sin potencia de red. La batería es la de los últimos 15 min |
| Enphase (autorizada por el propietario) | 10 por minuto y 1.000 al mes | Con la aplicación propia del instalador, el cupo es el suyo |
| Fronius | 1.000 por minuto. **Fronius cobra cada dato** | Alarga la caché |
| SolarEdge | 10 por minuto y un tope al mes | Se actualiza cada 15 min |
| Fox ESS | 1.440 al día por inversor | Puede faltar la energía de hoy en el estado: usa la de `/energy` |
| Ingeteam | 20 por minuto | Muestras cada 15 min |
| Victron | Unas 3 por segundo | Sin complicaciones |
| Riello, GreenHeiss | No publicado | Portales lentos: cuenta con algún `502` |

«Compartido» significa que el cupo es el de la aplicación de Suntropy en ese fabricante, para todos
sus clientes. Otro motivo para no consultar de más.

No escribas código por marca. Comprueba qué ha llegado: si hay `flow`, si hay consumo, si hay total.

## Errores

| Respuesta | Causa | Qué hace la app |
| --- | --- | --- |
| `401` | Clave revocada o mal puesta | Mensaje general y aviso al instalador |
| `402` | Sin saldo, límite de gasto o factura pendiente (`details.reason`) | Último dato y aviso al instalador |
| `403 INSUFFICIENT_SCOPE` | Falta `monitoring:read` | Clave nueva |
| `429 PROVIDER_QUOTA` | Ha cortado el fabricante | Último dato con su hora. No repitas antes de `Retry-After`. Pausa sólo esa cuenta conectada: las dos primeras partes del id. Si el cupo es compartido, caerán todas las de la marca |
| `429 RATE_LIMITED` | Límite por minuto de tu cuenta de Suntropy | Para todas las llamadas hasta `Retry-After` |
| `502 PROVIDER_UNAVAILABLE` | El portal del fabricante no responde | Último dato; si no hay, «vuelve a probar en unos minutos» |
| `200` con `issues` | Una cuenta ha fallado y las demás no | Usa lo que ha llegado y dilo en la vista del equipo |

- Tiempo máximo por petición: 30 segundos. La primera lectura del día puede tardar más de 10.
- Carga el estado y la energía por separado, para que una marca lenta no bloquee la pantalla.
- Apunta estado, `code` y `requestId`. Nunca la clave, la dirección ni el consumo del cliente.
