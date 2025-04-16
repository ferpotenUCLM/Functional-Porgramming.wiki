En este apartado se introducirá prolog como lenguaje de programación y el concepto de la programación funcional.
Uno de los que tenemos que tener en cuenta para resolver estos problemas es el uso de principio de inducción matemático , ejemplos como la demostración por inducción son populares. 

https://es.wikipedia.org/wiki/Inducci%C3%B3n_matem%C3%A1tica#:~:text=En%20matem%C3%A1ticas%2C%20la%20inducci%C3%B3n%20es%20un%20razonamiento%20que,la%20inducci%C3%B3n%20matem%C3%A1tica%20consiste%20en%20el%20siguiente%20razonamiento%3A

## Principio de Inducción Matemático :

Quiero demostrar si la proposición P es cierta para todos los elementos de un conjunto S.

El conjunto S tiene que ser ordenable.

n0,n1,n2,.....,n siendo n0 < n1 < n2 < ..... < n Para todo n que pertenece a S.

1) P tiene que ser cierta para n0
        P(N0)

2) Para todos los elementos mayores que N0 :

-Si la propiedad P es verdad para N-1 también lo será para N.
        P(N-1) ----> P(N)


Mi primer programa prolog : nos dirá si un numero es natural o no .
Definición de numeros naturales :    https://es.wikipedia.org/wiki/N%C3%BAmero_natural
N = 1,2,3,4,5,6, ...... (no tomamos el 0) [conjunto de números naturales]

Afirmamos que el primero , el numero 1 es natural (1ra  regla de la inducción):
>  natural(1).

Si natural(n-1) -> natural(n). Si natural de n-1 es natural entonces n también lo va a ser.
las variables en prolog comienzan por una mayúscula.
 
En matemáticas, una variable es un símbolo que se utiliza para representar un valor desconocido, cambiante o 
que puede variar dentro de un conjunto dado. Normalmente se representan con letras.
Una variable en Prolog cuando se le asigna un valor , este nunca cambia hasta que termina el ámbito de variable.

Después de un punto en un predicado la variable aunque escrita sea la misma en realidad será otra totalmente diferente :
EJEMPLO :
#Teorema 1,
Sea X pertenece a N,X <0,... .
#Teorema 2
Sea X pertenece a N,N<5,... .
Aunque en ambos X son totalmente diferentes .

Ámbito de las variables en Prolog hasta el punto "." o final de linea.
Una de las ventajas es que podemos centrarnos en una linea y esa linea tendrá que ser verdad ignorando las demás .
La Implicación lógica : a ---> b se define como "b:-a" en prolog.
ejemplo : hace_sol -> ire_playa se escribe como ire_playa :- hace_sol.

El símbolo "," es la conjunción.

>  natural(N) :- N > 1 , N2 is N-1,natural(N2).

Para N mayores que 1 , si N2 es N-1 tenemos que natural(N2) ---> natural(N)      natural(N):-natural(N2).

Guardaremos nuestros programas prolog con la extensión ".pl".

Programa prolog para saber si un numero es natural o no:

>  natural(1). 


>  natural(N) :- N > 1 , N2 is N+ -1,natural(N2).


En prolog nuestros programas serán predicados y nuestras preguntas consultas.
En prolog podemos tener predicados ya definidos , como por ejemplo : number(1).

>  natural(1). 


>  natural(N) :- number(N),N > 1 , N2 is N-1,natural(N2).

RECOREDEMOS : antecedente -----> consecuente se escribe en prolog como consecuente:-antecedente.

Proceso de pensamiento en prolog: natural(5) ? -> natural(4) ? -> natural(3) ? -> natural(2) ? -> natural(1).
natural(1) es verdadero por si mismo entonces ya el resto se van haciendo verdaderos por el principio de inducción.

En PROLOG tenemos una Hipótesis del mundo cerrado : Todo lo que no se defina es falso.

## Listas en Prolog

Las listas en prolog se definen con una cabeza y una cola :
El primer elemento es la cabeza de una lista , el remanente será la cola de la lista.

ejemplo:

La lista [WATER , WIND , SNOW , CLOUD] tiene de cabeza: WATER Y cola: [WIND , SNOW , CLOUD].

Las listas se pueden representar a su vez como un árbol , ejemplo :
 
![image](https://github.com/user-attachments/assets/c5cc32f7-67df-44b0-86a5-d49559126000)

En este caso podemos ver como al romper la lista la cabeza va cambiando hasta finalmente llegar a la lista vacía : 
 
[WATER , WIND , SNOW , CLOUD] cabeza: WATER cola: [WIND , SNOW , CLOUD].

[WIND , SNOW , CLOUD] cabeza: WIND cola: [SNOW , CLOUD]. 

[SNOW , CLOUD] cabeza: SNOW cola: [CLOUD].

[CLOUD] cabeza: CLOUD cola: [].

[a,b,c] = [a |[b,c]] = [a,b|[c]] = [a,b,c|[]]

La lista es una estructura de datos que está o vacía o consiste de dos partes : 

Una cabeza o una cola . La cola es una lista en si misma .

Ejemplo para comprobar si un objeto es un elemento de una lista : 

member(X,L)

Donde X es un objeto y L es una lista.

El objetivo member(X,L) es verdad si ocurre X en L.

ejemplos :   

 member(b,[a,b,c]) >>> true member(b,[a,[b,c]) >>> false member([b,c],[a,[b,c]]) >>> true

Principio de Inducción : 

P(n0) verdad para n0 entonces P(n-1) -> P(n) será verdad para los mayores de n0.

member(_,[]).
member(X,[T|L]) :- member(X,L).


Predicado para ver el numero de elementos de una lista predicado num_elem(Lista,Numero) :  

Aplicaremos el principio de inducción : 

1) P tiene que ser cierta para n0
        P(N0)

2) Para todos los elementos mayores que N0 :

-Si la propiedad P es verdad para N-1 también lo será para N.
        P(N-1) ----> P(N)

Para el primero, entonces ¿Cual es nuestro P(N0)? La lista más pequeña ¿Cual es la lista más pequeña?

La lista vacía [] 

Para la segunda regla si num_elem(Lista, ) :- num_elem(Lista-1, ). se debe de cumplir. Existirá una relación entre las variables más que una entrada y salida. ¿Como quito uno a la lista?

   num_elem([],0)

Una vez definida la primera regla del principio de inducción ,en la regla 2 buscamos la relación 
tipo P(N-1) ----> P(N) definiéndose esta mediante N2 como : 

   num_elem([Cab|Resto],N2):- num_elem(Resto,N), N2 is N+1.

![image](https://github.com/user-attachments/assets/b02520b8-2737-4e55-908e-a3ee13fbdc63)
![image](https://github.com/user-attachments/assets/e2a5ead3-8dd6-4b19-93cb-6032f657264f)




