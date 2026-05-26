# FASE 1: LOS CIMIENTOS DE LA INMUTABILIDAD

## Módulo 1.1: El fin de las Variables y el Triunfo de las Expresiones

Para entender Scala y la programación funcional, debemos destruir el primer vicio de la programación tradicional (Java, C, Python): **modificar cosas en memoria**.

### 1. La Intuición: El Pizarrón vs. El Libro Impreso

En la programación tradicional, la memoria de tu ordenador es como un **pizarrón**. Creas una variable, escribes un número, y si más tarde quieres cambiarlo, borras el pizarrón y escribes otro. Eso se llama **Mutabilidad**.

En Scala puro, la memoria es como un **Libro Impreso**. Una vez que escribes algo en una página, no puedes borrarlo. Si necesitas una versión modificada de esa información, no borras la página: **creas una página nueva con el cambio**. Eso se llama **Inmutabilidad**.

### 2. La Sintaxis Mínima: `val` vs `var`

En Scala existen dos palabras clave para declarar cosas:

* **`val` (Valor):** Es inmutable. Una vez asignado, jamás puede cambiar. Es una constante sagrada.
* **`var` (Variable):** Es mutable. Permite cambiar su valor (estilo tradicional).

**Regla de élite:** En este entrenamiento, **el uso de `var` está estrictamente prohibido**. Queremos entrenar a tu cerebro para resolver problemas complejos usando únicamente `val`.

Mira este código en Scala:

```scala
val edad = 24        // Correcto. Scala infiere que es un número entero (Int).
// edad = 25        // ¡ERROR DE COMPILACIÓN! No puedes reasignar un val.

var contador = 0    // Esto existe en Scala, pero NO lo usaremos.
contador = 1        // Compila, pero debilita el diseño funcional.

```

### 3. El Concepto Clave: Sentencias vs. Expresiones

Este es el secreto mejor guardado de Scala: **En Scala, casi todo es una Expresión**.

* **Sentencia (Statement):** Es una orden que le das a la máquina para que "haga algo" (un efecto secundario), pero no devuelve ningún valor. (Ejemplo en Java: un bucle `for` o un `if` tradicional).
* **Expresión (Expression):** Es una pieza de código que se evalúa y **devuelve un valor**.

En Scala, las estructuras de control como el `if-else` **no son órdenes, son expresiones que devuelven un valor**.

Mira la diferencia:

**En Java (Tradicional/Imperativo):**

```java
// El if no devuelve nada, solo modifica una variable externa
int resultado;
if (x > 10) {
    resultado = 100;
} else {
    resultado = 0;
}

```

**En Scala (Elegante/Funcional):**

```scala
// El if-else es una expresión que EVALÚA a un valor directamente
val x = 15
val resultado = if (x > 10) 100 else 0

```

¿Ves la magia? No necesitamos crear una variable vacía para luego modificarla dentro del `if`. El propio `if-else` nos escupe el resultado y lo guardamos directamente en nuestro `val inmutable`.

---

# TU PRIMER MICRO-RETO INTERACTIVO (Nivel 0)

Para comprobar que hemos asentado este primer cimiento, quiero que resuelvas el siguiente dilema mental. No necesitas herramientas de código, solo tu razonamiento.

Imagina que tenemos este código en Scala (nota cómo usamos un `if` dentro de otro, ya que son expresiones):

```scala
val puntuacion = 85

val calificacion = if (puntuacion >= 90) {
  "Matrícula de Honor"
} else {
  if (puntuacion >= 50) "Aprobado" else "Suspenso"
}

```

**Tus preguntas a responder:**

1. ¿Cuál será el valor final exacto guardado dentro de la constante `calificacion`?
2. Si intentáramos escribir justo debajo la línea `puntuacion = 95`, ¿qué pasaría y por qué?
3. Explicado con tus propias palabras: ¿Por qué este enfoque de usar `if-else` como expresiones nos ayuda a evitar el uso de variables mutables (`var`)?

**Tómate tu tiempo. Respóndeme a estas tres preguntas y, en base a tu respuesta, daremos el siguiente paso de la Fase 1.**                                        
```
1.                                                                                                                                                                                   val puntuacion: Int = 85
val calificacion: String = Aprobado
me sorprende que  no necesitemos introducir el tipo si no que pueda inferirlo.                             
2. no puedo modificar el valor de val a 95 porque es inmutable                                                             
3. el uso de if else nos permite la asignación de una forma ciertamente "dinámica" rule-based de un valor en una variable inmutable val
```

