---
name: racafe-estilos-compartido
description: Aplica o cambia la identidad visual de las apps Racafé con los recursos de HCamiloYateT/Compartido (CSS, JavaScript, logos y colores). Usala SIEMPRE que se pida cambiar colores, fuentes, tamaños, espaciado, hover, encabezado, footer, modales, tablas o logos de una app Shiny, agregar CSS o JavaScript, corregir algo que "se ve mal" o "no está alineado", crear una carpeta www, o editar cualquier archivo del repositorio Compartido, aunque el usuario no lo mencione.
---

# Estilos desde Compartido

Compartido es la única fuente de CSS, scripts y logos. Un estilo escrito dentro de una app no llega a las demás y termina
compitiendo con el corporativo, así que las apps leen estos recursos y no guardan copias.

## Antes de escribir CSS

1. **¿Lo resuelve un argumento?** Muchos componentes tienen `variant`, `size`, `padding` o `compact`.
2. **¿Existe ya la clase o la variable?** Buscar en `Styles/`, empezando por `tokens.css`.
3. **¿A cuántas apps afecta?** Eso decide el archivo.

| Alcance del cambio | Archivo en Compartido |
| --- | --- |
| Colores y medidas base | `Styles/tokens.css` |
| Componentes `rf-` | `Styles/racafe-forms.css`, `racafe-controls.css`, `racafe-modal-sizes.css` |
| Regla general de todas las apps | `Styles/application.css` |
| Layout de apps creadas con la plantilla | `Styles/plantilla.css`, prefijo `template-` |
| Una sola aplicación | Su archivo propio, si existe (por ejemplo `crm-nacional.css`) |

Elegir el alcance más pequeño que resuelva el caso. Usar las variables de `tokens.css`, no colores escritos a mano.

## `style.css` es un archivo generado

No editarlo: `Rscript utils/build_styles.R` lo reconstruye desde sus fuentes y borra lo escrito a mano, y el chequeo de
CI falla. Después de cambiar una fuente:

```sh
Rscript utils/build_styles.R
Rscript utils/build_styles.R --check
Rscript tests/test-build-styles.R
```

Confirmar la fuente y su resultado juntos. `plantilla.css` y los archivos por aplicación son independientes y no
requieren regenerar.

`racafeForms` distribuye copias de algunos de estos archivos. Si se cambian sus fuentes, avisar que falta sincronizarlas
en Libreria-Racafe.

## Consumir desde una app

Las apps de la plantilla definen la URL base una sola vez, en `global.R`:

```r
.url_compartido <- "https://raw.githubusercontent.com/HCamiloYateT/Compartido/refs/heads/main"
shiny::includeCSS(paste0(.url_compartido, "/Styles/style.css"))
shiny::includeScript(paste0(.url_compartido, "/Scripts/interactions.js"))
```

- Incrustar CSS y scripts con `includeCSS()` e `includeScript()`. Enlazarlos con `<link>` o `<script src>` no funciona:
  GitHub los sirve como texto plano y el navegador los rechaza. Las imágenes sí se enlazan.
- Respetar la referencia que ya usa la app, sea `main` o un commit fijo. Con un commit fijo, el cambio no llega hasta
  actualizar ese SHA.
- Logos: `img/logo2.png` en el encabezado e `img/logo.png` en el pie.
- No crear `www/` ni copiar archivos.

## Cuidado con el alcance

Un cambio en `main` llega a todas las apps que lo leen en su siguiente arranque, sin que nadie las despliegue. Por eso:

- Integrar primero Compartido y después la app que depende del cambio.
- No renombrar ni eliminar clases sin buscar sus usos en las apps.
- `racafeForms` declara parte de sus estilos con `!important`; usarlo también solo donde haga falta ganarle.
- Comprobar hover, foco, sidebar colapsado y ancho móvil, no solo la vista inicial.
- Modificar Compartido solo si la solicitud lo incluye o el usuario lo autoriza, y entregarlo en un pull request.
