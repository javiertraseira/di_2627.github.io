# UT4.5 Introducción a JavaScript

## Introducción a JavaScript

```note
**Javascript** es un lenguaje de programación interpretado, multiparadigma (orientado a objetos, funcional y basado en eventos), diseñado inicialmente para añadir interactividad a las páginas web.
```

Javascript es la última capa de funcionalidad en los sitios web interactivos; la capa de contenido la forma el HTML, el diseño el CSS, mientras que la interactividad Javascript.

![](media/63237645811ce797c14f0104b580524a.jpeg)

Hoy en día, JavaScript cuenta con multitud de frameworks y librerías para simplificar proyectos complejos, como **AngularJS**, **jQuery** y **ReactJS**, así como una versión tipada llamada TypeScript.

Aunque originalmente se ejecutaba en el lado del cliente, la implementación de JavaScript se ha extendido al lado del servidor tras el desarrollo de **Node.js**, un entorno de servidor multiplataforma construido sobre el motor V8 de JavaScript de Google Chrome.

![](media/e8990d5d38e1f0b5bea89ee16e1cd2f3.jpeg)

### Java vs JavaScript

Java y JavaScript son lenguajes distintos. Comparten parte de la sintaxis, pero presentan diferencias en el tratamiento de los datos y la organización del código:

| **Aspecto** | **Java** | **JavaScript** |
|---|---|---|
| Tipado | Estático: las variables tienen un tipo declarado o inferido. | Dinámico: los valores tienen tipo y una variable puede recibir valores de distintos tipos. |
| Compilación | Lenguaje compilado a *bytecode* y ejecutado en la JVM. | Lenguaje interpretado en tiempo de ejecución. |
| Organización del código | Habitualmente mediante clases y métodos. | Mediante funciones y objetos; también admite clases. |
| Declaración de variables | Se utilizan tipos como *int*, *double* o *String*. | Se utilizan *let* y *const*. |
| Trabajo en esta materia | Aplicaciones de escritorio. | Comportamiento de interfaces web. |

## Características de JavaScript

El núcleo del lenguaje JavaScript de lado del cliente consta de algunas características de programación comunes que permiten hacer cosas como:
-   Almacenar valores útiles dentro de variables. Por ejemplo, pedir que se ingrese un nombre y almacenarlo en una variable llamada *name*.
-   Leer los valores introducidos en un **formulario**. Generar contenido a partir de datos.
-   Ejecutar  código en respuesta a eventos que ocurren en una página web. Usar el evento clic para detectar cuándo se hace clic en el botón y luego ejecutar el código que actualiza una etiqueta de texto.

![](media/685f1afa988977442bece176cd521a73.png)

Lo más interesante de JavaScript es la posibilidad de utilizar diversas **API** que proporcionan funcionales muy interesantes para utilizar en el código JavaScript. Existen dos tipos de API, de navegador y externas. Veremos API más detalladamente en la siguiente unidad.

## APIs, bibliotecas y frameworks

**APIs del navegador de JavaScript**

Los navegadores ofrecen una API con funcionalidades para crear dinámicamente contenido HTML y establecer estilos CSS, hasta capturar y manipular un vídeo desde la cámara web del usuario, o generar gráficos 3D y muestras de sonido.

**APIs de terceros (de un servicio)**

Permiten a los desarrolladores incorporar funcionalidades en sus sitios de otros proveedores de contenidos o servicios como Meta, Google, etc.

**Librerías de terceros**

Permiten construir y añadir funcionalidades para construir rápidamente sitios y aplicaciones. Las más conocidas son *React* o *jQuery*

**Frameworks completos**

Los frameworks o marcos de trabajo podrían definirse como una especie de plantilla, a partir de la cual se genera su aplicación web, como *Angular*.


| **Concepto** | **Qué proporciona** | **Ejemplo** |
|---|---|---|
| API del navegador | Funcionalidades disponibles desde el navegador. | DOM y almacenamiento local. |
| API de un servicio | Acceso a datos u operaciones de otro sistema. | Servicio de información meteorológica. |
| Librería | Funcionalidades reutilizables para una tarea. | Chart.js para gráficos. |
| Framework | Una estructura y convenciones para desarrollar aplicaciones. | Angular. |
 

### Ubicación del código JavaScript

El código en JavaScript se puede indicar con la etiqueta \<script\> en el mismo código HTML, pero lo habitual es incluirlo en un **fichero externo** usando el siguiente formato:

```javascript
<script src="fichero.js" defer> </script>
```

La ubicación de la **etiqueta** `script` y el atributo `defer` es importante ya que tiene distinto efecto sobre la ejecución de éste:

| **Ubicación y configuración** | **Cuándo se ejecuta** |
|---|---|
| En `<head>`, **sin** `defer` | Al encontrar el script, antes de continuar analizando el HTML. |
| **Antes** de `</body>`, **sin** `defer` | Al llegar a esa posición, con los elementos anteriores ya analizados. |
| En `<head>`, **con** `defer` | Después de analizar el documento HTML. |


## Variables, operadores y datos

### Tipos de datos

```note
En JavaScript casi todo se trata como **objetos** y puede ser almacenado en una variable.
```

