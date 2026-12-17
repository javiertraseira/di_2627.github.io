# UT4.4 Interfaces web en Bootstrap y otros Frameworks

## Introducción a Bootstrap

```note
**Bootstrap** Bootstrap es un framework frontend de código abierto que proporciona un conjunto de estilos CSS, componentes y funcionalidades JavaScript para facilitar el desarrollo de interfaces web responsive, coherentes y adaptables a diferentes dispositivos.
```

Bootstrap se desarrolló inicialmente por Twitter en 2010, para estandarizar las herramientas de desarrollo de la compañía.

Inicialmente, se llamó Twitter *Blueprint* y, un poco más tarde, en 2011, se transformó en código abierto y su nombre cambió para Bootstrap. Desde entonces se ha ido actualizado continuamente y ya se encuentra por la **versión 5**, con la que trabajaremos.

Bootstrap combina CSS y JavaScript para estilizar los elementos de una página HTML y proporcionarle interactividad respetando el principio de diseño responsive en todo momento. 

La documentación oficial está disponible en <https://getbootstrap.com/docs/5.3>

![](media/7d6f06c1b29b7b47b3e7fa85e79fac00.png) ![](media/1dff958f3fd08966a66844bcf7684baa.jpeg)

Bootstrap sigue el concepto de **mobile first**. Esto significa que la preocupación del Framework es primero desarrollar una página que funcione perfectamente en dispositivos móviles y luego en el escritorio.

Bootstrap además está plentamente basado en **Flexbox** y *CSS3*.

Las funciones disponibles en Bootstrap ofrecen una experiencia rica al usuario. Además, está plenamente basado en Flexbox y usa las tendencias de diseño del mercado.

Actualmente es el segundo Framework frontend de CSS más usado en 2026.

![](media/status_market_bootstrap.png)

### Características


- **Mobile First**: Bootstrap 5 adopta un enfoque "Mobile First", lo que significa que el diseño y la funcionalidad se optimizan primero para dispositivos móviles y luego se escalan para pantallas más grandes.

- **Basado en Flexbox**: Utiliza Flexbox como base para su sistema de diseño, proporcionando una mayor flexibilidad y control sobre el diseño.

- **Sistema Grid responsive**: Incluye un sistema de cuadrícula responsive que se adapta a diferentes tamaños de pantalla.

- **Variedad de componentes propios**: Ofrece una amplia gama de componentes como navbar, card, botones, formularios, etc.

- **Tipografía receptiva**: Proporciona una tipografía adaptable según el dispositivo utilizado.

- **Compatibilidad con Javascript nativo y Sass**: Es compatible con Javascript nativo y también ofrece soporte para el preprocesador CSS Sass, permitiendo una personalización más avanzada.

![](media/html_bootstrap.png)

## CDN

La manera más sencilla de comenzar con *Bootstrap 5* es utilizar un **CDN.** (*Content Delivery Network*), es decir, un servidor donde se alojan todos los archivos de Bootstrap.

Usaremos el CDN de *jsDelivr*, incorporando la hoja de estilos de Bootstrap 5 dentro de la etiqueta <head> de nuestro documento HTML:

```html
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.9/dist/css/bootstrap.min.css" rel="stylesheet" >
```
💡 Se puede cambiar de versión de la URL según las necesidades.

Las **ventajas** de utilizar esta forma de cargar Bootstrap son:

- No es necesario descargar ni instalar Bootstrap.
- Reduce la carga de nuestros propios servidores.
- Permite aprovechar la distribución geográfica de los servidores y la caché del navegador.
- Facilita la actualización a nuevas versiones del framework.


Bootstrap incorpora complementos JavaScript que proporcionan interactividad a determinados componentes de la interfaz.

Desde Bootstrap 5, estos complementos utilizan **JavaScript nativo**, sin necesidad de incorporar la biblioteca *jQuery*.

Utilizaremos el archivo `bootstrap.bundle.min.js`, que incluye tanto el JavaScript de Bootstrap como la biblioteca Popper, utilizada para el posicionamiento de determinados componentes.


```html
<script src=https://cdn.jsdelivr.net/npm/bootstrap@5.3.9/dist/js/bootstrap.bundle.min.js> </script>
```

## Cuadrícula (Grid)

Bootstrap incluye un potente sistema de rejillas (grid) para la construcción de diseños de todas las formas y tamaños.

Bootstrap utiliza un modelo de cuadrícula basado en dos tipos de contenedores y una rejilla de hasta **12 columnas**, basada en Flexbox, con varios niveles que resulta muy práctica, y que como veremos podemos alterar cuando nos resulte conveniente.

El sistema de cuadrícula utiliza **tres clases CSS** principales para crear el diseño necesario: 
- **.container** contiene y delimita el espacio de trabajo.
- **.row** permite agrupar y distribuir las columnas.
- **.col** define las columnas en las que se distribuye el contenido.

![](media/bc2e59fb452aa03ae5cedbfb7b61ade4.png)

Cuando utilizamos la clase .col sin indicar un tamaño, Bootstrap distribuye automáticamente el espacio disponible de forma equitativa entre las columnas de una fila. En el siguiente ejemplo, las tres columnas ocupan el mismo ancho, independientemente del tamaño de la pantalla.

