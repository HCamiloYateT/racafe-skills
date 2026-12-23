# Esqueletos por script

Sustituir `<Objeto>` y los nombres de RDS. Todos los scripts cargan el config con la ruta absoluta.

## 00_config.R

```r
# Rutas compartidas por el ETL, la validación y el orquestador. Es el único lugar donde se definen.
DIR_BASE    <- "/home/compartido/data/<Objeto>"
DIR_SCRIPTS <- file.path(DIR_BASE, "scripts")
DIR_DATOS   <- file.path(DIR_BASE, "datos")

RUTA_OBJETO  <- file.path(DIR_DATOS, "<Objeto>.rds")
RUTA_ESTADO  <- file.path(DIR_DATOS, "<Objeto>_estado_lectura.rds")
RUTA_BLOQUEO <- file.path(DIR_DATOS, ".orquestador.lock")

DESTINATARIOS_REPORTE <- c("usuario@racafe.com")
CON_COPIA             <- TRUE
CORREO_COPIA          <- "usuario@racafe.com"
# Fase de pruebas: TRUE envía en cada ejecución. Con FALSE solo cuando cambió la fuente vigente
ENVIAR_SIEMPRE <- FALSE
```

## 01_etl.R (ideas clave)

```r
invisible(Sys.setlocale("LC_CTYPE", "C.UTF-8"))   # el cron arranca sin UTF-8
source("/home/compartido/data/<Objeto>/scripts/00_config.R")

# Huella del archivo descargado: la fuente no entrega fecha de modificación
huella <- unname(tools::md5sum(ruta))

# Estado: ID_ARCHIVO, HUELLA, FECHA_LECTURA. Se reprocesa lo que no está en el estado o cambió de huella.
# Un archivo que falla queda pendiente; el estado solo se actualiza con los leídos con éxito.

# RDS atómico
tmp <- tempfile(tmpdir = DIR_DATOS, fileext = ".rds")
saveRDS(objeto, tmp)
file.rename(tmp, RUTA_OBJETO)
```

## 02_validate.R (ideas clave)

```r
source("/home/compartido/data/<Objeto>/scripts/00_config.R")
# Compara solo el periodo de análisis (último cierre) para que resumen y detalle cuadren.
dir_reporte  <- Sys.getenv("<OBJETO>_DIR_REPORTE", unset = tempdir())
RUTA_REPORTE <- file.path(dir_reporte, paste0("Hallazgos_<Objeto>_", format(CIERRE, "%Y-%m"), ".xlsx"))
openxlsx::saveWorkbook(wb, RUTA_REPORTE, overwrite = TRUE)
```

Excel con `openxlsx`: pestaña Menu con hipervínculos, una pestaña por hallazgo, `gridLines = FALSE`, detalle con las
llaves del negocio (pedido, lote, factura), paleta sobria (rojos, negros, grises).

## 03_mail.R (ideas clave)

```r
# racafeMail genera el HTML (plantilla "personalizado"); blastula adjunta y envía
correo <- blastula::compose_email(body = htmltools::HTML(contenido$html),
                                  template = function(title, html_header, html_body, ...) html_body) %>%
  blastula::add_attachment(file = ruta_excel)
blastula::smtp_send(correo, from = remitente, to = para, cc = cc, subject = asunto,
                    credentials = blastula::creds_file(file = credenciales), verbose = FALSE)
```

## 04_main.R (orden)

```r
source("/home/compartido/data/<Objeto>/scripts/00_config.R")
# Flags: --sin-etl, --enviar, --sin-correo
bloqueo <- filelock::lock(RUTA_BLOQUEO, timeout = 0)
if (is.null(bloqueo)) stop("Ya hay una orquestación en curso", call. = FALSE)
dir_reporte <- tempfile("reporte_"); dir.create(dir_reporte)
tryCatch({
  # 1. snapshot de huellas y cierre previo -> 2. ETL (system2 Rscript, stop si status != 0)
  # 3. hubo_cambios (anti_join de huellas) y motivo: nuevo_mes / modificado / sin_cambios
  # 4. si hubo cambios o --enviar o ENVIAR_SIEMPRE: validar al temporal, enviar, y listo
}, finally = {
  unlink(dir_reporte, recursive = TRUE)
  filelock::unlock(bloqueo)
})
```

## README.md

Secciones: descripción, estructura, flujo, qué valida, opciones del orquestador, configuración, programación (cron),
requisitos, notas (cómo reconstruir desde cero, qué hacer si el bloqueo queda retenido).
