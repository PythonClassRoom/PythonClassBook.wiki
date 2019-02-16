
## Estructuras de datos

### sets o conjuntos

Python incluye un tipo de datos para conjuntos o sets. Un set es una colección no ordenada que contiene elementos no repetidos. Es empleado para comprobación de duplicados o operaciones matemáticas de conjuntos como: union, intersección y diferencia.

Las llaves o la operación set() puede ser utlizada para crear conjuntos.


```python
# Conjunto vacio
conjunto_vacio = set()
conjunto_vacio
```




    set()




```python
basket = {'apple', 'orange', 'apple', 'pear', 'orange', 'banana'}
basket
```




    {'apple', 'banana', 'orange', 'pear'}




```python
# Comprobación de membresia
'orange' in basket 
```




    True




```python
'crabgrass' in basket
```




    False




```python
# Obtención de conjuntos de letras basado en palabras
a = set('abracadabra')
b = set('alacazam')
a
```




    {'a', 'b', 'c', 'd', 'r'}




```python
# Letras en a pero no en b
a - b
```




    {'b', 'd', 'r'}




```python
# letras en a o en b o en ambos
a | b
```




    {'a', 'b', 'c', 'd', 'l', 'm', 'r', 'z'}




```python
# letras en a y en b
a & b
```




    {'a', 'c'}




```python
# Letras en a o en b pero no en ambos
a ^ b
```




    {'b', 'd', 'l', 'm', 'r', 'z'}




```python
# Se puede hacer set comprehensions
a = {x for x in 'abracadabra' if x not in 'abc'}
a
```




    {'d', 'r'}



## Diccionarios

Otro tipo de dato muy útil en el diccionario. Comúnmente llamado memoria asociativa. A diferencia de las secuencias que son accesadas por índices en el rango de números. Los diccionarios son accesados por llaves o keys. Las llaves puede ser de cualquier inmutable tipo. La mejor forma de tratar un diccionario como un conjunto de pares: llave : valor.


```python
# un diccionario vacio
a = {}
a
```




    {}




```python
# Creación de un diccionario
tel = {'jack': 4098, 'sape': 4139}
tel
```




    {'jack': 4098, 'sape': 4139}




```python
# Modificación de un valor
tel['guido'] = 4127
tel
```




    {'jack': 4098, 'sape': 4139, 'guido': 4127}




```python
# Acceso de un elemento por medio de una llave
tel['jack']
```




    4098




```python
# Borrado de un par llave: valor
del tel['sape']
tel
```




    {'jack': 4098, 'guido': 4127}




```python
# Creación de un nuevo par llave: valor
tel['irv'] = 4127
tel
```




    {'jack': 4098, 'guido': 4127, 'irv': 4127}




```python
# listar las llaves de un diccionario
list(tel)
```




    ['jack', 'guido', 'irv']




```python
sorted(tel)
```




    ['guido', 'irv', 'jack']




```python
# Consulta de una llave en específico
'guido' in tel
```




    True




```python
'jack' not in tel
```




    False




```python
# Otra forma de crear un diccionario
dict([('sape', 4139), ('guido', 4127), ('jack', 4098)])
```




    {'sape': 4139, 'guido': 4127, 'jack': 4098}




```python
# Por medio de dict comprehension
{x: x**2 for x in (2, 4, 6)}
```




    {2: 4, 4: 16, 6: 36}




```python
# POr medio de argumento de la función dict
dict(sape=4139, guido=4127, jack=4098)
```




    {'sape': 4139, 'guido': 4127, 'jack': 4098}




```python
# Borrar todos los elementos del diccionario
a = {'sape': 4139, 'guido': 4127, 'jack': 4098}
a.clear()
a
```




    {}




```python
# Obtiene una copia del diccionario
a = {'sape': 4139, 'guido': 4127, 'jack': 4098}
id(a)
```




    132333312




```python
b = a.copy()
id(b)
```




    7578608




```python
# crea un diccionario dado una secuencia de llaves
# vowels keys
keys = {'a', 'e', 'i', 'o', 'u' }

vowels = dict.fromkeys(keys)
vowels
```




    {'i': None, 'a': None, 'o': None, 'u': None, 'e': None}




```python
# utilizando valores
# vowels keys
keys = {'a', 'e', 'i', 'o', 'u' }
value = 'vowel'

vowels = dict.fromkeys(keys, value)
vowels
```




    {'i': 'vowel', 'a': 'vowel', 'o': 'vowel', 'u': 'vowel', 'e': 'vowel'}




```python
# Crear un diccionario basado un objeto mutable
# vowels keys
keys = {'a', 'e', 'i', 'o', 'u' }
value = [1]

vowels = dict.fromkeys(keys, value)
print(vowels)

# updating the value
value.append(2)
print(vowels)
```

    {'i': [1], 'a': [1], 'o': [1], 'u': [1], 'e': [1]}
    {'i': [1, 2], 'a': [1, 2], 'o': [1, 2], 'u': [1, 2], 'e': [1, 2]}
    

### Técnica de ciclos


```python
knights = {'gallahad': 'the pure', 'robin': 'the brave'}
for k, v in knights.items():
    print(k, v)
```

    gallahad the pure
    robin the brave
    


```python
# se puede obtener la secuencia con el índice de posición
for i, v in enumerate(['tic', 'tac', 'toe']):
    print(i, v)
```

    0 tic
    1 tac
    2 toe
    


```python
# Para iterar por 2 secuencias al mismo tiempo
# se pueden hacer parejas con la función zip()
questions = ['name', 'quest', 'favorite color']
answers = ['lancelot', 'the holy grail', 'blue']
for q, a in zip(questions, answers):
    print('What is your {0}?  It is {1}.'.format(q, a))
```

    What is your name?  It is lancelot.
    What is your quest?  It is the holy grail.
    What is your favorite color?  It is blue.
    
