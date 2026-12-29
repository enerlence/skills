# Costes

Confirma los precios en https://www.suntropy.ai/connect/monitorizacion/ y
https://docs.suntropy.ai/usage antes de dar cifras. Sin impuestos:

| Concepto | Precio |
| --- | --- |
| Planta conectada | 0,50 € al mes hasta 100. Después baja por tramos: 0,40 €, 0,35 €, 0,30 € y 0,25 € |
| Petición a la API con respuesta 2xx | 0,005 € |
| Análisis de producción | 0,05 € por planta y semana. Se puede apagar |
| Vigilancia de alarmas | Sin coste adicional |
| Incluido | 5 € al mes para todo lo anterior |

Las plantas se pagan por estar conectadas a Connect, haya app o no.

## Cuántas peticiones gastar

| Momento | Peticiones |
| --- | --- |
| Abrir la app | 2: estado y alarmas |
| Mirar la energía de hoy, del mes y del año | 1 cada una |
| Volver a ella pasados 5 minutos, o tirar hacia abajo | Hasta 2, según la caché |
| Abrir la web del equipo | 4 para toda la cuenta, hasta 100 plantas |

100 clientes × 4 visitas al mes × 5 peticiones = 2.000 peticiones = 10 €. Con las plantas y el
saldo incluido: 50 + 10 − 5 = **55 € al mes**. El análisis suma unos 22 €.

Fuera de Suntropy: las cuentas de Apple (99 $ al año) y Google (25 $ una vez), y el servidor.

## Caché en tu servidor

| Dato | Tiempo |
| --- | --- |
| Estado | 5 min |
| Alarmas y resumen | 15 min |
| Energía por horas | 15 min |
| Energía por días o meses | 1 h |
| Lista de plantas | 6 h |
| Oportunidades | 12 h |

Si el estado guardado es de otro día de la planta, no enseñes su `energyTodayKwh`: es la energía de ayer.

Suntropy también tiene caché, pero **una respuesta suya desde caché cuenta como petición**. La que
ahorra dinero es la tuya. En un hosting sin memoria compartida, usa Redis o la caché de la plataforma.

## Reglas

1. Diez visitas a la vez piden una sola vez: comparte la petición en curso.
2. Refresca sólo con la app en pantalla.
3. Nada de tareas que lean todas las plantas cada pocos minutos: 100 plantas cada 5 minutos son
   864.000 peticiones al mes, 4.320 €.
4. Para saber cómo van todas, `/summary` y no planta a planta.
5. Con `402`, la app enseña el último dato y avisa al instalador, no al cliente: una franja
   en la web del equipo y un correo, una vez al día como mucho. Haz lo mismo con `401`.