¡Excelente! Has respondido con una precisión del 100%. Has captado perfectamente la esencia del pensamiento funcional.

Antes de dar el siguiente paso, déjame celebrar y refinar dos cosas brillantes que has mencionado:

1. **Sobre la Inferencia de Tipos ("que pueda inferirlo"):** Esta es una de las grandes fortalezas de Scala. A diferencia de Python o JavaScript (que averiguan el tipo *mientras el programa se ejecuta*, lo cual puede causar errores catastróficos en producción), **Scala es un lenguaje de tipado estricto y estático**. El compilador de Scala es extremadamente inteligente: analiza el lado derecho de la ecuación (`85` es un entero, `"Aprobado"` es un texto) y "deduce" el tipo *en tiempo de compilación*. Tienes la seguridad de un lenguaje síncrono y ultra-seguro como Java, pero con la limpieza visual de un lenguaje dinámico.
2. **Sobre el `if-else` ("asignación dinámica basada en reglas"):** Definición perfecta. En el mundo funcional, en lugar de "cambiar el valor de una variable según las condiciones", **evaluamos las condiciones para producir el valor final directo**.

---

# Módulo 1.2: Bloques de Código como Expresiones y el Alcance (*Scope*)

Ahora que dominas las expresiones simples, subamos un peldaño. ¿Qué pasa si para calcular un valor inmutable necesitamos realizar varios pasos intermedios? En la programación imperativa crearías variables temporales fuera. En Scala, usamos **Bloques de Código `{}**`.

### 1. La Regla de Oro del Bloque `{}`

En Scala, un bloque de código delimitado por llaves `{ ... }` **es también una expresión**. Esto significa que todo el bloque se evalúa y devuelve un único valor.

> **Regla de élite:** El valor que devuelve un bloque de código es siempre **la última línea** del bloque.

Mira este ejemplo:

```scala
val areaCilindro = {
  val radio = 5.0
  val altura = 10.0
  val pi = 3.14159
  
  val areaBase = pi * radio * radio
  val areaLateral = 2 * pi * radio * altura
  
  areaBase + areaLateral // <--- ¡Última línea! Esto es lo que devuelve el bloque.
}

```

### 2. El Concepto de Alcance (*Scope*) o "Caja Negra"

Las constantes que creas *dentro* de las llaves (`radio`, `altura`, `areaBase`, etc.) son **locales** a ese bloque. Existen solo para cumplir el propósito de calcular la última línea.

Una vez que el bloque se cierra, esas variables intermedias se destruyen. Tu programa principal no se "ensucia" con nombres de variables temporales que solo usaste una vez. El bloque actúa como una **caja negra** higiénica e inmutable.

---

# TU SEGUNDO MICRO-RETO INTERACTIVO (Nivel 1)

Vamos a entrelazar lo que aprendiste en el módulo anterior (`if-else`) con lo que acabas de aprender (`bloques de código`).

Analiza detenidamente el siguiente fragmento de código:

```scala
val esClienteVIP = true
val costeSuscripcionBase = 50

val facturaFinal = if (esClienteVIP) {
  val descuento = 15
  val regaloBienvenida = 5
  costeSuscripcionBase - descuento + regaloBienvenida
} else {
  val impuesto = 10
  costeSuscripcionBase + impuesto
}

```

**Tus preguntas a responder:**

1. ¿Cuál es el valor final exacto que se guardará en la constante `facturaFinal`?
2. Si inmediatamente debajo de ese código intentamos escribir la línea: `val miDescuento = descuento`, ¿qué crees que dirá el compilador de Scala y por qué?
3. ¿Qué tipo de datos crees que ha inferido el compilador para la constante `facturaFinal` (¿un número entero `Int`, un texto `String`, un decimal `Double`)?

**Tómate tu tiempo para digerirlo, analiza las líneas y envíame tus respuestas.**
                                                                                 
