
# Ejemplo decorador

El decodador permite agregar un comportamiento o caracteristicas a la llamada de las funciones

Ocupamos de la biblioteca time para el caso del ejemplo

```python
import time
```

Para este ejemplo se define una función de cualquier nombre, en este caso elapsed_time que a su vez tiene una lógica interna con el funcionamineto adicional


```python
def elapsed_time(f):
    def wrapper():
        t1 = time.time()
        f()
        t2 = time.time()
        print(f'Elapsed time: {(t2 - t1) * 1000} ms')
    return wrapper
```

Para decorar cualquier función se nombra junto a la @ para decorar la función de nuestro ejemplo big_sum


```python
@elapsed_time
def big_sum():
    num_list = []
    for num in (range(0, 1000000)):
        num_list.append(num)
    print(f'Big sum: {sum(num_list)}')
```

Llamamos a la función big_sum, antes de su ejecución se toman muestras del tiempo del sistema a su vez en el momento de finalización. El resultante es permitir medir el tiempo de ejecución de la función.

```python
big_sum()
```

    Big sum: 499999500000
    Elapsed time: 202.50558853149414 ms
    
