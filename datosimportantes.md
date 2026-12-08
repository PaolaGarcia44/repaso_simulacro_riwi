# Guía práctica de HTML, CSS y Bootstrap 5

Guía de consulta sencilla para construir páginas web, entender tamaños,
organizar elementos y crear diseños responsive.

## 1. HTML, CSS y Bootstrap: ¿qué hace cada uno?

-   **HTML**: estructura y contenido de la página.
-   **CSS**: apariencia, colores, tamaños, espacios y distribución.
-   **Bootstrap**: framework que ofrece una grilla, utilidades y
    componentes listos para maquetar más rápido.

Piensa en HTML como la estructura de una casa, CSS como su decoración y
Bootstrap como una caja de herramientas con soluciones preparadas.

## 2. Estructura básica de HTML

``` html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mi página web</title>
    <link rel="stylesheet" href="css/styles.css">
</head>
<body>
    <header>
        <nav><!-- Menú --></nav>
    </header>

    <main>
        <section>
            <h1>Título principal</h1>
            <p>Contenido de la página.</p>
        </section>
    </main>

    <footer>Pie de página</footer>
</body>
</html>
```

-   `<!DOCTYPE html>`: indica HTML5.
-   `<html lang="es">`: raíz del documento e idioma.
-   `<head>`: configuración, título y enlaces.
-   `<meta charset="UTF-8">`: permite tildes y ñ.
-   `<meta name="viewport"...>`: permite adaptar la página al ancho del
    dispositivo.
-   `<title>`: texto de la pestaña.
-   `<body>`: contenido visible.

## 3. Cómo enlazar HTML, CSS y Bootstrap

### Estructura recomendada

``` text
mi-proyecto/
├── index.html
├── css/
│   └── styles.css
└── img/
    └── oficina.jpg
```

### Enlazar CSS propio

Dentro del `<head>`:

``` html
<link rel="stylesheet" href="css/styles.css">
```

Rutas comunes:

-   `styles.css`: archivo en la misma carpeta.
-   `css/styles.css`: entra a la carpeta css.
-   `../styles.css`: sube una carpeta.
-   `img/oficina.jpg`: entra a la carpeta img.

### Enlazar Bootstrap 5 por CDN

Coloca Bootstrap CSS primero y tu CSS después:

``` html
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css"
          rel="stylesheet">

    <!-- CSS propio: después de Bootstrap -->
    <link rel="stylesheet" href="css/styles.css">
</head>
```

Si utilizas componentes interactivos de Bootstrap (navbar desplegable,
acordeón, modal, carrusel, dropdown), agrega el Bundle antes de
`</body>`:

``` html
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/js/bootstrap.bundle.min.js"></script>
</body>
```

**Importante:** - Bootstrap CSS activa grillas, utilidades, botones y
estilos. - Bootstrap JavaScript activa componentes interactivos que lo
necesitan. - Si solo usas `container`, `row`, `col`, `d-flex`, colores y
espaciados, normalmente no necesitas JavaScript. - El Bundle incluye
Popper, requerido por componentes como dropdown y tooltip. - El CDN
requiere conexión a internet. - Mantén la misma versión de Bootstrap en
CSS y JS.

Documentación:
https://getbootstrap.com/docs/5.3/getting-started/introduction/

## 4. Etiquetas HTML importantes

  Etiqueta           Uso
  ------------------ -----------------------------------------------------
  `header`           Cabecera
  `nav`              Navegación
  `main`             Contenido principal
  `section`          Agrupa contenido relacionado
  `article`          Contenido independiente, como una noticia o tarjeta
  `div`              Contenedor genérico sin significado semántico
  `footer`           Pie de página
  `h1` a `h6`        Títulos jerárquicos
  `p`                Párrafo
  `a`                Enlace
  `img`              Imagen
  `button`           Botón de acción
  `form`             Formulario
  `label`            Etiqueta de un campo
  `input`            Campo de entrada
  `textarea`         Texto de varias líneas
  `select`           Lista desplegable
  `ul`, `ol`, `li`   Listas

### `div`, `section` y `article`

-   `div`: agrupa elementos para aplicar estilos o distribuirlos, sin
    significado especial.
-   `section`: agrupa contenido de un mismo tema; normalmente tiene un
    título.
-   `article`: contenido que puede entenderse por sí solo, como una
    publicación, noticia o reseña.

### Jerarquía de títulos

``` html
<h1>Altura Cowork</h1>
<h2>Nuestros espacios</h2>
<h3>Oficina privada</h3>
```

No elijas el título por su tamaño visual. El nivel representa jerarquía;
CSS controla el tamaño.

## 5. Enlaces, imágenes y formularios

### Enlaces

``` html
<a href="contacto.html">Ir a contacto</a>

<a href="#servicios">Ver servicios</a>

<section id="servicios">
    <h2>Servicios</h2>
</section>

<a href="https://getbootstrap.com/"
   target="_blank"
   rel="noopener noreferrer">
    Bootstrap
</a>
```

-   `href`: destino del enlace.
-   `#servicios`: busca el elemento con `id="servicios"`.
-   `target="_blank"`: abre otra pestaña.
-   `rel="noopener noreferrer"`: buena práctica de seguridad y
    privacidad al abrir una pestaña nueva.

### Imágenes

``` html
<img src="img/oficina.jpg"
     alt="Personas trabajando en una oficina"
     width="900"
     height="600"
     loading="lazy">
```

-   `src`: ruta de la imagen.
-   `alt`: descripción útil para accesibilidad.
-   `width` y `height`: dimensiones que ayudan a reservar espacio.
-   `loading="lazy"`: retrasa la carga de imágenes que están fuera de la
    zona visible inicial.

### Formularios

``` html
<form action="#" method="post">
    <label for="correo">Correo electrónico</label>

    <input type="email"
           id="correo"
           name="correo"
           placeholder="nombre@correo.com"
           required>

    <button type="submit">Enviar</button>
</form>
```

