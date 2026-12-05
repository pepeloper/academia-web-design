# AcademIA · diseño y hoja de estilos

El diseño de la web de la academia que construimos en las clases de React, y su CSS ya escrito. Tú escribes los componentes y pones las clases.

## Cómo usarlo

1. Copia el contenido de [`academia.css`](academia.css) en `src/index.css` de tu proyecto.
2. Mira en [`academia.html`](academia.html) el HTML de cada pantalla y qué clases lleva. En JSX, `class` pasa a `className` y `for` a `htmlFor`.

La hoja carga las fuentes desde Google Fonts, así que necesita conexión.

## Clases

| Zona | Clases |
| --- | --- |
| Página | `page`, `page-heading`, `count`, `toolbar`, `layout`, `breadcrumb` |
| Cabecera | `header`, `logo`, `nav`, `header-user` |
| Botones | `button` + `primary`, `secondary` o `danger`, y `small` o `block` |
| Niveles | `badge` + `beginner`, `intermediate` o `advanced` |
| Listado | `search`, `filters`, `filter` (+ `active`), `table`, `row-title`, `row-text` (+ `empty`), `price`, `actions` |
| Filas | `clickable` en las filas que abren un detalle, `selected` en la que se está editando |
| Detalle | `detail`, `detail-meta`, `enroll-box` |
| Formulario | `panel`, `panel-body`, `panel-footer`, `field` (+ `error`), `form-grid`, `login` |
| Avisos | `alert` + `success` o `danger`, `empty-state`, `loading` |
| Lista | `list`, `list-item` |

## Pantallas

### Cursos

![Cursos](exports/01-cursos.png)

### Detalle del curso

![Detalle del curso](exports/02-detalle.png)

### Entrar

![Entrar](exports/03-entrar.png)

### Mis inscripciones

![Mis inscripciones](exports/04-mis-inscripciones.png)

### Gestionar cursos

![Gestionar cursos](exports/05-gestionar-cursos.png)

![Editar un curso](exports/06-editar-curso.png)

### Avisos y estados

![Avisos y estados](exports/estados.png)

## Sistema de diseño

Colores, tipografía, espaciado y variantes de cada componente.

![Sistema de diseño](exports/sistema-de-diseno.png)