```html
    <div class="container"> 
    <div class="row"> 
        <div class="col"> 
        Columna 
        </div> 
        <div class="col"> 
        Columna 
        </div> 
        <div class="col"> 
        Columna 
        </div> 
    </div>
```

![](media/dcf49a2808ff7e847513eef61ed72271.png)

Para indicar el ancho de una columna utilizamos la clase `.col-#`, donde # es un valor comprendido entre 1 y 12:
- Si las columnas suman 12, ocuparán todo el ancho disponible.
- Si suman menos de 12, queda espacio libre.
- Si superan las 12 unidades, las columnas que no caben pasan a la siguiente línea.
- Si utilizamos `.col-auto`, el ancho se ajusta al contenido del elemento.

```html
    <div class="container"> 
    <div class="row"> 
        <div class="col-2"> 
        Columna-2 
        </div> 
        <div class="col-4"> 
        Columna-4
        </div> 
        <div class="col-6"> 
        Columna-6
        </div> 
    </div>
```

![](media/f0251ebb94bc2cd2b8111462300a4477.png)

### Breakpoints

El sistema de cuadrícula de Bootstrap puede a su vez adaptarse a seis **breakpoints** predeterminados basados en *media queries* de CSS.

Siguiendo el principio Mobile First, las clases asociadas a un breakpoint se aplican cuando el ancho del viewport alcanza o supera dicho valor. Cuando el tamaño de la pantalla alcanza o supera el breakpoint específico, se aplican los estilos correspondientes. Cuando es menor se apilan por defecto.

![](media/breakpoints_bootstrap.png)

De esta manera el prefijo de clases cambiará a *col-{breakpoint}* tal y como se muestra en la siguiente tabla:

|                      |  **xs** **\<576px** | **sm** **≥576px** | **md** **≥768px** | **lg** **≥992px** | **xl** **≥1200px** | **xxl** **≥1400px** |
|----------------------|--------------|-------------------|-------------------|-------------------|--------------------|---------------------|
| Contenedor max-width | Por defecto  | 540px             | 720px             | 960px             | 1140px             | 1320px              |
| Prefijo de clase     | **.col-\#**  | **.col-sm-\#**    | **.col-md-\#**    | **.col-lg-\#**    | **.col-xl-\#**     | **.col-xxl-\#**     |
| \# de columnas       | 12           |                   |                   |                   |                    |                     |

![](media/2ce1b4a87101d252ec2f699e4d56f4dc.png)

Es importante distinguir entre el ancho del viewport y el ancho máximo del contenedor, que no coincide:

![](media/viewport_container.png)

Al utilizar las clases `.col-sm-#`, las columnas se distribuyen horizontalmente a partir del breakpoint sm (≥576px). En este ejemplo, para tamaños inferiores a 576px, las columnas ocupan todo el ancho disponible y se apilan verticalmente:


```html
    <div class="container"> 
    <div class="row"> 
        <div class="col-sm-8">col-sm-8</div> 
        <div class="col-sm-4">col-sm-4</div> 
    </div> 
    <div class="row"> 
        <div class="col-sm">col-sm</div> 
        <div class="col-sm">col-sm</div> 
        <div class="col-sm">col-sm</div> 
    </div> 
    </div>
```

![](media/a8b552f86b32abd96d4aef75bd822730.png)

![](media/6020e7c34502d79529b3737167b08e7f.png)

Se pueden hacer combinaciones según diferentes tamaños (para sm y xl) y así obtener:

```html
    <div class="container"> 
      <div class="row"> 
       <div class="col-xl-3 col-sm-5 background">columna1<p> Lorem ipsum dolor sit amet,   consectetur adipiscing elit, sed do eiusmod tempor incididunt.</p></div> 
       <div class="col-xl-9 col-sm-7 background">columna2<p> Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor.</p></div> 
       </div> 
    </div>
```

![](media/ced415d22cfcc46804995ee57e9d73b9.png)

![](media/c890926478f5a27ac6da167924844936.png)
![](media/71ab04427c00d1ea4243046471339027.png) 

### Contenedor

Los contenedores son los elementos principales de maquetación en Bootstrap. Permiten delimitar, centrar y distribuir el contenido de una interfaz.

Existen tres tipos de contenedores:

- *.container* establece un ancho máximo que varía según el breakpoint.
- *.container-fluid*  ocupa siempre el 100 % del ancho disponible.
- *.container-{breakpoint}* mantiene el ancho 100% hasta el breakpoint indicado.

```html
<div class="container-fluid"> 
<!-- Contenido fluído aquí --> 
</div>
```

 
### Columnas de fila

Para establecer un número columnas predeterminadas, se pueden utilizar las clases responsive **.row-cols-\#** y así establecer rápidamente la cantidad de columnas que mejor representen el contenido y diseño.

Mientras que las clases .col-\# normales se aplican a las columnas las de columnas de fila se establecen en el **.row** principal.

```html
    <div class="row row-cols-2"> 
     <div class="col">Columna</div> 
     <div class="col">Columna</div> 
     <div class="col">Columna</div> 
     <div class="col">Columna</div>
    </div> 
```

![](media/4ae22f2c5d837fca6e684cbd4311d7fe.png)

### Anidamientos

Para **anidar** el contenido con la cuadrícula predeterminada, se debe agregar un nuevo .row y un conjunto de columnas **.col-\#** dentro de una columna **col-\#** ya existente. Las filas anidadas deben incluir un conjunto de columnas que sumen 12 o menos, aunque no es obligatorio usar las 12 columnas disponibles en los anidamientos.