-   `label`: describe el campo.
-   `for`: coincide con el `id` del input.
-   `name`: nombre con el que se envía el dato.
-   `type`: tipo de entrada.
-   `placeholder`: pista o ejemplo.
-   `required`: campo obligatorio.
-   `action`: destino de los datos.
-   `method`: método HTTP, normalmente `get` o `post`.

**Ojo:** HTML puede validar algunos campos, pero no guarda ni envía
datos a una base de datos por sí solo. Para eso necesitas un backend o
servicio de formularios.

## 6. CSS: cómo escribir reglas

``` css
h1 {
    color: white;
    font-size: 36px;
    text-align: center;
}
```

-   `h1`: selector.
-   `color`: propiedad.
-   `white`: valor.
-   `;`: termina una declaración.
-   `{ }`: agrupan las declaraciones.

### Selectores frecuentes

``` css
p { color: white; }             /* Etiquetas p */
.tarjeta { padding: 20px; }     /* class */
#inicio { margin: 20px; }       /* id */
.navbar a { text-decoration: none; } /* Descendientes */
button:hover { background: orange; } /* Cursor encima */
input:focus { border-color: orange; } /* Campo enfocado */
```

-   `class` se puede repetir: en CSS se escribe `.nombre`.
-   `id` identifica un elemento único: en CSS se escribe `#nombre`.
-   No repitas el mismo `id` en varios elementos.

## 7. Modelo de caja: margin, padding, border y content

``` text
+--------------------------------------+
|               MARGIN                 |
|   +------------------------------+   |
|   |            BORDER            |   |
|   |   +----------------------+   |   |
|   |   |       PADDING        |   |   |
|   |   |   +--------------+   |   |   |
|   |   |   |   CONTENT    |   |   |   |
|   |   |   +--------------+   |   |   |
|   |   +----------------------+   |   |
|   +------------------------------+   |
+--------------------------------------+
```

-   **Content**: contenido, como texto o imagen.
-   **Padding**: espacio interior entre contenido y borde.
-   **Border**: borde de la caja.
-   **Margin**: espacio exterior que separa elementos.

``` css
.tarjeta {
    width: 300px;
    padding: 20px; /* Por dentro */
    border: 2px solid white;
    margin: 30px;   /* Por fuera */
}
```

Buena práctica:

``` css
* {
    box-sizing: border-box;
}
```

Con `border-box`, el ancho y alto declarados incluyen contenido, padding
y borde.

Atajos:

``` css
.caja {
    margin: 20px;          /* Cuatro lados */
    margin-top: 10px;
    padding: 20px 10px;    /* Vertical 20, horizontal 10 */
    padding: 10px 15px 20px 25px;
    /* Arriba, derecha, abajo, izquierda */
}
```

## 8. Unidades CSS: px, %, rem, em, vw, vh y fr

  Unidad   Significado                                 Ejemplo
  -------- ------------------------------------------- -------------------
  `px`     Píxeles CSS                                 `width: 300px`
  `%`      Porcentaje relativo a una referencia        `width: 50%`
  `rem`    Relativo al tamaño de fuente de `html`      `font-size: 2rem`
  `em`     Relativo al tamaño de fuente del contexto   `padding: 1em`
  `vw`     1% del ancho de la ventana                  `width: 50vw`
  `vh`     1% de la altura de la ventana               `height: 50vh`
  `fr`     Fracción del espacio disponible en Grid     `1fr 2fr`

### ¿Cómo funcionan los porcentajes?

En propiedades como `width`, el porcentaje normalmente se calcula
respecto al ancho del contenedor padre.

``` html
<div class="contenedor">
    <div class="caja"></div>
</div>
```

``` css
.contenedor {
    width: 800px;
}

.caja {
    width: 50%;
}
```

La caja mide 400 px porque el 50% de 800 es 400.

**Fórmula:** ancho del padre × porcentaje / 100.

Ejemplos: - 50% de 1000 px = 500 px. - 25% de 600 px = 150 px. - 100% de
400 px = 400 px.

El porcentaje depende de la propiedad: por ejemplo, `font-size: 150%` se
relaciona con el tamaño de fuente heredado. El porcentaje de `height`
puede depender de que el padre tenga una altura definida.

### ¿Cuándo usar cada unidad?

-   `px`: bordes, sombras o medidas precisas.
-   `%`: anchos flexibles dentro de un contenedor.
-   `rem`: tipografía y espacios escalables.
-   `em`: tamaños relacionados con el texto del componente.
-   `vw` y `vh`: dimensiones relacionadas con la ventana; úsalas con
    cuidado en móviles.
-   `fr`: repartir espacio en CSS Grid.

``` css
html {
    font-size: 16px;
}

h1 {
    font-size: 2rem; /* 32px */
}

p {
    font-size: 1rem; /* 16px */
}
```

### `min()`, `max()` y `clamp()`

``` css
.contenedor {
    width: min(90%, 1100px);
    margin: 0 auto;
}

h1 {
    font-size: clamp(2rem, 5vw, 4rem);
}
```

`clamp(mínimo, valor flexible, máximo)` permite adaptar un tamaño dentro
de límites.

## 9. Flexbox: organizar en una dimensión

Flexbox distribuye elementos en una fila o columna. Es ideal para
navbars, grupos de botones, cabeceras y alineaciones.

``` html
<div class="contenedor">
    <div>Uno</div>
    <div>Dos</div>
    <div>Tres</div>
</div>
```

``` css
.contenedor {
    display: flex;
}
```

El elemento con `display: flex` es el **contenedor flex**; sus hijos
directos son los **elementos flex**.

### `flex-direction`

``` css
.contenedor {
    display: flex;
    flex-direction: row;
}
```

