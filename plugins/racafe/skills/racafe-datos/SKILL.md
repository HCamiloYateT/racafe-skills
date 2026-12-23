---
name: racafe-datos
description: Lee y escribe datos corporativos con racafeBD (MySQL y SQL Server) y racafeDrive (OneDrive y SharePoint) en apps, ETL y jobs de R. Usala SIEMPRE que una tarea en R consulte o escriba una base de datos, ejecute SQL, cargue o reemplace una tabla, lea un Excel de OneDrive o SharePoint, arme o corrija un ETL, un proceso incremental o un job programado, o use DBI, RMySQL, odbc o Microsoft Graph, aunque el usuario no mencione estos paquetes. También al revisar inyección SQL, credenciales en el código o cargas duplicadas.
---

# Datos corporativos con racafeBD y racafeDrive

Estos paquetes centralizan conexiones, credenciales y limpieza. Una conexión propia repite credenciales y deja
resultados con nombres y tipos distintos a los del resto de las apps.

Confirmar las firmas en la versión instalada (`args(racafeBD::CargarDatos)`) o en `HCamiloYateT/Libreria-Racafe`.

## Elegir la función

| Necesidad | Función | Tener en cuenta |
| --- | --- | --- |
| Leer una tabla | `racafeBD::CargarDatos()` | Trae todas las columnas y quita las tildes de sus nombres |
| Leer con SQL propio | `racafeBD::Consulta()` | Devuelve los nombres en `snake_case` |
| Leer los sistemas en SQL Server | `racafeBD::ConsultaSistema()` | Conserva los nombres; acepta solo los alias documentados |
| Agregar filas | `racafeBD::AgregarDatos()` | Repetir la ejecución duplica las filas |
| Reemplazar un grupo de filas | `racafeBD::ReemplazarDatos()` | Borra e inserta dentro de una transacción |
| Reconstruir una tabla | `racafeBD::EscribirDatos()` | **Reemplaza la tabla completa**, con sus tipos e índices |
| Varias operaciones juntas | `racafeBD::ConectarBD()` con `DBI::dbWithTransaction()` | Cerrar con `on.exit(DBI::dbDisconnect(con))` |
| Excel en OneDrive o SharePoint | `racafeDrive::LeerExcelDesdeOneDrive()`, `racafeDrive::CargarExcelSite()` | Ubicar el archivo por ID, no por posición |

Cambiar `CargarDatos()` por `Consulta()` cambia los nombres de las columnas: revisar todo el código que las usa.

`Consulta()` y `ConsultaSistema()` convierten a fecha las columnas cuyo nombre contiene `fec` y limpian los textos.
Comprobar los tipos en lugar de suponerlos.

## SQL con valores del usuario

`CargarDatos()`, `Consulta()` y las llaves de `ReemplazarDatos()` insertan el texto tal como llega; no lo escapan. Si un
valor viene de un input, una URL o un archivo externo, construir la consulta con `DBI::sqlInterpolate()`:

```r
con <- racafeBD::ConectarBD()
on.exit(DBI::dbDisconnect(con), add = TRUE)
sql <- DBI::sqlInterpolate(con, "SELECT * FROM clientes WHERE codigo = ?codigo", codigo = input$codigo)
clientes <- DBI::dbGetQuery(con, sql)
```

Los nombres de tablas y columnas no se pueden interpolar así: validarlos contra una lista fija. Para las llaves de
`ReemplazarDatos()`, convertir y validar antes el tipo de cada valor.

## Escribir sin dañar datos

- Antes de escribir, validar columnas, tipos, llaves vacías o duplicadas y número de filas. Detenerse si `df` llega
  vacío y eso no es un resultado válido.
- Preferir `ReemplazarDatos()` por periodo o lote en cargas incrementales: repetir el proceso deja el mismo resultado.
- Las llaves de `ReemplazarDatos()` deben cubrir exactamente las filas de `df`. Si son más amplias, borra datos que no
  vuelve a insertar.
- Usar `EscribirDatos()` solo en tablas que el proceso reconstruye por completo, y con autorización.
- No ejecutar escrituras contra una base real para probar. Mostrar el SQL o probar con datos ficticios.

## ETL y jobs

- Separar extracción, transformación, validación y carga, para poder repetir una etapa sin las demás.
- Registrar inicio, fin, filas leídas y escritas, y el periodo procesado. No registrar datos personales ni credenciales.
- Terminar con error si una validación falla; un job que falla en silencio publica datos incompletos.
- Fijar la zona horaria (`America/Bogota`) al calcular periodos.
- En Shiny, no consultar la base dentro de cada `render*()`: usar un reactivo compartido y cargar en el ETL lo pesado.

## Credenciales

Van en variables de entorno; los nombres exactos están en el README de cada paquete. No pasarlas como texto en el
código, ni imprimirlas al depurar. Si aparece una credencial en el código o en el historial, avisar que hay que
**rotarla**: borrarla del archivo no basta.
