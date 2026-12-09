# El formulario: pasos, configuración y resultados

La calculadora la diseña la web (sus componentes, sus estilos, su idioma). Esta es la secuencia que
funciona y la configuración de `public-view` que la condiciona. Respeta lo que el instalador ha
configurado en su SolarForm: es su forma de vender.

## Pasos

1. **Dirección** → `center` + `completeAddress` + `market` (país de la dirección). Ver `api.md`.
   - Mercados con cálculo: `es`, `pt`, `it`, `fr` (los de la calculadora oficial). Fuera de ellos,
     no prometas resultados.
   - `addressValidationMode` (`strict`, `standard`, `noStreetNumber`, `flexible`) dice cuánto exigir
     de la dirección (número, código postal).
2. **Tipo de consumidor** (si `consumerStepEnabled`): vivienda → `Domestic`; negocio → `Commercial`
   (o el patrón horario que elija: `Morning`, `Afternoon`, `Nightly`, `Balance`). Ofrece solo los
   tipos con `residentialConsumerTypeEnabled` / `commercialConsumerTypeEnabled`. **Comunidades no
   se pueden calcular por la API**: ocúltalas aunque estén activas. Por defecto,
   `defaultConsumptionPattern` o `Domestic`.
3. **Tejado** (si `inclinationStepEnabled` / `surfaceStepEnabled`): plano, inclinado, muy inclinado
   (respeta `hideFlatRoof`, `hideInclinedRoof`… y sus textos `textFlatRoof`…). Sin paso, usa
   `defaultInclination`/`defaultOrientation`.
4. **Consumo**: gasto mensual en € (`monthlySpending`) o consumo mensual en kWh
   (`monthlyConsumption`), según `defaultConsumptionIntroductionMode` y
   `showOnlyOneConsumptionFieldAtATime`. Pide el **mensual** y dilo en la etiqueta («¿Cuánto pagas de
   luz al mes?»). Valores típicos de vivienda: 40-200 €/mes.
5. **Botón «Calcular»** → estimación sin `save`.
6. **Resultados** (ver tabla en `api.md`), respetando `hideResults`, `hideFinalProjectPrice`,
   `hideROI`, `showLifetimeSavings`, `showFinancingInResults`, `showPaybackInYearsAndMonths`,
   `hideDecimalsInPrices`. Si `hideResults` está activo, pide los datos de contacto antes de enseñar
   nada y muestra solo una confirmación.
7. **Contacto y envío** → estimación con `save=true&email=…` (una vez).
   - Nombre (`enableRequiredNameField`), teléfono (`enableRequiredPhoneNumberField`; oculto si
     `hidePhoneFieldOnResults`), email (oculto si `hideEmailFieldOnResults`), comentario
     (`hideCommentField`), DNI/CIF (`showDniFieldOnResults`), prefijo (`showPhonePrefixFieldOnResults`).
   - **Campos personalizados** (`customFields[]`): pinta cada uno según `type` (`text`, `number`,
     `date`, `options` con `customFieldOptions`, `labels`…), con `label` y `description`, agrupados
     por `group`. Valida `required` tú mismo. Envíalos en `customFieldsValues` por
     `group.apiName` (o `otros`) y `apiName`.
   - **Privacidad**: casilla obligatoria enlazando a la política de privacidad **de la web del
     instalador** (o `privacyPolicy` de la configuración), y opcional la comercial
     (`advertisingPolicy`). Sin aceptación, no se envía. Respeta `hidePrivacyPolicyOnResults` y
     `privacyPolicyNoticeOnResults`.
8. **Confirmación**: «Te hemos enviado tu propuesta» y, si llega `shareableUrl`, un botón para verla.

## Aspecto

Usa el diseño de la web. Si no tiene uno claro, puedes tomar `themeColor`, `logoUrl`, `coverTitle`,
`coverSubtitle` y `formTitle` de `public-view`. La moneda no viene en la configuración: usa la del
país (€ en es/pt/it/fr) con el formato local (`Intl.NumberFormat`).

## Calidad

- Móvil primero; un paso por pantalla en móvil, todo en una columna.
- Etiquetas reales, mensajes de error junto al campo, foco al primer error, navegable con teclado.
- Estado de carga claro durante la estimación (tarda unos segundos).
- Textos honestos: los resultados son una estimación; el instalador confirmará con una visita.
- Si la web usa analítica, emite eventos propios (`calculadora_calcular`, `calculadora_lead`) sin datos personales.