-   `row`: fila.
-   `row-reverse`: fila en sentido inverso.
-   `column`: columna.
-   `column-reverse`: columna en sentido inverso.

### `justify-content`

Distribuye elementos sobre el eje principal:

``` css
.contenedor {
    display: flex;
    justify-content: center;
}
```

Valores comunes: - `flex-start`: inicio. - `center`: centro. -
`flex-end`: final. - `space-between`: espacio entre elementos, sin
espacio extra en los extremos. - `space-around`: espacio alrededor. -
`space-evenly`: espacios iguales entre elementos y extremos.

### `align-items`

Alinea los elementos en el eje secundario:

``` css
.contenedor {
    display: flex;
    align-items: center;
}
```

Valores: `stretch`, `flex-start`, `center`, `flex-end`.

**Truco:** `justify-content` actúa en el eje principal y `align-items`
en el secundario. Si cambias `flex-direction` de `row` a `column`, los
ejes también cambian.

### `gap` y `flex-wrap`

``` css
.contenedor {
    display: flex;
    gap: 20px;
    flex-wrap: wrap;
}
```

-   `gap`: separación entre elementos.
-   `nowrap`: intenta mantenerlos en una línea.
-   `wrap`: permite que bajen a otra línea.

### Propiedades de los hijos

-   `flex-grow`: cuánto puede crecer un elemento.
-   `flex-shrink`: cuánto puede reducirse.
-   `flex-basis`: tamaño base.
-   `flex`: abreviatura de esas propiedades.
-   `align-self`: alineación individual de un hijo.

### Ejemplo de navbar

``` html
<nav class="navbar">
    <div class="logo">MiLogo</div>
    <ul class="menu">
        <li><a href="#">Inicio</a></li>
        <li><a href="#">Servicios</a></li>
        <li><a href="#">Contacto</a></li>
    </ul>
</nav>
```

``` css
.navbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 20px;
}

.menu {
    display: flex;
    gap: 20px;
    list-style: none;
    margin: 0;
    padding: 0;
}
```

## 10. CSS Grid: filas y columnas

Grid organiza elementos en dos dimensiones: filas y columnas. Es útil
para galerías, paneles, tarjetas y estructuras de página.

### Crear tres columnas iguales

``` css
.tarjetas {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
}
```

`repeat(3, 1fr)` repite tres columnas del mismo tamaño.

### ¿Qué significa `fr`?

Es una fracción del espacio disponible:

``` css
.contenedor {
    display: grid;
    grid-template-columns: 1fr 2fr;
}
```

La segunda columna recibe el doble de espacio que la primera,
descontando el espacio usado por el `gap`.

### Filas y espacios

``` css
.contenedor {
    display: grid;
    grid-template-rows: 100px 200px;
    row-gap: 10px;
    column-gap: 25px;
}
```

-   `grid-template-rows`: define filas.
-   `grid-template-columns`: define columnas.
-   `gap`: separación de filas y columnas.
-   `row-gap`: separación vertical entre filas.
-   `column-gap`: separación horizontal entre columnas.

### Grid adaptable con `auto-fit` y `minmax`

``` css
.tarjetas {
    display: grid;
    grid-template-columns: repeat(
        auto-fit,
        minmax(220px, 1fr)
    );
    gap: 20px;
}
```

-   `minmax(220px, 1fr)`: cada columna intenta tener al menos 220 px y
    puede crecer.
-   `auto-fit`: ajusta las columnas que caben y permite que las
    existentes ocupen el espacio disponible.
-   `auto-fill`: conserva las pistas potenciales que caben, aunque
    algunas queden vacías.

### ¿Flexbox o Grid?

  Necesidad                            Conviene
  ------------------------------------ ----------
  Navbar con logo y enlaces            Flexbox
  Alinear un botón con texto           Flexbox
  Elementos en fila que pueden bajar   Flexbox
  Galería de tres columnas             Grid
  Panel con filas y columnas           Grid
  Tarjetas en dos dimensiones          Grid

Se pueden combinar: Grid para la estructura de una sección y Flexbox
dentro de cada tarjeta.

## 11. Responsive Design: adaptar a pantallas

Responsive significa que la página se adapta a celular, tablet y
escritorio. No es solo hacer todo más pequeño: puede cambiar la
distribución, orden, espacios y tipografía.

### Primero: viewport

Dentro de `<head>`:

``` html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

### Evita anchos rígidos

Menos adaptable:

``` css
.contenedor {
    width: 1200px;
}
```

Más adaptable:

``` css
.contenedor {
    width: 90%;
    max-width: 1200px;
    margin: 0 auto;
}
```

-   `width: 90%`: ocupa el 90% del espacio disponible.
-   `max-width: 1200px`: no crece más allá de 1200 px.
-   `margin: 0 auto`: centra horizontalmente el contenedor.

### Media queries

Permiten aplicar estilos según el tamaño de pantalla:

``` css
/* Móvil primero */
.tarjetas {
    display: grid;
    grid-template-columns: 1fr;
    gap: 15px;
}

/* Desde 768 px */
@media (min-width: 768px) {
    .tarjetas {
        grid-template-columns: repeat(2, 1fr);
    }
}

/* Desde 1024 px */
@media (min-width: 1024px) {
    .tarjetas {
        grid-template-columns: repeat(3, 1fr);
    }
}
```

En este ejemplo: - Menos de 768 px: una columna. - Desde 768 px: dos
columnas. - Desde 1024 px: tres columnas.

Los puntos de cambio son ejemplos; se eligen cuando el diseño lo
necesita.

### Mobile first

Primero escribes estilos para móvil y después agregas cambios para
pantallas mayores:

``` css
.menu {
    display: flex;
    flex-direction: column;
}

@media (min-width: 768px) {
    .menu {
        flex-direction: row;
    }
}
```

### Imágenes responsive

``` css
img {
    max-width: 100%;
    height: auto;
}
```

Para llenar una caja con recorte:

``` css
.contenedor-imagen {
    width: 100%;
    height: 300px;
    overflow: hidden;
}