```html
    <div class="row"> 
    <div class="col-lg-6"> 
    <h1>Columna 2</h1> 
    <div class="row"> 
        <div class="col-lg-6"> <h2>Columna 2a</h2> </div> 
        <div class="col-lg-6"> <h2>Columna 2b</h2> </div> 
        </div> 
    </div>
```

![](media/91912598cdc31d4379f0ab62cab2862a.jpeg)

### Gutter

Los **gutters** son el padding horizontal entre las columnas, que se utilizan para espaciar y alinear de manera responsive el contenido en el sistema de cuadrícula de Bootstrap.

- Las clases **.gx-\#** se pueden usar para controlar los anchos de los gutters horizontales.
- Las clases **g-#** se usan para separación horizontal y vertical.


```html
    <div class="container px-4"> 
    <div class="row gx-5"> 
    <div class="col"> 
    <div class="p-3 border bg-light">Padding de columna personalizado</div>
    </div>
    <div class="col"> 
    <div class="p-3 border bg-light">Padding de columna personalizado</div> 
    </div> 
    </div> 
    </div>
```

![](media/b151c102770f1a66c571fda1e6591dc9.png)

### Espacios en blanco (offset)

Para generar espacios en blanco (*offsets*) podemos utilizar la clase **.offset-\#**

Con dicha clase moveremos las columnas a la derecha tantas posiciones como el número indicado en la clase **.offset-\#**

```html
    <div class="row">
    <div class="col-md-4">.col-md-4</div>
    <div class="col-md-4 offset-md-4">.col-md-4 .offset-md-4</div>
    </div>
```

![](media/3353c13dd5c87eeb3e676eef29adebcb.png)

### Margin y padding

Bootstrap también tiene clases para controlar el **margin** y el **padding** para no tener que recurrir a CSS, usando para ello el formato siguiente:

    {propiedad}{lados}-{tamaño}

Donde *propiedad* puede ser:
- m - para clases que establecen margin
- p - para clases que establecen padding

Y *lados* puede ser:
- t - para clases que establecen margin-top o padding-top
- b - para clases que establecen margin-bottom o padding-bottom
- x - para clases que establecen tanto *-left como *-right
- y - para clases que establecen tanto *-top como *-bottom
- (*blanco*) para clases que establecen un margin/padding en los 4 lados del elemento.

Por último, el *tamaño* puede variar entre 0 y 5.

Bootstrap usa un sistema de espaciado escalonado basado en rem para definir el margin y el padding entre otros. Cada número en el sistema (0 a 5) corresponde a un valor específico:

| Valor | Equivalencia | Píxeles |
|:-----:|-------------|--------:|
| **0** | 0 rem       | 0 px    |
| **1** | 0,25 rem    | 4 px    |
| **2** | 0,5 rem     | 8 px    |
| **3** | 1 rem       | 16 px   |
| **4** | 1,5 rem     | 24 px   |
| **5** | 3 rem       | 48 px   |

```html
<div class="m-3 bg-primary text-white">
  Este div tiene un margen de 1rem en todos los lados.
</div>
```

```html
<div class="card m-4 p-5 bg-primary text-white">
  <h5 class="card-title mb-3">Tarjeta con Espaciado</h5>
</div>
```

### Ancho respecto los padres

Podemos utilizar también la clase **\w-{25%|50%|75%|100%}** para dar soporte al ancho respecto al contenedor padre.

Así de esta forma podemos tener:

```html
<div class="w-25 p-3" style="background-color: #eee;">Width 25%</div> 
<div class="w-50 p-3" style="background-color: #eee;">Width 50%</div> 
<div class="w-75 p-3" style="background-color: #eee;">Width 75%</div> 
<div class="w-100 p-3" style="background-color: #eee;">Width 100%</div> 
<div class="w-auto p-3" style="background-color: #eee;">Width auto</div>
```

![](media/4cb7ssfdfwe4rwe4rsdf6756fghe11.png)


### Visibilidad de elementos

Con la clase \d-{tamaño}-{none|block} podemos mostrar u ocultar elementos que indiquemos para ciertos tamaños.

| **Efecto** | **Clase**    | 
|-----------|---------------------|
|  Ocultar para todos   |  d-none | 
|  Ocultar solo para xs    |  d-none d-sm-block|flex | 
|  Ocultar solo para sm    |  d-sm-none d-md-block|flex | 
|  Ocultar solo para md    |  d-md-none d-lg-block|flex | 
|  Ocultar solo para lg    |  d-lg-none d-xl-block|flex | 
|  Ocultar solo para xl    |  d-xl-none d-xxl-block|flex | 
|  Visible para todos    |  d-block | 
|  Visible solo para xs   |  d-block d-sm-none | 
|  Visible solo para sm   |  d-none d-sm-block d-md-none | 
|  Visible solo para md   |  d-none d-md-block d-lg-none | 
|  Visible solo para lg   |  d-none d-lg-block d-xl-none | 


### Alineación: align-content

Bootstrap permite alinear los elementos de un contenedor Flexbox mediante las clases:
- align-items-*: alinea los elementos respecto al eje transversal.
- align-content-*: distribuye las diferentes líneas cuando existe un contenedor Flexbox multilínea con espacio adicional en el eje transversal.


