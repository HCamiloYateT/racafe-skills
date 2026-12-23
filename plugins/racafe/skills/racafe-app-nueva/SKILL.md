---
name: racafe-app-nueva
description: Crea apps Shiny de Racafé a partir de PlantillaBs4Dash y agrega vistas o módulos respetando su estructura. Usala SIEMPRE que se pida crear, iniciar, prototipar o estructurar una app, dashboard, tablero o aplicación Shiny o bs4Dash, o agregar una pestaña, vista, opción de menú, filtro del controlbar o módulo a una app que ya sigue la plantilla (tiene misc/parametros.R, misc/ui y misc/modules), aunque el usuario no mencione la plantilla. También para llevar una app existente a esa estructura.
---

# Apps Shiny desde PlantillaBs4Dash

La plantilla ya trae encabezado, sidebar, footer, loaders, avisos, estilos y carga de módulos. Partir de cero o copiar
otra app arrastra código ajeno y produce una app que nadie más del equipo reconoce.

La fuente vigente es el README de `HCamiloYateT/PlantillaBs4Dash`. Si contradice este skill, seguir el README e
informar la diferencia.

## Crear una app

1. **Elegir plantilla.** `"dashboard"` (carpeta `APP`) si hay varias vistas o filtros laterales; `"single"`
   (`APP_SINGLE`) si cabe en una sola vista. Ante la duda, `"dashboard"`.
2. **Descargar** con la función oficial. Requiere Git, no sobrescribe carpetas e incluye los estándares del equipo:

   ```r
   source("https://raw.githubusercontent.com/HCamiloYateT/PlantillaBs4Dash/main/utils/descargar_plantilla.R",
          encoding = "UTF-8")
   DescargarPlantillaBs4Dash("dashboard", destino = "ruta/existente")
   ```

3. **Configurar** `misc/parametros.R`: `tit_app`, `badge_estado` y `url_portal`.
4. **Agregar los módulos** del proyecto y comprobar que funcionan.
5. **Retirar la demo** al final, en el orden que indica el README: primero las referencias, después `demo.R`.

No agregar conexiones, permisos ni datos supuestos. Lo que falte por definir se pregunta o se deja como pendiente.

## Agregar una vista

Son cuatro cambios. Si falta uno, la vista queda vacía o el módulo no responde.

| Archivo | Cambio |
| --- | --- |
| `misc/modules/<nombre>.R` | `.nombre_ui(id)` y `.nombre_server(id, ...)` |
| `misc/ui/body.R` | `bs4TabItem(tabName = "Nombre", ...)` con la UI |
| `misc/ui/sidebar.R` | `bs4SidebarMenuItem(..., tabName = "Nombre")` con el mismo `tabName` |
| `server.R` | Una sola llamada a `.nombre_server()` por sesión, con el mismo ID que la UI |

`tabName` va sin espacios, puntos ni tildes. En la plantilla de página única no hay sidebar: basta agregar la UI en
`tags$main()`.

Para los controles, tablas y KPI del módulo, seguir el skill `racafe-componentes`.

## Reglas de la estructura

- **`misc/` se carga completo.** `racafeCore::load_modules()` ejecuta todos sus `.R`: no agregar `source()` ni dejar
  allí pruebas, copias o scripts sueltos.
- **`global.R` es compartido.** Todas las sesiones ven esos objetos: tratarlos como solo lectura. El estado de cada
  usuario va en reactivos dentro de `server`.
- **Un reactivo por conjunto de datos.** KPI, tabla y descarga deben partir del mismo, para mostrar siempre las mismas
  filas.
- **Sin `www/`.** Estilos, scripts y logos salen de Compartido: ver el skill `racafe-estilos-compartido`.
- **Usuario y grupos son visuales.** `session$user` y `session$groups` no autorizan; validar permisos en el server.

## Llevar una app existente a la estructura

Es un cambio amplio: confirmar el alcance y avanzar por partes que dejen la app funcionando. Mover sin cambiar lógica,
conservar los IDs de inputs y outputs, y no mezclar el traslado con mejoras. Buscar todos los usos antes de eliminar.

## Entrega

Distinguir lo que solo parsea de lo que se vio funcionando. Si no están los paquetes o no hay red hacia
`raw.githubusercontent.com`, informar el arranque como pendiente.