.contenedor-imagen img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}
```

-   `cover`: llena la caja, puede recortar.
-   `contain`: muestra toda la imagen, puede dejar espacio libre.

Si aparece desplazamiento horizontal, revisa anchos fijos, `100vw` con
padding, imágenes, textos largos y columnas. No uses
`overflow-x: hidden` como solución automática: primero identifica el
elemento que se sale.

## 12. Bootstrap 5: lo más importante

Bootstrap ofrece grilla, utilidades y componentes listos para usar.
Documentación: https://getbootstrap.com/docs/5.3/

### A. Sistema de grilla de 12 columnas

Estructura habitual:

``` text
container
   └── row
         ├── col
         ├── col
         └── col
```

``` html
<div class="container">
    <div class="row">
        <div class="col">Columna 1</div>
        <div class="col">Columna 2</div>
        <div class="col">Columna 3</div>
    </div>
</div>
```

La grilla se divide en 12 partes:

  Clase      Espacio aproximado
  ---------- --------------------------
  `col-12`   12 de 12: ancho completo
  `col-6`    6 de 12: mitad
  `col-4`    4 de 12: un tercio
  `col-3`    3 de 12: un cuarto
  `col-8`    8 de 12: dos tercios

Ejemplo:

``` html
<div class="container">
    <div class="row">
        <div class="col-8">Contenido principal</div>
        <div class="col-4">Barra lateral</div>
    </div>
</div>
```

8 + 4 = 12. Las columnas completan la fila.

### B. Breakpoints de Bootstrap

  Prefijo            Ancho mínimo
  ------------- -----------------
  Sin prefijo     Menos de 576 px
  `sm`                     576 px
  `md`                     768 px
  `lg`                     992 px
  `xl`                    1200 px
  `xxl`                   1400 px

Son anchos mínimos: `col-md-6` se aplica desde 768 px en adelante, salvo
que otra clase posterior de breakpoint cambie la distribución.

### C. Grilla responsive

``` html
<div class="container">
    <div class="row">
        <div class="col-12 col-md-6 col-lg-4">Tarjeta 1</div>
        <div class="col-12 col-md-6 col-lg-4">Tarjeta 2</div>
        <div class="col-12 col-md-6 col-lg-4">Tarjeta 3</div>
    </div>
</div>
```

-   Móvil: `col-12`, una tarjeta por fila.
-   Desde 768 px: `col-md-6`, dos columnas por fila.
-   Desde 992 px: `col-lg-4`, tres columnas por fila.

**Regla mental:** `col-12 col-md-6 col-lg-4` = 12 partes en móvil, 6 en
tablet y 4 en escritorio.

### D. `container`, `container-fluid`, `row` y `col`

  -----------------------------------------------------------------------
  Clase                               Función
  ----------------------------------- -----------------------------------
  `container`                         Contenedor centrado con anchos
                                      máximos según breakpoint

  `container-fluid`                   Ocupa todo el ancho disponible

  `row`                               Fila que organiza las columnas

  `col`                               Columna flexible

  `col-6`                             Ocupa 6 de las 12 partes
  -----------------------------------------------------------------------

Estructura recomendada:

``` html
<section class="container">
    <div class="row">
        <div class="col-md-6">Texto</div>
        <div class="col-md-6">Imagen</div>
    </div>
</section>
```

Normalmente coloca una `row` entre `container` y las columnas.

### E. Espaciados Bootstrap

Formato general:

-   `m`: margin.
-   `p`: padding.
-   `t`: top, arriba.
-   `b`: bottom, abajo.
-   `s`: start, inicio.
-   `e`: end, final.
-   `x`: horizontal.
-   `y`: vertical.

``` html
<div class="m-3">Margen en todos los lados</div>
<div class="mt-4">Margen arriba</div>
<div class="mb-3">Margen abajo</div>
<div class="px-4">Padding horizontal</div>
<div class="py-5">Padding vertical</div>
<div class="mx-auto">Margen horizontal automático</div>
```

Escala común:

  Clase   Espaciado
  ------- -----------
  `0`     0
  `1`     0.25rem
  `2`     0.5rem
  `3`     1rem
  `4`     1.5rem
  `5`     3rem

También hay utilidades responsive:

``` html
<div class="p-2 p-md-4 p-lg-5">Contenido</div>
```

### F. Flexbox con Bootstrap

``` html
<div class="d-flex justify-content-between align-items-center">
    <h2>Servicios</h2>
    <button class="btn btn-primary">Ver más</button>
</div>
```

  Clase                       Función
  --------------------------- -----------------------------
  `d-flex`                    Activa Flexbox
  `d-inline-flex`             Flexbox en línea
  `flex-row`                  Dirección horizontal
  `flex-column`               Dirección vertical
  `flex-wrap`                 Permite saltar a otra línea
  `justify-content-center`    Centra en eje principal
  `justify-content-between`   Espacio entre elementos
  `justify-content-end`       Alinea al final
  `align-items-center`        Centra en eje secundario
  `align-items-start`         Alinea al inicio
  `gap-3`                     Agrega separación

Ejemplo responsive:

``` html
<div class="d-flex flex-column flex-md-row gap-3">
    <div>Texto</div>
    <div>Imagen</div>
</div>
```

En móvil se organiza en columna; desde `md`, en fila.

### G. Botones

``` html
<button class="btn btn-primary">Principal</button>
<button class="btn btn-secondary">Secundario</button>
<button class="btn btn-success">Éxito</button>
<button class="btn btn-danger">Eliminar</button>
<button class="btn btn-warning">Advertencia</button>
<button class="btn btn-outline-primary">Contorno</button>
```

Ancho completo:

``` html
<button class="btn btn-primary w-100">Reservar</button>
```

### H. Colores y fondos

``` html
<p class="text-primary">Texto principal</p>
<p class="text-success">Texto de éxito</p>
<p class="text-danger">Texto de error</p>

