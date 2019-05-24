
<h1>Slicing Arrays</h1>

Los numpy arrays comparte la misma habilidad de seleccionar un fragmento de los datos con algún criterio.

Si aún la biblioteca no ha sido importante, la podemos agregar.


```python
import numpy as np
```

Creamos un numpy array


```python
my_vector = np.array ([-17, -4, 0, 2, 21, 37, 105])
```


```python
my_vector
```




    array([-17,  -4,   0,   2,  21,  37, 105])



Podemos consulta un elemento en particular por medio de su índice


```python
my_vector[0] 
```




    -17



Se puede reemplazar una posición en particular por un valor en específico.


```python
my_vector[0] = -102
```


```python
my_vector
```




    array([-102,   -4,    0,    2,   21,   37,  105])




```python
my_vector[-3]

```




    21



No se puede acceder a elementos que no existen. Lo siguiente da un error.


```python
my_vector[305]
```


    ---------------------------------------------------------------------------

    IndexError                                Traceback (most recent call last)

    <ipython-input-10-0e6798d45069> in <module>()
    ----> 1 my_vector[305]
    

    IndexError: index 305 is out of bounds for axis 0 with size 7


Se puede consulta su tamaño


```python
my_vector.size
```




    7



<h2>Two Dimensional Arrays</h2>

Se puede crear arreglos más grandes y con más dimensiones

 Primero creando un arreglo de 35 elementos pero se le puede reconfigurar su forma


```python
my_array= np.arange(35)
my_array.shape = (7,5)
my_array
```




    array([[ 0,  1,  2,  3,  4],
           [ 5,  6,  7,  8,  9],
           [10, 11, 12, 13, 14],
           [15, 16, 17, 18, 19],
           [20, 21, 22, 23, 24],
           [25, 26, 27, 28, 29],
           [30, 31, 32, 33, 34]])



Consultando la fila de índice 2


```python
my_array[2]
```




    array([10, 11, 12, 13, 14])



Accediendo a la penúltima fila


```python
my_array[-2]
```




    array([25, 26, 27, 28, 29])



Accediendo al elmento de la fila 5 y la columna 2


```python
my_array[5,2]
```




    27




```python
row = 5
column = 2
my_array[row, column]
```




    27




```python
my_array[5][2]
```




    27



<h2>Three Dimensional Arrays</h2>

Mediante arreglos de 3 dimensiones, se puede replicar las anteriores operaciones.


```python
my_3D_array = np.arange(70)
my_3D_array.shape = (2, 7, 5)
my_3D_array
```




    array([[[ 0,  1,  2,  3,  4],
            [ 5,  6,  7,  8,  9],
            [10, 11, 12, 13, 14],
            [15, 16, 17, 18, 19],
            [20, 21, 22, 23, 24],
            [25, 26, 27, 28, 29],
            [30, 31, 32, 33, 34]],
    
           [[35, 36, 37, 38, 39],
            [40, 41, 42, 43, 44],
            [45, 46, 47, 48, 49],
            [50, 51, 52, 53, 54],
            [55, 56, 57, 58, 59],
            [60, 61, 62, 63, 64],
            [65, 66, 67, 68, 69]]])




```python
my_3D_array[1]
```




    array([[35, 36, 37, 38, 39],
           [40, 41, 42, 43, 44],
           [45, 46, 47, 48, 49],
           [50, 51, 52, 53, 54],
           [55, 56, 57, 58, 59],
           [60, 61, 62, 63, 64],
           [65, 66, 67, 68, 69]])




```python
my_3D_array[1,3]
```




    array([50, 51, 52, 53, 54])




```python
my_3D_array[1,3,2] =1111
```


```python
my_3D_array
```




    array([[[   0,    1,    2,    3,    4],
            [   5,    6,    7,    8,    9],
            [  10,   11,   12,   13,   14],
            [  15,   16,   17,   18,   19],
            [  20,   21,   22,   23,   24],
            [  25,   26,   27,   28,   29],
            [  30,   31,   32,   33,   34]],
    
           [[  35,   36,   37,   38,   39],
            [  40,   41,   42,   43,   44],
            [  45,   46,   47,   48,   49],
            [  50,   51, 1111,   53,   54],
            [  55,   56,   57,   58,   59],
            [  60,   61,   62,   63,   64],
            [  65,   66,   67,   68,   69]]])


