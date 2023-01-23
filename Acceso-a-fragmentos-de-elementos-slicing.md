
Acceso a elemetos de una coleccion: slicing

Suponga que se tiene una colección por ejemplo un string


```python
my_string = 'hola a todos'
```

Este string tiene una longitud de 12


```python
len(my_string)
```




    12




```python
# Todos los elementos
my_string[:]
```




    'hola a todos'



Los primeros 3 elementos


```python
my_string[:3]
```




    'hol'



Todos excepto los últimos 3


```python
my_string[:-3]
```




    'hola a to'



Los últimos 3 elementos


```python
my_string[-3:]
```




    'dos'



Todos los elementos pares


```python
my_string[::2]
```




    'hl  oo'



Todos los elementos impares


```python
my_string[1::2]
```




    'oaatds'



Todos los elementos en reversa


```python
my_string[::-1]
```




    'sodot a aloh'



En reversa pero de 2 en 2


```python
my_string[::-2]
```




    'sdtaao'



Del anteatepenúltimo a penúltimo


```python
my_string[-4:-1]
```




    'odo'


