# Qué planta es de quién

Suntropy sabe qué plantas hay en la cuenta. **No sabe de qué cliente es cada una**: eso lo guardas tú.
Un error aquí le enseña a una persona el consumo de la casa de otra.

## Con qué cuentas

`GET /plants` da `id`, `name`, `address`, `capacityKwp`, `provider` y `connectionLabel`. La dirección
y la potencia faltan a menudo. El nombre lo escribió alguien en la app del fabricante: puede ser
«García», «Nave 2» o el número del registrador.

## En qué orden buscar

1. **Número de serie del inversor.** `GET /plants/{id}/devices` lo da (`kind: "inverter"`, `serial`) en
   casi todas las marcas. Si el instalador lo tiene en la ficha de obra, la pareja es segura.
   Cuesta una petición por planta: hazlo una vez y guárdalo.
2. **Invitación al propietario** (sólo Enphase). Si la planta entró porque el dueño la autorizó, el
   enlace ya llevaba su nombre en `label`.
3. **Nombre y dirección.** Sólo para proponer. Quita tildes y palabras como «casa», «planta» o
   «calle», y exige dos coincidencias. Un apellido solo no basta. Si hay empate, no propongas a nadie.

Enseña una tabla con planta, cliente propuesto, motivo y confianza. **El instalador confirma cada
fila.** Lo dudoso se queda sin asignar: una planta que nadie ve es mejor que una que ve quien no debe.

## El id de la planta

`huawei:3f2a9c1e:NE=33554875` es marca, cuenta conectada e id del fabricante.

- Cópialo entero y como texto. Lleva `:` y `=`: en la ruta va con `encodeURIComponent`.
- **La parte central es la cuenta conectada.** Si el instalador borra la cuenta en Suntropy y la vuelve
  a conectar, todos sus ids cambian y la app deja de encontrar las plantas.
- La misma planta puede salir dos veces si dos cuentas la ven. Son ids distintos: usa uno.

## Mantenerlo al día

Compara la lista de plantas con tus parejas cada vez que el equipo abra su vista:

| Qué ves | Qué ha pasado | Qué haces |
| --- | --- | --- |
| Planta sin cliente | Instalación nueva | Propón y pide confirmación |
| Pareja cuya planta no está, o sale en `unknownPlantIds` | Cuenta reconectada o permiso retirado | Busca el mismo número de serie; el equipo confirma el id nuevo |
| Una planta con dos clientes | Copropietarios, o un error | Pregunta |

Si `GET /plants` trae algo en `issues`, una cuenta no ha respondido y la lista está incompleta. **No
des ninguna planta por perdida en ese caso.**

Cuando una casa cambia de dueño, cierra la pareja con fecha y crea otra. El nuevo dueño no tiene por
qué ver el consumo del anterior: guarda `desde` y no le enseñes periodos previos. En la vista
de ese año, pide ese mes por días: por meses, el primero mezcla a los dos.
