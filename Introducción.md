
## Mostrando un hola mundo puede ser mostrado de múltiples formas


```python
# Esto es un comentario

print('Hola Mundo')
```

    Hola Mundo
    

Podría mostrar el mismo mensaje pero usando 2 o más líneas de código. Mediante configurando el valor de terminación con un string ' ' en lugar del '\n' que trae prederterminado


```python
# Esto es un comentario
# Con el parámetro end como un string con un espacio
print('Hola', end= ' ')
print('Mundo')
```

    Hola Mundo
    

Utilizando el parámetro end = '\n' para forzar la creación de una nueva línea.


```python
# Esto es un comentario
# Con el parámetro end como '\n'
print('Hola', end= '\n')
print('Mundo')
```

    Hola
    Mundo
    

Por otro lado, se puede crear una expresión con 2 o más líneas utilizando en '\n' para insertar nueva línea.


```python
# Esto es un comentario
print('Hola\nMundo')
```

    Hola
    Mundo
    

## Secuencia de escape

| Escape | Descripción |
|--|--|
| \n | Nueva línea |
| \t | tabulador horizontal |
| \r | Retorno de carro |
| \b | Mover el cursor para atrás un espacio |
| \a | alerta. sonido de alarma|
| \\ | Backslash |
| \" | Impresión de comillas dobles |
| \' | Impresión de la comilla simple  |

Ejemplos:


```python
print('Esto es un mensaje \n Me muestra el funcionamineto de',
      'varios caracteres de \t escape \b. Me permite controlar la constitución de mensajes',
     'como la inserción de comillas simples \' o dobles \". ')
```

    Esto es un mensaje 
     Me muestra el funcionamineto de varios caracteres de 	 escape . Me permite controlar la constitución de mensajes como la inserción de comillas simples ' o dobles ". 
    

## Conceptos de memoria: básico

Supongamos que tenemos un dato que se desea almacenar en la memoria, para ello es útil que se utilice un nombre de variable para tener una referencia del dato si se desea utilizar a continuación.

Se puede utilizar el comando id() para consulta la ubicación del dato asignado a la variable dicha. Con ello se puede imprimir en pantalla para observar dicho valor.


```python
# Mi dato. Empezando con el valor del número 10
mi_variable = 10
print(id(mi_variable))
```

    1351886912
    

Si manipulamos dicho dato para obtener otro. Por ejemplo sumandole uno


```python
mi_variable = 10 + 1
print(id(mi_variable))
```

    1351886928
    

El valor del dato que tiene la variable 'mi_variable' es otro. En este caso 11. La ubicación del mismo ya otro. Por otro lado si retornamos al original valor. Se mostrará la ubicación original


```python
mi_variable = 10
print(id(mi_variable))
```

    1351886912
    

El comportamiento aqui es: Cada dato tiene una ubicación distinta en memoria, aunque estemos utilizando la misma variable.

Esto incluye aunque en apariencicia parece el mismo dato pero su tipo de dato es distinto. Por ejemplo, el número 10 y la palabra '10'


```python
mi_variable = 10
print('ubicación de memoria del número 10:',id(mi_variable))
mi_variable = '10'
print('ubicación de memoria de la palabra 10:',id(mi_variable))
```

    ubicación de memoria del número 10: 1351886912
    ubicación de memoria de la palabra 10: 88101280
    