<div class="bg-dark text-white p-3">
    Fondo oscuro y texto blanco
</div>
```

Clases útiles: `text-white`, `text-dark`, `text-muted`, `bg-primary`,
`bg-dark`, `bg-light`, `bg-success`, `bg-warning`.

### I. Mostrar y ocultar

``` html
<div class="d-none d-md-block">
    Aparece desde md.
</div>

<div class="d-block d-md-none">
    Aparece en móvil y se oculta desde md.
</div>
```

-   `d-none`: oculta.
-   `d-block`: muestra como bloque.
-   `d-md-block`: desde md muestra como bloque.
-   `d-md-none`: desde md oculta.

### J. Imágenes

``` html
<img src="img/foto.jpg"
     class="img-fluid"
     alt="Descripción de la imagen">
```

`img-fluid` hace que la imagen no supere el ancho de su contenedor y
conserve su proporción.

### K. Tarjetas

``` html
<div class="card">
    <img src="img/oficina.jpg" class="card-img-top" alt="Oficina">

    <div class="card-body">
        <h5 class="card-title">Oficina privada</h5>
        <p class="card-text">Un espacio cómodo para trabajar.</p>
        <a href="#contacto" class="btn btn-primary">Conocer más</a>
    </div>
</div>
```

Clases: `card`, `card-img-top`, `card-body`, `card-title`, `card-text`.

### L. Navbar responsive

``` html
<nav class="navbar navbar-expand-lg navbar-dark bg-dark">
    <div class="container">
        <a class="navbar-brand" href="#">Mi página</a>

        <button class="navbar-toggler"
                type="button"
                data-bs-toggle="collapse"
                data-bs-target="#menu"
                aria-controls="menu"
                aria-expanded="false"
                aria-label="Abrir menú">
            <span class="navbar-toggler-icon"></span>
        </button>

        <div class="collapse navbar-collapse" id="menu">
            <ul class="navbar-nav ms-auto">
                <li class="nav-item">
                    <a class="nav-link" href="#inicio">Inicio</a>
                </li>
                <li class="nav-item">
                    <a class="nav-link" href="#servicios">Servicios</a>
                </li>
            </ul>
        </div>
    </div>
</nav>
```

-   `navbar`: barra de navegación.
-   `navbar-expand-lg`: menú expandido desde `lg`; debajo se contrae.
-   `navbar-dark`: estilos de navegación para fondo oscuro.
-   `bg-dark`: fondo oscuro.
-   `navbar-toggler`: botón que abre/cierra.
-   `data-bs-toggle="collapse"`: activa el comportamiento colapsable.
-   `data-bs-target="#menu"`: identifica qué elemento se controla.
-   `collapse navbar-collapse`: contenido que se contrae.
-   `ms-auto`: margen automático al inicio; empuja el menú hacia la
    derecha en este ejemplo.

Requiere Bootstrap JavaScript Bundle.

### M. Acordeón

``` html
<div class="accordion" id="preguntas">
    <div class="accordion-item">
        <h2 class="accordion-header">
            <button class="accordion-button"
                    type="button"
                    data-bs-toggle="collapse"
                    data-bs-target="#respuesta1"
                    aria-expanded="true"
                    aria-controls="respuesta1">
                ¿Qué es coworking?
            </button>
        </h2>

        <div id="respuesta1"
             class="accordion-collapse collapse show"
             data-bs-parent="#preguntas">
            <div class="accordion-body">
                Es un espacio compartido para trabajar.
            </div>
        </div>
    </div>
</div>
```

También requiere el Bundle de Bootstrap.

## 13. Otras propiedades CSS frecuentes

### `display`

Controla cómo participa un elemento en el diseño:

-   `block`: comienza en una nueva línea y ocupa el ancho disponible.
-   `inline`: ocupa el espacio de su contenido; normalmente no acepta
    width/height como bloque.
-   `inline-block`: queda en línea y permite dimensiones.
-   `flex`: activa Flexbox.
-   `grid`: activa Grid.
-   `none`: oculta el elemento y lo quita del flujo del diseño.

### `position`

``` css
.contenedor {
    position: relative;
}

.etiqueta {
    position: absolute;
    top: 10px;
    right: 10px;
}
```

-   `static`: posición normal.
-   `relative`: conserva su espacio y puede desplazarse; también sirve
    como referencia para elementos absolutos.
-   `absolute`: sale del flujo y se posiciona respecto al ancestro
    posicionado más cercano.
-   `fixed`: se posiciona respecto a la ventana.
-   `sticky`: se comporta normalmente hasta alcanzar un límite de
    desplazamiento.

`z-index` controla la superposición cuando el contexto de apilamiento lo
permite.

### Bordes, sombras y transiciones

``` css
.tarjeta {
    border: 1px solid #444;
    border-radius: 15px;
    box-shadow: 0 5px 20px rgba(0, 0, 0, 0.2);
    transition: background-color 0.3s ease;
}

.tarjeta:hover {
    background-color: #253044;
}
```

### Variables CSS

``` css
:root {
    --color-fondo: #090a0e;
    --color-texto: white;
    --color-acento: #55a8e8;
}

body {
    background-color: var(--color-fondo);
    color: var(--color-texto);
}

