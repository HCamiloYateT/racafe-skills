---
name: racafe-revision-app
description: Revisa una app Shiny, un módulo, un ETL o un pull request de R contra los estándares de Racafé y entrega hallazgos priorizados con evidencia, sin modificar código. Usala SIEMPRE que se pida revisar, auditar, evaluar, diagnosticar o dar visto bueno a código R o Shiny de Racafé, preguntar qué está mal, qué se puede mejorar o si está listo para producción, buscar por qué una app es lenta, o revisar permisos, SQL o reactividad, aunque el usuario no mencione el estándar.
---

# Revisión de apps Racafé

El resultado es una lista corta de problemas reales, cada uno con su ubicación, su consecuencia y su corrección. Una
revisión larga de preferencias esconde lo importante. No modificar archivos salvo que lo pidan.

## Procedimiento

1. **Delimitar.** Un pull request: revisar el diff y el código que lo llama. Un módulo: su UI, su server y quién lo usa.
   Una app completa: empezar por `global.R`, `server.R`, escrituras y permisos.
2. **Buscar señales** con las búsquedas de abajo. Una coincidencia es un punto para leer, no un hallazgo.
3. **Leer el contexto** y confirmar que el problema puede ocurrir: con qué entrada o estado, y qué pasa.
4. **Descartar** lo intencional, lo que ya está protegido en otra capa y las preferencias de estilo.
5. **Ordenar por gravedad** y entregar.

## Señales

Ejecutar desde la raíz de la app, con `rg` o la herramienta de búsqueda disponible:

```sh
# SQL armado con texto: ¿algún valor viene del usuario sin escapar?
rg --pcre2 -n -g '*.R' '(paste0?|sprintf|glue)\(.*(SELECT|DELETE|UPDATE|INSERT|WHERE)'
# Escrituras: ¿hay permiso en server, validación, llaves y control de duplicados?
rg --pcre2 -n -g '*.R' '(Escribir|Agregar|Reemplazar)Datos\(|dbExecute|dbWriteTable'
# Credenciales: ¿es un secreto real? Listar solo archivos para no mostrar el valor
rg --pcre2 -l -g '*.R' '(?i)(password|pwd|token|secret)\s*(<-|=)\s*"[^"]+"'
# Estado compartido: ¿un usuario puede ver o alterar datos de otro? Revisar también global.R
rg --pcre2 -n -g '*.R' '<<-'
# Lecturas: ¿la misma consulta corre más de una vez o dentro de un render?
rg --pcre2 -n -g '*.R' '(CargarDatos|Consulta|ConsultaSistema)\('
# Controles sin componente corporativo
rg --pcre2 -n -g '*.R' '\b(select|picker|numeric|date|text)Input\(|\b(actionButton|modalDialog|showNotification)\('
# CSS dentro de la app: ¿corresponde a Compartido? Revisar también si existe www/
rg --pcre2 -n -g '*.R' 'tags\$style\(|style *= *"'
```

Revisar además los `observe()` y `observeEvent()` creados dentro de otro observer, `lapply()` o `render*()`: suelen
registrarse varias veces.

## Qué revisar

**Seguridad.** Cada operación sensible valida identidad y permiso en el server; ocultar un botón no basta.
`session$groups` es informativo si la app no lo contrasta. Los valores de reserva para desarrollo local no deben otorgar
permisos en producción. HTML armado con datos del usuario debe ir escapado.

**Datos.** Las escrituras relacionadas van en una transacción, y repetir una carga no duplica ni borra de más. Los
errores no se convierten en cero o en tabla vacía sin aviso. Los totales, la tabla y la descarga parten de las mismas
filas.

**Reactividad.** Cada entidad tiene un reactivo compartido. Las acciones usan `observeEvent()`; los cálculos,
`reactive()`. Los botones de guardar resisten el doble clic. Los loaders se cierran también con error.

**Concurrencia.** El estado del usuario vive dentro de `server`. Un cálculo largo bloquea a todos los que comparten el
proceso: valorar precálculo en el ETL o caché.

**Módulos.** IDs con `ns()`, un solo server por instancia y sin dependencias de `input` globales.

**Ecosistema.** Componentes de Libreria-Racafe y racafeModulos, estilos de Compartido y estructura de PlantillaBs4Dash.
Para elegir el componente correcto, usar el skill `racafe-componentes`. No pedir cambios de estructura en apps que
funcionan con otra.

## Gravedad

| Nivel | Criterio |
| --- | --- |
| **Crítico** | Expone o daña datos, permite actuar sin permiso o deja la app inutilizable |
| **Alto** | Resultado incorrecto o falla en un uso normal |
| **Medio** | Falla en un caso poco común, lentitud apreciable o riesgo al mantener |
| **Bajo** | Desvío del estándar sin efecto para el usuario |

Los desvíos del estándar son bajos por sí solos: agruparlos en un único hallazgo con el número de casos y ejemplos.

## Entrega

Empezar con el veredicto en una frase. Después, los hallazgos de mayor a menor gravedad:

```markdown
### [Alto] La carga repetida duplica las ventas
`etl/ventas.R:48`: usa AgregarDatos() sin borrar antes el periodo.
**Ocurre cuando** el job se vuelve a ejecutar el mismo día.
**Corrección:** ReemplazarDatos() con la fecha como llave.
```

Cerrar con lo que no se revisó o no se pudo confirmar, por ejemplo si la app no se ejecutó. Separar lo comprobado de lo
que solo se sospecha. Si no hay hallazgos importantes, decirlo sin rellenar.

No incluir credenciales ni datos de clientes en el informe. Si se encuentra una credencial real, indicar archivo y
línea, y recomendar **rotarla**: borrarla no la invalida.
