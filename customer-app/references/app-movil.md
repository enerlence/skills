# La app

## Tecnología

**Expo (React Native)**, salvo que el instalador ya tenga una app: un solo código para iPhone y Android,
se prueba en el móvil en minutos y se publica sin un Mac con EAS Build. Usa la versión estable de
Expo y añade paquetes con `npx expo install`, que elige la versión compatible.

No metas la web en un WebView: Apple rechaza las apps que sólo envuelven una página (norma 4.2).

## Qué va en la app y qué no

La app se puede abrir y leer. **Nada de lo que lleva dentro es secreto**, tampoco las variables
`EXPO_PUBLIC_*`.

| En la app | En tu servidor |
| --- | --- |
| La dirección de tu servidor | La clave `sun_` |
| La sesión del cliente | Qué plantas tiene cada cliente |
| Pantallas y textos | Precios, alarmas, caché, envío de avisos |

La app llama a tu servidor. Nunca a `api.suntropy.ai`.

## Pantallas

1. **Entrar.** Correo y contraseña o enlace por correo. Sin registro: las cuentas las crea el instalador.
2. **Hoy.** Estado en una frase, lo que pasa ahora y lo producido hoy.
3. **Energía.** Hoy, mes y año. Ahorro estimado, gráfico y totales.
4. **Ayuda.** Escribir al instalador, activar avisos y salir.

Con varias instalaciones, un selector arriba. El equipo del instalador trabaja mejor en una web:
revisa muchas plantas y escribe. No hace falta otra app.

## Sesión

- El servidor devuelve un token al azar y guarda sólo su huella. La app lo manda en
  `Authorization: Bearer`.
- Guárdalo con `expo-secure-store` (llavero del iPhone, Keystore en Android). Nunca en AsyncStorage.
- Que dure meses: nadie quiere escribir la contraseña cada mañana. 90 días es razonable, y tiene que
  poder anularse desde el servidor.
- En iPhone, el llavero sobrevive a desinstalar la app. En el primer arranque tras instalarla, borra el
  token guardado.
- Con un 401, borra el token y vuelve a la entrada.
- En el servidor, acepta el token de la app sin comprobar `Origin`, pero sigue comprobándolo cuando la
  sesión venga en una cookie.

## Datos

- Lee al abrir, al volver a primer plano si han pasado 5 minutos y al tirar hacia abajo. **Nunca en
  segundo plano.**
- Si una lectura falla, deja en pantalla lo que había y di por qué.
- Sin internet, un mensaje y un botón para volver a probar. No cierres la sesión.
- No dependas de `Intl` para los números: algunos motores de Android no traen el formato español.

## Avisos al móvil

Avisa cuando **una persona del equipo escribe al cliente**. No con cada alarma: muchas se arreglan
solas, y cinco avisos de madrugada acaban en una app desinstalada.

```
Alarma → el equipo la revisa → escribe una frase → se guarda → aviso al móvil → el cliente la abre
```

- `expo-notifications` en la app y el servicio de Expo en el servidor
  (`POST https://exp.host/--/api/v2/push/send`).
- Pide permiso **desde un botón**, cuando el cliente ya sabe para qué es. En iPhone sólo hay una
  oportunidad.
- **No pongas el mensaje, la dirección ni el consumo en el aviso.** Pasa por Expo y por Apple o Google,
  y se ve con el móvil bloqueado. «Te hemos escrito sobre tu instalación» basta.
- Guarda el identificador del móvil con la sesión. Al salir, bórralo: si no, el siguiente que use ese
  teléfono recibe avisos de otra casa.
- Vuelve a pedir el identificador al abrir la app y mándalo si ha cambiado.
- `DeviceNotRegistered` puede llegar en el envío o en el recibo. Pide los recibos a los 15 minutos
  (`POST https://exp.host/--/api/v2/push/getReceipts`) y olvida esos móviles.
- En Android, crea un canal (`setNotificationChannelAsync`) antes de pedir permiso.
- Si alguien sale sin internet, borra el token en el móvil y anula la sesión en cuanto haya conexión.
- Si el aviso falla, el mensaje sigue guardado y se ve al abrir la app.
- Hace falta un proyecto de EAS (`extra.eas.projectId`), la clave de avisos de Apple y Firebase para
  Android. No funciona en Expo Go para Android: usa una versión de desarrollo.

## Probarla

```bash
EXPO_PUBLIC_API_URL=https://<tu servidor> npx expo start   # QR para el móvil
npx expo run:ios · npx expo run:android                   # app completa
npx expo-doctor                                           # versiones y configuración
```

En el móvil, `127.0.0.1` es el propio móvil: usa la dirección de tu ordenador en la red o un servidor
de pruebas con HTTPS. Android bloquea `http://` en la versión final.

## Publicarla

| | Apple | Google |
| --- | --- | --- |
| Cuenta | 99 $ al año, **a nombre de la empresa** (pide número D-U-N-S) | 25 $ una vez |
| Prueba con clientes | TestFlight | Prueba interna o cerrada |
| Revisión | Cada versión | Cada versión |

- **La app la publica el instalador con su propia cuenta.** Apple rechaza las apps hechas con
  una plantilla comercial si las sube un tercero en nombre del cliente (norma 4.2.6).
- En Google, mejor cuenta de **organización**: a las personales nuevas les pide 12 personas probando la
  app durante 14 días antes de publicar.
- **Da una cuenta de prueba al revisor**, con una planta de ejemplo. Sin ella la rechazan. Que no sea la
  de un cliente.
- Rellena la ficha de privacidad: correo, datos de consumo e identificador para avisos.
- Si la app deja **crear** una cuenta, tiene que dejar borrarla (norma 5.1.1). Si las crea el
  instalador, no hace falta, pero di cómo pedir la baja.
- Política de privacidad con enlace público, e icono de 1024 × 1024 sin transparencia.
- El nombre del paquete (`es.misolar.app`) no se puede cambiar después.

Comprueba las normas y los precios antes de decírselos al instalador: cambian.
