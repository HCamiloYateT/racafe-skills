---
name: racafe-code-style
description: Convenciones de estilo de código R/Shiny/tidyverse de Camilo para el ecosistema racafeBD, racafeShiny, racafe y racafeModulos. Usala SIEMPRE que se escriba, edite o revise código R (módulos Shiny, UI, server, pipelines, ETL) en este contexto, y especialmente cuando el usuario pida una edición puntual o quirúrgica de un script existente, por ejemplo pidiendo no reescribir todo, cambiar solo una parte, o mantener el estilo original. Cubre formato de paréntesis en firmas y llamadas, ruptura condicional de pipes, comentarios de sección tipo XXX ----, prefijo de punto para objetos privados del módulo, namespacing con doble dos puntos, longitud de línea y reglas de edición mínima sin refactor. Aplica también aunque el usuario no mencione el nombre del skill explícitamente.
---

# Racafe Code Style (R / Shiny / tidyverse)

Skill de referencia de estilo. No es un flujo de trabajo por pasos: es un
conjunto de reglas de formato y edición que se deben aplicar cada vez que se
escribe o modifica código R/Shiny en el ecosistema de Camilo
(racafeBD, racafeShiny, racafe, racafeModulos).

## Cuándo aplica

- Cualquier tarea de escritura o edición de código R/Shiny en este contexto.
- Especialmente crítico cuando el usuario pide una **edición puntual** sobre
  un script ya existente (ver sección "Modo edición quirúrgica").
- Aplica a módulos Shiny, UI (`bs4Dash`), server, pipelines ETL y código
  tidyverse en general.

## 1. Formato general

- Ninguna línea debe superar **120 caracteres** (salvo que el usuario indique
  otro límite explícito, p. ej. 100).
- Si una llamada/firma cabe en una sola línea sin pasar el límite, se deja
  en una sola línea.
- Asignación: `obj <- valor`. Argumentos con nombre: `param = valor`.
- Espacio después de coma y alrededor de `=`; **sin espacio** después de `(`
  ni antes de `)`.
- Bloques `{}`: apertura en la misma línea, contenido indentado, cierre en
  línea separada y alineada.

## 2. Paréntesis en firmas y llamadas

- `function(id, usuario, codigo_contacto)` — sin espacio interno.
- Cuando una llamada tiene muchos argumentos, se abre en la misma línea del
  nombre de la función y los argumentos que continúan en líneas siguientes
  se **alinean en columna bajo el primer argumento** (indentación por
  alineación, no por múltiplos fijos de espacios):

```r
ListaDesplegable(ns("GES_Tipo"), label = Obligatorio("Tipo de Gestión"),
                 choices = .TIPOS_RELACIONAMIENTO, selected = NULL, multiple = FALSE),
```

- Llamadas anidadas cortas se mantienen inline: `Obligatorio("Comentario")`,
  `ns(paste0("REC_Cumplir_", dat$IdRecordatorio[i]))`.

## 3. Pipes (`%>%`) — ruptura condicional

Regla real observada: el pipe se rompe en varias líneas **solo cuando no
cabe en una sola línea** dentro del límite de caracteres. Si cabe, se deja
inline. No es una regla fija de "una operación por línea siempre".

```r
# No cabe en una línea -> se rompe, %>% al final de la primera línea
fila_actual <- listar_recordatorio(codigo_contacto()) %>%
  filter(IdRecordatorio == id_rec)

# Cabe en una línea -> se deja inline
fila_actual <- listar_recordatorio(codigo_contacto()) %>% filter(IdRecordatorio == id_rec)
```

Si el pipe tiene varias operaciones y no cabe, cada operador `%>%` va en su
propia línea, con un comentario breve en español antes del bloque
describiendo su propósito.

## 4. Comentarios de sección

- Secciones principales: `# XXX ----` (ej. `# Modulo Principal ----`,
  `# Relacionamiento ----`, `# Retorno ----`).
- Subniveles: `## XXX ----`. En scripts de datos van sin guiones: `## XXX` (ver sección 10).
- En español, con tildes/ñ, describiendo la **finalidad del bloque**, no
  línea por línea.
- Se permiten comentarios largos (varias líneas, sin `----`) antes de un
  bloque complejo cuando se necesita explicar el *por qué* de una decisión
  de diseño (ej. por qué se centralizó una carga reactiva).

## 5. Prefijo `.` para objetos privados del módulo

Funciones, constantes y helpers internos de un módulo (no exportados, de uso
solo dentro del archivo) llevan prefijo `.`:
`.rc_card`, `.rc_marcar_cumplido`, `.badge_etapa`, `.TIPOS_RELACIONAMIENTO`,
`.rc_escapar_sql`, `.rc_limpiar_observers`.

## 6. Namespacing explícito

Llamadas a funciones de paquetes propios usan `::` de forma explícita:
`racafeShiny::Boton(...)`, `racafeShiny::MostrarModalConfirmacion(...)`,
`racafeBD::ReemplazarDatos(...)`.

## 7. Shiny — patrones estructurales

- Arquitectura modular obligatoria (`*UI()` + `moduleServer()`), con `ns()`.
- `reactiveVal()` / `reactiveValues()` agrupados al inicio del
  `moduleServer`, antes de cualquier `reactive()` u `observe*`.
- Un solo `reactive()` centralizado por entidad de datos, invalidado por su
  propio trigger (`*_trigger <- reactiveVal(0)`), reutilizado tanto por los
  `render*` como por los `observe` dinámicos — evitar múltiples llamadas
  independientes a `CargarDatos()`/consultas por ciclo.