![](media/b3681310a4804be679a16275e5eb5975.jpeg)
![](media/d0688bf8d1525eab6e76ced7e83ef334.jpeg)
![](media/c0487af2afb48885383387816f448f30.jpeg) 

### Alineación: justify-content

La propiedad **jusfify-content** funciona al igual que en Flexbox alineando en horizontal:

![](media/afd2cdf555224cb9fd3fb71efeaf5478.jpeg)

## Contenido

### Texto

Bootstrap proporciona clases utilitarias para modificar el tamaño del texto sin necesidad de escribir CSS.

Estas clases (fs-1 a fs-6) aplican tamaños de fuente predefinidos organizados en una escala, desde textos más grandes a más pequeños.

Su uso permite cambiar rápidamente el tamaño del texto manteniendo una apariencia coherente en toda la interfaz.

![](media/fonts-bs.png)

Otras clases utilizadas en relación al **texto**:

| Clases | Función |
|--------|---------|
| `fw-bold`, `fw-normal`, `fw-light` | Grosor de fuente. |
| `fst-italic` | Texto en cursiva. |
| `text-start`, `text-center`, `text-end` | Alineación. |
| `text-primary`, `text-danger` | Color del texto. |
| `text-uppercase`, `text-lowercase` | Transformación del texto. |

### La clase table

Con solo utilizar la clase **table** en nuestro código dentro del elemento **table** (\<table class="**table**"\>) podemos obtener lo siguiente directamente:

![](media/8a8b79f735b2caaad356b1d693af0f20.png)

![](media/e17b85a6c4c376389b65c805d344f05c.png)

Las reglas que define Bootstrap 5 permiten mostrar las filas separadas por una línea horizontal, los textos de la cabecera en negrita y la tabla se expandirá por defecto a todo su contenedor.

Pueden utilizarse numerosas clases auxiliares (table-primary, table-secondary, table-danger) para darle formato a color a las filas o columnas de una **table** y que pueden consultarse en la página de documentación de Bootstrap.

![](media/5be5694ebdf2cda878e9dd2e82b4fcea.png)

### Botones

Para crear botones en Bootstrap se utilizará **btn**, y alguna de las siguientes **clases** listadas a continuación con la siguiente apariencia:

![](media/e8c719bfcfb1828c19d9d693fa04bcf0.jpeg)

Utilizar este estándar ayuda a que los visitantes se sientan cómodos navegando ya que seguramente sus colores/formas les sean familiares de otros sitios/interfaces.

Disponemos de diferentes clases para definir el tamaño de los botones: *.btn-sm*, para botones pequeños y *.btn-lg*, para botones grandes. 

Por ejemplo:

```html
<button type="button" class="btn btn-sm">btn-sm</button> 
<button type="button" class="btn btn-lg">btn-lg</button>
```

Para que un botón aparezca **activado** o **desactivado** utilizamos las clases .active y .disabled. Se pueden usar para botones, inputs y enlaces.

```html
<button type="button" class="btn btn-lg btn-primary" disabled>Boton primario</button>
```


### Imágenes

Las imágenes en Bootstrap se hacen responsive con la clase **.img-fluid**. Esto aplica un **max-width: 100%** y **height: auto** a la imagen para que se escale con el ancho de su elemento padre.

```html
    <img src="..." class="img-fluid" alt="...">
```

![](media/452f144515c107e2b8f7552176152d98.png)

Las siguientes clases se utilizan para personalizar la apariencia de **imágenes**:

![](media/f1c2bf257b685e4dbd6929f35eadb52c.jpeg)

```html
    <img src="..." class="rounded" alt="...">
    <img src="..." class="rounded-circle" alt="...">
    <img src="..." class="img-thumbnail" alt="...">
```

### Tarjeta (card)

La clase card en Bootstrap 5 es un componente flexible y personalizable que se utiliza para crear contenedores de contenido con un diseño elegante. Es ideal para mostrar información como títulos, texto, imágenes, listas, enlaces y botones de una forma estructurada y estilizada.

```html
<div class="card" style="width: 18rem;"> 
  <img src="..." class="card-img-top" alt="..."> 
    <div class="card-body"> 
    	<p class="card-text">Ejemplo rápido de título de la tarjeta (card)</p> 
    </div>
</div>
```

### Iconos

Bootstrap no incluye iconos por defecto dentro de su CSS principal, pero proporciona una librería oficial de iconos independiente llamada **Bootstrap Icons**. 

Agregar usando su CDN:

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.css">
```

Bootstrap Icons es un conjunto de **iconos SVG** diseñados específicamente para Bootstrap y su sistema de clases, manteniendo coherencia visual y facilidad de uso.

Para insertar un icono se usa la etiqueta \<i> con la clase `bi` y luego *bi-nombre_icono*:

```html
<i class="bi bi-alarm"></i>
```

![](media/bootstrap_icons.png)

```html
<button class="btn btn-primary">
 <i class="bi bi-save" aria-hidden="true"></i> Guardar
</button>
```

### Alertas (card)

La clase card en Bootstrap 5 es un componente flexible y personalizable que se utiliza para crear contenedores de contenido con un diseño elegante. Es ideal para mostrar información como títulos, texto, imágenes, listas, enlaces y botones de una forma estructurada y estilizada.

```html
<div class="alert alert-success" role="alert">
    <i class="bi bi-check-circle me-2"></i>
    Los cambios se han guardado correctamente.