button {
    background-color: var(--color-acento);
}
```

-   `:root`: define variables globales.
-   `--nombre`: declara una variable.
-   `var(--nombre)`: utiliza su valor.

## 14. Errores comunes

1.  Olvidar el viewport.
2.  Usar anchos fijos para todo; una caja de 1200 px no cabe en un
    celular.
3.  Confundir margin (exterior) con padding (interior).
4.  Olvidar `box-sizing: border-box`.
5.  Usar `justify-content` para centrar verticalmente sin revisar los
    ejes de Flexbox.
6.  Usar propiedades de Grid o Flexbox sin activar `display: grid` o
    `display: flex`.
7.  Colocar una `col` directamente dentro de `container`; normalmente
    debe existir una `row`.
8.  Olvidar que las columnas de Bootstrap se organizan sobre 12 partes.
9.  Enlazar CSS propio antes de Bootstrap; coloca tu CSS después para
    facilitar personalizaciones.
10. Olvidar el JavaScript Bundle cuando usas navbar desplegable,
    acordeón, modal, dropdown o carrusel Bootstrap.
11. Confundir `href` con `src`.
12. Repetir IDs.
13. Olvidar `alt` en imágenes.
14. Usar muchos `<br>` para crear espacios; utiliza margin, padding o
    gap.
15. Ocultar desbordamientos con `overflow: hidden` sin encontrar primero
    la causa.

## 15. Receta para comenzar una página desde cero

### Paso 1. Crea la estructura

``` text
proyecto/
├── index.html
├── css/
│   └── styles.css
└── img/
```

### Paso 2. Prepara el HTML

``` html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mi proyecto</title>

    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css"
          rel="stylesheet">

    <link rel="stylesheet" href="css/styles.css">
</head>
<body>
    <header><!-- Navbar --></header>

    <main>
        <section id="inicio"><!-- Portada --></section>
        <section id="servicios"><!-- Servicios --></section>
        <section id="contacto"><!-- Contacto --></section>
    </main>

    <footer><!-- Pie de página --></footer>

    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```

### Paso 3. Prepara el CSS

``` css
* {
    box-sizing: border-box;
}

:root {
    --color-fondo: #090a0e;
    --color-texto: #ffffff;
    --color-acento: #55a8e8;
}

body {
    margin: 0;
    background-color: var(--color-fondo);
    color: var(--color-texto);
    font-family: Arial, sans-serif;
}

img {
    max-width: 100%;
    height: auto;
}

.contenedor {
    width: 90%;
    max-width: 1200px;
    margin: 0 auto;
}

/* Cambios para tablet y pantallas mayores */
@media (min-width: 768px) {
}

/* Cambios para escritorio */
@media (min-width: 1024px) {
}
```

### Paso 4. Construye por secciones

1.  Navbar.
2.  Hero o portada.
3.  Secciones de contenido.
4.  Tarjetas o servicios.
5.  Formularios.
6.  Footer.

Primero construye la estructura. Después trabaja colores, tamaños,
espacios y detalles.

### Paso 5. Comprueba el responsive

Prueba al menos estos anchos:

-   320 px: móvil pequeño.
-   375--390 px: móvil habitual.
-   768 px: tablet.
-   1024 px: portátil o pantalla intermedia.
-   1440 px: escritorio.

En Chrome abre herramientas de desarrollador con `F12` y activa el modo
de dispositivos con `Ctrl + Shift + M`.

## 16. Resumen rápido

  -----------------------------------------------------------------------
  Si quieres...                       Utiliza
  ----------------------------------- -----------------------------------
  Separar elementos por fuera         `margin`

  Separar contenido del borde por     `padding`
  dentro                              

  Ocupar la mitad del contenedor      `width: 50%`

  Centrar un contenedor de ancho      `margin: 0 auto`
  limitado                            

  Poner elementos en una fila         `display: flex`

  Distribuir elementos con Flexbox    `justify-content`

  Alinear en el eje secundario        `align-items`

  Crear filas y columnas              `display: grid`

  Repetir tres columnas iguales       `repeat(3, 1fr)`

  Crear columnas adaptables           `repeat(auto-fit, minmax(...))`

  Cambiar diseño según ancho          `@media`

  Hacer una imagen adaptable          `max-width: 100%; height: auto;`

  Recortar imagen para llenar una     `object-fit: cover`
  caja                                

  Separar elementos con espacio       `gap`

  Redondear esquinas                  `border-radius`

  Crear sombra                        `box-shadow`

  Cambiar estilo al pasar cursor      `:hover`

  Reutilizar colores                  Variables CSS

  Crear tres columnas Bootstrap       Tres `col-md-4` dentro de `row`
  iguales                             

  Ocultar en móvil y mostrar en       `d-none d-md-block`
  escritorio                          

  Centrar con Bootstrap               `text-center`, `mx-auto` o
                                      utilidades Flexbox

  Crear navbar desplegable Bootstrap  `navbar`, `navbar-expand-*`,
                                      `collapse` y JS Bundle
  -----------------------------------------------------------------------

## 17. Recursos oficiales

-   HTML -- MDN: https://developer.mozilla.org/es/docs/Web/HTML
-   CSS -- MDN: https://developer.mozilla.org/es/docs/Web/CSS
-   Flexbox -- MDN:
    https://developer.mozilla.org/es/docs/Web/CSS/CSS_flexible_box_layout
-   Grid -- MDN:
    https://developer.mozilla.org/es/docs/Web/CSS/CSS_grid_layout
-   Responsive Design -- MDN:
    https://developer.mozilla.org/es/docs/Learn_web_development/Core/CSS_layout/Responsive_Design
-   Bootstrap 5.3:
    https://getbootstrap.com/docs/5.3/getting-started/introduction/
-   Bootstrap Grid: https://getbootstrap.com/docs/5.3/layout/grid/
-   Bootstrap Utilities:
    https://getbootstrap.com/docs/5.3/utilities/api/
-   Validador HTML W3C: https://validator.w3.org/

**Consejo final:** no intentes memorizar todas las propiedades. Aprende
a reconocer cuándo necesitas Flexbox, Grid, porcentajes, unidades
relativas y media queries. Practica construyendo secciones pequeñas y
revisa cómo se comportan en distintos tamaños de pantalla.


---

# 18. Casos borde en HTML: situaciones que debes anticipar

Un **caso borde** (*edge case*) es una situación poco habitual o extrema que puede hacer que una página se vea mal, deje de funcionar o sea difícil de utilizar.

No basta con probar una página cuando todo está perfecto. También debes comprobar qué ocurre cuando faltan datos, las imágenes no cargan, el texto es muy largo o alguien utiliza la página desde un dispositivo pequeño.

A continuación tienes casos frecuentes en páginas HTML y qué revisar.

## A. Contenido vacío o incompleto

**Situación:** un usuario deja un campo vacío, una tarjeta no tiene descripción o falta el título de una sección.

Riesgo:
- Se muestran espacios vacíos que parecen errores.
- Un formulario se envía sin los datos necesarios.
- Una tarjeta queda visualmente desbalanceada.

Qué hacer:

```html
<form action="#contacto" method="get">
    <label for="email">Correo electrónico</label>
    <input
        type="email"
        id="email"
        name="email"
        required
        autocomplete="email">

    <button type="submit">Enviar</button>
