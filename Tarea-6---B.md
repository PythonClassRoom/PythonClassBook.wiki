# Preguntas comunes de Python

Responder las preguntas de manera directa utilizando ejemplos.

1. Cuáles son las diferencias en la lista y la tupla?

1. Cómo se puede usar expresiones if else en una sóloa línea, comúnmente llamadas operaraciones ternarias

1. Para que sirve dir() y help()?

1. Que son diccionarios?


1. Que son *args y **kwargs ? Como se usan?

1. Qué son índices negativos?

1. Como se puede order aleatoriamente -o desordenar- una lista? 

1. Como se puede ordenar una lista ?

1. Explique o justifique los resultados de A0,A1,A2,A3,A4,A5,A6 ?

A0 = dict(zip(('a','b','c','d','e'),(1,2,3,4,5)))


A1 = range(10)

A2 = sorted([i for i in A1 if i in A0])


A3 = sorted([A0[s] for s in A0])

A4 = [i for i in A1 if i in A3]

A5 = {i:i*i for i in A1}

A6 = [[i,i*i] for i in A1]

print(A0,A1,A2,A3,A4,A5,A6)

1. Cómo se pueden generar números aleatorios? enteros y decimales

1. Qué es pickling y unpickling?

1. Para que sirve la función map, lambda y filter?

1. Qué es list comprehension, set comprehension y dict comprehension?
