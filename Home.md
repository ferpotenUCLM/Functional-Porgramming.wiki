# REPOSITORIO BASADO EN EL ESTUDIO DE : https://en.wikibooks.org/wiki/Haskell
# MOTIVACION

Ou-vrier de li-ttérature po-tentielle (1960)
![image](https://github.com/ferpotenUCLM/Functional-Porgramming/assets/115221495/c563d732-f34c-416f-af3f-93e77c16c0bf)


Palabras con restricciones 
Bolas de nieve
Lipogramas
Palíndromos
Litertura en grafo
Co-rimas
...

Se aplicó a diferentes disciplinas :

Oulipopo --> policiaco

Oumupopo --> música

Oupeinpo --> pintura

OUcinépo --> cine

Oucuipo  --> cocina

¿ Ouprogpo ?

Diseña un programa para X con estas restricciones:

 + No puedes usar bucles

 + Todas las funciones tienen un solo único parámetro

 + Cada funcion consta de una sola expresión 

 + No hay efectos secundarios

 + Una vez se asigna un valor a un identificador, no se puede modificar.

 + Las operaciones sobre estructuras de datos son no destructivas 
 
 + El orden de ejecución no importa 
 
 + Tipado estático


 + Operaciones sobre estructuras de datos no destructivas significa que si por ejemplo le meto un elemento a una lista, tengo un lista con un elemento , la vieja aún no la he destruido , tendré ambas versiones de la lista.

# BASE MATEMÁTICA DE HASKELL

 + lambda-cálculo

![image](https://github.com/ferpotenUCLM/Functional-Porgramming/assets/115221495/a9fac14d-8c5a-4629-be3a-243b6d33871c)

Una función anónima es una función que no tiene nombre.

 + teoría de categorías

# Comandos GHCi

+ :load - cargar archivos .hs
+ :reload - recargar archivos
+ :quit - salir
+ :cd - cambiar de directorio

# Comentarios 

+ Single line: -- Comentario
+ Multiple line : {- Comentario -}

# Variables
Una variable no puede tomar dos valores ejemplo:

r = 2.0
r = 4.0

No se puede hacer.
La mayoria de programas no usan variables iniciadas a un valor.

r = r + 1

No incrementa r crea una funcion recursiva llamada r.
CÓDIGO INMUTABLE

Si lo hubieramos declarado antes , funciones recursivas .

Como para las variables el valor no cmabia para cualquier programa las podemos declarar
en cualquier orden , ejemplo :

y = x * 2           x = 3
x =  2              y = x * 2 

En Haskell no hay nocion de que variable se declaro primero (en este caso x o y), obviamente usar
la variable "y" requiere de un valor en x , pero no importa hasta que necesites un valor numerico
especifico. LENGUAJE TIPO VAGO (hasta que no llame a y no funciona)

# Funciones
Para el ejemplo anterior obviamente no apetece que estemos cambiando las variables cada dos por tres 
por código inmutable ejemplo :

 r = 5                                r2 = 3  
 area = pi * r ^ 2                    area2 = pi * r2 ^ 2


Se aplica los mismo de : 

r = 2.0
r = 4.0

por ello se declaran los dos tipos de variables r y r2.

Una funcion toma un parametro/valor argumento y da un resultado - //Como en mates.
Nos permite no duplicar código.


area r = pi * r ^ 2 ejemplo usando un argumento de entrada.

SINTAXIS : nombre_funcion parametro = ...definición...

Es como declarar expresiones pero poniendo *argumentos antes del igual*.

Como llamamos a estas funciones desde la linea de comandos :  
ghci> area 5     ghci> area 6

A(r) = PI * r ^ 2  ejemplo evaluacion matemática

USO DE PARENTESIS:
ghci> area 5 * 3   diferente de ghci> area (5 * 3) 

En la primera se hace el área de 5 y el resultado se multiplica por 3 en cambio en el otro
se hace el área de 15 .

+  EN HASKELL LAS FUNCIONES TOMAN PRECEDENCIA SOBRE LOS DEMAS OPERADORES COMO + , * . 

Evaluación de Expresiones:

ghci> area 5

=>    { replace the left-hand side  area r = ...  by the right-hand side  ... = pi * r^2 }
   pi * 5 ^ 2
=>    { replace  pi  by its numerical value }
   3.141592653589793 * 5 ^ 2
=>    { apply exponentiation (^) }
   3.141592653589793 * 25
=>    { apply multiplication (*) }
   78.53981633974483

OTRAS FUNCIONES : 

double x    = 2 * x
quadruple x = double (double x)
square x    = x * x
half   x    = x / 2

# EJERCICIOS : 

1) Explain how GHCi evaluates quadruple 5.
2) Define a function that subtracts 12 from half its argument.

## EJERCICIO 1:
ghci> quadruple 5