</form>
```

`required` evita que el navegador acepte el envío si el campo está vacío. Recuerda que la validación del navegador no sustituye la validación del servidor.

## B. Datos con formato incorrecto

**Situación:** alguien escribe un correo sin `@`, deja un campo requerido vacío o introduce un número donde se espera una fecha.

Puedes usar tipos de input y atributos HTML:

```html
<label for="email">Correo</label>
<input type="email" id="email" name="email" required>

<label for="age">Edad</label>
<input type="number" id="age" name="age" min="18" max="100">

<label for="date">Fecha de visita</label>
<input type="date" id="date" name="date" required>
```

Atributos útiles:

| Atributo | Función |
|---|---|
| `required` | Campo obligatorio |
| `min` | Valor mínimo |
| `max` | Valor máximo |
| `minlength` | Longitud mínima de texto |
| `maxlength` | Longitud máxima de texto |
| `type="email"` | Comprueba formato básico de correo |
| `type="number"` | Campo numérico |
| `pattern` | Patrón de validación |

La validación del lado del cliente puede modificarse o saltarse. Los datos importantes siempre deben validarse también en el servidor.

## C. Texto demasiado largo

**Situación:** un nombre, título, dirección o párrafo es mucho más largo de lo que esperabas.

Riesgo:
- El texto se sale de una tarjeta.
- Empuja botones o columnas.
- Produce scroll horizontal.

CSS para ayudar:

```css
.card {
    min-width: 0;
    overflow-wrap: anywhere;
}

.card img {
    max-width: 100%;
    height: auto;
}
```

Para títulos, puedes adaptar el tamaño:

```css
h1 {
    font-size: clamp(2rem, 5vw, 3.5rem);
}
```

No cortes texto importante sin necesidad. Si decides limitarlo visualmente, asegúrate de que el contenido completo siga disponible de una forma accesible.

## D. Imagen que no carga

**Situación:** la ruta está mal escrita, el archivo fue movido o el servidor externo no responde.

```html
<img
    src="img/oficina.jpg"
    alt="Personas trabajando en un espacio de coworking"
    width="900"
    height="600">
```

Comprueba:
- Que el nombre del archivo coincida exactamente, incluidas mayúsculas y extensión.
- Que la ruta sea correcta desde el archivo HTML.
- Que la imagen exista y el servidor permita acceder a ella.
- Que el `alt` describa la información importante.

Si la imagen es decorativa y no aporta información, utiliza `alt=""`. No omitas el atributo `alt`.

## E. Pantallas pequeñas o muy grandes

**Situación:** la página se ve bien en tu computador, pero en un móvil se desborda; o en un monitor grande el contenido queda demasiado estirado.

Prácticas útiles:

```css
.container-custom {
    width: min(90%, 1200px);
    margin-inline: auto;
}

img {
    max-width: 100%;
    height: auto;
}
```

Prueba al menos:
- 320 px: móvil pequeño.
- 375–390 px: móvil habitual.
- 768 px: tablet.
- 1024 px: portátil o pantalla intermedia.
- 1440 px: escritorio.

Revisa especialmente:
- Menús con muchos enlaces.
- Tarjetas que no caben en una fila.
- Imágenes con ancho fijo.
- Palabras largas, URL y correos electrónicos.
- Formularios con input y botón uno al lado del otro.

## F. Enlaces rotos o destinos inexistentes

**Situación:** un enlace apunta a `#servicios`, pero no existe ningún elemento con `id="servicios"`.

Incorrecto:

```html
<a href="#servicios">Ver servicios</a>

<section id="espacios">
    <h2>Espacios</h2>
</section>
```

Correcto:

```html
<a href="#servicios">Ver servicios</a>

<section id="servicios">
    <h2>Servicios</h2>
</section>
```

También evita enlaces vacíos como `href="#"` cuando no tienen un destino real. Para acciones utiliza `<button>`; para navegar utiliza `<a>`.

## G. IDs duplicados

**Situación:** dos elementos tienen el mismo `id`.

Incorrecto:

```html
<section id="contacto">Contacto</section>
<footer id="contacto">Pie de página</footer>
```

Correcto:

```html
<section id="contacto">Contacto</section>
<footer id="footer">Pie de página</footer>
```

Un `id` debe ser único en el documento. Para aplicar el mismo estilo a varios elementos, utiliza `class`.

## H. Navegación por teclado y accesibilidad

**Situación:** una persona navega sin mouse, usando Tab, Shift + Tab y Enter.

Comprueba:
- Que los enlaces y botones puedan recibir foco.
- Que el foco sea visible.
- Que los botones tengan nombres claros.
- Que las imágenes informativas tengan texto alternativo.
- Que cada input tenga un `label` asociado.
- Que el orden del teclado siga un recorrido lógico.

Ejemplo de foco visible:

