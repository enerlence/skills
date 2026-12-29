# Alarmas y oportunidades

El cliente quiere saber si su casa va bien. El equipo necesita saber qué hacer. Son dos pantallas.

## Lo que ve el cliente

| Situación | Texto |
| --- | --- |
| `healthy` y sin alarmas serias | Todo funciona |
| `faulty`, o una alarma `critical` o `major` | Tu instalación ha dado un aviso. Escríbenos |
| `disconnected` | Sin conexión con tu inversor. Puede seguir produciendo |
| `unknown` o sin respuesta | Sin datos de estado |

Si coinciden varias, manda la primera de esta lista: mensaje del equipo, `disconnected`, alarma seria
sin decidir, `faulty`, `healthy`. `faulty` no cuenta si la planta tiene alarmas serias y el equipo las
ha descartado todas: el fabricante puede tardar en cambiar el estado.

- Sin códigos ni nombres del fabricante: están en inglés y pensados para un técnico.
- Las leves no se le enseñan. Las ve el equipo.
- Si el equipo le ha escrito, ese mensaje sustituye al texto general.
- Si fallan las alarmas pero no el estado, enseña el estado. No digas «todo funciona» si no pudiste
  leer ninguno de los dos.

## Lo que ve el equipo

`GET /alarms?state=open` trae por alarma: `id` (`alm_…`, estable), `plantId`, `plantName`, `severity`
(`critical`, `major`, `minor`, `warning`, `unknown`), `name`, `cause`, `suggestion`, `raisedAt`,
`deviceName` y `source`.

- **Sin `source`**: la ha dado el fabricante.
- **`source: "analysis"`**: la ha encontrado el análisis semanal de Suntropy comparando lo que la
  planta produjo con lo que se esperaba (`ANALYSIS_DROP`, `ANALYSIS_STOP`, `ANALYSIS_NO_DATA`,
  `ANALYSIS_DEGRADATION`…). Muchas no tienen alarma del fabricante.

Junta cada alarma con su cliente y ordénalas por gravedad y fecha. Cada una acaba en una de estas:

1. **Mensaje al cliente.** El equipo escribe una frase y aparece en su app y le llega un aviso al móvil.
2. **Descartada.** Deja de contar para el cliente. Si no hay otra, vuelve a ver «Todo funciona».
3. **Sin decidir.** Sigue arriba.

**Guarda la decisión en tu base de datos**, por `id` de alarma. Marcarla como leída en Suntropy
(`POST /alarms/read`) o silenciarla pide `monitoring:write`, y el servidor no necesita ese permiso.

Cuando la alarma se cierra, sale de la lista y el mensaje desaparece solo. Pero la lista que tienes en
caché puede ser más vieja que el mensaje: **enseña también los mensajes escritos después de la última
lectura de alarmas**. Si no, el cliente toca el aviso y no encuentra nada.

## Vigilancia

Con la vigilancia activada, Suntropy lee las alarmas de esa marca cada 10-30 minutos y las guarda 30
días después de cerrarse. Sin ella, `/alarms` pregunta al fabricante en ese momento y tarda más. Se
activa en Suntropy; `GET /alarm-watch` dice qué marcas la tienen.

La respuesta puede traer `issues` con las cuentas que han fallado y `resumesAt`. Enséñalo: **una lista
corta no es lo mismo que pocas alarmas.**

La API no llama a tu servidor cuando salta una alarma. Para enterarte sin abrir la web, usa los
avisos de Suntropy.

## Oportunidades

`GET /opportunities` trae `name`, `cause`, `suggestion` y `opportunity` con `type`:

| `type` | Qué ha visto |
| --- | --- |
| `ev` | El consumo ha subido con la forma de un coche eléctrico |
| `new_load` | Hay un consumo nuevo durante todo el día |
| `heating`, `cooling`, `climate` | Más climatización |
| `activity`, `consumption` | Más consumo, por actividad o sin causa clara |
| `battery` | `reason: "export"` vierte mucho y no tiene batería; `expand`, la que tiene se queda corta; `curtailment`, el antivertido está tirando energía |

- **Nunca en la app del cliente.** Decide el instalador a quién llamar.
- `savingsEurYear` usa **precios de referencia** (`prices.reference: true`). No lo copies en una
  oferta: haz el estudio con la tarifa del cliente.
- `suspect: "meter_change"`: el salto es tan grande que puede ser el contador. Compruébalo antes.
- `stale: true`: empezó hace tiempo. No la presentes como nueva.
- El análisis es semanal: con leerlas una o dos veces al día sobra.