</div>

<div class="alert alert-warning" role="alert">
    <i class="bi bi-exclamation-triangle me-2"></i>
    Comprueba los datos antes de continuar.
</div>

<div class="alert alert-danger" role="alert">
    <i class="bi bi-exclamation-circle me-2"></i>
    No se ha podido establecer la conexión.
</div>

<div class="alert alert-info" role="alert">
    <i class="bi bi-info-circle me-2"></i>
    Hay una nueva actualización disponible.
</div>
```

![](media/alerts_bootstrap.png)

### Navbar

Un **navbar** es una barra de navegación superior responsive con menús, submenús, y otros componentes, como una barra de búsqueda entre otros, y que tiene las siguientes características:
- La barra de navegación es **adaptable** y fluida de forma predeterminada, lo que significa que se amplía o reduce en función de la anchura del viewport.
- Las navbars requieren un envoltorio *\.navbar* con las clases *\.navbar-expand{-sm -md -lg -xl}*, que determinan cuándo se colapsa la barra en un sólo botón.
- Existen diversas clases para darle color a un navbar como *.bg-light* o *.bg-dark*.

![](media/3242365346345120978978.png)

Podemos crear una barra estándar con:

    \<nav class="navbar .navbar-expand{tamaño}">

Para agregar **enlaces** dentro de la barra de navegación, usar el elementos *\<ul>* con la clase *class="navbar-nav"*. Luego agrega elementos *\<li>* con una clase *.nav-item* seguido de un elemento *\<a>* con una clase *.nav-link*:

```html
<nav class="navbar navbar-expand-sm bg-light"> 
<div class="container-fluid"> 
<ul class="navbar-nav"> 
<li class="nav-item"> <a class="nav-link" href="#">Link 1</a> </li> 
<li class="nav-item"> <a class="nav-link" href="#">Link 2</a> </li> 
<li class="nav-item"> <a class="nav-link" href="#">Link 3</a> </li> 
</ul> 
</div>
</nav>
```

![](media/navbar_bootstrap1.png)

Si eliminamos el *navbar-expand* tendremos un menú de navegación siempre en vertical:

```html
<nav class="navbar bg-light"> 
<div class="container-fluid"> 
<ul class="navbar-nav"> 
<li class="nav-item"> <a class="nav-link" href="#">Link 1</a> </li> 
<li class="nav-item"> <a class="nav-link" href="#">Link 2</a> </li> 
<li class="nav-item"> <a class="nav-link" href="#">Link 3</a> </li> 
</ul> 
</div>
</nav>
```
![](media/navbar_bootstrap2.png)


Para crear **submenús desplegables** dentro de un elemento de la barra de navegación indicaremos que el elemento es dropdown y dentro anidaremos un elemento ul con la clase dropdown-menú y dentro sus respectivos *\<li>* con sus respectivos enlaces *\<a>*.

```html
<nav class="navbar navbar-expand-sm bg-dark" data-bs-theme="dark">
    <div class="container-fluid">
        <ul class="navbar-nav">
            <li class="nav-item">
                <a class="nav-link" href="#">Enlace</a>
            </li>
            <li class="nav-item dropdown">
                <a class="nav-link dropdown-toggle" href="#"
                   role="button" data-bs-toggle="dropdown"
                   aria-expanded="false">Desplegable</a>
                <ul class="dropdown-menu">
                    <li><a class="dropdown-item" href="#">Subenlace1</a></li>
                    <li><a class="dropdown-item" href="#">Subenlace2</a></li>
                </ul>
            </li>
        </ul>
    </div>
</nav>
```

![](media/navbar_bootstrap3.png)


### Carousel

La clase *carousel* en Bootstrap se utiliza para implementar un carrusel o slider de imágenes o contenido. Es un componente popular para mostrar imágenes, contenido destacado o en Lading Pages.

```html
<div id="basicCarousel" class="carousel slide" data-bs-ride="carousel"> 
  <div class="carousel-inner"> 
    <!-- Diapositiva 1 --> 
    <div class="carousel-item active"> 
        <img src="imagen1.jpg" class="d-block w-100">
     </div> 
    <!-- Diapositiva 2 --> 
    <div class="carousel-item"> 
        <img src="imagen2.jpg" class="d-block w-100" alt="Segunda imagen">
     </div> 
  </div> 
</div>
```

### Notificaciones Toast

Los *toast* de Bootstrap son **ventanas emergentes no intrusivas** que se utilizan para mostrar mensajes breves al usuario, como confirmaciones, avisos de éxito o errores,
sin interrumpir el flujo de la aplicación.

A diferencia de las alertas tradicionales, los *toast*:
- Aparecen superpuestos sobre el contenido
- Pueden desaparecer automáticamente (o configurarse a manualmente)
- No interrumpen la navegación del usuario.
- No ocupan espacio fijo en la página.

![](media/toast_model.png)

Un toast en Bootstrap se compone de:
- Un contenedor posicionado (position-fixed)
- Un elemento principal con la clase .toast y un cuerpo (.toast-body)
- Opcionalmente, un botón de cierre.

Ejemplo básico:

```html
<!-- Contenedor del toast -->
<div class="position-fixed bottom-0 end-0 p-3" style="z-index: 11"> 
   <div class="toast align-items-center text-bg-success border-0" role="alert" aria-live="assertive" aria-atomic="true"> 
    <div class="d-flex"> 
     <div class="toast-body"> Operación realizada correctamente. 
     </div> 
     <button type="button" class="btn-close btn-close-white me-2 m-auto" data-bs-dismiss="toast" aria-label="Cerrar"></button> 
    </div> 
 </div>
