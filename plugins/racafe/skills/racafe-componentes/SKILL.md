---
name: racafe-componentes
description: Elige y usa componentes de Libreria-Racafe (racafeForms, racafeShiny, racafeCore, racafeGraph, racafeForecast, racafeMail) y de racafeModulos antes de escribir código propio. Usala SIEMPRE que se vaya a crear o cambiar en R/Shiny un formulario, input, botón, modal, notificación, validación, tabla, KPI o caja de valor, gráfico, tablero Kanban, línea de tiempo, loader, formato de números, pronóstico, correo o función auxiliar de texto y fechas, aunque el usuario no mencione los paquetes Racafé ni pida reutilizar. También al reemplazar un helper, CSS o JavaScript hecho a mano, o al dudar entre dos componentes parecidos.
---

# Componentes Racafé primero

Los paquetes corporativos ya resuelven casi toda la interfaz y buena parte de los cálculos auxiliares. Reimplementarlos
crea apps que se ven distinto, repite errores ya corregidos y multiplica el mantenimiento. El objetivo es encontrar el
componente correcto, confirmar su firma real y usarlo.

## Procedimiento

1. **Buscar en el proyecto.** Si la app ya resuelve el caso, usar el mismo componente y patrón.
2. **Buscar en el catálogo.** Leer [references/catalogo.md](references/catalogo.md) y elegir por necesidad. Es un índice:
   sirve para saber qué existe, no para adivinar argumentos.
3. **Confirmar la firma** en la versión que usa el proyecto (ver abajo).
4. **Usar** como `paquete::funcion()`, sin `library()`.
5. **Escribir código propio solo si no hay componente.** Preferir R base, Shiny o bs4Dash antes que una dependencia nueva,
   y decir en la entrega qué faltó en la librería. Si serviría a varias apps, sugerir llevarlo a la librería; no
   modificarla sin autorización.

## Confirmar la firma

Con el paquete instalado:

```r
args(racafeForms::racafeInputSelect)
help("racafeInputSelect", package = "racafeForms")
```

Sin el paquete, leer la fuente. No instalar paquetes solo para consultar.

| Paquete | Fuente |
| --- | --- |
| `racafeCore`, `racafeBD`, `racafeDrive`, `racafeGraph`, `racafeShiny`, `racafeForms`, `racafeForecast`, `racafeMail` | `HCamiloYateT/Libreria-Racafe`, carpeta del mismo nombre: `NAMESPACE`, `R/` y `README.md` |
| `racafeModulos` | `HCamiloYateT/racafeModulos`: `NAMESPACE`, `R/` y `README.md` |

La rama `main` puede ir por delante de la versión instalada. Si una función no existe en la instalada, informarlo como
actualización necesaria; no crear un sustituto silencioso.

Si no hay forma de consultar la firma, copiar un uso que ya exista en el proyecto y declararlo como no verificado.

## Elegir entre componentes parecidos

Regla general: en **código nuevo**, preferir el componente de la columna "Usar". En **código existente**, mantener el que
ya usa la pantalla; migrarlo solo si lo piden, porque cambia la apariencia y a veces el valor que recibe el server.

| Necesidad | Usar | En lugar de |
| --- | --- | --- |
| Campo, botón, modal o aviso | `racafeForms::racafe*` | `Boton`, `ListaDesplegable`, `InputNumero` e `InputFecha` de racafeShiny; `actionButton`, `showNotification` |
| KPI con módulo | `racafeModulos::cajaValor_ui()` y `cajaValor_server()` | Las funciones homónimas de `racafeShiny`, con menos opciones |
| KPI estático en cuadrícula | `racafeForms::racafeMetric()` en `racafeMetricGrid()` | HTML propio |
| Tabla interactiva | `racafeModulos::TablaVancouverUI()` y `TablaVancouverServer()`, o `TablaReactable2()` si el proyecto ya la usa | `reactable` o `DT` directos |
| Tabla de solo lectura | `racafeShiny::racafeTableVancouver()` | `gt` con estilos propios |
| Resumen corto dentro de un modal | `racafeForms::racafeSummaryTable()` | `tableOutput()` |
| Confirmación simple | `racafeForms::racafeConfirm()` | `modalDialog()` propio |
| Confirmación con resumen de datos | `racafeForms::racafeConfirmation()` | `modalDialog()` propio |
| Detalle de un registro | `racafeForms::racafeModalDetail()` | `modalDialog()` propio |

Nombrar siempre el paquete: `cajaValor_ui()` existe en dos y no son equivalentes.

## Detalles que suelen fallar

- **Namespace.** Muchos inputs de `racafeForms` reciben `ns`. Pasar `ns = ns` con el ID local, o `ns("id")` sin `ns`;
  nunca ambos, porque duplica el prefijo. Las funciones `racafeUpdate*` reciben el ID local, sin `ns()`.
- **Módulos.** Reciben el ID local dentro de `moduleServer()` y los datos como reactivo sin evaluar: `data = registros`.
- **Formularios.** Declarar `required = TRUE` en la UI, crear un solo `racafeFormValidation()` por formulario y llamar
  `validate()` antes de guardar. Deshabilitar un botón no reemplaza la validación en el server.
- **Números.** Conservarlos numéricos y formatear solo en la salida con `racafeShiny::ObtenerFormato("coma")(x)`. La
  convención es `1,234.56`. Algunas tablas usan `es-CO` por defecto: comprobar el separador.
- **Loaders.** Cerrar también ante error, con `on.exit()` o `finally`.

## Entrega

Indicar qué componentes se usaron, qué se escribió a mano y por qué, y qué firmas no se pudieron confirmar.