```css
a:focus-visible,
button:focus-visible,
input:focus-visible {
    outline: 3px solid #FFB347;
    outline-offset: 3px;
}
```

No elimines el contorno de foco sin ofrecer otra señal visible.

## I. Elementos HTML mal anidados

**Situación:** una etiqueta se abre dentro de otra, pero se cierra en un orden incorrecto, o se colocan elementos en un lugar donde no corresponden.

Incorrecto:

```html
<p>
    Texto
    <div>Otro bloque</div>
</p>
```

Correcto:

```html
<div>
    <p>Texto</p>
    <div>Otro bloque</div>
</div>
```

Respeta las reglas de anidamiento de HTML. Usa el validador para detectar errores de estructura.

## J. Formularios sin etiquetas o con nombres repetidos

**Situación:** un campo no tiene una etiqueta asociada, o varios controles no tienen nombres adecuados.

Incorrecto:

```html
<input type="email" placeholder="Correo">
```

Mejor:

```html
<label for="newsletter-email">Correo electrónico</label>
<input
    type="email"
    id="newsletter-email"
    name="email"
    autocomplete="email"
    required>
```

El `placeholder` no reemplaza al `label`. El atributo `name` permite identificar el dato al enviarlo.

## K. Caracteres especiales y contenido en otros idiomas

**Situación:** aparecen tildes, eñes, símbolos de moneda o caracteres de otros idiomas.

Incluye:

```html
<meta charset="UTF-8">
```

Así el navegador interpreta correctamente la mayoría de los caracteres usados en contenido web.

Para texto normal, escribe los caracteres directamente en UTF-8. Para mostrar literalmente caracteres que HTML interpreta como parte de su sintaxis, utiliza entidades:

```html
<p>Para escribir el símbolo menor que: &lt;</p>
<p>Para escribir el símbolo ampersand: &amp;</p>
```

## L. Contenido que tarda en cargar

**Situación:** hay muchas imágenes pesadas o recursos externos lentos.

Buenas prácticas:
- Comprime y utiliza dimensiones adecuadas para las imágenes.
- Usa formatos modernos cuando sea conveniente, como WebP o AVIF.
- Utiliza `loading="lazy"` en imágenes que estén más abajo del primer pantallazo.
- No apliques carga diferida a la imagen principal que debe aparecer inmediatamente.
- Evita cargar librerías que no necesitas.

```html
<img
    src="img/equipo.webp"
    alt="Equipo trabajando en una sala"
    width="900"
    height="600"
    loading="lazy">
```

## M. Bootstrap no funciona como esperabas

**Situación:** las columnas no se organizan o el menú móvil no se abre.

Revisa:
1. Que el CDN de Bootstrap CSS esté bien enlazado.
2. Que el JavaScript Bundle esté incluido si el componente lo necesita.
3. Que las clases estén escritas correctamente.
4. Que `container`, `row` y `col` estén organizados correctamente.
5. Que el `data-bs-target` coincida con el `id` del elemento que se abre o cierra.
6. Que tu CSS personalizado no esté sobrescribiendo accidentalmente Bootstrap.

Ejemplo de relación entre botón y menú:

```html
<button
    class="navbar-toggler"
    type="button"
    data-bs-toggle="collapse"
    data-bs-target="#menuPrincipal"
    aria-controls="menuPrincipal"
    aria-expanded="false"
    aria-label="Abrir menú">
    <span class="navbar-toggler-icon"></span>
</button>

<div class="collapse navbar-collapse" id="menuPrincipal">
    <!-- Enlaces -->
</div>
```

El valor de `data-bs-target="#menuPrincipal"` debe coincidir con `id="menuPrincipal"`.

---

## 19. Checklist para probar una página HTML antes de terminar

Utiliza esta lista cada vez que finalices una página:

### Estructura y contenido

- [ ] El documento tiene `<!DOCTYPE html>`.
- [ ] Tiene `lang` correcto, `charset` y `viewport`.
- [ ] Tiene un título de página y una descripción.
- [ ] Utiliza `header`, `nav`, `main`, `section` y `footer` cuando corresponda.
- [ ] Tiene una jerarquía lógica de encabezados.
- [ ] Los `id` son únicos.
- [ ] Los enlaces llevan a destinos existentes.
- [ ] Las imágenes tienen `alt` apropiado.

### Formularios

- [ ] Cada campo tiene un `label` asociado.
- [ ] Los tipos de input corresponden al dato.
- [ ] Los campos obligatorios usan `required`.
- [ ] Los campos tienen `name`.
- [ ] Los errores de validación son comprensibles.
- [ ] El formulario tiene un destino o comportamiento definido.

### Diseño y responsive

- [ ] La página funciona desde 320 px.
- [ ] No aparece scroll horizontal inesperado.
- [ ] Las imágenes se adaptan al contenedor.
- [ ] Las tarjetas no se salen de sus columnas.
- [ ] Los textos largos no rompen el diseño.
- [ ] El menú funciona en móvil y escritorio.
- [ ] Los botones y enlaces tienen estados `hover` y `focus-visible`.

### Bootstrap y CSS

- [ ] Bootstrap CSS carga correctamente.
- [ ] Mi CSS está enlazado después de Bootstrap.
- [ ] El JavaScript Bundle está incluido si uso componentes interactivos.
- [ ] Las clases `container`, `row` y `col` están bien estructuradas.
- [ ] No hay estilos duplicados o reglas que se contradicen.

### Validación final

- [ ] Revisé la consola del navegador.
- [ ] Probé la navegación con teclado.
- [ ] Revisé la página en distintos tamaños.
- [ ] Pasé el HTML por https://validator.w3.org/.

**Idea clave:** un buen frontend no solo se ve bien cuando todo sale perfecto. También debe seguir siendo claro, accesible y usable cuando aparecen datos vacíos, textos largos, imágenes que fallan o pantallas pequeñas.
