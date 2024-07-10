# Valores de verdad Haskell 

Valores de verdad

Contenidos

+ 1 Igualdad y otras comparaciones

+ 2 Valores booleanos
+ 2.1 Introducción a los tipos

+ 3 Operadores infijos

+ 4 Operaciones booleanas

+ 5 Guardas
+ 5.1 Where y guardas

+ 6 Notas

## 1. Igualdad y otras comparaciones
En el último capítulo, usamos el signo igual para definir variables y funciones en Haskell como en el siguiente código:

r = 5

Eso significa que la evaluación del programa reemplaza todas las ocurrencias de r con 5 (dentro del alcance de la definición). De manera similar, la evaluación del código
f x = x + 3
reemplaza todas las ocurrencias de f seguido de un número (argumento de f) con ese número más tres.


Prelude> 2 + 3 == 5 

True 

GHCi devuelve "True" porque 2 + 3 es igual a 5.

+ ¿Qué sucede si usamos una ecuación que no es verdadera?

 Prelude> 7 + 3 == 5 False 

Bien y coherente. 

A continuación, usaremos nuestras propias funciones en estas pruebas. 
Probemos la función f que mencionamos al principio del capítulo: 

Prelude> let f x = x + 3 

Prelude> f 2 == 5 
True 

Esto funciona como se esperaba porque f 2 se evalúa como 2 + 3. 

También podemos comparar dos valores numéricos para ver cuál es mayor. Haskell proporciona una serie de pruebas, incluyendo: < (menor que), > (mayor que), <= (menor o igual que) y >= (mayor o igual que).

Estas pruebas funcionan de manera similar a == (igual a). 

Por ejemplo, podríamos usar < junto con la función de área del módulo anterior para ver si un círculo de cierto radio tendría un área menor que algún valor.

Prelude> let area r = pi * r ^ 2 

Prelude> area 5 < 50 False


## 2. Valores Booleanos

Con mayúscula.

True ,False.

### 2.1 Introducción a tipos

Prelude> True == True

True

Prelude> True == False

False

![image](https://github.com/ferpotenUCLM/Functional-Porgramming/assets/115221495/eae07b0f-ea08-43bb-8cdc-fc96092f8d2d)

No podemos comparar un número con un no-número , numero con booleano que no es un número.

Los valores tienen tipos que definen lo que podemos hacer o no hacer.

En general, los tipos proporcionan un gran poder porque regulan el comportamiento de los valores con reglas que tienen sentido, facilitando la escritura de programas que funcionen correctamente. Volveremos al tema de los tipos muchas veces, ya que son muy importantes para Haskell.

## 3 Operadores infijos

Una prueba de igualdad como 2 == 2 es una expresión al igual que 2 + 2; se evalúa a un valor de manera muy similar.
'==' toma dos argumentos .

La notación puede ser cambiada metiendo el operador entre paréntesis:

![image](https://github.com/ferpotenUCLM/Functional-Porgramming/assets/115221495/b14c51e1-bc81-4b61-b87f-d1518b9a8e22)

Las cosas tangibles en Haskell son valores o funciones.

## 4 Operaciones booleanas

### (&&) Puerta AND and o Conjunción

Prelude> (3 < 8) && (False == False)

True


Prelude> (&&) (6 <= 5) (1 == 1) 

False

### (||) Puerta OR o Disyunción

Prelude> (2 + 2 == 5) || (2 > 0)

True

Prelude> (||) (18 == 17) (9 >= 11)

False

### not PUERTA NOT O NEGACIÓN

Prelude> not (5 * 2 == 10)

False

+ El not también se puede escribir como el símbolo (/=)

x /= y = not (x == y)

Tenga en cuenta que podemos escribir operadores infix incluso al definirlos. Incluso se pueden crear operadores completamente nuevos a partir de símbolos ASCII (lo que significa principalmente los símbolos comunes utilizados en un teclado).

![image](https://github.com/ferpotenUCLM/Functional-Porgramming/assets/115221495/f4e0be48-068a-43a2-b289-2468750b5ca1)


+ Recordamos al final operadores son funciones/funcionan igual que funciones.

## 5 Guardas / Guards

Los programas de Haskell a menudo utilizan operadores booleanos en una sintaxis conveniente y abreviada. Cuando la misma lógica se escribe en estilos alternativos, llamamos a esto azúcar sintáctico porque endulza el código desde la perspectiva humana. Comenzaremos con guardas, una característica que depende de los valores booleanos y nos permite escribir funciones simples pero poderosas.

+ Ejemplo implementación de la función de valor absoluto : (Valor siempre positivo)

![image](https://github.com/ferpotenUCLM/Functional-Porgramming/assets/115221495/cbe2fc93-3859-4412-86a3-ac76fb008fc2)

EN HASKELL :

![image](https://github.com/ferpotenUCLM/Functional-Porgramming/assets/115221495/53115f7d-18cf-4917-bdad-e87c7ea6a602)

donde para usar:

![image](https://github.com/ferpotenUCLM/Functional-Porgramming/assets/115221495/f1587cfa-bfa1-46c4-ae93-aed249f4cd85)

### OTHERWISE

No hay magia sintáctica detrás de lo contrario. Se define junto con las variables y funciones predeterminadas de Haskell simplemente como:

otherwise = True

Esta definición convierte lo contrario en un guardia de captura general. Dado que la evaluación de los predicados del guardia es secuencial, el predicado de lo contrario solo se alcanzará si ninguno de los casos anteriores se evalúa como Verdadero (¡así que asegúrate de colocar siempre lo contrario como el último guardia!). En general, es una buena idea proporcionar siempre un guardia de lo contrario, porque se producirá un error de tiempo de ejecución bastante feo si ninguno de los predicados es verdadero para alguna entrada.

En palabras llanas sirve para control de errores también similar al default de un switch de otros lenguajes de programación .

### 5.1 WHERE y GUARDAS

ejemplo:


    numOfRealSolutions a b c
        | discriminante > 0  = 2
        | discriminante == 0 = 1
        | otherwise = 0
            where
            discriminante = b^2 - 4*a*c


Definición Matemática :

![image](https://github.com/ferpotenUCLM/Functional-Porgramming/assets/115221495/7a328e96-8b1d-40a1-8141-350e20db999b)



## 6 Notas

