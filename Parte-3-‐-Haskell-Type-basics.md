En programación, los tipos se utilizan para agrupar valores similares en categorías. En Haskell, el sistema de tipos es una forma eficaz de reducir el número de errores en el código.


Usando :type o su abreviación :t

El operador :: se traduce por "es de tipo". Por ejemplo, si calculo :type True, me dice True :: Bool, que se puede leer como True es de tipo Bool.

Prelude> :type True

True :: Bool

Prelude> :type False

False :: Bool

Prelude> :t (3 < 5)

(3 < 5) :: Bool

:type revela que los valores de verdad en Haskell son de tipo , como se ilustra anteriormente para los dos valores posibles, y , así como para una expresión de muestra que se evaluará como uno de ellos. 

## Caracteres y cadenas

Ahora probemos algo nuevo. Los caracteres literales se introducen entre comillas simples. Por ejemplo, esta es la letra H: :t

+ Ejemplo: Uso del comando :type en GHCi en un carácter literal

Prelude> :t 'H'

'H' :: Char

![image](https://github.com/user-attachments/assets/ec82eecd-595d-4dd2-a7e6-9228ce2770e4)

### Ejercicios
1. Intente usar :type en el valor literal "H" (observe las comillas dobles). ¿Lo que sucede? ¿Por qué?


2. Intente usar :type en el valor literal 'Hello World' (observe las comillas simples). ¿Lo que sucede? ¿Por qué?


![image](https://github.com/user-attachments/assets/4404d767-855f-4a20-8300-e98df08bce43)

' ' - para caracteres

" " - para cadenas/strings

Por cierto, Haskell permite sinónimos de tipos, que funcionan de forma muy parecida a los sinónimos en los lenguajes humanos (palabras que significan lo mismo). 

En Haskell, los sinónimos de tipos son nombres alternativos para tipos. Por ejemplo, String se define como sinónimo de [Char], por lo que podemos sustituir libremente uno por otro. Por lo tanto, decir:

"Hola mundo" :: String

También es perfectamente válido y, en muchos casos, mucho más legible. De aquí en adelante nos referiremos principalmente a los valores de texto como String , en lugar de [Char].´

![image](https://github.com/user-attachments/assets/c64c8ce1-70fe-4cac-8ee9-1a600dda06c7)

## FUNCIONES

+ Ejemplo: Uso en funciones 

![image](https://github.com/user-attachments/assets/7e125400-2165-43c3-9f1d-a43e74693352)

![image](https://github.com/user-attachments/assets/f79a2559-c819-4024-a458-f7f4eb31a9a3)

+ Importante:  Cuando Num a => a parte izquierda es una restricción , si numerico de a entonces a.


![image](https://github.com/user-attachments/assets/faf95dc5-efd0-45ad-852c-e3842a786e48)

## PARSING INT <-> CHAR (& VICEVERSA)
+ Para convertir de Enteros a Caracteres y viceversa se usan chr y ord :


chr :: Int  -> Char

ord :: Char -> Int

![image](https://github.com/user-attachments/assets/0c6394be-0df3-4c81-b5ce-d2372fb75398)

## FUNCIONES DE MÁS DE UN ARGUMENTO

![image](https://github.com/user-attachments/assets/403a8f8a-9778-4c58-b026-3940b90407e2)

En este caso por ejemplo 2 argumentos p y q entonces  (*1)  Bool -> Bool (recuerda currificación vista antes)

Las operaciones booleanas como el uso del or o el and no cambian el tipo del resultado también bool, entonces :
 
num.args bools - > Bool 

(*1) - > Bool

Porque el resultado sigue siendo un bool.


Entonces:

Bool -> Bool -> Bool


xor :: Bool -> Bool -> Bool


## EJERCICIOS


![image](https://github.com/user-attachments/assets/982120dc-ff96-440d-b339-ec316943ad5e)

![image](https://github.com/user-attachments/assets/f58f0bd3-f126-4619-b1c1-72dc1d1b6f85)

![image](https://github.com/user-attachments/assets/7ca85db4-64b9-4fb3-aa28-612db53299c9)

![image](https://github.com/user-attachments/assets/2c8ff065-719c-4691-84ef-8da12be90bc9)

![image](https://github.com/user-attachments/assets/f65788db-c12b-41c8-a351-bd21ec4166d0)

![image](https://github.com/user-attachments/assets/2ad4d7ad-d6e3-45c6-b64d-b2fd5c4988d0)



ejemplo:


    numOfRealSolutions a b c
        | discriminante > 0  = 2
        | discriminante == 0 = 1
        | otherwise = 0
            where
            discriminante = b^2 - 4*a*c




