
# Introducción

La clase más sencilla que se puede crear en Python es la siguiente:


```python
class First:
    pass
```

Una vez que se tiene la clase definida, se crea objeto utilizando la siguiente línea de código:



```python
a = First()

```

Para definir el la clase con su constructor quedaría de la siguiente forma:
  



```python
class First:
    def __init__(self):
        print('Constructor ejecutado')
```

Al crear una nueva instancia de la clase, es decir un nuevo objeto, se imprime el mensaje:


```python
f=First()

```

    Constructor ejecutado
    

# Ejemplo de instanciación de objeto

En este ejemplo se defina una clase que llamamos Duck 'pato', a dicho pato se le puede definir 2 acciones o funciones -métodos- que puede realizar cualquier pato tales como: decir quak o caminar -walk-


```python
class Duck:
    def quack(self):
        print('Quaaack!')

    def walk(self):
        print('Walks like a duck.')
```

Al final, puede crearse una instancia de pato llamado donald. Para que donald pueda decir quack y caminar.


```python
# Nace un pato llamado donald
donald = Duck()
# Donald dice quack y camina
donald.quack()
donald.walk()
```

    Quaaack!
    Walks like a duck.
    

Por otro lado se puede modificar la clase Duck para agregarse más funcionalidades, como ejemplo definirle un nombre en el momento de la creación.


```python
class Duck:
    def __init__(self, nombre):
        self.duck_nombre = nombre
        
    def quack(self):
        print('Quaaack!')

    def walk(self):
        print('Walks like a duck.')
```


```python
# Nace un pato llamado donald
donald = Duck('donald')
# Donald dice quack y camina
donald.quack()
donald.walk()
print('Cual es tu nombre?', donald.duck_nombre)
```

    Quaaack!
    Walks like a duck.
    Cual es tu nombre? donald
    