```1.                                                                                                                                                          val esClienteVIP: Boolean = true
val costeSuscripcionBase: Int = 50
val facturaFinal: Int = 40                                                                                                                                                   2. error porque fuera de los "{" , "}"  no existe descuento :                   
    scala> val esClienteVIP = true
     | val costeSuscripcionBase = 50
     | 
     | val facturaFinal = if (esClienteVIP) {
     |   val descuento = 15
     |   val regaloBienvenida = 5
     |   costeSuscripcionBase - descuento + regaloBienvenida
     | } else {
     |   val impuesto = 10
     |   costeSuscripcionBase + impuesto
     | } val miDescuento = descuento
-- Error: ----------------------------------------------------------------------
11 |} val miDescuento = descuento
   |  ^^^
   |  end of statement expected but 'val' found                                                                                              3. Se infieren a Int porque no hay decimales si hubiera decimales e hubiera inferido el tipo double o si texto el String el compilador es lo suficientemente listo para saber eso.


```


Analicemos brevemente un detalle técnico crucial de tu prueba:
Cuando viste el error `end of statement expected but 'val' found`, se debe a que pusiste `val miDescuento` en la misma línea justo al cerrar la llave (`} val miDescuento`). Si lo hubieras puesto en la línea de abajo, el compilador te habría dado el error de alcance puro: `not found: value descuento`. Pero la conclusión a la que has llegado es 100% correcta: **lo que pasa dentro de las llaves, se queda dentro de las llaves**.

---

# Módulo 1.3: Funciones Puras — Expresiones con Nombre

Ya dominas los valores (`val`), las expresiones condicionadas (`if-else`) y los bloques aislados (`{}`). El siguiente paso natural es: ¿Cómo reutilizamos un bloque de código sin tener que copiarlo y pegarlo? La respuesta son las **Funciones**.

### 1. La Intuición Matemática y el Símbolo `=`

En la programación tradicional, una función es "un subprograma que ejecuta una lista de instrucciones".
En programación funcional, una función es exactamente igual que en las matemáticas: **un mapeo que transforma un valor de entrada en un valor de salida**.

Por eso, la sintaxis de Scala para definir funciones usa el símbolo del igual (`=`):

```scala
def duplicar(x: Int): Int = x * 2

```

Piénsalo así: la función `duplicar(x)` **es igual a** la expresión `x * 2`. Cuando el ordenador vea `duplicar(5)`, simplemente lo reemplazará por `5 * 2`.

### 2. Anatomía de una Función en Scala

Miremos la estructura con lupa:

* `def`: Palabra clave para decirle a Scala "voy a definir una función".
* `duplicar`: El nombre de la función.
* `(x: Int)`: Los parámetros de entrada. **Aquí sí es obligatorio poner el tipo de datos**. El compilador necesita saber qué le vas a meter para asegurarse de que nadie intente "duplicar" un texto o un cliente VIP por error.
* `: Int` (después de los paréntesis): El tipo de datos que la función **devuelve**. (Aunque Scala a veces puede inferirlo, como buena práctica de ingeniería siempre lo escribiremos explícitamente para que nuestro código sea auto-documentado).
* `=`: Conecta la firma de la función con su cuerpo.
* `x * 2`: El cuerpo de la función (la expresión que se evalúa).

### 3. La Regla de Élite: Prohibido usar `return`

En Scala, **nunca se usa la palabra clave `return**`.
¿Por qué? Porque como una función es simplemente una expresión, **devuelve automáticamente el resultado de la última línea que se evalúa**. Añadir un `return` rompe la filosofía matemática del lenguaje y puede causar comportamientos inesperados en estructuras avanzadas.

Mira cómo podemos meter un bloque entero dentro de una función:

```scala
def calcularPrecioConImpuesto(precioBase: Double): Double = {
  val tasaImpuesto = 0.21
  precioBase * (1 + tasaImpuesto) // <--- Última línea, se devuelve automáticamente
}

```

---

# TU TERCER MICRO-RETO INTERACTIVO (Nivel 1.5)

Vamos a crear tu primera función combinando el `if-else` del Módulo 1.1 con las funciones que acabamos de ver.

Tu tarea es diseñar una función llamada `calcularValorAbsoluto`. En matemáticas, el valor absoluto de un número es su distancia al cero (básicamente, si el número es positivo se queda igual, y si es negativo se le cambia el signo para que sea positivo).

**Aquí tienes la plantilla inicial:**

```scala
def calcularValorAbsoluto(numero: Int): Int = {
  // Tu código va aquí
  if (???) ??? else ???
}

```

**Tus tareas y preguntas:**

