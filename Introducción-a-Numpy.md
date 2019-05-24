
<h1>Create NumPy arrays using Python's "array like" data types</h1>


Para poder utilizar  la biblioteca numpy, basta con importarla


```python
import numpy as np
```

Un arreglo del tipo numpy puede crearse basado en una simple lista

En este caso, una lista de enteros


```python
my_list = [-17, 0, 4, 5, 9]
my_array_from_list = np.array(my_list)
my_array_from_list
```




    array([-17,   0,   4,   5,   9])



Ya que el array del tipo numpy ha sido creada, se puede utilizar para las diversas operaciones matematicas. Por ejemplo la operaciÃ³n por constante.


```python
my_array_from_list * 10
```




    array([-170,    0,   40,   50,   90])