</div>
```

> ⚠️ Bootstrap **no muestra el toast automáticamente**, es necesario inicializarlo mediante JavaScript (lo veremos posteriormente)


## Formularios

Bootstrap aplica estilos a los elementos de tipo formulario para convertirlos en elementos responsive, mejorando su apariencia y permitiendo crear diferentes alineaciones como en el resto de elementos de Bootstrap ya vistos:
- **Controles de Formulario**: Bootstrap estiliza las entradas de texto y áreas de texto con soporte para múltiples estados.
- **Select**: Se mejoran los elementos select predeterminados del navegador con una apariencia inicial personalizada.
- **Checks y radio buttons**: Utiliza botones de radio y checks personalizados para seleccionar opciones de entrada.
- **Rangos**: Reemplaza las entradas de rango predeterminadas del navegador.
- **Etiquetas flotantes**: Diseñadas para flotar sobre los campos de entrada.
- **Layout**: Permite utilizar cuadrículas complejas con los formularios.
- **Validaciones**: Permite validar formularios con estilos y comportamientos de validación nativos o personalizados.

Bootstrap aplica estilos a los elementos de tipo formulario para convertirlos en elementos responsive, mejorando su apariencia y permitiendo crear diferentes alineaciones como en el resto de elementos de Bootstrap ya vistos. 

La **estructura general** de un formulario sería como la siguiente:
- No olvidar utilizar el atributo *type* para cada uno de los elementos input del formulario (por ejemplo, email para las direcciones de correo electrónico o number para información numérica)
- Conviene utilizar *label* for para describir cada control de formulario (para la accesibilidad)


```html
<form> 
<div class="mb-3"> 
    <label for="exampleInputEmail1" class="form-label">Correo</label> 
    <input type="email" class="form-control" id="exampleInputEmail1" placeholder="Introduzca correo"> 
    <label for="inputPassword5" class="form-label">Contraseña</label> 
    <input type="password" id="inputPassword5" class="form-control"> 
    <div id="passwordHelpBlock" class="form-text"> Tu contraseña debe tener entre 8 y 20 caracteres, conteniendo letras y números.
</div> 
</form>
```

![](media/navbar_bootstrap4.png)

### Menús select

Los menús de selección se definen mediante la etiqueta *\<select>* y solo necesitan la clase personalizada *form-select* para activar los estilos de Bootstrap. Los estilos están limitados a la apariencia de *\<select>* y no pueden modificar los *\<option>* debido a las limitaciones del navegador.

```html
<select class="form-select"> 
<option selected>Abre este menú select</option> 
<option value="1">Uno</option> 
<option value="2">Dos</option> 
<option value="3">Tres</option> 
</select>
```

![](media/select_bootstrap.png)

### Checks y radios

Los checks y radio buttons predeterminados del navegador se reemplazan con la ayuda de la clase *\.form-check*, una serie de clases para ambos tipos de entrada que mejoran el diseño y el comportamiento de sus respectivos elementos HTML.

```html
<div class="form-check"> 
    <input class="form-check-input" type="checkbox" value="" id="flexCheckDefault">
    <label class="form-check-label" for="flexCheckDefault"> Casilla de verificación por defecto </label> 
    </div> 
    <div class="form-check"> 
    <input class="form-check-input" type="checkbox" value="" id="flexCheckChecked" checked> 
    <label class="form-check-label" for="flexCheckChecked"> Casilla de verificación marcada </label> 
    </div> 
    <div class="form-check"> 
    <input class="form-check-input" type="radio" name="flexRadioDefault" id="flexRadioDefault1"> 
    <label class="form-check-label" for="flexRadioDefault1"> Radio por defecto </label>
    </div>
    <div class="form-check"> 
    <input class="form-check-input" type="radio" name="flexRadioDefault" id="flexRadioDefault2" checked> 
    <label class="form-check-label" for="flexRadioDefault2"> Radio marcado por defecto </label> 
</div> 
```

![](media/checkradios_bootstrap.png)

### Formulario en ventana modal

Bootstrap permite mostrar formularios y otros contenidos dentro de ventanas modales, que aparecen superpuestas sobre la interfaz principal y requieren la interacción del usuario antes de continuar.

```html
<button class="btn btn-primary" data-bs-toggle="modal"
        data-bs-target="#modalAcceso">
    Iniciar sesión
</button>

<div class="modal fade" id="modalAcceso" tabindex="-1"
     aria-labelledby="tituloModal" aria-hidden="true">

    <div class="modal-dialog modal-dialog-centered">
        <div class="modal-content">

            <div class="modal-header">
                <h5 class="modal-title" id="tituloModal">Acceso</h5>
                <button type="button" class="btn-close"
                        data-bs-dismiss="modal" aria-label="Cerrar">
                </button>
            </div>

            <div class="modal-body">
                <!-- Formulario de la diapositiva 51 -->
            </div>

        </div>
    </div>
