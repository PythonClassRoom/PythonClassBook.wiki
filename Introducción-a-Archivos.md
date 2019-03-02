
Python dispone una estructura de datos específica para trabajar con ficheros: el stream como flujo de información entre la aplicación, el sistema de archivos y el sistema de memoria.

Comprende 4 operaciones básicas como la apertura, creación, lectura y escritura de datos

Para la apertura se tiene el comando open. Tiene como argumentos la ruta del archivo, el modo.

Básicamente hay 2 tipos de archivos: texto y binarios.


```python
# Por defecto el modo es de lectura: r
f = open('data.txt')
```

El paquete path es recomendado para aumentar la compatibilidad entre sistemas a la hora de componer rutas de archivos. Por ejemplo, en Windows es común fijar la ruta como c:\directorio\mi_archivo.txt pero en linux sería similar a /home/usuario/directorio/mi_archivo.txt


```python
from os import path
ruta_archivo = path.join('directorio', 'archivo.txt')
```


```python

archivo = open(ruta_archivo)
contenido = archivo.read()
archivo.close()
contenido
```




    'mis datos'



## Escritura

Una forma de escribir archivo puede ser de la siguiente forma


```python
# Se abre el archivo para escritura con el modo 'w'
archivo = open('texto.txt', 'w')
# se escriben algunas líneas
archivo.write('primera linea\n')
archivo.write('segunda linea\n')
# Y se cierra el archivo para que el sistema actulice la información en disco
archivo.close()
```

Se Recomienda usar contexto 'with' para administrar los archivos de mejor manera. el contexto para el método open permite gestionar la apertura y el cierra automáticamente para evitar especificarlo explícitamente.


```python
with open('data.txt', 'w') as f:
    f.write('Hello\n')
```


```python
%ls data.txt
```

     Volume in drive C is OS
     Volume Serial Number is D69D-F564
    
     Directory of C:\Users\ecsa
    
    02/28/2019  07:31 AM                 7 data.txt
                   1 File(s)              7 bytes
                   0 Dir(s)  80,039,895,040 bytes free
    


```python
% echo data.txt
```

    data.txt
    

Igualmente la lectura se puede hacer con la misma estrategia.

## Lectura


```python
with open('data.txt', 'r') as f:
    text = f.read()
```

Se creó una variable 'text' con el contenido del archivo


```python
text
```




    'Hello\n'



## Escritura de varias líneas


```python
with open('mas_datos.txt', 'a') as f:
    f.writelines(['primera linea\n', 'segunda linea\n'])
```


```python
with open('mas_datos.txt', 'r') as f:
    text = f.read()
    text
```


```python
text
```




    'primera linea\nsegunda linea\nprimera linea\nsegunda linea\nprimera linea\nsegunda linea\nprimera linea\nsegunda linea\n'



Para leer todas las líneas al mismo tiempo


```python
with open('mas_datos.txt', 'r') as f:
    text = f.readlines()
    text
```


```python
text
```




    ['primera linea\n',
     'segunda linea\n',
     'primera linea\n',
     'segunda linea\n',
     'primera linea\n',
     'segunda linea\n',
     'primera linea\n',
     'segunda linea\n']



## Serialización

Para el transporte de datos a través de una red o crear una copia exacta de un objecto.

Por ejemplo se crea una clase personalizada y un objecto de la misma


```python
# ejemplo creación de una clase
class Alumno:
    def __init__(self, nombre_completo, titulo, edad):
        self.apellidos = nombre_completo['apellidos']
        self.nombre = nombre_completo['nombre']
        self.titulacion = titulo
        self.edad = edad
        
    def __repr__(self):
        return repr([self.nombre, self.apellidos, self.titulacion])
```


```python
nombre_completo = {'apellidos': 'Salas Chaverri', 'nombre': 'Erick'}
alumno = Alumno(nombre_completo, 'ing', 18)
```


```python
alumno
```




    ['Erick', 'Salas Chaverri', 'ing']



Se intenta serializar para condensar dicho objecto en forma de archivo


```python
import pickle

with open('alumno.pickle', 'wb') as f:
    # Pickle the 'data' dictionary using the highest protocol available.
    pickle.dump(alumno, f, pickle.HIGHEST_PROTOCOL)
```

Para el proceso inverso: la deserialización se invoca al método load()


```python
with open('alumno.pickle', 'rb') as f:
    # Pickle the 'data' dictionary using the highest protocol available.
    mi_alumno = pickle.load(f)
```


```python
mi_alumno
```




    ['Erick', 'Salas Chaverri', 'ing']



## Archivos CSV

Se importa el modulo de csv


```python
import csv
```


```python
with open('archivo_csv.csv') as f:
    reader = csv.reader(f)
    for i in reader:
        print(i)
```

    ['maria', 'salas', 'derecho', '22']
    ['jose', 'lopez', 'doctor', '34']
    ['carlos', 'arias', 'maestro', '44']
    

### escritura


```python
with open('otro_archivo_csv.csv', 'w') as f:
    writer = csv.writer(f, delimiter='$')
    empleados = [
        ['juan', 'perez', 'medico', 21],
        ['pepe', 'alfaro', 'abogado', 31],
    ]
    for i in empleados: 
        writer.writerow(i)
```
