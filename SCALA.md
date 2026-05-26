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
1.                                                                                                                                                                                   val puntuacion: Int = 85
val calificacion: String = Aprobado
me sorprende que  no necesitemos introducir el tipo si no que pueda inferirlo.                             2. no puedo modificar el valor de val a 95 porque es inmutable                                                             3. el uso de if else nos permite la asignación de una forma ciertamente "dinámica" rule-based de un valor en una variable inmutable val