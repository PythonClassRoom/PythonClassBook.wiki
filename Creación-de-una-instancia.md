
# Creación de una instancia

## Ejemplo de objectos del tipo animal


```python
class Animal:
    def __init__(self, e, a):
        self.especie = e
        self.edad = a

    def correr(self):
        print('Soy un {}. '
              'Estoy corriendo'.format(self.especie))

    def crecer(self, edad=0):
        if (self.edad + edad) > 14:
            self.vivo = False

        else:
            self.edad += edad
            self.vivo = True
```

Se instancia un perro


```python
perro = Animal('perro', 3)
```

Para obtener algunos atributos


```python
print("hola soy un {} "
      "tengo {} años".format(perro.especie,
                        perro.edad))
```

    hola soy un perro tengo 3 años
    

Se puede ejecutar algunas funciones


```python
perro.crecer(10)
```


```python
print("hola soy un {} "
      "tengo {} años".format(perro.especie,
                        perro.edad))
```

    hola soy un perro tengo 13 años
    


```python
perro.crecer(2)
```

Adicionalmente se puede consultar atributos


```python
if perro.vivo:
    print("hola soy un {} "
          "tengo {} años".format(perro.especie,
                            perro.edad))
else:
    print('...Me morí... RIP')
```

    ...Me morí... RIP
    
