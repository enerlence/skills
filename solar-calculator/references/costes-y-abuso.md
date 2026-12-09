# Costes y abuso: una calculadora pública no puede ser un grifo abierto

La API v2 se paga por uso: **cada petición admitida cuesta** (5 € por cada 1.000, antes de
impuestos; la cuenta tiene un crédito mensual incluido que comparte con Suntropy Connect). La
calculadora es pública: bots, recargas y formularios mal hechos se traducen en dinero del
instalador. Implementa todo lo de esta página; no es opcional.

Consulta el precio vigente en https://docs.suntropy.ai/usage antes de dar cifras al usuario.

## Cuántas peticiones debe gastar una visita

| Momento | Peticiones a Suntropy |
| --- | --- |
| Cargar el formulario | **0** (configuración cacheada) |
| Pulsar «Calcular» | **1** estimación |
| Cambiar un dato y recalcular | 1 por recálculo, **solo al pulsar el botón** |
| Enviar el lead | **1** estimación con `save=true` |

Una visita normal: 1-3 peticiones. Si tu implementación hace más, hay un fallo.

## Reglas

1. **Nunca estimes en `onChange`, al teclear ni al mover un deslizador.** Solo al pulsar un botón
   explícito, con el botón deshabilitado mientras hay una petición en curso (evita el doble clic).
2. **Cachea `public-view` en el servidor** (memoria, KV, transient de WordPress, `fetch` con
   `revalidate`…) entre 10 minutos y 1 hora. Cambia muy poco; si el instalador cambia su
   configuración, verá el cambio al caducar.
3. **Cachea estimaciones idénticas** unos minutos (clave = hash del cuerpo validado). La misma
   dirección y el mismo consumo dan el mismo resultado.
4. **Valida en el servidor antes de llamar**: tipos, rangos razonables (consumo > 0 y por debajo de
   un máximo sensato, coordenadas dentro del país), campos obligatorios. Un cuerpo inválido rechazado
   por tu servidor no cuesta; uno rechazado por la API, sí (cuenta toda petición autenticada, también
   las que devuelven error).
5. **Protección anti-bots en el endpoint de estimación y en el de lead**: Cloudflare Turnstile,
   hCaptcha o reCAPTCHA (lo que ya use la web; si no usa ninguno, Turnstile es gratuito y no molesta).
   Verifica el token **en el servidor** antes de llamar a Suntropy.
6. **Límite por IP** en tus rutas propias, por ejemplo 10 estimaciones/10 min y 3 leads/hora. Usa lo
   que tenga la plataforma (middleware, KV, Upstash, transients, `wp_cache`…). Responde `429` propio
   sin llamar a Suntropy.
7. **Honeypot** en el formulario (campo oculto que un humano no rellena) y tiempo mínimo de relleno.
8. **`save=true` solo una vez por lead**: tras el envío correcto, deshabilita el botón y guarda en la
   sesión que ya se envió. Repetirlo crea otro estudio y otro lead.
9. **No reintentes en bucle.** Reintenta como mucho una vez ante `502/503/504` y nunca ante `4xx`.
   Ante `429` de Suntropy, respeta `Retry-After`.
10. **Comprueba el origen** (`Origin`/`Referer` del propio dominio) en las rutas propias. No es una
    defensa completa, pero corta el uso directo más tosco.

## Cuando se acaba el saldo

Si el saldo no alcanza y no hay tarjeta, si se llega al límite de gasto, si hay una factura
pendiente o la cuenta está pausada, la API responde `402 PAYMENT_REQUIRED` (motivo en
`error.details.reason`); si la facturación no responde, `503 BILLING_UNAVAILABLE`. La calculadora debe:
- mostrar un mensaje amable («La calculadora no está disponible ahora mismo, déjanos tus datos y
  te llamamos») y **seguir recogiendo el contacto** por la vía habitual de la web (formulario de
  contacto, correo), para que no se pierda el lead;
- registrar el error en el servidor para que el instalador se entere.

## Qué contarle al instalador al terminar

- Cuántas peticiones gasta una visita con su implementación y un cálculo orientativo
  (por ejemplo, 1.000 visitas que calculan ≈ 2.000 peticiones ≈ 10 €; compruébalo con el precio vigente).
- Dónde ver el uso: **Configuración → Automatizaciones → API pública** (registro y contador mensual).
- Que puede fijar un límite de gasto en su cuenta.
