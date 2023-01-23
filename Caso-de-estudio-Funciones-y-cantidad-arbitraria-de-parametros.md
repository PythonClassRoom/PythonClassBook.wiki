
## Ejercicio

Se tiene una coleccion de datos,


```python
# ('Carlos', 25252525, 'San Jose', 'carlos@gmail.com')
```


```python
# crear una funcion que imprima el nombre, llame al numero de telefono,
# envie carta a san jose y envie correo electronico
```


```python
# la funcion. envia_datos
```


```python
datos = ('Carlos', 25252525, 'San Jose', 'carlos@gmail.com', 10, 5,7,877,9,7,5,1)
```


```python
def envia_dato(nombre, telefono, lugar, email, *args):
    print(f'Hola soy {nombre}')
    print(f'...llamando al {telefono}')
    print(f'...enviado carta a {lugar}')
    print(f'...enviado email a {email}')
    print(f'...y todo lo demas {args}')
```


```python
envia_dato(*datos)
```

    Hola soy Carlos
    ...llamando al 25252525
    ...enviado carta a San Jose
    ...enviado email a carlos@gmail.com
    ...y todo lo demas (10, 5, 7, 877, 9, 7, 5, 1)
    


```python
# otra opcion
```


```python
def envia_dato_2(mis_datos):
    nombre, telefono, lugar, email , *args= mis_datos
    print(f'Hola soy {nombre}')
    print(f'...llamando al {telefono}')
    print(f'...enviado carta a {lugar}')
    print(f'...enviado email a {email}')
```


```python
envia_dato_2(datos)
```

    Hola soy Carlos
    ...llamando al 25252525
    ...enviado carta a San Jose
    ...enviado email a carlos@gmail.com
    