1. Completa los signos de interrogación (`???`) para que la función devuelva el valor absoluto de forma puramente funcional (recuerda: sin usar variables, ni `return`, solo la expresión `if-else`).
2. Si ejecutamos `calcularValorAbsoluto(-7)`, cuéntame el viaje que hace el número dentro de tu función y cuál es el resultado final.
3. ¿Por qué crees que el compilador nos obliga a poner obligatoriamente el tipo en el parámetro de entrada `(numero: Int)` pero en cambio dentro del cuerpo de la función puede inferir los tipos de las operaciones?


```scala
def calcularValorAbsoluto(numero: Int): Int =
  if (numero < 0) -numero else numero

```


¡Impecable! Tu código es limpio, directo y 100% funcional. Has capturado a la perfección la esencia del lenguaje: sin variables auxiliares, sin `return` y usando el `if-else` como lo que es, una expresión matemática.

---

## El Viaje del `-7` y el Secreto del Compilador

### 1. El viaje del `-7`

Cuando ejecutas `calcularValorAbsoluto(-7)`, ocurre lo siguiente:

1. El valor `-7` se introduce en la "caja" llamada `numero`.
2. Se evalúa la condición del `if`: ¿Es `-7 < 0`? **Sí (True)**.
3. Al ser verdadero, el flujo se va directo a la primera rama: `-numero`.
4. El compilador calcula `-(-7)`, lo cual por aritmética básica se transforma en `7`.
5. Como es la última (y única) línea evaluada, la función "escupe" un `7` hacia afuera.

### 2. ¿Por qué las entradas llevan tipo obligatorio y el cuerpo no?

Este es un principio de diseño de lenguajes de programación clave (y te servirá mucho para cuando veas la teoría de Compiladores):

* **La Firma es el Contrato (Frontera):** Scala exige que definas el tipo en `(numero: Int)` porque ese parámetro es la frontera con el mundo exterior. El compilador necesita proteger la función. Si alguien intenta pasarle un texto (`"hola"`), el compilador frena el programa *antes* de que entre a la función.
* **El Cuerpo es Territorio Seguro (Interior):** Una vez que el compilador sabe con 100% de certeza que `numero` es un `Int`, ya no necesita que le ayudes dentro de las llaves `{}`. Sabe que si a un `Int` le restas algo, o lo comparas con `0`, el resultado seguirá siendo un `Int` o un `Boolean`. Va deduciendo los tipos en cadena automáticamente.

---

## Módulo 1.4: Introducción a las Colecciones Inmutables — La `List`

Ya sabemos procesar datos individuales (enteros, booleanos). Pero los exámenes de la universidad no van de procesar un solo número; van de procesar **grandes volúmenes de datos**. Para ello, la estructura reina en la programación funcional es la **`List` (Lista)**.

### 1. La Intuición: Una Cadena de Eslabones Inmutables

Olvídate de los *Arrays* tradicionales de Java o C. Un Array es un bloque de memoria donde puedes cambiar los elementos de dentro.

Una `List` en Scala es una **lista enlazada inmutable**. Imagínala como una cadena de eslabones donde cada eslabón conoce su valor y apunta al siguiente.

Si creamos una lista:

```scala
val enteros = List(10, 20, 30)

```

Esta lista jamás podrá cambiar. No existe un `enteros.add(40)` ni un `enteros[0] = 99`. Es sagrada.

### 2. Operaciones Básicas de Supervivencia con Listas

Para empezar a jugar con ellas, necesitas conocer sus tres propiedades fundamentales:

* **`.head` (Cabeza):** Te da el **primer** elemento de la lista.
* **`.tail` (Cola):** Te da **una nueva lista** con todo lo demás, excluyendo el primer elemento.
* **`.isEmpty` (¿Está vacía?):** Te devuelve `true` si la lista no tiene elementos, o `false` si tiene algo.

Mira este ejemplo con atención:

```scala
val lista = List(1, 2, 3)

val cabeza = lista.head  // Devuelve el número: 1
val cola   = lista.tail  // Devuelve una NUEVA lista: List(2, 3)

```

> **Aviso de élite:** Nota que `lista.tail` **no ha modificado** la lista original. `lista` sigue valiendo `List(1, 2, 3)`. Lo que ha hecho es crearte una vista/referencia nueva a partir del segundo elemento. ¡Inmutabilidad pura!

---

# TU CUARTO MICRO-RETO INTERACTIVO (Nivel 2)