En JavaScript, los tipos de datos se dividen en **primitivos** y **objetos**. Existen por tanto tipos primitivos que no son objetos, aunque JavaScript los envuelve temporalmente cuando se usan métodos.

Los **tipos de datos primitivos** son los principales:

| **Tipo primitivo** | **Descripción** | **Ejemplo básico** |
|---|---|---|
| *number* | Valor numérico (enteros, decimales, etc.). | `42` |
| *bigint* | Valor entero de tamaño arbitrario. | `1234567890123456789n` |
| *string* | Valor de texto (cadenas de texto, caracteres, etc.). | `'MZ'` |
| *boolean* | Valor booleano (verdadero o falso). | `true` |
| *undefined* | Ausencia de un valor definido, por ejemplo, en una variable declarada sin inicializar. | `undefined` |
| *null* | Ausencia intencionada de un valor. | `variable = null` |


### Declaraciones de variables

Las variables pueden definirse mediante las palabras clave `var` o `let`:

Las declaraciones var tienen un **ámbito global** o un ámbito función/local y pueden ser modificadas y redeclaradas, mientras que let tiene un **ámbito de bloque** y no pueden ser redeclaradas.

```javascript
var text = "Hola, me llamo Javier";
``` 

Las constantes se definen mediante `const`:

```javascript
const constate = 42;
``` 
> 👉 Las constantes no pueden ser redeclaradas una vez asignadas.

Se pueden declarar varias variables a la vez:

```javascript
let person = "Jose", carName = "Volvo", precio = 100;
``` 

Los **comentarios** en javascript se indican usando // y para multilíneas usando */\* y \*/*

> ⚠️ Actualmente se recomienda usar *let* en vez de *var* para definir variables.

### Hoisting

El **hoisting** en JavaScript es un concepto confuso de entender al principio y se refiere al hecho de que las declaraciones de variables se **mueven al principio del ámbito** en el que están definidas, sin importar dónde aparezcan en el código.

Su **comportamiento** según se declare de una forma u otra la variable:
- Con `var`, puede accederse a ella antes de su asignación, obteniendo *undefined*.
- Con `let` y const, acceder antes de su inicialización produce un error.

![ ](media/06982ea7d00e5e12c96d216cc7c4503b.jpeg)

En este ejemplo vemos el comportamiento con `var`:

```javascript
console.log(puntos); // undefined
var puntos = 5; 
console.log(puntos); //  5
```
- La declaración con var se prepara con el valor *undefined*. 
- La asignación de 5 se realiza cuando la ejecución llega a esa instrucción.


En cambio, para este caso, usando `let` devolverá error:

```javascript
console.log(y); // ❌ error 
let y = 5;
```

Ello es debido a que let también tiene hoisting, pero NO permite acceder a la variable antes de su declaración.


### Operadores

Los principales **operadores** en Javascript se parecen a los que ya conocemos:

| **Operación**                    | **Descripción**                                                                | **Símbolo**   | **Ejemplo**                       |
|----------------------------------|--------------------------------------------------------------------------------|---------------|-----------------------------------|
| Suma/concatenación               | Se usa para sumar dos números, o juntar dos cadenas en una.                    | +             | 6 + 9; "Hola " + "mundo!";        |
| Resta, multiplicación, división  | Operaciones matemáticas básicas de resta, multiplicación y división            | - \* /        | 9 - 3; 8 \* 2; 9 / 3;             |
| Operador de asignación           | Vistos anteriormente: asignan un valor a una variable.                         | =             |  let miVariable = 'Bob';          |
| Igualdad                         | Comprueba si dos valores son iguales entre sí                                  |  ==           |  2 == "2" (true)                  |
| Igualdad estricta                | Comprueba si dos valores son iguales entre sí y si son el mismo tipo de dato   |  ===          |  2 === "2" (false)                |
| Desigualdad o desigualdad estricta | Funciona de la misma forma que la igualdad o la igualdad estricta, pero negada | != !==        | 2 != "2" (false) 2 !== "2" (true) |
| Mayor/Menor o igual que          | Para establecer comparaciones mayor o igual que, menor o igual que              | \< \> \<= \>= |  'Z' \>= 'A'                      |

Ciertos operadores pueden **simplificarse** como **operadores de asignación**:

| **Operador** | **Ejemplo** | **Igual que** |
|--------------|-------------|---------------|
| =            | x = y       | x = y         |
| +=           | x += y      | x = x + y     |
| -=           | x -= y      | x = x - y     |
| \*=          | x \*= y     | x = x \* y    |
| /=           | x /= y      | x = x / y     |

Por último, los **operadores lógicos** son:

| **Operador** | **Significado** | **Ejemplo** |
|---|---|---|
| `&&` | Y: ambas condiciones deben cumplirse. | `edad >= 18 && aceptaCondiciones` |
| `\|\|` | O: al menos una condición debe cumplirse. | `esAdministrador \|\| esEditor` |
| `!` | Negación: invierte un valor booleano. | `!estaRegistrado` |

### Cadenas

En JavaScript, las cadenas (*strings*) son un tipo de dato primitivo utilizado para representar texto.

