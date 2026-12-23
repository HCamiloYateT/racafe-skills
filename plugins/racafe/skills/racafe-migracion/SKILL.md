---
name: racafe-migracion
description: Migra apps Shiny existentes a los componentes de racafeForms, racafeShiny y racafeModulos, y a los estilos de Compartido, sin cambiar la lógica de negocio. Usala SIEMPRE que se pida migrar, estandarizar, unificar, modernizar o limpiar una app R/Shiny, reemplazar showNotification, modalDialog, pickerInput, actionButton, racafeShiny::Boton o ListaDesplegable, quitar helpers duplicados, CSS propio, carpeta www o tablas hechas a mano, o dejar una app "como las demás", aunque no se mencionen los paquetes.
---

# Migración al ecosistema Racafé

Migrar es cambiar el componente y conservar el comportamiento. El riesgo está en las diferencias silenciosas: un
selector que antes empezaba con todo marcado y ahora empieza vacío no da error, pero cambia el resultado.

## Procedimiento

1. **Acotar.** Confirmar qué se migra. Sin indicación, empezar por un módulo, no por toda la app.
2. **Inventariar** los usos del elemento y todo lo que depende de él: `input$id`, actualizaciones (`update*`),
   validaciones, JavaScript, CSS y pruebas.
3. **Elegir el destino** con el skill `racafe-componentes` y confirmar la firma en la versión instalada.
4. **Comparar comportamiento** con [references/equivalencias.md](references/equivalencias.md): valor inicial, valor
   vacío, tipo que recibe el server y evento que lo dispara.
5. **Reemplazar por lotes pequeños** de un mismo tipo, dejando la app funcionando en cada paso.
6. **Retirar lo que quedó sin uso** solo después de buscar referencias en todo el proyecto, incluidas cadenas y
   JavaScript.

## Qué conservar

- IDs de inputs y outputs, namespaces, nombres de columnas y contratos entre módulos.
- Reglas de negocio, permisos, validaciones y textos que ve el usuario.
- Valores iniciales y límites, escribiéndolos de forma explícita cuando los predeterminados difieren.
- Tipos: un número sigue siendo numérico y una fecha, `Date`.

Una mejora o un error encontrado en el camino se informa aparte. Mezclarlo con la migración impide saber qué causó un
cambio.

## Orden recomendado

De menor a mayor riesgo:

1. Avisos y botones.
2. Modales y confirmaciones.
3. Campos de formulario y su validación.
4. Cajas de valor y tablas.
5. CSS y `www/`, que pasan a Compartido: ver el skill `racafe-estilos-compartido`.
6. Conexiones y SQL: ver el skill `racafe-datos`.
7. Estructura de carpetas: ver el skill `racafe-app-nueva`. Solo si lo piden.

## Cuándo no migrar

- El componente corporativo no cubre un comportamiento que el usuario necesita. Dejar el actual e informar qué falta.
- El helper contiene reglas de negocio: reemplazar solo su parte visual.
- El cambio exige actualizar un paquete que también usan otras apps. Informarlo antes.

## Validación y entrega

Comprobar por cada lote que los archivos parsean, que no quedan referencias al elemento retirado y que los argumentos
existen. Para lo que solo se ve en ejecución, entregar una lista breve de pasos: valor inicial, selección vacía,
guardar, cancelar y error.

Informar qué se migró, qué quedó igual y por qué, las diferencias visibles para el usuario y lo que falta comprobar.
