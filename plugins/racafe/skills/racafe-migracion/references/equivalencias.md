# Equivalencias y diferencias

Comprobadas en la fuente de racafeForms 0.8.1 y racafeShiny 1.6.0. En otra versión, confirmar la firma.

## Avisos

| Antes | Después |
| --- | --- |
| `showNotification("Guardado", type = "message")` | `racafeForms::racafeNotify(session, "Guardado", type = "success")` |

- `session` es el primer argumento y el texto principal es `title`; el detalle va en `text`.
- Tipos: `info`, `success`, `warning` y `error`. `"message"` y `"default"` no existen: elegir según el sentido del
  aviso.
- `title` y `text` son texto, no HTML.
- Si el código usa `removeNotification(id)`, cambiarlo por `racafeRemoveNotify(id, session)`.

## Botones

| Antes | Después |
| --- | --- |
| `actionButton()`, `racafeShiny::Boton()` | `racafeForms::racafeButton()` |
| `downloadButton()`, `racafeShiny::BotonDescarga()` | `racafeForms::racafeButtonDownload()` |

- `Boton()` tiene por defecto la etiqueta "Guardar" y un icono de disquete; `racafeButton()` exige `label` y no pone
  icono.
- `Boton()` y `BotonDescarga()` alinean a la derecha dentro de su propio contenedor. Los nuevos no alinean: usar
  `racafeFormFooter()` o `racafeActionBar()`.
- Los colores libres pasan a `variant`: `primary`, `secondary`, `success`, `warning`, `danger` o `ghost`.
- El tamaño va de `xxs` a `lg`; `xl` y `xxl` no existen.
- `icono` pasa a `icon`, y `titulo` a `title`. `BotonDescarga()` usa `button_id`; el nuevo, `id`.

## Selectores

| Antes | Después |
| --- | --- |
| `pickerInput()`, `selectInput()`, `racafeShiny::ListaDesplegable()` | `racafeForms::racafeInputSelect()` |

| Comportamiento | `ListaDesplegable()` | `racafeInputSelect()` |
| --- | --- | --- |
| Selección múltiple | `TRUE` | `FALSE` |
| Valor inicial | Todas las opciones | Ninguna |
| Opción vacía en selección única | No | Sí: agrega `""` con la etiqueta "Ninguno" |
| Mayúsculas | Como vienen | Las muestra en mayúscula; el valor no cambia |

- Para conservar un `ListaDesplegable()` predeterminado: `multiple = TRUE, selected = opciones`.
- En selección única, el server puede recibir `""`: comprobar con `racafeCore::EsVacio()`, o usar `empty = FALSE`.
- Frente a `selectInput()`, que marca la primera opción, el nuevo empieza vacío salvo con `empty = FALSE`.
- `updatePickerInput()` y `updateSelectInput()` pasan a `racafeUpdateSelect(session, "id", ...)`. Si cambian las
  opciones y no se indica `selected`, conserva las que sigan siendo válidas.

## Números y fechas

| Antes | Después |
| --- | --- |
| `numericInput()`, `racafeShiny::InputNumero()`, `InputDinero()`, `InputPorcentaje()` | `racafeForms::racafeInputNumeric()` con `format` |
| `dateInput()`, `racafeShiny::InputFecha()` | `racafeForms::racafeInputDate()` |
| `racafeShiny::InputMes()` | `racafeForms::racafeInputMonth()` |

- `format` admite `integer`, `number`, `currency`, `percent`, `factor`, `kg`, `sacks`, `cop` y `usd`. Los decimales
  cambian según el formato: indicar `decimals` para conservar los actuales.
- Comprobar la escala de los porcentajes (15 o 0.15) antes y después.
- Cambiar también las actualizaciones: `updateNumericInput()` pasa a `racafeUpdateNumeric()`. Para fechas,
  `racafeUpdateDate()` o `racafeUpdateMonth()`.
- `racafeInputMonth()` entrega el primer día del mes. `InputMes()` podía iniciar con otro día: revisar comparaciones.
- `min_date` y `max_date` pasan a `min` y `max`; `tipo` pasa a `view` (`day`, `month`, `year`). La fecha se muestra como
  `dd/MM/yyyy`.

## Interruptores y opciones

| Antes | Después |
| --- | --- |
| `materialSwitch()`, `racafeShiny::BotonEstado()` | `racafeForms::racafeInputSwitch()` |
| `radioButtons()`, `radioGroupButtons()`, `racafeShiny::BotonesRadiales()` | `racafeForms::racafeInputRadio()` |

- `racafeInputRadio()` muestra opciones radiales, no un grupo de botones: es un cambio visible.

## Modales y confirmaciones

| Antes | Después |
| --- | --- |
| `modalDialog()` | `racafeForms::racafeModal()` o `racafeModalDetail()` |
| Confirmación sin detalle | `racafeForms::racafeConfirm()` |
| Confirmación con resumen | `racafeForms::racafeConfirmation()` |

Las dos confirmaciones responden distinto:

```r
# racafeConfirm() se muestra sola y devuelve TRUE o FALSE en input$confirmar
racafeForms::racafeConfirm(session, "confirmar", "Eliminar", "¿Desea continuar?", ns = session$ns)
shiny::observeEvent(input$confirmar, {
  if (!isTRUE(input$confirmar)) return()
  eliminar()
})

# racafeConfirmation() devuelve la UI: hay que mostrarla y cerrarla; el botón cuenta clics
shiny::showModal(racafeForms::racafeConfirmation("confirmar", list(Cliente = nombre), ns = session$ns))
shiny::observeEvent(input$confirmar, {
  shiny::removeModal()
  eliminar()
})
```

Sin `isTRUE()`, cancelar en `racafeConfirm()` también ejecutaría la acción. Registrar cada observer una sola vez,
fuera del que abre el modal.

## Cajas de valor y tablas

- `racafeShiny::cajaValor_ui()` y `cajaValor_server()` existen con el mismo nombre en `racafeModulos`. Cambiar la UI y
  el server a la vez; no combinar paquetes.
- Al cambiar una tabla, comprobar columnas visibles, orden, formato numérico, selección y lo que recibe el server al
  seleccionar.