Se pueden definir utilizando comillas simples ' ', comillas dobles " " o template literals **\`** **\`** (que permiten incluir variables o expresiones).

```javascript
let saludo = 'Hola'; // comillas simples 
let nombre = "Carlos"; // comillas dobles 
let mensaje = `Hola, ${nombre}!`; // Los template literals permiten incluir variables usando el referenciador $
```

> 👉 Los template literals utilizan acentos y permiten insertar variables o expresiones mediante ${...}.


Los siguientes propiedades y métodos son útiles para el manejo y manipulación de cadenas:

| **Método**             | **Descripción**                                            | **Ejemplo**                        | **Resultado**                  |
|------------------------|------------------------------------------------------------|------------------------------------|--------------------------------|
| length                 | Devuelve la longitud de la cadena.                         | "Hola".length                      | 4                              |
| toUpperCase()          | Convierte la cadena a mayúsculas.                          |  "Hola".toUpperCase()              | "HOLA"                         |
| toLowerCase()          | Convierte la cadena a minúsculas.                          |  "Hola".toLowerCase()              | "hola"                         |
| trim()                 | Elimina espacios al inicio y al final.                     |  " Hola ".trim()                   | "Hola"                         |
| substring(inicio, fin) | Extrae una parte de la cadena (sin incluir fin).           |  "JavaScript".substring(0, 4)      | "Java"                         |
| slice(inicio, fin)     | Extrae una parte de la cadena (permite índices negativos). |  "JavaScript".slice(-6)            |  "Script"                      |
| split(separador)       | Divide la cadena en un array según un separador.           |  "manzana,pera".split(",")         | ["manzana", "pera"]            |
| includes(texto)        | Comprueba si contiene un fragmento de texto.               |  "Cuaderno".includes("der")        | true                           |

### Comparación de cadenas (igualdad y conversión)

La **comparación de cadenas** en JavaScript puede ser problemática porque el lenguaje admite diferentes formas de evaluar la igualdad, y los resultados pueden variar según los **operadores** (como == igualdad flexible o === igualdad estricta) que se utilicen:

```javascript
let cadena = "123"; 
let numero = 123; 

console.log(cadena === numero); // false (diferentes tipos) 
console.log(cadena == numero); // true (convierte "123" en número antes de comparar)
console.log(cadena === "123"); // true
```

La comparación == **convierte los tipos automáticamente** si son distintos, mientras que === no hace conversiones automáticas (es el que actualmente se recomienda usar).

Además, las **cadenas vacías** o los valores *null* pueden provocar resultados inesperados:

```javascript
console.log("" == null); // false (no son iguales) 
console.log("" === null); // false (diferente tipo y valor)
```

En resumen:

```javascript
0 == false // true ⚠️
0 === false // false 

"" == false // true ⚠️ 
"" === false // false 

null == undefined // true ⚠️
null === undefined // false
```

> ⚠️ Por lo tanto, usar la igualdad estricta === en lugar de == para evitar errores lógicos. Cuando necesites convertir un valor haz la conversión explícita.


## Condicionales y bucles

### Condicionales

La forma de condicional más común en Javascript, como en la mayoría de lenguajes, es el `if... else`

Así, por ejemplo:

```javascript
let helado = "chocolate"; 
if (helado === "chocolate") { 
    alert("Me gusta el helado de chocolate"); 
} 
else { 
alert("No es helado de chocolate, pero está bien");
} 
```

También podemos utilizar el `switch`:

```javascript
const vista = "tabla"; 

switch (vista) {
 case "tabla": 
 console.log("Mostrar los datos en una tabla.");
 break; 

 case "tarjetas": 
 console.log("Mostrar los datos en tarjetas."); 
 break; 

 default: 
 console.log("Vista desconocida."); 
}
```

### Bucles

**Bucle for**

```javascript
for (let i = 0; i < 5; i++) { 
    console.log(i); 
}
```

**Bucle for in**

Se utiliza para **recorrer** los nombres de las propiedades enumerables de un **objeto**.

```javascript
const obj = { a: 1, b: 2, c: 3 }; // initiating a a const object 

for (let key in obj) { 
console.log(`${key}: ${obj[key]}`); 
} 
```

**Bucle for each**

Se utiliza para ejecutar una **función** para cada elemento de un **array**.

```javascript
miArray.forEach(function (value) { 
console.log(value); 
});
```

> forEach es un método exclusivo para arrays

**Bucle while**

```javascript
let i = 0;

while (i < 5) { 
console.log(i); 
i++; 
}
```

**Do while**

```javascript
let i = 0;

do { 
i = i + 1; 
console.log(i); 
} 
while (i < 5); 
```

## Funciones

Una **función** agrupa instrucciones para realizar una tarea y permite reutilizar ese comportamiento. Puede recibir datos mediante parámetros y devolver un resultado mediante **return**.

En JavaScript, las funciones también pueden:
- Guardarse en variables.
- Pasarse como argumentos a otras funciones.
- Devolverse como resultado de otra función.

Existen los siguientes **tipos de funciones**, según las definamos y que veremos a continuación:

| **Forma de definición** | **Sintaxis** |
|---|---|
| Declaración de función | `function nombre(parametros) { ... }` |
| Expresión de función | `const nombre = function(parametros) { ... };` |
| Función flecha | `const nombre = (parametros) => { ... };` |

### Funciones declaradas

Una función declarada se define mediante la palabra clave `function`, seguida de su nombre, sus parámetros y las instrucciones que ejecuta.

Definición de una **función** normal mediante **declaración**:

```javascript
function suma(a, b) {
    return a + b;
}

