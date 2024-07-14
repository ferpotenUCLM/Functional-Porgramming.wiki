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

##FUNCIONES

+ Ejemplo: Uso en funciones 

![image](https://github.com/user-attachments/assets/7e125400-2165-43c3-9f1d-a43e74693352)