Vamos a combinar todo lo que has aprendido hoy: `val`, `if-else` como expresiones, `bloques de código {}`, `funciones` y las propiedades de las `List` (`head` y `tail`).

Quiero que diseñes una función llamada `obtenerSegundoElemento`. Esta función va a recibir una lista de números enteros y debe devolver el segundo elemento de esa lista.

**Aquí tienes la plantilla para rellenar:**

```scala
def obtenerSegundoElemento(miLista: List[Int]): Int = {
  // Tu magia va aquí. 
  // Pista: Usa .tail para descartar el primero, y luego extrae la cabeza de lo que quede.
  ???

```

**Tus tareas y preguntas:**

1. Completa el código de la función (reemplaza los `???`). Intenta que sea una sola línea limpia.
2. Si invocamos tu función pasándole una lista vacía como `List()`, ¿qué crees que pasará en el ordenador y por qué? (Trata de intuir el peligro).

**Escribe tu propuesta. Estamos empezando a conectar los cables de la lógica compleja.**

```val lista = List(1, 2, 3)
def obtenerSegundoElemento(miLista: List[Int]): Int = {

miLista.tail
val cabeza = miLista.head
cabeza
}

val lista: List[Int] = List(1, 2, 3)
def obtenerSegundoElemento(miLista: List[Int]): Int
val res0: Int = 1

¿ QUE HA PASADO ?
                           
obtenerSegundoElemento(lista) 2. si pasamos una lista vacía posiblemente no podremos separar la colo o la  cabeza porque básicamente no hay nada . procedo a probarlo : scala> val lista1 = List()
val lista1: List[Nothing] = List()
                                                                                           
scala> obtenerSegundoElemento(lista1)
java.lang.UnsupportedOperationException: tail of empty list
  at scala.collection.immutable.Nil$.tail(List.scala:665)
  at scala.collection.immutable.Nil$.tail(List.scala:662)
  at rs$line$1$.obtenerSegundoElemento(rs$line$1:4)
  ... 32 elided
 exactamente
```
¡Brillante! Tu experimento en la REPL demuestra que tienes el instinto correcto: **probar los límites del código antes de que lo haga el profesor**. Tu intuición sobre la lista vacía es 100% correcta. Al no haber elementos, no existe ni cabeza ni cola, y el sistema colapsa lanzando un `UnsupportedOperationException`. En el mundo de la programación funcional de élite, provocar un *crash* (una excepción) se considera un fallo de diseño.

Sin embargo, has caído en una **trampa sutil de la inmutabilidad** dentro de tu función. Si ejecutas tu función con la lista original `List(1, 2, 3)`, ¡sorpresa! No te va a devolver el `2` (el segundo elemento), sino el `1` (el primer elemento).

Vamos a analizar tu código con lupa de cirujano para entender por qué y cómo corregirlo de forma elegante.

---

## 1. El Diagnóstico del Bug Oculto

Miremos tu bloque de código línea a línea:

```scala
def obtenerSegundoElemento(miLista: List[Int]): Int = {
  miLista.tail              // Línea 1: Calculas la cola, pero ¡NO LA GUARDAS EN NINGÚN SITIO!
  val cabeza = miLista.head // Línea 2: Extraes la cabeza de la lista ORIGINAL.
  cabeza                    // Línea 3: Devuelves esa cabeza.
}

```

### ¿Por qué devolvió `1` en lugar de `2`?

Porque **`miLista.tail` no modifica la lista**. Como `miLista` es inmutable, la línea `miLista.tail` genera una nueva lista interna `List(2, 3)`, pero como no la asignaste a ningún `val`, Scala la descarta inmediatamente.

Cuando pasas a la siguiente línea (`val cabeza = miLista.head`), la variable `miLista` sigue siendo la lista completa original `List(1, 2, 3)`. Por lo tanto, su cabeza es `1`.

### La Solución Idiomática en una Sola Línea

Para obtener el segundo elemento, debes encadenar las operaciones de forma fluida: queremos **la cabeza de la cola**.

```scala
def obtenerSegundoElemento(miLista: List[Int]): Int = {
  miLista.tail.head // Primero extrae la cola (List(2,3)) y de esa cola, toma su cabeza (2)
}

```

---

## Módulo 1.5: El Peligro de las Funciones Parciales