// Llamada a la función
console.log(suma(5, 3)); // 8
```
> 👉 Las funciones podrán ser llamadas antes de su declaración debido al **hoisting**.

### Funciones expresadas

Las funciones expresadas son funciones asignadas a una **variable**. Después podemos ejecutarlas utilizando el nombre de esa variable.

No están sujetas al **hoisting**, por lo que deben ser declaradas antes de usarse.

Por ejemplo:

```javascript
const saludo = function saludar() {
 return "Hola"; 
}; 
…

console.log(saludo()); // 'Hola'
```

### Funciones flecha (arrow function)

En JavaScript podemos utilizar las **arrow function** que es una forma de sintaxis más concisa y corta de escribir funciones.

Así, por ejemplo:

```javascript
const multiplicar = (a, b) => a * b;

// Llamada a la función
console.log(multiplicar(4, 5)); // 20
```
Si utilizásemos un bloque con llaves y queremos devolver un valor, debemos escribir return.

### Funciones anónimas

En JavaScript se pueden declarar **funciones anónimas**. Son todas aquellas que no han sido declaradas con un nombre, lo que significa que no se pueden referenciar directamente fuera del contexto donde están definidas. Son útiles si no van a reutilizarse, como en el caso de *eventos*, que veremos posteriormente:

```javascript
const saludar = function () { 
    return "Hola!"; 
}; 
console.log(saludar()); // "Hola!"
```

En este caso, aunque la función no tiene un nombre explícito, puede ser referenciada a través de la variable *saludar*.

También podemos usar el **arrow function**, para tener una sintaxis más compacta (**=\>)**

```javascript
const saludar = (nombre) => `Hola, ${nombre}`;
console.log(saludar("Javier")); // "Hola, Javier"
```

### Funciones como argumentos (callbacks)

Una función puede recibir otra función como **argumento**. Cuando esa función se proporciona para que otra parte del código la invoque, hablamos de un **callback**.

```javascript
function mostrarSaludo() {
 console.log("Hola"); 
} 

function ejecutarAccion(accion) {
 accion(); } 

ejecutarAccion(mostrarSaludo);
```

### Resumen de funciones

| **Tipo de función** | **Sintaxis básica** | **Nombre propio** | **Hoisting** | **Uso recomendado** |
|---|---|---|---|---|
| Función declarada | `function nombre() {}` | ✅ Sí | ✅ Sí | Funciones principales del programa |
| Función expresada | `const f = function() {}` | ❌ No | ❌ No | Guardar funciones en variables |
| Función anónima | `function() {}` | ❌ No | ❌ No | Callbacks, eventos, funciones de un solo uso |
| Función flecha (arrow) | `const f = () => {}` | ❌ No | ❌ No | Callbacks cortos, código conciso |


## Objetos

Un **objeto** es una colección de pares *clave-valor* que representan una entidad del mundo real con sus propiedades y comportamientos. 

En JavaScript los objetos son muy flexibles y se pueden crear de varias maneras:

```javascript
const persona = { 
    nombre: "Juan", 
    edad: 30, saludar: function () { 
       console.log(`Hola, me llamo ${this.nombre} y tengo ${this.edad} años.`); } }; 

// Acceso a propiedades 
console.log(persona.nombre); // "Juan" 
console.log(persona['edad']); // 30 

// Llamada a un método 
persona.saludar(); // "Hola, me llamo Juan y tengo 30 años."
```

### Recorrer y consultar propiedades


Para **iterar** propiedades de un objeto:

```javascript
for (let clave in persona) { 
console.log(`${clave}: ${persona[clave]}`); 
}
```

Para obtener claves, valores o entradas:

```javascript
console.log(Object.keys(producto)); // ["id", "nombre", "precio"] 
console.log(Object.values(producto)); //  [1, "Cuaderno", 4.5]
console.log(Object.entries(producto)); // [["id", 1], ["nombre", "Cuaderno"], ["precio", 4.5]], ...]
```

### Arrays

Un **array** almacena una colección ordenada de valores.
Sus elementos se escriben entre corchetes, separados por comas. Las posiciones comienzan en 0.

```javascript
const nombres = ["Cuaderno", "Mochila", "Bolígrafo"];

console.log(nombres[0]); // "Cuaderno" 
console.log(nombres[2]); // "Bolígrafo" 
console.log(nombres.length); // 3
```

Un array puede contener **objetos**. Así podemos representar una colección de elementos que comparten una estructura:

```javascript
const productos = [ 
{ id: 1, nombre: "Cuaderno", precio: 4.5 }, 
{ id: 2, nombre: "Mochila", precio: 29 }, 
{ id: 3, nombre: "Bolígrafo", precio: 1.8 } 
]; 

//recorrer la colección anterior 
for (const producto of productos) {
 console.log(`${producto.nombre}: ${producto.precio} €`); 
}
```

### Transformar datos con map

**map() **crea un nuevo array con el resultado de aplicar una función a cada elemento.

```javascript
const nombresProductos = productos.map(producto => { 
 return producto.nombre; 
}); 