=>    { replace the left-hand side  quadruple x = ...  
	by the right-hand side  ... = double (double x) }

   =>    { replace the left-hand side  double x = ...  
	by the right-hand side  ... = 2 * (double x) }

      =>    { replace the left-hand side  double x = ...
	by the right-hand side  ... = 2 * x }


=>    { replace  x  by its numerical value }
         2 * 5   -> final value 10
=>    { apply sustitution, replace (double x) with 10 }
         2 * 10   -> final value 20
=>    { apply sustitution, replace double(double x) with 20}
      quadruple 5 = 20 .

## EJERCICIO 2:

quita12 x = (x / 2) - 12

ghci > quita12 26              
1.0

# MULTIPLES PARAMETROS

areaTriangle b h = (b * h) / 2


![image](https://github.com/ferpotenUCLM/Functional-Porgramming/assets/115221495/996dd1a8-109b-4898-a845-090fd83330f2)

Multiples parametros separados por espacios

Argumentos siempre se pasan en el orden dado. Por ejemplo:

minus x y = x - y

ghci> minus 10 5
5

ghci> minus 5 10
-5

# OTROS EJERCICIOS
1)Escribe una función para calcular el volumen de una caja. 
2)Calcular el volumen de una piramide.

El volumen de un cubo viene dado por la multiplicacion de su 
altura*anchura*profundidad como iguales en cubo , entonces i^3.

EXPR.MATEMÁTICA V = I x I x I o V = I ^ 3

vcaja x y z = x * y * z
vcubo x = x ^ 3

![image](https://github.com/ferpotenUCLM/Functional-Porgramming/assets/115221495/cdd9ba92-a7a4-4b33-9a08-542e9ae3ae39)

Volumen de una pirámide:

vPiramide = ( Area_de_la_base * Altura ) / 3

![image](https://github.com/ferpotenUCLM/Functional-Porgramming/assets/115221495/826a9927-01f1-4d8b-946f-706eeb274402)


# TEST DE IVOKCION FUNCIONES 

ejemplos:

vCaja 5 5 error   (vCaja 5 5) 5 correcto  (vCaja 5 5) error 

prueba = (vCaja 5 5)
prueba 10                  correcto

# USO DE VARIABLES LOCALES

Ejemplo ejercicio formula de Heron :

La formula de Heron sirve para calcular el area de un triangulo en funcion de la longitud de sus 3 lados a,b,c , siendo s el semiperimetro del triangulo : s = 1/2 (a+b+c) de area A es 

A = sqrt(s*(s-a)*(s-b)*(s-c)).

![image](https://github.com/ferpotenUCLM/Functional-Porgramming/assets/115221495/5dc515f0-aaff-4fda-918a-c37b90995c7a)

En este caso por ejemplo seria:

heron a b c = sqrt (s * (s - a) * (s - b) * (s - c))
    where
    s = (a + b + c) / 2 

funciona    

Where sive para declarar variables locales con expresiones intermedias que hacen falta para evaluar una función .

heron a b c = sqrt (s * (s - a) * (s - b) * (s - c))
s = (a + b + c) / 2 -- a, b, and c are not defined here

no funcionaria 

Gracias a usar where no tendríamos que escribir la expresion de
s cada vez que usamos esta.

--ejemplo encapsulado
heron a b c = sqrt (formula)
   where
    formula = s * (s - a) * (s - b) * (s - c)
    s = (a + b + c) / 2 

En este último ejemplo podemos ver como podemos declara las diferentes partes de las formulas .
where y las definiciones locales estan indentadas 4 espacios para diferencialas de las subsecuentes.

areaTriangleTrig  a b c = c * height / 2   -- use trigonometry
    where
    cosa   = (b ^ 2 + c ^ 2 - a ^ 2) / (2 * b * c)
    sina   = sqrt (1 - cosa ^ 2)
    height = b * sina

areaTriangleHeron a b c = result           -- use Heron's formula
    where
    result = sqrt (s * (s - a) * (s - b) * (s - c))
    s      = (a + b + c) / 2

en estos ejemplos se respeta la indentación si no daria un error.    
4 espacios con where siempre.

# SCOPE
En el siguiente ejemplo vemos como declarar la variable previa r a 0 
no afecta a lo siguiente :

Prelude> let r = 0
Prelude> let area r = pi * r ^ 2
Prelude> area 5
78.53981633974483

Esto es porque son rs diferentes, la variable solo sirve dentro de su resultado.

# Haskell/Tablas de Verdad

El símbolo igual '=' es asignación, mientras el símbolo '==' es comparación.

ejemplos :

Prelude> 2 + 3 == 5
True

Prelude> 7 + 3 == 5
False

+Acoredemonos de uso de let para definir funciones dentro del Prelude.

Prelude> let f x = x + 3
Prelude> f 2 == 5
True

Prelude> let f x = x + 3
Prelude> f 2 == 4
False

Los símbolos < (menor que), > (mayor que), <= (menor o igual que) y >= (mayor o igual que) funcionan de la misma manera.

Prelude> let area r = pi * r ^ 2

Prelude> area 5 < 50

False