</div>
```

### Validaciones HTML

HTML5 permite establecer restricciones sobre los datos introducidos en los formularios mediante atributos de validación.

Cuando el usuario intenta enviar el formulario, el navegador comprueba automáticamente si se cumplen estas restricciones. En caso contrario, impide su envío y muestra un mensaje de error.

| Atributo | Función |
|----------|---------|
| `required` | Campo obligatorio. |
| `minlength`, `maxlength` | Longitud mínima y máxima del texto. |
| `min`, `max` | Valores mínimo y máximo. |
| `step` | Incremento permitido en valores numéricos. |
| `type` | Tipo de dato esperado. |
| `pattern` | Patrón definido mediante una expresión regular. |

### Mensajes de validación

Bootstrap proporciona **clases** CSS para personalizar la apariencia de los controles y mostrar **mensajes de validación**:

| Clase | Función |
|-------|---------|
| `valid-feedback` | Mensaje de validación correcta. |
| `invalid-feedback` | Mensaje de error. |
| `is-valid` | Marca manualmente un campo como válido. |
| `is-invalid` | Marca manualmente un campo como incorrecto. |
| `was-validated` | Activa los estilos de validación HTML en el formulario. |

La clase `invalid-feedback` se utiliza para **mostrar mensajes de error** asociados a un campo de formulario cuando dicho campo **no cumple las reglas de validación**.

Siempre debe colocarse inmediatamente después del control de formulario (input, select o textarea) al que hace referencia, dentro del mismo contenedor.

```html
<div class="mb-3">
    <label for="email" class="form-label">Correo electrónico</label>

    <input type="email" class="form-control is-invalid"
           id="email" value="usuario@"
           aria-invalid="true" aria-describedby="errorEmail">

    <div id="errorEmail" class="invalid-feedback">
        Introduce un correo electrónico válido.
    </div>
</div>
```
> El mensaje *invalid-feedback* debe ir justo debajo del campo que valida.

Bootstrap **no muestra automáticamente** el mensaje solo por usar la clase, tiene que cumplirse alguna de estas condiciones: *required* sin rellenar, *type="email"* con formato incorrecto, *minlength*, *pattern*, etc.

Para utilizar los mensajes de validación de Bootstrap, se definen las restricciones HTML, se desactiva la validación automática mediante novalidate y se utiliza JavaScript para comprobar los campos y activar los estilos correspondientes.


```html
<form class="row g-3 needs-validation" novalidate> 
<div class="col-md-6"> 
    <label for="validationCustom03" class="form-label">Ciudad</label> 
    <input type="text" class="form-control" id="validationCustom03" required> 
    <div class="invalid-feedback"> Proporciona una ciudad válida. </div> 
</div> 
<div class="col-md-3"> 
    <label for="validationCustom05" class="form-label">Código postal</label> 
    <input type="text" class="form-control" id="validationCustom05" required>
    <div class="invalid-feedback"> Proporciona un código postal válido. </div> 
</div>
<div class="col-12"> <div class="form-check"> 
    <input class="form-check-input" type="checkbox" value="" id="invalidCheck" required> 
    <label class="form-check-label" for="invalidCheck"> Acepta los términos y condiciones </label> 
    <div class="invalid-feedback"> Debe estar de acuerdo antes de enviar. </div> 
</div> </div> 
<div class="col-12"> 
    <button class="btn btn-primary" type="submit">Enviar formulario</button>
</div> 
</form>
```

![](media/navbar_bootstrap5.png)

La clase was-validated, aplicada al formulario, permite mostrar los estilos y mensajes de Bootstrap según el cumplimiento de las restricciones HTML.


```html
<form class="was-validated">
    <div class="mb-3">
        <label for="edad" class="form-label">Edad</label>

        <input type="number" class="form-control" id="edad"
               min="18" max="99" required>

        <div class="invalid-feedback">
            Introduce una edad entre 18 y 99 años.
        </div>

        <div class="valid-feedback">
            Edad correcta.
        </div>
    </div>

    <button type="submit" class="btn btn-primary">Enviar</button>