- Observers dinámicos (creados en `lapply` dentro de un `observe()`) se
  registran una sola vez por id (`if (is.null(rv_obs$x[[id]])) { ... }`) y se
  limpian con una función tipo `.rc_limpiar_observers()` cuando el id ya no
  existe en los datos.
- Acciones que escriben en BD van precedidas de modal de confirmación
  (`racafeShiny::MostrarModalConfirmacion`) con `id_cancelar`/`id_confirmar`
  explícitos, y la escritura real ocurre en el `observeEvent` del id de
  confirmación, envuelta en `tryCatch` con `showNotification` de éxito/error.
- Validaciones de formulario como vector nombrado de condiciones + `sapply`
  para notificar cada una:

```r
cond <- c("El tipo de gestión es obligatorio" = EsVacio(input$GES_Tipo),
          "El comentario es obligatorio" = EsVacio(input$GES_Comentario))
if (any(cond)) {
  sapply(names(cond), function(x) if (cond[[x]]) showNotification(x, duration = 4, type = "error"))
  return(invisible(NULL))
}
```

## 8. Strings y caracteres especiales

- Uso completo de tildes, `ñ` y UTF-8 en strings y comentarios, sin
  reemplazar, simplificar ni omitir.
- No tocar el contenido de bloques `sprintf`/JavaScript salvo que la edición
  lo requiera explícitamente.

## 9. Modo edición quirúrgica (edición puntual sobre script existente)

Cuando el usuario pide corregir/ajustar/agregar algo puntual sobre un script
ya escrito (no pide reescritura completa), aplicar estrictamente:

- No reescribir, reorganizar, optimizar ni entregar el script completo —
  solo el fragmento/bloque modificado.
- No cambiar nombres de variables, funciones, objetos, tablas, columnas ni
  estructuras que no estén directamente relacionados con la solicitud.
- No aplicar refactorizaciones, mejoras adicionales, cambios de estilo ni
  formateo general fuera de lo pedido.
- Mantener la lógica y el estilo original intactos.
- Conservar tildes, `ñ` y caracteres especiales tal cual estaban.
- Mantener o agregar comentarios `# XXX ----` / `## XXX ----` breves que
  describan el funcionamiento general de cada bloque afectado.
- Ninguna línea debe superar 120 caracteres (o el límite que el usuario haya
  indicado), aprovechando el espacio disponible sin excederlo.
- Entregar solo el fragmento afectado, no el archivo completo.

## 10. Scripts de datos (`DataPrep.R` y ETL)

Orden: encabezado (`tic`, fecha, `setwd`, locale, zona horaria, `options`), `# Librerías ----`, `# Fechas ----`,
`# Funciones ----` si hacen falta, `# Auxiliares ----` y después una sección por tema.

- Secciones principales con guiones (`# Auxiliares ----`); cada objeto en su subsección corta y sin guiones
  (`## Marcas`, `## Defectos`). No agrupar varios catálogos en una subsección ni bajar a `###`.
- El título de la subsección basta como comentario. Agregar otro solo si explica una regla del negocio.
- Paquetes con `racafeCore::Loadpkg(c(...))`; después, las funciones se llaman sin `paquete::`.
- Un objeto por fuente, con nombre propio (`nom_comercial`, `preparaciones`), y luego los `left_join()` en cadena, uno
  por línea, con `relationship = "many-to-one"` para que un código repetido detenga el proceso.
- No repetir la limpieza de `racafeBD::ConsultaSistema()`, que ya quita espacios sobrantes. No cambia a mayúsculas:
  usar `LimpiarNombres()` solo si el cruce o la comparación lo necesita.
- Consultar directamente la tabla conocida, sin sondeos de esquema ni tablas alternativas.
- Cerrar cada sección con las validaciones en una línea (`if (...) stop(...)`), un `message()` de resumen y `rm()` de los
  objetos intermedios. Al renombrar un objeto, actualizar también sus cruces y el `rm()`, y probar en una sesión limpia.

Catálogos manuales con `tribble()`: encabezado en la línea de apertura, una fila por registro, columnas alineadas y
cierre en la última fila. No usar secuencias (`917:922`) ni vectores paralelos: cada fila se debe poder editar sola.

```r
## Puntos de compra
puntos_compra <- tribble(~CtbCecCos, ~PuntoCompra,
                         917,        "MANZANAREZ",
                         918,        "LA PLATA")
```

SQL corto en la misma línea. Si es largo, `sprintf()` va en la línea siguiente, alineado con el primer argumento; cada
cláusula empieza bajo `SELECT`, cada condición ocupa una línea y termina en `AND`, y los valores van uno por línea. Las
fechas se pasan como `%Y%m%d`.

```r
## Lotes
lotes <- ConsultaSistema("cafesys",
                         sprintf("SELECT DISTINCT SucCod, CLotCod AS LotCod, MCCod, MrcCod, DefCod
                                  FROM LOTORD
                                  WHERE CiaCod = 10 AND
                                        SucCod IN (%s) AND
                                        CLotFec >= '%s'",
                                 paste(sucs$SucCod, collapse = ", "),
                                 format(fecha_ini, "%Y%m%d")
                                 )
                         ) %>%
  left_join(marcas, by = "MrcCod", relationship = "many-to-one") %>%
  left_join(defectos, by = "DefCod", relationship = "many-to-one")
```