El error que viste en tu REPL (`UnsupportedOperationException`) ocurre porque `.head` y `.tail` son lo que las matemáticas llaman **Funciones Parciales**. Son funciones que no están definidas para todos los valores posibles de entrada (en este caso, no funcionan si la entrada es una lista vacía `List()`).

En los exámenes de la URJC, el uso directo de `.head` y `.tail` suele estar **penalizado** o directamente prohibido si existe el riesgo de recibir estructuras vacías. El profesor busca que uses la herramienta reina de Scala para abrir listas de forma segura: **El Pattern Matching (Control de Patrones)**.

---

## Módulo 1.6: Tu Introducción al Pattern Matching

El *Pattern Matching* es como un `if-else` supervitaminado que no solo comprueba condiciones, sino que **desestructura** los datos. Es como un escáner de rayos X para listas.

Una lista en Scala solo puede tener dos formas reales en el universo:

1. `Nil`: Es el nombre oficial en Scala para la **Lista Vacía**.
2. `cabeza :: cola`: Una lista que tiene al menos un elemento (la `cabeza`) unido (`::`) al resto de la lista (la `cola`).

Mira cómo reescribimos una función defensiva que saluda al primer elemento si existe, o avisa si está vacía:

```scala
def inspeccionarLista(miLista: List[Int]): String = {
  miLista match {
    case Nil => "¡La lista está completamente vacía!"
    case cabeza :: cola => s"La cabeza es $cabeza y la cola contiene $cola"
  }
}

```

¿Ves la magia? El operador `::` (llamado *Cons*) separa la lista dinámicamente en dos variables nuevas (`cabeza` y `cola`) que solo existen dentro de esa rama del caso. ¡Y lo mejor es que es 100% seguro! Jamás lanzará una excepción.

---

# TU QUINTO MICRO-RETO INTERACTIVO (Nivel 2.5)

Vamos a subir el nivel. Quiero que diseñes una función llamada `obtenerSegundoSeguro`. Esta función debe intentar obtener el segundo elemento utilizando *Pattern Matching*.

Para solucionar el problema de "qué devolver si la lista no tiene un segundo elemento", vamos a devolver un número ficticio como `-1` en caso de error (más adelante aprenderemos una forma mucho mejor llamada `Option`, pero vayamos paso a paso).

**Tu objetivo es rellenar los patrones (`case`):**

```scala
def obtenerSegundoSeguro(miLista: List[Int]): Int = {
  miLista match {
    // Caso 1: La lista está vacía (Nil) -> no hay segundo elemento.
    case Nil => -1
    
    // Caso 2: La lista tiene exactamente un elemento (ej: List(5), que es 5 :: Nil) -> tampoco hay segundo.
    case cabeza :: Nil => -1
    
    // Caso 3: La lista tiene una cabeza, luego un segundo elemento, y luego el resto de la cola.
    // Pista: Puedes anidar patrones como: cabeza :: segundoElemento :: resto
    case cabeza :: segundo :: resto => ??? 
  }
}

```

**Tus tareas:**

1. Completa el código sustituyendo el `???`.
2. Prueba tu función en tu REPL con tres casos distintos: `List()`, `List(10)` y `List(10, 20, 30)`.
3. Dime qué valores te devuelve para cada uno y si logramos evitar que el programa se rompa (sin excepciones).

**Poco a poco estamos tocando la sintaxis real que verás en el 90% de los exámenes. ¡A por ello!**
```scala
def obtenerSegundoSeguro(miLista: List[Int]): Int = {
  miLista match {
    // Caso 1: La lista está vacía (Nil) -> no hay segundo elemento.
    case Nil => -1
    
    // Caso 2: La lista tiene exactamente un elemento (ej: List(5), que es 5 :: Nil) -> tampoco hay segundo.
    case cabeza :: Nil => -1
    
    // Caso 3: La lista tiene una cabeza, luego un segundo elemento, y luego el resto de la cola.
    // Pista: Puedes anidar patrones como: cabeza :: segundoElemento :: resto
    case cabeza :: segundo :: resto =>  
    print(s"La cabeza es $cabeza , segundo es $segundo y la cola contiene $resto")
    segundo
  }
}
```
```scala> val lista = List(1, 2, 3)
val lista: List[Int] = List(1, 2, 3)
                                                                                         
scala> obtenerSegundoSeguro(lista)
La cabeza es 1 , segundo es 2 y la cola contiene List(3)val res0: Int = 2
 ``` 


