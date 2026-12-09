# Comprobación final (antes de decir «terminado»)

Recorre esta lista **ejecutando** cada punto, no de memoria. Si uno falla, arréglalo y vuelve a
empezar la lista.

## Seguridad
- [ ] `grep -rn "sun_" .` (excluyendo `.env*` ignorados) no encuentra la clave en ningún archivo versionado ni en el bundle del cliente (`.next/static`, `dist/`, `build/`, `public/`…).
- [ ] Ninguna variable con la clave lleva prefijo público (`NEXT_PUBLIC_`, `VITE_`, `PUBLIC_`, `NUXT_PUBLIC_`, `REACT_APP_`, `EXPO_PUBLIC_`).
- [ ] En la pestaña Red del navegador, ninguna petición va a `api.suntropy.ai`: todas van a las rutas propias de la web.
- [ ] Las rutas propias solo aceptan las 2-3 operaciones de la calculadora; una ruta inventada (p. ej. `/api/solar-calculator/../studies`) da 404.
- [ ] `GET /v2/me` con la clave de la web devuelve solo `["solar-form:write"]` (o, si no hubo más remedio, los permisos documentados en `claves.md`).
- [ ] La clave de preparación, si se usó, no está en ningún archivo y el usuario sabe que debe revocarla.

## Coste
- [ ] Cargar la página no llama a Suntropy (configuración cacheada): compruébalo en los logs del servidor recargando 3 veces.
- [ ] Teclear o mover controles no llama a la API; solo el botón «Calcular».
- [ ] El botón se deshabilita durante la petición; un doble clic hace una sola llamada.
- [ ] Captcha verificado en el servidor, límite por IP y honeypot activos.
- [ ] `save=true` solo se envía una vez por lead y solo tras aceptar la privacidad.

## Funcionamiento (con datos reales)
- [ ] Una dirección real del país del instalador y un consumo típico (p. ej. 80 €/mes) devuelven un resultado coherente: kWp razonables para ese consumo, ahorro anual positivo, retorno de pocos años. Si el resultado es absurdo, revisa unidades (€ frente a kWh, mensual frente a anual).
- [ ] Los errores de dominio (`422`) se muestran como mensajes útiles en el idioma de la web (p. ej. «No encontramos esa dirección»), no como JSON.
- [ ] Sin red o con `5xx`, el formulario muestra un mensaje y ofrece dejar el contacto.
- [ ] El lead de prueba aparece en Suntropy (lista de estudios / SolarForm). **Usa un correo del propio instalador** y avisa de que se ha creado un lead de prueba que puede borrar.
- [ ] Los campos personalizados obligatorios de `public-view` se piden y se envían.
- [ ] Se ve bien en móvil (la mayoría de visitas lo son) y es accesible: etiquetas en los campos, foco visible, se puede usar con teclado.

## Entrega al usuario
- [ ] Explicado dónde está el código (archivos creados o cambiados) y cómo poner la clave en producción en su hosting.
- [ ] Explicado el coste aproximado por visita y dónde ver el uso.
- [ ] Explicado cómo cambiar kits, precios y textos: desde la configuración de SolarForm en Suntropy, sin tocar código.