</form>
```

El inconveniente de este método es que los estilos de validación aparecen desde el momento en que se carga el formulario, incluso antes de introducir datos.

En la siguiente unidad veremos cómo utilizar **JavaScript** para activar estos estilos únicamente cuando el usuario intente enviar el formulario.


### Procesar los datos del formulario

Bootstrap se encarga únicamente del **diseño, la maquetación y la validación visual de los formularios**, pero no procesa los datos enviados.

Para tratar la información introducida por el usuario (guardar datos, validar credenciales, consultar bases de datos, etc.) es necesario utilizar un **servicio del lado del servidor** (backend), desarrollado con lenguajes como *PHP, Python o Node.js*.

En aplicaciones web modernas, es habitual enviar los datos mediante llamadas a **APIs** utilizando tecnologías que veremos posteriormente.

![](media/processing_backend.png)

## Introducción a Tailwind

Tailwind CSS es un **framework CSS utility-first**, es decir, basado en utilidades.

En lugar de traer componentes ya diseñados como Bootstrap, ofrece un conjunto de clases pequeñas y **atómicas** que permiten construir interfaces personalizadas directamente en el HTML.

Tailwind proporciona clases de bajo nivel que se pueden combinar para crear prácticamente cualquier diseño. Esta metodología permite a los desarrolladores construir interfaces de manera rápida y con un control detallado sobre el estilo, sin la necesidad de salirse de la lógica del framework.

![](media/tailwind.png)

### Bootstrap vs Tailwind


| Aspecto                  | Bootstrap                              | Tailwind                                   |
|--------------------------|----------------------------------------|--------------------------------------------|
| Enfoque                  | Componentes listos                     | Utilidades para construir                  |
| Estética                 | Opinada (look común)                   | Libre, totalmente personalizable           |
| Curva de aprendizaje     | Baja                                   | Media (hay que aprender naming)            |
| Tamaño final del CSS     | Más pesado                             | Optimizado                                 |
| Componentes              | Incluidos (botones, modales, etc.)     | No incluidos (hay que crearlos)            |
| Responsive               | Clases y cuadrícula de 12 columnas.    | Variantes responsive, Flexbox y CSS Grid.  |

- **Bootstrap** es como comprar muebles ya montados en IKEA → rápidos de usar, pero todos se parecen.
- **Tailwind** es como tener un juego de piezas de LEGO → puedes construir lo que quieras, pero requiere más código.

### Clases principales

| Categoría | Clases principales | Ejemplo / Descripción |
|-----------|--------------------|-----------------------|
| **Colores** | `bg-blue-500`, `bg-red-200`, `text-green-600` | Fondo azul, fondo rojo claro, texto verde. |
| **Tipografía** | `text-sm`, `text-xl`, `font-bold`, `italic`, `text-center` | Texto pequeño, grande, en negrita, en cursiva y centrado. |
| **Espaciado** | `p-4`, `px-6`, `py-2`, `m-4`, `mt-8` | Padding de 1 rem, padding horizontal de 1,5 rem, padding vertical de 0,5 rem, margen de 1 rem y margen superior de 2 rem. |
| **Tamaño** | `w-1/2`, `w-full`, `h-10`, `h-screen` | Ancho del 50 %, ancho completo, altura de 2,5 rem y altura del viewport. |
| **Bordes** | `border`, `border-2`, `border-gray-400` | Borde de 1 px, borde de 2 px y borde gris. |
| **Redondeado** | `rounded-sm`, `rounded-lg`, `rounded-full` | Diferentes grados de redondeado de esquinas. |

| Categoría | Clases principales | Ejemplo / Descripción |
|-----------|--------------------|-----------------------|
| **Flexbox** | `flex`, `flex-col`, `justify-center`, `justify-between`, `items-center` | Contenedor Flexbox, dirección en columna, centrado y distribución en el eje principal, centrado en el eje transversal. |
| **Grid** | `grid`, `grid-cols-2`, `grid-cols-3`, `gap-4` | Contenedor Grid, 2 columnas, 3 columnas y separación entre elementos. |
| **Texto / Fondo hover** | `hover:bg-blue-700`, `hover:text-red-500` | Cambia el color de fondo o del texto al pasar el cursor. |
| **Sombras y efectos** | `shadow-sm`, `shadow-md`, `shadow-lg`, `opacity-50` | Sombras pequeñas, medianas y grandes, y opacidad del 50 %. |
| **Otras utilidades** | `hidden`, `block`, `inline-block`, `overflow-hidden`, `cursor-pointer` | Ocultar, mostrar en bloque, mostrar en bloque en línea, ocultar el desbordamiento y cursor de mano. |

### Diseño responsive y breakpoints

Tailwind CSS sigue también la filosofía **Mobile First**.

Las clases sin prefijo se aplican a todos los tamaños de pantalla, mientras que los prefijos responsive permiten modificar los estilos a partir de determinados breakpoints

| Breakpoint | Tailwind CSS | Bootstrap |
|------------|-------------:|----------:|
| `sm`       | 640 px       | 576 px    |
| `md`       | 768 px       | 768 px    |
| `lg`       | 1024 px      | 992 px    |
| `xl`       | 1280 px      | 1200 px   |
| `2xl` / `xxl` | 1536 px   | 1400 px   |


### Utilización

Para usar Tailwind en un proyecto hay varias opciones.

La forma más sencilla de comenzar a utilizar Tailwind CSS 4 es mediante *Play CDN*, que permite experimentar con sus clases directamente desde un documento HTML, sin instalar herramientas adicionales.

```html
<script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
```

Para proyectos reales, Tailwind puede integrarse mediante herramientas como Vite, PostCSS o su propia interfaz de línea de comandos (CLI). Para la instalación con Node.js (modo profesional):
    - Se instala con *npm install -D tailwindcss*
    - Se configura el archivo *tailwind.config.js*
    - Tailwind genera el CSS final con las clases realmente utilizadas (optimización).

### Ejemplos prácticos

Un botón en Tailwind se podría definir de la siguiente forma:

```html
<button class="bg-green-500 hover:bg-green-700 text-white font-bold py-2 px-4 rounded">
     Guardar 
</button>
```

- bg-green-500 → fondo verde
- hover:bg-green-700 → cambia al pasar el ratón
- text-white → texto blanco
- font-bold → texto en negrita
- py-2 px-4 → padding vertical y horizontal
- rounded → esquinas redondeadas

Tailwind permite aplicar estilos de manera condicional mediante prefijos denominados **variantes**.

```html
<button class="bg-blue-700 text-white rounded-lg px-4 py-2
         hover:bg-blue-800 
         focus-visible:ring-2 
         focus-visible:ring-blue-500 
         disabled:opacity-50"> 
  Guardar 
</button>
```