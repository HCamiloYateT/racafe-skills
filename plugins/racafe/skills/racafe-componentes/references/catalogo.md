# Catálogo por necesidad

Índice de funciones exportadas en `main`. Confirmar los argumentos en la fuente antes de usar.

- [Formularios y campos](#formularios-y-campos)
- [Botones, avisos y modales](#botones-avisos-y-modales)
- [Presentación de datos](#presentación-de-datos)
- [Tablas](#tablas)
- [Módulos de interfaz](#módulos-de-interfaz)
- [Carga y errores](#carga-y-errores)
- [Formatos](#formatos)
- [Gráficos](#gráficos)
- [Texto, fechas y utilidades](#texto-fechas-y-utilidades)
- [Pronóstico y analítica](#pronóstico-y-analítica)
- [Correo](#correo)
- [Datos](#datos)

## Formularios y campos

Paquete `racafeForms`. `racafeFormsGallery()` abre una galería con ejemplos copiables.

| Necesidad | Función |
| --- | --- |
| Estructura | `racafeForm`, `racafeFormGroup`, `racafeFormRow`, `racafeFormFooter`, `racafeStack` |
| Texto | `racafeInputText`, `racafeInputTextArea`, `racafeInputReadOnly` |
| Número | `racafeInputNumeric` |
| Selección | `racafeInputSelect`, `racafeInputRadio`, `racafeInputCheckbox`, `racafeInputSwitch`, `racafeChecklist` |
| Fecha | `racafeInputDate`, `racafeInputDateRange`, `racafeInputDateTime`, `racafeInputMonth` |
| Archivo | `racafeInputFile` y, en el server, `racafeValidateInputFile` |
| Validar | `racafeFormValidation`; `racafeValidateForm` con `racafeShowValidation` para reglas puntuales |
| Actualizar desde el server | `racafeUpdateSelect`, `racafeUpdateNumeric`, `racafeUpdateDate`, `racafeUpdateDateRange`, `racafeUpdateMonth`, `racafeUpdateSwitch` |
| Habilitar o limpiar | `racafeUpdateEnabled`, `racafeEnable`, `racafeDisable`, `racafeToggle`, `racafeResetForm`, `racafeResetValidation` |

Lista que permite agregar opciones: `racafeModulos::ListaDesplegableAgregableUI` y `ListaDesplegableAgregable`.

## Botones, avisos y modales

Paquete `racafeForms`.

| Necesidad | Función |
| --- | --- |
| Botón | `racafeButton`, `racafeButtonSave`, `racafeButtonCancel`, `racafeButtonDelete`, `racafeUpdateButton` |
| Descarga | `racafeButtonDownload`; con validación, `racafeDownloadHandler` |
| Barra de acciones | `racafeActionBar` |
| Aviso breve | `racafeNotify`, `racafeRemoveNotify` |
| Alerta que exige atención | `racafeAlert` |
| Mensaje dentro del formulario | `racafeFormMessage`, `racafeNoticeList` |
| Confirmar | `racafeConfirm`, `racafeConfirmation` |
| Modal | `racafeModal`, `racafeModalDetail`, `racafeModalFooter` |
| Copiar | `racafeCopyButton`, `racafeCopyText`, `racafeCopyImage` |

## Presentación de datos

| Necesidad | Función |
| --- | --- |
| Panel o tarjeta | `racafeForms::racafePanel`, `racafeForms::racafeCard` |
| Indicadores | `racafeForms::racafeMetric`, `racafeForms::racafeMetricGrid` |
| Pares etiqueta y valor | `racafeForms::racafeInfoGrid`, `racafeForms::racafeInfoItem`, `racafeForms::racafeDetailSection` |
| Estado | `racafeForms::racafeStatusBadge`, `racafeForms::racafeDataBadge` |
| Fecha o total monetario | `racafeForms::racafeDateLabel`, `racafeForms::racafeMoneyTotal` |
| Pestañas o contenido desplegable | `racafeForms::racafeTabs`, `racafeForms::racafeDisclosure`, `racafeShiny::racafeCollapsible` |
| Listas | `racafeShiny::racafeListGroup`, `racafeShiny::racafeListItem`, `racafeShiny::racafeItemList` |
| Composición con participación | `racafeShiny::racafeCompositionList` |
| Etapas o procesos | `racafeShiny::racafeStepper`, `racafeShiny::racafeProcessList` |
| Datos por dimensión | `racafeShiny::racafeDetailColumns`, `racafeShiny::racafeDetailValue` |

## Tablas

| Necesidad | Función |
| --- | --- |
| Interactiva, con descarga o selección | `racafeModulos::TablaVancouverUI`, `racafeModulos::TablaVancouverServer` |
| Interactiva con detalle en modal | `racafeModulos::TablaVancouver` |
| Selección por celda | `racafeModulos::TablaVancouverCeldas` |
| Reactable con modal integrado | `racafeModulos::TablaReactable2UI`, `racafeModulos::TablaReactable2` |
| Estática con totales | `racafeShiny::racafeTableVancouver`, `racafeShiny::racafeTableNote` |
| Compacta en paneles | `racafeShiny::racafeCompactTable` |
| Ajustes sobre `gt` | `racafeShiny::gt_minimal_style`, `racafeShiny::gt_pct_style`, `racafeShiny::gt_var_style`, `racafeShiny::gt_mensaje_vacio` |

## Módulos de interfaz

Paquete `racafeModulos`.

| Necesidad | Función |
| --- | --- |
| Caja de valor | `cajaValor_ui`, `cajaValor_server` |
| Caja con detalle en modal | `cajaValorModal`, `CajaModalUI`, `CajaModal` |
| Tarjeta de indicador con acción | `TarjetaUI`, `Tarjeta` |
| Menú de avisos en el encabezado | `MenuHeaderUI`, `MenuHeaderServer` |
| Menú de acciones por fila | `MenuAccionesUI`, `MenuAccionesDependencies` |
| Kanban | `TableroKanbanUI`, `ColumnaKanbanUI`, `TarjetaKanbanUI`, `TableroTareasTarjetas` |
| Línea de tiempo | `TimelineUI`; con actualización desde el server, `racafeShiny::racafeTimeline` |

## Carga y errores

Paquete `racafeShiny`.

| Necesidad | Función |
| --- | --- |
| Inicio de la app | `racafePreloader` |
| Actividad por botón | `racafeLoaderUI`, una sola vez en el body |
| Cubrir un contenedor | `racafeOverlayLoader`, `racafeUpdateOverlayLoader`, `racafeLoader` |
| Render con manejo de error corporativo | `racafeRenderUI`, `racafeRenderPlot`, `racafeRenderPlotly` |

## Formatos

Paquete `racafeShiny`.

| Necesidad | Función |
| --- | --- |
| Formato registrado | `ObtenerFormato("coma")(x)`; ver nombres con `ListarFormatos()` |
| Número con estilo HTML | `FormatearNumero` |
| Texto con estilo HTML | `FormatearTexto` |
| Formato para JavaScript o D3 | `FormatoJS`, `FormatoD3` |
| Color por cumplimiento | `col_kpi`, `chr_kpi` |

## Gráficos

Paquete `racafeGraph`.

| Necesidad | Función |
| --- | --- |
| Tema | `tema_racafe_plotly`, `tema_racafe_ggplot`, `aplicar_tipografia_plotly` |
| Colores | `ColoresRacafe`, `ColoresGreenBlue` |
| Líneas de referencia | `vline`, `hline` |
| Gráficos listos | `racafeWaterfallChart`, `ImprimirAnillo`, `ImprimeSankey`, `ImprimirDensidad` |

## Texto, fechas y utilidades

Paquete `racafeCore`.

| Necesidad | Función |
| --- | --- |
| Valor vacío o validaciones | `EsVacio`, `EsNumero`, `EsEnteroPositivo`, `EsEmail`, `EsNumTelefono` |
| Limpiar texto | `LimpiarCadena`, `LimpiarNombres`, `UnirCadenas`, `IdentificadorTexto` |
| Fechas | `PrimerDia`, `FechaTexto`, `EdadCumplida` |
| Agrupar categorías menores | `RecodificarTop`, `TopAbsoluto`, `TopRelativo` |
| Unir tablas y revisar llaves | `left_join_all`, `bind_rows_na`, `RevisarDuplicados` |
| Cálculo | `Variacion`, `Moda`, `RedondearMultiplo`, `SumaEstricta`, `ValorOCero`, `SiError_0` |
| Cargar scripts de una carpeta | `load_modules` |

`SiError_0` y `ValorOCero` convierten problemas en cero: usarlas solo si cero es un valor correcto para el negocio.

## Pronóstico y analítica

Paquete `racafeForecast`.

| Necesidad | Función |
| --- | --- |
| Flujo completo de pronóstico | `Pronosticar`; luego `PronMetricas`, `PronSeleccionar`, `PronSerie`, `PronMensual` |
| Imputar faltantes | `aplicar_imputacion` |
| Valor y recompra de clientes | `AjustarBGNBD`, `PredecirBGNBD` |
| Canasta de compra | `ConjuntosFrecuentes`, `ReglasAsociacion`, `ValidarReglasAsociacion` |

## Correo

Paquete `racafeMail`. `racafeMailPreview` y `racafeMailRender` no envían; `racafeMailEnviar` y los atajos
`racafeMailOTP`, `racafeMailInvitacion`, `racafeMailNotificacion` y `racafeMailConfirmacion` sí. No ejecutar envíos para
probar sin autorización expresa.

## Datos

Lectura y escritura con `racafeBD` y archivos de Microsoft 365 con `racafeDrive`: ver el skill `racafe-datos`.