console.log(nombresProductos); // ["Cuaderno", "Mochila", "Bolígrafo"]
```
La cual podríamos escribir de forma abreviada:

```javascript
const precios = productos.map(producto => producto.precio);
```

También podemos utilizar la función `filter` para filtrar los datos de un array que cumpla ciertas condiciones.


## Asíncronía en JavaScript

JavaScript es un lenguaje que por defecto utiliza un **único hilo de ejecución** para procesar las tareas. Este diseño puede generar problemas cuando se ejecutan tareas que requieren mucho tiempo, como operaciones de red, acceso a bases de datos o cálculos intensivos. Si estas tareas se ejecutaran de manera síncrona (es decir, una después de la otra), el programa se **bloquearía** hasta que cada tarea termine, causando una mala experiencia para el usuario.

Por este motivo, JavaScript utiliza un **modelo de programación asíncrona**, que permite ejecutar tareas lentas (como llamadas a APIs, temporizadores o operaciones de lectura/escritura en archivos) sin detener el **flujo principal** del programa.


![](media/15efac791a6fab8c72fe2f23b7dec8b9.png)

### Orden de ejecución

Para resolver este problema, JavaScript utiliza un **modelo asincrónico**, apoyado por:

-   El **Event Loop** (bucle de eventos).
-   Cola de tareas y cola de microtareas.
-   Herramientas como **callbacks**, **promesas**, y **async/await**.

En el modelo asincrónico:

- Se lanza una tarea a procesar aparte (en segundo plano)
- Se sigue ejecutando el resto.
- Cuando la tarea termina, avisa. El resultado de esas tareas vuelve al hilo principal mediante el **Event Loop**, sin bloquear el flujo principal del programa.


### Callback

Un **callback** es una función que se pasa como argumento y se ejecuta después de que una operación **asincrónica** se complete. Es la forma más básica (y antigua) de trabajar con asincronía en JavaScript.


```javascript
function procesarDatoAsincrono(dato, callback) { 
    console.log("Procesando:", dato); 
    setTimeout(() => { 
        callback(`Dato procesado: ${dato}`); }, 2000); 
} 

procesarDatoAsincrono("Ejemplo", (resultado) => { 
    console.log(resultado); 
});
```

1. Se llama a *procesarDatoAsincrono*
2. Se inicia setTimeout.
3. El programa no espera.
4. A los 2 segundos se ejecuta el *callback*

Cuando se encadenan muchas operaciones asíncronas usando callbacks, el código se vuelve difícil de leer y mantener:

```javascript
tarea1(function() {
     tarea2(function() { 
        tarea3(function() { 
            tarea4(function() { 
                console.log("Fin"); 
            }); 
        }); 
    }); 
});
```

ℹ️ Este problema se conoce como **callback hell** o pirámide de la muerte.


### Promesas  

Las promesas se introdujeron para resolver los problemas de legibilidad y mantenimiento de los callbacks. Una **promise** es un objeto que representa un valor que estará disponible ahora, en el futuro o nunca.

Puede encontrarse en 3 estados:
- Pending: pendiente
- fulfilled : resuelta correctamente
- rejected : rechazada por error


```javascript
const tareaAsincrona = new Promise((resolve, reject) => { 
    setTimeout(() => resolve("Promesa completada"), 2000);
});

tareaAsincrona .then(resultado => { console.log(resultado); })
```

### Async/await

Las palabras clave *async* y *await* son una forma moderna y más clara de trabajar con promesas y con la que trabajaremos en la siguiente unidad:


```javascript
const tareaConAwait = async () => {
    try {
        const resultado = await new Promise((resolve) =>
            setTimeout(() => resolve("Resultado con await"), 2000)
        );
        console.log(resultado);
    } catch (error) {
        console.error(error);
    }
};
tareaConAwait();
```

¿Qué hace `await`?
- Hace que JavaScript espere el resultado de la promesa
- Sin bloquear el hilo principal
- El código parece síncrono, pero sigue siendo asíncrono


## El árbol DOM

Una página web no es solo texto HTML estático. Cuando el navegador carga una página, transforma el código HTML en una estructura interna en forma de árbol, conocida como **DOM** (*Document of Object Model*).

El DOM representa cada elemento de la página (etiquetas, textos, imágenes, formularios…) como objetos organizados jerárquicamente, permitiendo que lenguajes de programación accedan, modifiquen y reaccionen a los elementos de la web.

En el desarrollo web, JavaScript utiliza el DOM para crear **webs dinámicas**, ya que permite:
- Cambiar contenido y estilos en tiempo real.
- Responder a acciones del usuario.
- Crear o eliminar elementos sin recargar la página.

![](media/1b438b9139c4d8684bcc5debfb44a482.jpeg)

En Javascript, la forma de acceder al DOM es a través de un objeto llamado `document`, que representa el árbol DOM de la página.
En su interior pueden existir varios tipos de elementos, pero principalmente serán:

-  **document:** el documento HTML cargado que ya comentamos.
-  Cada etiqueta *HTML* es un **nodo**.
    -   Los textos dentro de las etiquetas son **nodos de texto.**
    -   Los atributos son **nodos de atributo.**

![](media/c4c91d18e85f36f228fc1c810dc75a36.jpeg)

### Interfaces del DOM

JavaScript permite acceder a los elementos del DOM para recuperar su información, agregar nueva o modificarlos, haciendo uso para ello de varias interfaces de su API.

Veremos para ellos los métodos más usados según su uso:

#### Seleccionar elementos

| **Método**                            | **Descripción**                                        |
|---------------------------------------|--------------------------------------------------------|
| document.getElementById(id)           | Buscar a un elemento HTML mediante su **id**           |
| document.getElementsByClassName(name) | Buscar a un elemento HTML mediante su **clase**        |
| document.querySelector(name)          | Buscar a un elemento HTML por su *selector CSS*        |
| document.getElementsByTagName()       | Selecciona todos los elementos de un tipo de etiqueta. |

```javascript
const titulo = document.getElementById("titulo");
console.log(titulo.textContent);  

