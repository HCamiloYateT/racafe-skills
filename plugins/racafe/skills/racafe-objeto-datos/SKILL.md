---
name: racafe-objeto-datos
description: Crea un objeto de datos global de Racafé (un conjunto de RDS consolidados que consumen varias apps y procesos) con la estructura de carpetas, el orden de scripts, la detección de cambios, la validación, el correo y el cron del proyecto PyGFinanciero. Usala SIEMPRE que se pida crear, montar o replicar un proceso que lea fuentes (Excel de OneDrive, bases de datos), consolide un objeto de datos compartido, lo valide, notifique por correo o lo programe con cron, aunque el usuario no mencione la plantilla. También al ordenar, renombrar o documentar un proyecto de este tipo.
---

# Objeto de datos global (estructura PyGFinanciero)

Un objeto de datos global se construye una vez y lo leen muchas apps. Cada proyecto con su propio orden de carpetas
y scripts obliga a reaprender cómo se carga, valida y programa. Esta estructura los deja iguales.

## Estructura

```
<Objeto>/                      /home/compartido/data/<Objeto>
├── README.md
├── cron.log                   lo crea el cron
├── scripts/
│   ├── 00_config.R            único lugar de rutas, destinatarios y parámetros
│   ├── 01_etl.R               lee las fuentes y escribe los RDS
│   ├── 02_validate.R          valida el objeto y arma el reporte
│   ├── 03_mail.R              texto del correo y envío con adjunto
│   └── 04_main.R              punto de entrada: orquesta, bloquea y limpia
└── datos/                     RDS, estado de lectura y bloqueo (sin reportes)
```

Los nombres y la numeración son fijos: el número es el orden de ejecución. Si un paso no aplica (por ejemplo no hay
correo), se omite el archivo pero los demás conservan su número. Los esqueletos de cada script están en
[references/plantilla.md](references/plantilla.md).

## Procedimiento

1. **Definir el objeto.** Qué RDS produce, de qué fuentes, cuál es el periodo de análisis (el cierre más reciente) y
   quién consume. Confirmar con el usuario lo que no se pueda deducir.
2. **Crear carpetas y `00_config.R`.** Rutas absolutas fijas (`DIR_BASE`, `DIR_SCRIPTS`, `DIR_DATOS`, `RUTA_*`).
   Los demás scripts lo cargan con `source()` de la ruta absoluta: `commandArgs()` no sirve al lanzar con `source()`
   o desde RStudio.
3. **Escribir `01_etl.R`** incremental: leer solo lo nuevo o modificado. Para fuentes de OneDrive, que no entregan
   fecha de modificación, comparar la huella `md5` del archivo descargado con la guardada en un RDS de estado. Solo
   se actualiza el estado de lo leído con éxito; un libro que falla queda pendiente para la próxima ejecución.
4. **Escribir `02_validate.R`** con el reporte solo del periodo de análisis, para que el resumen y el detalle
   cuadren. El Excel se escribe en la carpeta de `PYG_DIR_REPORTE` (variable de entorno que fija el orquestador;
   en otro proyecto, `<OBJETO>_DIR_REPORTE`), nunca en el proyecto.
5. **Escribir `03_mail.R`** con `racafeMail` para el texto y `blastula` para el adjunto (`racafeMail` no adjunta).
   Tercera persona, asunto corto, sin explicar el Excel.
6. **Escribir `04_main.R`**: bloqueo, ETL, decisión, validación, correo y limpieza (ver reglas).
7. **README.md** en la raíz: estructura, flujo, opciones, configuración, requisitos, cron y notas.
8. **Programar el cron** y comprobar la primera ejecución en `cron.log`.

## Reglas que no se saltan

- **Escritura atómica:** escribir el RDS en un temporal y renombrar, para no dejar nunca un archivo a medias.
- **Si el ETL falla, no se valida ni se envía:** el orquestador se detiene (`stop()` si `system2()` devuelve ≠ 0).
- **Bloqueo:** `filelock::lock(RUTA_BLOQUEO, timeout = 0)` y liberar con `tryCatch(..., finally = unlock())`.
  `on.exit()` no funciona a nivel superior con `source()`; el bloqueo se quedaría retenido por la sesión de RStudio.
- **El reporte no se guarda:** carpeta temporal (`tempfile()`), adjuntar, y `unlink()` en el `finally`.
- **Validar y enviar solo si cambió algo**, o con `--enviar` / `ENVIAR_SIEMPRE`. Con `ENVIAR_SIEMPRE <- TRUE` el cron
  envía todos los días: dejarlo en `FALSE` fuera de pruebas.
- **Motivo del correo:** distinguir `nuevo_mes` (el cierre cargado es posterior al previo), `modificado` (mismo mes,
  archivo distinto) y `sin_cambios`.
- **Destinatarios** en un vector (`DESTINATARIOS_REPORTE`), con copia controlada por un booleano (`CON_COPIA`) y
  `CORREO_COPIA`; no repetir en copia a quien ya es destinatario.
- **Locale:** en `01_etl.R`, `Sys.setlocale("LC_CTYPE", "C.UTF-8")`; el cron arranca sin UTF-8 y daña tildes y eñes.
- Estilo de código: aplicar `racafe-code-style` (líneas ≤120, `# XXX ----`, `::`, español con tildes).

## Cron

Todos los días a la hora pedida, con el `Rscript` de la instalación de R que tiene los paquetes `racafe*`
(comprobar con `Rscript -e 'requireNamespace("racafeCore")'`; no todos los R del servidor los tienen):

```
0 7 * * * /usr/lib64/R/bin/Rscript <DIR_BASE>/scripts/04_main.R >> <DIR_BASE>/cron.log 2>&1
```

Agregar la línea sin borrar las existentes: `(crontab -l; echo '<línea>') | crontab -`. El cron corre con entorno
mínimo: confirmar que encuentra las credenciales (`.Renviron` del usuario) mirando el primer `cron.log`.

## Al terminar

Informar qué no se probó (envío real, cron con su entorno, ejecución completa del orquestador). No enviar correos
reales ni ejecutar el ETL de producción para probar sin que el usuario lo pida.
