# Introducción

Para poder crear cadenas de caracteres se puede delimitar texto entre comillas simples o dobles.


`'mensaje, esto es un mensaje'`

Es posible crear una variable para tener referencia o simplemente para **_almanenarlo_ **para usarlo luego

`mi_cadena = 'mensaje, esto es un mensaje'`

Existen múltiples funciones o formas para manipular strings según el objetivo que se busca, por ejemplo:

1. capitalize
Permite cambiar a mayúscula la primera letra de la cadena.

`'mensaje, esto es un mensaje'.capitalize()`

`'Mensaje, esto es un mensaje'`
1. center

Permite centrar el texto dentro de un tamaño, permite usar un padding char para rellenar con algún caracter.

`'mensaje, esto es un mensaje'.center(50, '*')`

`'***********mensaje, esto es un mensaje************'`

1. count

Permite contar el número de ocurrencias de un carater en especifico

`'mensaje, esto es un mensaje'.count('a')`

`2`

Adicionalmente permite definir los límites inferior y superior para hacer las busquedas.

` 'mensaje, esto es un mensaje'.count('e', 4, 10)`

`2`

1. decode
1. encode
1. endswith
1. expandtabs
1. find
1. format
1. index
1. isalnum
1. isalpha
1. isdigit
1. islower
1. isspace
1. istitle
1. isupper
1. join
1. ljust
1. lower
1. lstrip
1. partition
1. replace
1. rfind
1. rindex
1. rjust
1. rpartition
1. rsplit
1. rstrip
1. split
1. splitlines
1. startswith
1. strip
1. swapcase
1. title
1. translate
1. upper
1. zfill