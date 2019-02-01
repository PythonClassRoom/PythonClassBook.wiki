# Introducción


## Como verificar si todos los elementos de una colección están en una lista
### Aproximación mediante sets
`In [1]: l = ['a', 'b', 'c']`

`In [2]: set(['a', 'b']) <= set(l)`
`Out[2]: True`

`In [3]: set(['a', 'x']) <= set(l)`
`Out[3]: False`

### Mediante método all() y comprensión
`In [1]: l = ['a', 'b', 'c']`

`In [2]: all(x in l for x in ['a', 'b'])`
`Out[2]: True`

`In [3]: all(x in l for x in ['a', 'x'])`
`Out[3]: False`

### Mediante comprobación de subconjunto
`In [1]: set(['a', 'b']).issubset(['a', 'b', 'c'])`
`Out[2]: True`

### Mediante comprobación de superconjunto
`In [1]: l = ['a', 'b', 'c']`

`In [2]: set(l).issuperset(set(['a','b']))`
`Out[2]: True`

### Mediante método all() y comprensión
`In [1]: all(x in {'a', 'b', 'c'} for x in ['a', 'b'])`
`Out[1]: True`

### Mediante conjuntos por medio de {}
`In [1]: {'a', 'b'}.issubset({'a', 'b', 'c'})`
`Out[1]: True`


# Como verficar si una lista es una subsecuencia dentro de otra lista
`In [1]: v1 = ['s', 'h', 'e', 'e', 'p']`
   `...: v2 = ['s', 's', 'h']`

`In [2]: v1 = sorted(v1)`

`In [3]: v2 = sorted(v2)`

`In [4]: def is_subseq(v2, v1):`

       `         """Comprueba si v2 es una subsecuencia de v1."""`

       `         it = iter(v1)`

       `         return all(c in it for c in v2)`

`In [5]: is_subseq(v2, v1)`
`Out[5]: False`