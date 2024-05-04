# ¿Qué diferencia a Javascript de cualquier otro lenguaje de programación?

El JavaScript es un lenguaje de programación de alto nivel que se utiliza principalmente para crear páginas web interactivas. Es un lenguaje de script interpretado que se ejecuta en el lado del cliente, es decir, en el navegador web del usuario. Fue creado por Netscape en 1995 y se ha convertido en uno de los lenguajes de programación más populares y ampliamente utilizados en la actualidad.

![JavaScript](https://miro.medium.com/v2/resize:fit:1200/1*LyZcwuLWv2FArOumCxobpA.png)

## _Sintaxis_

La sintaxis de JavaScript es similar a la de otros lenguajes de programación como Java, C++ o Python en muchos aspectos, pero también tiene algunas diferencias importantes. Algunas de las diferencias más notables son:

1. Tipado dinámico: JavaScript es un lenguaje de tipado dinámico, lo que significa que no es necesario declarar el tipo de una variable antes de usarla. Esto permite una mayor flexibilidad en la escritura de código, pero también puede llevar a errores si no se tiene cuidado.

2. Funciones de primera clase: En JavaScript, las funciones se pueden asignar a variables, pasar como argumentos a otras funciones y devolver como valores de otras funciones. Esto permite escribir código más modular y reutilizable.

3. Prototipado en lugar de clases: A diferencia de lenguajes como Java o C++, JavaScript utiliza un sistema de prototipado en lugar de clases para la herencia. Esto puede resultar confuso para los programadores acostumbrados a la programación orientada a objetos tradicional.

4. Uso de callbacks y promesas: JavaScript es conocido por su uso extensivo de callbacks y promesas para manejar operaciones asíncronas, como llamadas a API o tareas de lectura/escritura de archivos. Esto puede hacer que el código sea más complicado de seguir para los desarrolladores que no están familiarizados con este enfoque.

En resumen, aunque JavaScript comparte ciertas similitudes con otros lenguajes de programación, también tiene características únicas que lo hacen único en su sintaxis y forma de abordar ciertos problemas de programación.

## _Buenas Prácticas_

Hay varias prácticas que se consideran buenas para escribir un código limpio y eficiente. Aquí hay algunas de ellas con ejemplos detallados:

### 1. Uso de nombres descriptivos de variables y funciones:
Es importante usar nombres descriptivos para las variables y funciones en tu código para que sea más fácil de entender y mantener. Por ejemplo:

```javascript
// Mal
let x = 5;
function abc() {
  // código
}

// Bien
let edad = 30;
function calcularPromedio() {
  // código
}
```

### 2. Evitar el uso de variables globales:
Es recomendable evitar el uso de variables globales en JavaScript, ya que pueden causar conflictos y dificultar el mantenimiento del código. En su lugar, puedes utilizar variables locales y encapsular el código en funciones. Por ejemplo:

```javascript
// Mal
let total = 0;

function sumar(num) {
  total += num;
}

// Bien
function sumar(num) {
  let total = 0;
  total += num;
  return total;
}
```

### 3. Usar funciones de flecha en lugar de funciones anónimas:
Las funciones de flecha son una forma más concisa y legible de definir funciones en JavaScript. Además, conservan el ámbito de 'this' de manera más consistente. Por ejemplo:

```javascript
// Mal
setTimeout(function() {
  console.log('Hola mundo');
}, 1000);

// Bien
setTimeout(() => {
  console.log('Hola mundo');
}, 1000);
```

### 4. Evitar el uso excesivo de anidamientos:
Es recomendable evitar anidar demasiadas estructuras de control (if, for, while, etc.) en tu código, ya que esto puede hacerlo menos legible y más propenso a errores. En su lugar, puedes dividir el código en funciones más pequeñas y modulares. Por ejemplo:

```javascript
// Mal
if (condicion) {
  for (let i = 0; i < 10; i++) {
    // código
  }
}

// Bien
function realizarAccion() {
  // código
}

if (condicion) {
  realizarAccion();
}
```

Es importante tener en cuenta que la legibilidad y mantenibilidad del código son clave para el desarrollo exitoso de aplicaciones.

## _Por qué se utiliza_

JavaScript se utiliza principalmente para mejorar la experiencia del usuario en las páginas web, permitiendo la creación de contenido dinámico e interactivo. También se utiliza en el desarrollo de aplicaciones web y móviles, y en la creación de videojuegos. Además, JavaScript es compatible con la mayoría de los navegadores web modernos, lo que lo hace una opción atractiva para los desarrolladores.

## _Diferencia a Javascript de cualquier otro lenguaje de programación_

Una de las principales diferencias de JavaScript con respecto a otros lenguajes de programación es que es un lenguaje interpretado, lo que significa que el código se ejecuta directamente en el navegador del usuario en lugar de compilarse previamente. Esto permite que JavaScript sea altamente flexible y adaptable a diferentes plataformas y dispositivos.

Otra diferencia importante es que JavaScript es un lenguaje orientado a objetos basado en prototipos, en lugar de ser orientado a objetos basado en clases como otros lenguajes como Java o C++. Esto le otorga a JavaScript una mayor flexibilidad en la creación y manipulación de objetos en tiempo de ejecución.

Además, JavaScript es ampliamente utilizado en el desarrollo web para agregar interactividad y dinamismo a las páginas, lo que lo convierte en un lenguaje crucial para el desarrollo front-end. También es utilizado en el desarrollo de aplicaciones móviles, servidores (Node.js) y en herramientas de desarrollo como los frameworks Angular, React y Vue.js.

# ¿Cuáles son algunos tipos de datos JS?

En JavaScript, existen varios tipos de datos que se pueden utilizar para almacenar diferentes tipos de información. Algunos de los tipos de datos más comunes son:

## _Números_

En JavaScript, los números son un tipo de datos primitivo que se utiliza para representar valores numéricos. Estos valores pueden ser enteros o decimales, positivos o negativos. Por ejemplo:

![Numeros](https://github.com/krylchuk/Checkpoint_7_images/blob/main/image1.png)

### Sintaxis y buenas prácticas

- A la hora de declarar variables numéricas en JavaScript, no es necesario especificar si son enteras o decimales. Simplemente se utiliza la palabra clave `let` seguida del nombre de la variable y su valor numérico.
- Es importante tener en cuenta que JavaScript utiliza el estándar IEEE 754 para representar números en punto flotante, lo que puede llevar a imprecisiones en cálculos con decimales.
- Se pueden realizar todas las operaciones matemáticas habituales con números en JavaScript, como la suma, resta, multiplicación y división.
- Es recomendable utilizar la función `Number.isInteger()` para verificar si un número es entero o decimal, y `Number.isNaN()` para comprobar si un valor es NaN (Not a Number).

### Ejemplos de operaciones con números en JavaScript

![Ejemplos de operaciones con números en JavaScript](https://github.com/krylchuk/Checkpoint_7_images/blob/main/image2.png)

Los números en JavaScript son una parte fundamental del lenguaje que se utilizan para realizar cálculos matemáticos y representar valores numéricos en aplicaciones web. Es importante comprender cómo trabajar con este tipo de datos y tener en cuenta las buenas prácticas al manipularlos.

## _Cadenas de texto en JavaScript_

Las cadenas de texto en JavaScript son un tipo de dato que representa una secuencia de caracteres Unicode. Se pueden crear utilizando comillas simples (''), dobles ("") o el uso de templates strings (``). 

![Cadenas del texto](https://github.com/krylchuk/Checkpoint_7_images/blob/main/image3.png)

Las cadenas de texto en JavaScript son inmutables, lo que significa que una vez que se crea una cadena, no se puede modificar directamente. Sin embargo, se pueden manipular utilizando métodos de cadenas como `charAt()`, `toUpperCase()`, `substring()`, entre otros.

Es importante tener en cuenta que JavaScript es un lenguaje de programación débilmente tipado, por lo que no es necesario declarar explícitamente el tipo de dato de una variable de cadena.

### Sintaxis

![La palabra clave `let`](https://github.com/krylchuk/Checkpoint_7_images/blob/main/image4.png)

### Buenas prácticas

- Es recomendable utilizar comillas simples o dobles de manera consistente a lo largo del código para mejorar la legibilidad.
- Para concatenar múltiples cadenas de texto, es preferible utilizar templates strings ya que permiten la interpolación de variables de forma más sencilla.
- Evitar el uso excesivo de métodos de cadenas en bucles o en operaciones intensivas, ya que pueden afectar el rendimiento de la aplicación.

### Por qué se utiliza

Las cadenas de texto son ampliamente utilizadas en JavaScript para almacenar y manipular texto, mensajes, nombres, direcciones, entre otros datos que requieran de representación textual. Se utilizan en el desarrollo web para mostrar contenido dinámico en la interfaz de usuario, validar formularios, procesar datos de entrada, entre otras tareas.

Las cadenas de texto en JavaScript son un tipo de dato fundamental que permite trabajar con texto de manera eficiente y versátil en aplicaciones web y móviles.

## _Booleanos_

Los tipos de datos booleanos en JavaScript representan un valor de verdad, es decir, pueden ser verdadero (true) o falso (false). Este tipo de dato es fundamental en la programación ya que se utiliza para evaluar condiciones y tomar decisiones en base a si una expresión es verdadera o falsa.

### Sintaxis

![La sintaxis para declarar un valor booleano](https://github.com/krylchuk/Checkpoint_7_images/blob/main/image5.png)

Los valores booleanos suelen utilizarse en estructuras de control como condicionales (if, else if, else) y bucles while o for. Por ejemplo:

![La sintaxis](https://github.com/krylchuk/Checkpoint_7_images/blob/main/image6.png)

Es importante tener en cuenta que en JavaScript, aparte de true y false, existen otros valores que son considerados "falsy" (falsos) como 0, NaN, undefined, null, "", etc. Esto puede llevar a errores si no se tiene cuidado al evaluar condiciones.

### Buenas practicas

Algunas buenas prácticas al trabajar con booleanos en JavaScript son:
- Nombrar las variables de forma descriptiva para que sea claro su significado.
- Evitar la negación doble (!!) ya que puede llevar a confusiones en la lectura del código.
- Utilizar los valores booleanos directamente en las expresiones condicionales en lugar de hacer comparaciones redundantes.

Los tipos de datos booleanos en JavaScript son fundamentales para la programación ya que permiten la evaluación de condiciones y la toma de decisiones en base a la verdad o falsedad de una expresión. Es importante conocer su sintaxis, buenas prácticas y cómo utilizarlos correctamente en el desarrollo de aplicaciones.

## _Objetos_

Los objetos en JavaScript son una de las estructuras de datos más importantes y versátiles en este lenguaje de programación. Un objeto en JavaScript es una colección de propiedades, las cuales son pares clave-valor. 

### Sintaxis

Para declarar un objeto en JavaScript, se utiliza la siguiente sintaxis:

![Declaracion de un objeto](https://github.com/krylchuk/Checkpoint_7_images/blob/main/image7.png)

Las propiedades de un objeto pueden ser de cualquier tipo de dato en JavaScript, incluyendo strings, números, booleanos, arrays, funciones e incluso otros objetos. Para acceder a una propiedad de un objeto, se puede utilizar la siguiente sintaxis:

![Acceder a una propiedad de un objeto](https://github.com/krylchuk/Checkpoint_7_images/blob/main/image8.png)

También es posible agregar nuevas propiedades a un objeto en cualquier momento:

![Agregacion nuevas propiedades a un objeto](https://github.com/krylchuk/Checkpoint_7_images/blob/main/image9.png)

Los objetos en JavaScript son muy útiles para organizar y manipular datos de una manera clara y estructurada. Se utilizan frecuentemente en el desarrollo web para representar elementos de la interfaz de usuario, datos de formularios, respuestas de servidores, entre otros.

### Buenas practicas

Una buena práctica al trabajar con objetos en JavaScript es utilizar la notación de punto para acceder a las propiedades, ya que es más legible y fácil de entender. También se pueden utilizar corchetes para acceder a las propiedades de un objeto dinámicamente:

![sintaxis](https://github.com/krylchuk/Checkpoint_7_images/blob/main/image10.png)


En resumen, los objetos en JavaScript son una parte fundamental de la programación en este lenguaje y proporcionan una forma efectiva de organizar y manipular datos de manera estructurada. Su versatilidad los convierte en una herramienta poderosa para desarrolladores web y de aplicaciones.

## _Arreglos_ 

Los arreglos en JavaScript son una colección ordenada de elementos que se almacenan en una sola variable. Cada elemento en un arreglo está identificado por un índice, que comienza en 0 y se incrementa en 1 por cada elemento nuevo.

![Arreglos](https://github.com/krylchuk/Checkpoint_7_images/blob/main/image11.png)

### Ejemplo

![Arreglos](https://github.com/krylchuk/Checkpoint_7_images/blob/main/image12.png)

### _Buenas prácticas_
- Evita arreglos muy largos para no impactar en el rendimiento de la aplicación.
- Usa nombres descriptivos para tus arreglos.
- Utiliza métodos de arreglos como `push()`, `pop()`, `shift()`, `unshift()`, `splice()` para manipular los elementos del arreglo de forma eficiente.

### Por qué se utiliza
Los arreglos son utilizados en JavaScript para almacenar múltiples valores relacionados de manera compacta y conveniente. Son útiles para almacenar listas de datos, realizar iteraciones sobre elementos, implementar estructuras de datos como pilas y colas, entre otros usos.

En resumen, los arreglos en JavaScript son una herramienta fundamental para contar con un sistema de almacenamiento y manipulación de datos eficiente. Utilízalos de manera adecuada siguiendo buenas prácticas para optimizar el rendimiento de tu código.

# ¿Cuáles son las tres funciones de String en JS?

Un string es un tipo de Variables que permiten representar una cadena de caracteres. A diferencia de otros lenguajes, en Javascript no existe una representación de un solo caracter.

## _Varias formas de crear strings_
En Javascript existen varias formas de crear strings. La primera es usando las dobles comillas, veamos un ejemplo:

```javascript
const user = "Jhon Doe";
console.log(user)
```

Si ejecutamos este código veremos que lo que sale en la consola literalmente es Jhon Doe, el valor del string.

Mucho ojo porque no es lo mismo crear una variable string con un número que una variable de tipo número, es decir, estas dos variables no son iguales:

```javascript
const varString = 10;
const varNum = "10";
```

La variable string tiene operaciones de string (combinar strings, mirar su longitud, etc) y la variable número tiene operaciones para números (sumar, restar, multiplicar, dividir, etc)

Otra forma de crear strings en Javascript es usando comillas simples. Aquí es importante saber que da igual usar comillas simples o comillas sobles, el resultado es el mismo, es más cuestión de gustos que otra cosa.

Como en Javascript se puede hacer lo mismo usando varias sintaxis, es bastante habitual en el proyecto usar algún tipo de linter o fixer en el proyecto que se encargue de asegurar de que todas las personas que toquen el proyecto lo hagan igual. En Javascript para hacer esto se suele usar Prettier 

```javascript
const user = 'Jhon Doe';
console.log(user)
```
En realidad hay una diferencia, y es que si quieres meter comillas dobles dentro de un string no lo puedes hacer usando comillas dobles, es decir, esto +NO* se puede hacer:

```javascript
const user = "Jhon "The great" Doe";
console.log(user)
```
En cambio, esto sí que se puede hacer:
```javascript
const user = 'Jhon "The great" Doe';
console.log(user)
```
La última forma es la más avanzada y se hace usando los Backticks es decir así:

```javascript
const user = `Jhon "The great" Doe`;
console.log(user)
```

Esta forma también es igual que las anteriores, de no ser que quieras meter algún caracter especial te da igual usar una forma que la otra (eso sí, dentro de un proyecto intenta usar siempre la misma).

Pero los strings con backticks tienen una propiedad especial, se pueden usar para intercalar variables dentro del string, por ejemplo:

```javascript
const name = "Jhon";
const nickname = "The great";
const surname = "Doe";
const fullName = `${Jhon} "${nickname}" ${Doe}`;
console.log(fullName);
```

Si lo ejecutamos veremes que el resultado es: Jhon "The great" Doe, igual que el ejemplo anterior, con la diferencia de que ahora tenemos el nombre, apellidos y nickname separados en variables.

Esto nos va a resultar un poco raro de primeras, pero tiene su lógica. La idea es que dentro del string creado con backticks puedas meter otras variables, para hacer eso hay que usar la sintaxis de ${nombreVariable}. Gracias a eso puedo crear un string con el nombre completo usando otras variables y metiendo de por medio los espacios y las comillas.

Otra cosa que mola de los strings creados con backticks es que pueden tener varias líenas, por ejemplo:

```javascript
const text = `Primera línea
más líneas del string
otra línea
la última línea del string
`;
```
Esto con la otra forma de crear strings no puedes hacerlo, de no ser que metas el salto de línea usando el caracter especial de \n.

El objeto String se utiliza para representar y manipular una secuencia de caracteres.

## _Concatenación de Strings_

Javascript nos da facilidades para trabajar con strings, una de ellas es la concatenación de los mismos, es decir, unión de varios strings. La concatenación se hace usando el más (+), como si fueran números.

El ejemplo anterior de los backticks lo podemos cambiar para usar concatenación:

```javascript
const name = "Jhon";
const nickname = "The great";
const surname = "Doe";
const fullName = name + ' ' + '"' + nickname + '"' + ' ' + surname;
console.log(fullName);
```
Como vemos este ejemplo queda mucho más lioso que con backticks, ya que hay que ir concatenando los espacios a cada variable, además he tenido que usar comillas simples para poder poder las comillas dobles.

Antes he dicho que lo mejor es no mezclar sintaxis. Yo lo que suelo hacer es usar comillas dobles siempre que puedo y cuando necesito combinación de variables variables strings, o concateno usando el más, si no es muy complejo, o uso backticks directamente.

## _Longitud de los strings_

Una cosa que podemos mirar de los strings es su longitud, es decir, el número de caracteres que tiene el string en cuestión, para ello se usa la notación del punto para acceder a sus propiedades, es este caso la longitud (length).

Por ejemplo:

```javascript
const pokemon = "Charizard";
const pokemonNameLength = pokemon.length;
console.log(pokemon);
console.log(pokemonNameLength);
```
El código anterior primero imprimirá Charizard y luego 9, ya que el string contiene 9 caracteres.

Es interesante saber que el tipo de variable que devuelve la propiedad length es un número, por lo que podrás usar las propiedades de los Números en Javascript.

Las tres funciones principales de String en JavaScript son:  length,  charAt(),  concat().

## _length_

La función length en JavaScript devuelve la longitud de un objeto, ya sea una cadena de texto, un array, un objeto, etc. Esta función es muy útil para obtener la cantidad de elementos que contiene un objeto o una cadena.

### Sintaxis

La sintaxis de la función length es la siguiente:
```
objeto.length
```

Donde "objeto" puede ser cualquier tipo de estructura que contenga una propiedad length, como por ejemplo un array o una cadena de texto.

Ejemplo de uso con una cadena de texto:
```javascript
let texto = "Hola mundo";
console.log(texto.length); // Devuelve 10
```

Ejemplo de uso con un array:
```javascript
let array = [1, 2, 3, 4, 5];
console.log(array.length); // Devuelve 5
```

Es importante mencionar que la función length es una propiedad y no un método, por lo que no lleva paréntesis al momento de llamarla.

Esta función es ampliamente utilizada en JavaScript para realizar operaciones donde sea necesario conocer la cantidad de elementos de un objeto, como por ejemplo en la iteración de un array o en la validación de la longitud de una cadena.

### Buenas prácticas

Algunas buenas prácticas al utilizar la función length son:
- Verificar que el objeto sobre el que se ejecuta la función realmente tenga una propiedad length.
- Utilizar la función length de forma eficiente, ya que puede afectar el rendimiento de la aplicación si se utiliza de manera innecesaria en bucles u operaciones repetitivas.

La función length es una herramienta útil y versátil para obtener la longitud de un objeto, lo cual es fundamental en el desarrollo de aplicaciones web y en la manipulación de datos.

## _charAt()_

La función `charAt()` en JavaScript se utiliza para devolver el carácter en un índice específico de una cadena. Esta función toma un único parámetro, que es el índice del carácter que se desea extraer de la cadena.

### Sintaxis

La sintaxis de la función `charAt()` es la siguiente:

```javascript
string.charAt(index)
```

Donde `string` es la cadena de texto de la cual se quiere extraer el carácter y `index` es la posición del carácter deseado, comenzando desde 0.

Por ejemplo:

```javascript
let greetings = 'Hello World';
let character = greetings.charAt(6);
console.log(character); // Output: W
```

La función `charAt()` es útil cuando se necesita extraer caracteres individuales de una cadena de texto, por ejemplo, para validar un formato de entrada o para realizar operaciones específicas en cada carácter de la cadena.

Es importante tener en cuenta que si se proporciona un índice que está fuera de los límites de la cadena, la función `charAt()` devolverá una cadena vacía.

### Buena práctica

Una buena práctica al usar la función `charAt()` es validar que el índice proporcionado esté dentro de los límites de la cadena para evitar errores.

La función `charAt()` en JavaScript es una herramienta útil para acceder a caracteres específicos dentro de una cadena de texto y se utiliza comúnmente en operaciones que requieren manejo de cadenas.

## _concat()_

La función `concat()` en JavaScript se utiliza para concatenar dos o más cadenas de texto o arrays y devolver una nueva cadena o array que contiene la unión de todos los elementos.

### Sintaxis
La sintaxis básica de la función `concat()` es la siguiente:

```javascript
concat(string1, string2, ..., stringN)
```

### Ejemplos
**Concatenación de cadenas de texto:**
```javascript
const str1 = 'Hola ';
const str2 = 'mundo!';
const mensaje = str1.concat(str2);
console.log(mensaje); // Resultado: 'Hola mundo!'
```

**Concatenación de arrays:**
```javascript
const array1 = [1, 2, 3];
const array2 = [4, 5, 6];
const newArray = array1.concat(array2);
console.log(newArray); // Resultado: [1, 2, 3, 4, 5, 6]
```

### Buenas prácticas
- Utiliza la función `concat()` en lugar del operador `+` cuando necesitas concatenar múltiples strings para evitar posibles errores.
- Puedes concatenar más de dos elementos a la vez pasándolos como argumentos separados por comas.
- Ten en cuenta que la función `concat()` no modifica los arrays originales, sino que crea y devuelve un nuevo array concatenado.

### Por qué se utiliza
La función `concat()` es útil cuando necesitas combinar contenido textual o elementos de arrays de forma eficiente y sin modificar los elementos originales. Es una alternativa segura y fácil de utilizar para realizar concatenaciones en JavaScript.

# ¿Qué es un condicional?

Un condicional en JavaScript es una estructura de control que permite ejecutar cierto código dependiendo de si una condición se cumple o no. Por ejemplo, imaginamos cómo podríamos hacer un programa que nos diga si un número es mayor o menor a diez. Si es mayor a 10 debería imprimir una cosa, pero si es menor debería imprimir otra.

A este concepto se le conoce como condicionales y su sintaxis es la siguiente:
```javascript
if (<condición>) {
  // código que se ejecuta si se cumple la condición
}
```
La condición puede ser cualquier expresión que evalúa a verdadero _(true_) o falso (_false_). Crea un archivo llamado conditionals.js y agrega el siguiente contenido:
```javascript
if (true) {
  console.log("Hola Mundo");
}
```
Nota: Las líneas que terminan con un corchete (_{_ o _}_) no se les agrega punto y coma (;).

Ejecúta el archivo desde la consola, deberías ver lo siguiente:

```javascript
$ node conditionals.js
Hola Mundo
```
No importa cuántas veces ejecutes este archivo, el resultado siempre será el mismo.

Ahora probemos con falso (_false_) en vez de verdadero (_true_):

```javascript
if (false) {
  console.log("Hola Mundo");
}
```
Ejecútalo. Esta vez nunca debería imprimir "Hola mundo", no importa cuantas veces lo ejecutes.

En vez de utilizar _true _o _false _como condición, podemos utilizar una expresión que evalúe a _true _o _false_.

```javascript
if (1 == 1) {
  console.log("Hola Mundo");
}
```
El resultado al ejecutarlo debería ser:

```javascript
$ node conditionals.js
Hola mundo
```
Prueba ahora con _1 == 2_, _1 < 6_ y _8 < 6_ en la condición y fíjate que tenga sentido.

Ahora que ya sabes cómo funciona los condicionales (muchos los llamamos los ifs) crea un programa en un archivo llamado _number.js_ que imprima "El número es menor a 10" solo si el número que está almacenado en la variable _num _es menor a 10:

```javascript
var num = 8;

if (num < 10) {
  console.log("El número es menor a 10");
}
```
Si lo ejecutas te debería aparecer lo siguiente:

```javascript
$ node number.js
El número es menor a 10
```
Ahora vamos a modificar el programa para que, además de imprimir "El número es menor a 10" si el número es menor a 10, también imprima "El número es igual o mayor a 10" si el número es igual o mayor a 10. Podemos utilizar otro condicional debajo del que ya teníamos:

```javascript
var num = 8;

if (num < 10) {
  console.log("El número es menor a 10");
}

if (num >= 10) {
  console.log("El número es igual o mayor a 10");
}
```
Ejecutamos el programa e ingresamos un número menor a 10, después un número mayor a 10, y por último 10. Verificamos que el resultado sea el esperado.

## _De lo contrario (else)_

Lo único que necesitas para hacer condicionales es el _if_. Pero existen dos atajos que te van a permitir escribir código más corto.

El primer atajo es el _else_, que significa "de lo contrario" en Inglés. El _else_ nos permite definir el código que se debe ejecutar si el _if _no se cumple, es decir si la condición evalúa a falso. La sintaxis es la siguiente:

```javascript
if (<condición>) {
  // código que se ejecuta si se cumple la condición
} else {
  // código que se ejecuta si NO se cumple la condición
}
```
Podemos modificar el programa anterior, que nos dice si el número almacenado en la variable _num _es menor a 10, o si es mayor o igual, con un _else_.

```javascript
var num = 8;

if (num < 10) {
  console.log("El número es menor a 10");
} else {
  console.log("El número es igual o mayor a 10");
}
```
Más corto y si lo ejecutas debería funcionar igual.

## _Condiciones anidadas_

Ahora imagina que queremos modificar este programa para que en vez de imprimir "El número es igual o mayor a 10", imprima "El número es igual a 10" o "El número es mayor a 10" dependiendo si el número es igual 10 o mayor a 10 respectivamente.

En JavaScript (y en la mayoría de lenguajes de programación) es posible anidar condicionales, así que una posible solución sería la siguiente:

```javascript
var num = 8;

if (num < 10) {
  console.log("El número es menor a 10");
} else {
  if (num > 10) {
    console.log("El número es mayor a 10");  
  } else {
    console.log("El número es igual a 10");
  }
}
```
Prúebalo con un número menor a 10, otro mayor a 10 y con 10. Te debería aparecer "El número es menor a 10", "El número es mayor a 10" y "El número es igual a 10" respectivamente.

## _De lo contrario, si (else if)_

En general, es preferible no tener que anidar condicionales porque son difíciles de leer y entender. Otro atajo que nos ofrece JavaScript para los condicionales es el else if, que significa "De lo contrario, si ..." en Inglés. La sintaxis es la siguiente:

```javascript
if (<primera condición>) {
  // código que se ejecuta si <primera condición> se cumple
} else if (<segunda condición>) {
  // código si <primera condición> NO se cumple, pero <segunda condición> se cumple
} else if (<tercera condición>) {
  // código si <primera condición> y <segunda condición> NO se cumplen, pero <tercera condición> sí se cumple
} else {
  // código si ninguna de las condiciones se cumple
}
```
Puedes definir tantos _else if_ como desees. El _else _es opcional.

Modifiquemos nuestro ejemplo anterior y en vez de utilizar condiciones anidadas, utilicemos _else if_:

```javascript
var num = 8;

if (num < 10) {
  console.log("El número es menor a 10");
} else if (num > 10) {
  console.log("El número es mayor a 10");  
} else {
  console.log("El número es igual a 10");
}
```
Lo más importante de entender en este código es que el programa sólo va a entrar a una de estas ramas. Por ningún motivo va a entrar a dos de ellas. Si la condición del primer _if _se cumple, el programa ejecuta el código que esté en ese bloque y después salta hasta después del _else _para continuar con el resto del programa o terminar.

Si la condición del primer _if _no se cumple, pero la del _else if_ sí se cumple, el programa ejecuta el código de ese bloque y salta hasta después del _else _para continuar con el resto del programa o terminar.

## _Condiciones compuestas_

Imagina que queremos escribir un programa que imprima "El número está entre 10 y 20" si el valor de una variable está efectivamente entre 10 y 20. ¿Cómo te imaginas que lo podríamos solucionar?

Una opción es usar condiciones anidadas, de esta forma:

```javascript
var num = 15;

if (num >= 10) {
  if (num <= 20) {
    console.log("El número está entre 10 y 20");
  }
}
```
Sin embargo, cómo decíamos antes, leer condiciones anidadas es difícil y, en lo posible, es mejor evitarlas. En cambio, podemos utilizar los operadores lógicos y (_&&_) y ó (_||_) para crear condiciones compuestas. El ejemplo anterior lo podemos mejorar con y:

```javascript
var num = 15;

if (num >= 10 && num <= 20) {
  console.log("El número está entre 10 y 20");
}
```
Lo que estamos diciendo con este código es: si el número es mayor o igual a 10 y menor o igual 20 entonces imprima "El número está entre 10 y 20". Fíjate que a cada lado del _&&_ hay una expresión que evalúa a verdadero o falso: _num >= 10_ y _num <= 20_.

Imagina ahora que necesitamos escribir un programa que imprima "Excelente elección" cuando el valor de una variable sea "rojo" o "negro" únicamente:

```javascript
var color = "negro";

if (color === "rojo" || color === "negro") {
  console.log("Excelente elección");
}
```

## _Buenas prácticas_

- Es importante mantener un buen formato de código para una mejor legibilidad.
- Utilizar identación adecuada para resaltar los bloques de código.
- Evitar condiciones anidadas excesivamente para no complicar el código.
- Usar operadores lógicos para combinar múltiples condiciones.

## _Por qué se utiliza_

Los condicionales son fundamentales en la programación ya que nos permiten tomar decisiones y controlar el flujo de ejecución del programa. Son útiles para realizar acciones en base a condiciones específicas, permitiendo que el programa sea más dinámico y adaptativo. 

En resumen, los condicionales en JavaScript nos permiten ejecutar diferentes bloques de código según ciertas condiciones, lo que facilita la toma de decisiones en nuestros programas.


# ¿Qué es un operador ternario?

Un operador ternario en JavaScript es un operador condicional que se utiliza para tomar decisiones basadas en una condición booleana. La sintaxis básica del operador ternario es la siguiente:

```javascript
condicion ? expresionSiVerdadero : expresionSiFalso;
```
En esta sintaxis, la condición es evaluada primero. Si la condición es verdadera, se ejecuta la expresión después del signo de interrogación (?), si es falsa, se ejecuta la expresión después de los dos puntos (:).

El operador ternario es muy útil para escribir de manera más concisa y clara ciertas comparaciones y asignaciones condicionales. Además, ayuda a mejorar la legibilidad del código al evitar la anidación excesiva de declaraciones condicionales.

Ejemplo de operador ternario en JavaScript:

```javascript
const edad = 20;
const mensaje = edad >= 18 ? "Eres mayor de edad" : "Eres menor de edad";
console.log(mensaje);
```

En el ejemplo anterior, el operador ternario se utiliza para asignar un mensaje basado en la edad de una persona.

### Parametros
_condicion_
  Una expresion que se evalua como true o false.
_expr1_, _expr2_
  Expresion con valores de algun tiopo

## _Descripcion_
Si la _condicion_ es _true_, el operador retorna el valor de ka _expr1_; de lo contrario, devuelve el valor de _expr2_. por ejemplo, para mostrar un mensaje diferente en funcion de valor de la variable _isMember_, se puede usar esta declaracion:
```javascript
"La Cuota es de:  " + (isMember ? "$2.00" : "$10.00");
```
También puedes asignar variables dependiendo del resultado de la condición ternaria:
```javascript
var elvisLives = Math.PI > 4 ? "Sip" : "Nop";
```
También es posible realizar evaluaciones ternarias múltiples (Nota: El operador condicional es asociativo):
```javascript
var firstCheck = false,
  secondCheck = false,
  access = firstCheck
    ? "Acceso Denegado"
    : secondCheck
      ? "Acceso Denegado"
      : "Acceso Permitido";

console.log(access); // muestra "Acceso Permitido"
```
También puede usar operaciones ternarias en espacio vacío con el propósito de realizar diferentes operaciones:
```javascript
var stop = false,
  age = 16;

age > 18 ? location.assign("continue.html") : (stop = true);
```
También puede realizar más de una operación por caso, separándolas con una coma:
```javascript
var stop = false,
  age = 23;

age > 18
  ? (alert("OK, puedes continuar."), location.assign("continue.html"))
  : ((stop = true), alert("Disculpa, eres menor de edad!"));
```
También puede realizar más de una operación durante la asignación de un valor. En este caso, el último valor separado por una coma del paréntesis será el valor asignado.
```javascript
var age = 16;

var url =
  age > 18
    ? (alert("OK, puedes continuar."),
      // alert devuelve "undefined", pero será ignorado porque
      // no es el último valor separado por comas del paréntesis
      "continue.html") // el valor a ser asignado si age > 18
    : (alert("Eres menor de edad!"),
      alert("Disculpa :-("),
      // etc. etc.
      "stop.html"); // el valor a ser asignado si !(age > 18)

location.assign(url); // "stop.html"
```
## _Buenas prácticas_

Algunas buenas prácticas al utilizar el operador ternario incluyen ser conciso en su uso, evitar anidar múltiples ternarios para mantener la legibilidad del código y utilizarlo en situaciones donde sea más claro que una declaración condicional convencional.

En resumen, el operador ternario en JavaScript es una herramienta poderosa para tomar decisiones basadas en condiciones booleanas de forma concisa y legible en el código. Aprender a utilizarlo correctamente puede ayudar a mejorar la eficiencia y la claridad en la escritura de programas JavaScript.

# ¿Cuál es la diferencia entre una declaración de función y una expresión de función?

## _Declaración de función_

Una declaración de función en JavaScript es una forma de definir una función antes de ser invocada. La sintaxis de una declaración de función es la siguiente:

```javascript
function nombreDeLaFuncion(parametro1, parametro2) {
  // cuerpo de la función
  return resultado;
}
```

En este ejemplo, `nombreDeLaFuncion` es el nombre de la función, `parametro1` y `parametro2` son los parámetros que la función espera recibir, y `resultado` es el valor que la función retorna.

Las funciones en JavaScript se utilizan para encapsular bloques de código que realizan una tarea específica y pueden ser reutilizadas en diferentes partes de un programa. También permiten modularizar el código y mejorar la legibilidad.

Algunas buenas prácticas al declarar funciones en JavaScript incluyen dar nombres descriptivos a las funciones, usar comentarios para documentar el propósito de la función, y mantener las funciones cortas y centradas en una tarea específica.

Aquí hay un ejemplo de una declaración de función en JavaScript que suma dos números:

```javascript
function sumarNumeros(num1, num2) {
  return num1 + num2;
}
```

Para invocar la función `sumarNumeros`, se puede hacer de la siguiente manera:

```javascript
var resultado = sumarNumeros(3, 5);
console.log(resultado); // Output: 8
```

Las declaraciones de funciones en JavaScript son una forma de definir bloques de código reutilizables que realizan tareas específicas. Son fundamentales en el desarrollo de aplicaciones web y permiten organizar y estructurar el código de manera eficiente.

## _Expresión de función_

Una declaración de función en JavaScript se utiliza para definir una función que puede luego ser invocada en cualquier parte del código. Para declarar una función en JavaScript, se utiliza la palabra clave `function`, seguida por el nombre de la función y los parámetros que puede recibir, si los tiene, y luego el bloque de código que define las acciones que realiza la función.

La sintaxis de una declaración de función en JavaScript es la siguiente:

```javascript
function nombreDeLaFuncion(parametro1, parametro2) {
  // Bloque de código
}
```

Por ejemplo, si queremos declarar una función que sume dos números, la declaración sería la siguiente:

```javascript
function sumar(num1, num2) {
  return num1 + num2;
}
```

Para utilizar la función declarada, simplemente se invoca por su nombre y se le pasan los argumentos necesarios:

```javascript
let resultado = sumar(2, 3);
console.log(resultado); // Imprime 5
```

Es importante tener en cuenta algunas buenas prácticas al declarar funciones en JavaScript, como dar nombres descriptivos a las funciones, seguir el principio de responsabilidad única (una función debe hacer una sola cosa), y utilizar comentarios para documentar el propósito y uso de la función.

Las funciones en JavaScript se utilizan para modularizar el código, reutilizar piezas de lógica que se repiten en diferentes partes de la aplicación, y mejorar la legibilidad y mantenibilidad del código. Además, las funciones permiten encapsular comportamientos y datos, lo que contribuye a una mejor organización del código.

La declaración de funciones en JavaScript es una parte fundamental de la programación en este lenguaje, y su correcto uso puede hacer que el código sea más claro, eficiente y fácil de mantener.

## _Diferencias_
* Una declaración de función se declara con la palabra clave function, mientras que una expresión de función se asigna a una variable.
* El nombre de la función en una declaración de función es hoisted, mientras que en una expresión de función no lo es.
* Las expresiones de función son útiles cuando queremos asignar una función a una variable o como callback en eventos.
* En resumen, la diferencia principal entre una declaración de función y una expresión de función radica en cómo se define y utiliza la función en el código. Cada enfoque tiene sus propias ventajas y usos específicos en programación JavaScript.

# ¿Qué es la palabra clave "this" en JS?

La palabra clave "this" en JavaScript hace referencia al objeto que está siendo ejecutado en ese momento. En otras palabras, "this" representa el contexto en el que se está ejecutando el código en ese momento.

En JavaScript, la palabra clave this siempre se refiere a un objeto. Lo que pasa es que el objeto al que se refiere variará dependiendo de cómo y dónde se llame this.

Hay algunas formas diferentes de usar la palabra clave this, así que veamos los casos más comunes y cómo se comporta en cada uno de ellos. Un comentario importante es que _this_ no es una variable, es una palabra clave, por lo que su valor no se puede cambiar ni reasignar.

## _Cómo llamar a this por sí mismo_

Si llamamos a _this_ por sí mismo, es decir, no dentro de una función, objeto o lo que sea, se referirá al objeto de ventana global.

Si lo imprimes como _console.log('this alone', this);_ obtendrás esto en tu consola: _[object Window]._

O esto si lo expandes:

![this](https://www.freecodecamp.org/news/content/images/2023/01/image-367.png)

Expanded result of calling _this_ by itself

## _Cómo llamar a `this` en un método de objeto_
Pero si llamamos a _thisd_ dentro de un método de objeto, como en el siguiente ejemplo:
```javascript
const person = {
    firstName: "John",
    lastName : "Doe",
    id       : 5566,
    getThis : function() {
      return this;
    }
};

console.log('this in object method', person.getThis());
```
Veremos que _this_ ya no se refiere al objeto en sí:

![Result of calling this within an object method](https://www.freecodecamp.org/news/content/images/2023/01/image-368.png)

Result of calling _this_ within an object method

Y con esto, podemos usar _this_ para acceder a otras propiedades y métodos desde el mismo objeto:
```javascript
const person = {
    firstName: "John",
    lastName : "Doe",
    id       : 5566,
    getFullName : function() {
      return this.name + ' ' + this.lastName;
    }
};

console.log('this in object method', person.getFullName());
```
## _Cómo llamar a this en una función_

Sí llamamos a thisdentro de una función como en el siguiente ejemplo:
```javascript
function test() {
    console.log('this in a function', this);
}

test()
```
_this_ ahora se referirá nuevamente al objeto de la ventana general, y obtendremos esto en nuestra consola: _[object Window]_.

## _Sintaxis_
La palabra clave "this" se escribe simplemente como "this" en JavaScript.

## _Ejemplos_
```javascript
const persona = {
  nombre: 'Juan',
  saludar: function() {
    console.log(`¡Hola, mi nombre es ${this.nombre}!`);
  }
}

persona.saludar(); // Salida: ¡Hola, mi nombre es Juan!
```

## _Buenas prácticas_
- Es recomendable utilizar la palabra clave "this" en métodos de objetos para referenciar a las propiedades del objeto en el que se está trabajando.
- Evitar usar "this" en arrow functions, ya que estas no crean su propio contexto y "this" se referirá al contexto superior, lo cual podría generar errores.

## _Por qué se utiliza_
La palabra clave "this" se utiliza para acceder a las propiedades de un objeto desde dentro de ese mismo objeto, permitiendo una referencia directa a sus valores. Esto hace que el código sea más legible y fácil de mantener, al evitar repeticiones innecesarias de nombres de variables o propiedades.

En resumen, "this" en JavaScript es una palabra clave fundamental que permite acceder y manipular las propiedades de un objeto desde dentro del mismo, facilitando la escritura de código orientado a objetos y mejorando la legibilidad de nuestro código.