const titulo = document.getElementByClassName("parrafo");
console.log(parrafos[0].textContent);  
```

#### Modificar contenido, clases y propiedades (nodos)

| **Método**                                   | **Descripción**                                  |
|----------------------------------------------|--------------------------------------------------|
| element.**innerHTML** = nuevo contenido html | Modifica el HTML interno del elemento            |
| element.textContent = nuevo valor            | Modifica el texto contenido dentro de un elemento|
| element.attribute = nuevo valor              | Modifica el valor del atributo del elemento HTML |
| element.style.property = new style           | Modifica el valor del estilo del elemento HTML   |
| element.setAttribute()                       | Modificar atributos                              |

```javascript
function cambiarLista() {
document.getElementById("listaTest").innerHTML = "<li>Item1 después del clic</li><li>Item2 después del clic</li>";
}
```

#### Crear, añadir y eliminar elementos


| **Método**                      | **Descripción**           |
|---------------------------------|---------------------------|
| document.createElement(element) | Crear un elemento HTML    |
| document.removeChild(element)   | Eliminar un elemento HTML |
| document.appendChild(element)   | Agregar un elemento HTML  |

```javascript
// Crear un nuevo elemento
const nuevoParrafo = document.createElement("p");
nuevoParrafo.textContent = "Este es un párrafo nuevo.";

// Añadirlo al body
document.body.appendChild(nuevoParrafo);

// Eliminar un nodo
document.body.removeChild(nuevoParrafo);
```

#### Navegar por el DOM

| **Método**            | **Descripción**                             |
|-----------------------|---------------------------------------------|
| parentNode            | Obtiene el nodo padre.                      |
| childNodes            | Obtiene una lista de todos los nodos hijos. |
| firstChild, lastChild | Obtiene el primer/último hijo.              |

```javascript
// Acceder a los hijos
const body = document.body;
console.log(body.children); //Colección de elementos directos dentro de <body>

// Primer y último hijo
console.log(body.firstChild); // Primer nodo (puede ser texto o elemento)
console.log(body.firstElementChild); // Primer elemento <h1>
```

Así por ejemplo para recuperar en una variable la información del elemento que tiene por id *demo*:

```javascript
<body> 
<h2>Mi primera página</h2> 
<p id="demo">Hola</p> 
<script> var elememento = document.getElementById("demo"); </script> 
</body> 
```

O para buscarlo por la clase principal:

```javascript
let elemento = document.getElementsByClassName("principal"); 
```

Si luego queremos modificar su valor usaremos *innerHTML*:

```javascript
elemento.innerHTML = "<p>Nuevo párrafo</p>"; 
```

> En este caso se sustituye completamente el valor del id o *clase* ya que usamos el operador **=**. Para añadir a lo que ya tentemos deberíamos usar el +=

## Eventos

Un **evento** comunica que ha ocurrido algo en la página, por ejemplo:
- El usuario activa un botón.
- Cambia el contenido de un campo.
- Se envía un formulario.
- Termina de cargar un recurso.

 ![](media/5d3a5cb88a83a2e3f867afe13f4e2e4b.jpeg)

 Podemos asociar una función a un evento para responder cuando se produzca. Esa función se denomina **manejador de eventos**.
 
Para que los eventos resulten útiles, se deben asociar funciones o código JavaScript. El ejemplo más obvio es un clic (`onclick`), que se activa al hacer clic sobre algo:

```javascript
document.querySelector("html").onclick = function () { 
 alert("has hecho clic en mi"); 
};
```

### Listado de eventos importantes:

| **Evento** | **Tipo** | **Descripción** |
|---|---|---|
| **click** | Interacción | Ocurre al activar un elemento, como un botón mediante ratón o teclado. |
| **input** | Formulario | Ocurre mientras el usuario modifica el valor de un campo. |
| **change** | Formulario | Ocurre al confirmar un cambio: por ejemplo, al seleccionar una opción o salir de un campo de texto modificado. |
| **submit** | Formulario | Ocurre cuando se envía un formulario. |
| **keydown** | Teclado | Ocurre cuando se presiona una tecla. |
| **keyup** | Teclado | Ocurre cuando se suelta una tecla. |
| **focus** | Foco | Ocurre cuando un elemento recibe el foco. |
| **load** | Carga | Ocurre cuando termina de cargar la página, según dónde se escuche. |
| **resize** | Ventana | Ocurre cuando cambia el tamaño de la ventana del navegador. |

### Asociar una función con addEventListener

`addEventListener` permite registrar una función que se ejecutará cuando un elemento reciba un determinado **evento**.

A continuación, un ejemplo en el que se utiliza `addEventListener` para hacer que al hacer clic sobre un botón se imprima un mensaje por la consola de JavaScript:

```javascript
<input id="boton" type="button" value="Aprétame"> 

<script> 
// Capturamos el boton 
const boton = document.querySelector('#boton'); 

// Escuchamos del boton, el evento 'click’ y ejecutaremos la función 
boton.addEventListener('click', function(evento) { 
   console.log('funcionó'); }, false);
</script>
```

En un campo de texto:
- `input` se produce mientras el usuario modifica su contenido.
- `change` se produce cuando el valor ha cambiado y el campo pierde el foco.

En otros controles, como un *select*, *change* se produce al confirmar una selección

```javascript
<input id="nombre" type="text" placeholder="Escribe tu nombre">

<script>
    // Capturamos el campo de texto
    const campoNombre = document.querySelector('#nombre');

    // Escuchamos el evento 'change'
    campoNombre.addEventListener('change', function (evento) {
        console.log("Nuevo valor:", evento.target.value);
    });
</script>
```

## Tratamiento de formularios

Los **formularios HTML** son uno de los elementos más habituales en las aplicaciones web, ya que permiten al usuario **introducir y enviar datos** (registro, inicio de sesión, contacto, búsquedas, etc.).

HTML proporciona controles y validaciones básicas, como *required* o *type="email"*.

JavaScript se utiliza para:

- Leer y **procesar** los valores introducidos.
- Añadir **comprobaciones** específicas.
- Mostrar **mensajes** de error o confirmación.
- Actualizar la interfaz sin recargar la página.

### Evento submit

El evento más importante en un formulario es `submit`, que se dispara cuando:
- El usuario pulsa un botón de tipo **submit**
- O presiona la tecla Enter dentro de un campo del formulario.

Ejemplo de captura del evento:

```javascript
const formulario = document.querySelector("#formulario");
formulario.addEventListener("submit", function (evento) { 
  console.log("Formulario enviado");
  // códigos de validación 
});
```

### e.preventDefault

Por defecto, cuando un formulario se envía:
- El navegador recarga la página.
- Se intentan enviar los datos al servidor

Esto puede provocar una **recarga** de la página, con la consiguiente pérdida de información que contenía el formulario.

Cuando queremos procesar los datos con JavaScript dentro de la propia página, utilizamos `preventDefault()` para cancelar ese comportamiento.

La llamada debe situarse dentro del manejador del evento submit:

```javascript
formulario.addEventListener("submit", function (evento) { 
    evento.preventDefault();
```

> ℹ️ Utilizaremos siempre preventDefault() cuando nuestro código sustituya al envío habitual del formulario.

### Lectura de campos

Una vez capturado el evento, podemos acceder a los **valores de los campos**:

```javascript
formulario.addEventListener("submit", function (evento) {
     evento.preventDefault(); 
     const email = document.querySelector("#email").value;
     console.log("Correo introducido:", email); 
});
```

### Feedback al usuario

Hasta ahora hemos visto `alert()` para dar feedback al usuario, pero en interfaces modernas utilizaremos en su lugar:

- Mensajes HTML
- Clases **Bootstrap**
- Ventanas emergentes (**toast**)

En la Unidad anterior ya habíamos visto cómo usar la clase *toast* en formularios:

Para mostrar el toast en Javascript:

```javascript
const botonAbrir = document.querySelector("#abrirToast");
const toastElemento = document.querySelector("#toastForm");

botonAbrir.addEventListener("click", () => {
    const toast = new bootstrap.Toast(toastElemento); 
    toast.show(); 
});
```

## JSON

**JSON** (JavaScript Object Notation) es un formato de texto para representar información basado en una sintaxis similar a la de los objetos de JavaScript.  

En JavaScript, **JSON** se utiliza comúnmente para enviar y recibir datos en aplicaciones web, especialmente cuando se trabaja con **APIs**.

![](media/json_info.png)

### Conversión entre JavaScript y JSON


| **Método**                      | **Descripción**                                                                                            | **Entrada**                     | **Salida**                    | **Ejemplo**                                                                      |
|---------------------------------|------------------------------------------------------------------------------------------------------------|---------------------------------|-------------------------------|----------------------------------------------------------------------------------|
|  **JSON.stringify()**           |  Convierte un valor compatible de JavaScript en texto JSON.                      |  Objeto o valor de JavaScript   |  Cadena JSON                  |  JSON.stringify({ nombre: "Ana" }); // '{"nombre":"Ana"}'                        |
|  **JSON.parse()**               | Convierte una cadena JSON válida en un objeto o valor de JavaScript.              |  Cadena JSON                    |  Objeto o valor de JavaScript |  JSON.parse('{"nombre":"Carlos"}'); // { nombre: "Carlos" }                      |

![](media/7a317ccceeb341f07a935816d5cd7518.png)

Convertir un objeto JavaScript a JSON:

```javascript
// Objeto JavaScript 
const alumno = { nombre: "Ana", edad: 20, curso: "2º DAM" }; 

// Convertimos el objeto a una cadena JSON 
const alumnoJSON = JSON.stringify(alumno);
 
// Mostramos el resultado por consola 
console.log(alumnoJSON);
```

Convertir un objeto JSON a JavaScript:

```javascript
// Cadena JSON 
const textoJSON = '{"nombre":"Luis","edad":22,"curso":"1º DAM"}'; 
// Convertimos JSON a objeto JavaScript 
const alumnoObjeto = JSON.parse(textoJSON); 
// Accedemos a una propiedad 
console.log(alumnoObjeto.nombre); //  "Luis"
```

## Almacenamiento local en el navegador

En las aplicaciones web modernas, a menudo es necesario guardar información en el navegador del usuario para poder reutilizarla más adelante sin necesidad de un servidor o base de datos.

Para este propósito, JavaScript proporciona el **localStorage**, que permite almacenar datos de forma persistente en el navegador.

Los datos almacenados en **localStorage**:
- Permanecen guardados incluso si se cierra el navegador.
- Conservan datos entre sesiones sin una fecha de caducidad automática.
- Son específicos del navegador y del sitio web.
- Pueden desaparecer si el usuario los borra o por las condiciones de navegación, como el modo privado.

Por este motivo, cuando queremos guardar objetos o arrays, debemos convertirlos previamente a JSON.

### Métodos de almacenamiento

| **Método** | **Descripción** |
|---|---|
| `localStorage.setItem(clave, valor)` | Guarda un valor o sustituye el existente para esa clave. |
| `localStorage.getItem(clave)` | Recupera el valor; devuelve `null` si la clave no existe. |
| `localStorage.removeItem(clave)` | Elimina la entrada correspondiente a esa clave. |
| `localStorage.clear()` | Elimina todas las entradas de `localStorage` del origen actual. |

```javascript
//Guardar datos simples 
localStorage.setItem("nombre", "Ana"); 

//Recuperar el dato: 
const nombre = localStorage.getItem("nombre"); 
console.log(nombre); → "Ana" 

//Eliminarlo: 
localStorage.removeItem("nombre");

console.log(localStorage.getItem("nombre")); // null 
```

### Guardar y recuperar objetos

Un ejemplo completo:

```javascript
const preferencias = { 
 categoria: "Papelería", 
 vista: "tarjetas" 
}; 

// Guardamos el objeto convertido en texto. 
localStorage.setItem( 
 "preferencias", 
 JSON.stringify(preferencias) 
); 

// Recuperamos el texto. 
const textoGuardado = localStorage.getItem("preferencias");

if (textoGuardado !== null) { 
const preferenciasRecuperadas = JSON.parse(textoGuardado);

console.log(preferenciasRecuperadas.vista); // "tarjetas" 
}

```

## Debugging

La **depuración** del código o *debugging* es uno de los procesos fundamentales que debe llevar a cabo cualquier programador. Todos los navegadores modernos tienen una herramienta de depuración integrada llamada *Developer Tools* o *DevTools*, según el navegador, y que se invoca pulsando la tecla *F12*.

Otra forma no tan ecomendable para debugear código es utilizando los métodos `console.log()`, `console.table()` o `console.error()` para mostrar mensajes en la consola del navegador:

```javascript
const datos = [
 { nombre: "Ana", edad: 25 }, 
 { nombre: "Luis", edad: 30 }];

console.table(datos);

``` 

### Panel de Developer Tools

En la **consola** podemos escribir los comandos y presionar *Enter* para ejecutar. Después de que se ejecuta una sentencia, el resultado se muestra debajo.

Por ejemplo, aquí 1+2 da el resultado 3, mientras que la llamada a función hello("debugger") no devuelve nada, con lo que el resultado será *undefined*:

![ ](media/cf33829388fe45b423e3257c189c86a8.png)

También podemos ejecutar funciones y examinar los valores de las variables.

Al abrir el panel de depuración deberemos de acceder a la pestaña *Sources* y seleccionar nuestro fichero *js* para ver el código a debugear incluida la consola. Al hacer clic en la línea podemos poner **breakpoints** al igual que hacíamos en Netbeans.

![](media/518736f9f1666ef2a2d9a873bf8d0b10.jpeg)

Una vez llegado al breakpoint o pausando el código podemos utilizar los botones para debugear al igual que hacíamos en Netbeans llamados: *Step into next function call* y *Step out of current function*.

-   El primero lo que nos permite es ingresar al código de una función que usamos en tiempo de ejecución.
-   El segundo permite salir de la función en la que nos encontramos depurando.

![](media/29685190ff97a29dd5e86c555386fb06.png)

También podemos pausar el código utilizando el comando `debugger`, así:

```javascript
function hello(name) { 
let phrase = `Hello, ${name}!`; 
    
debugger; // <-- El debugger parará aquí 

say(phrase); 
}
```

> 👉 Este comando solo funciona cuando el panel de depuración esté abierto, de otro modo el navegador lo ignorará.

