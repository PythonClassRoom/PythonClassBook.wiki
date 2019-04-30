# Ejercicios sobre listas


# Tarea 3



## La fila en el hospital

Suponga que un hospital abre la atención de pacientes muy temprano.
Uno a uno personas van llegando al hospital.


Llega la primer persona y la secretaria apunta sus datos personas y la razón de la consulta.


```python
# Para definir la agenda del hospital
agenda_hospital = []
```


```python
persona = ('Juan', 'Mora', 100103111,65 , 81118811, 'dolor')
```


```python
# agregamos una persona
agenda_hospital.append(persona)
```


```python
# podemos revisar cual es el estatus de la agenda
print(agenda_hospital)
```

    [('Juan', 'Mora', 100103111, 65, 81118811, 'dolor')]
    


```python
# viene otra persona
persona = ('Ana', 'Jimenez', 32415116,50 , 46261266, 'consulta')
# agregamos otra persona
agenda_hospital.append(persona)
```


```python
# podemos revisar cual es el estatus de la agenda
print(agenda_hospital)
```

    [('Juan', 'Mora', 100103111, 65, 81118811, 'dolor'), ('Ana', 'Jimenez', 32415116, 50, 46261266, 'consulta')]
    


```python
# suponga que vienen 5 personas mas
persona =[('Sofia',   'Alfaro',   32415116,   36 , 51161161, 'consulta'),
          ('Carlos',  'Sanchez',  33411151,   15 , 41655161, 'dolor'),
          ('Felipe',  'Perez',    12243151,   42 , 65151111, 'documento'),
          ('Melissa', 'Alvarado', 734114144,  10 , 87421312, 'dolor'),
          ('Pedro',   'Castro',   4372124141, 2 ,  99313131, 'dolor'),]
```


```python
# Podemos agregar esas personas que vienen todos de una sola vez
agenda_hospital.extend(persona)
```


```python
print(agenda_hospital)
```

    [('Juan', 'Mora', 100103111, 65, 81118811, 'dolor'), ('Ana', 'Jimenez', 32415116, 50, 46261266, 'consulta'), ('Sofia', 'Alfaro', 32415116, 36, 51161161, 'consulta'), ('Carlos', 'Sanchez', 33411151, 15, 41655161, 'dolor'), ('Felipe', 'Perez', 12243151, 42, 65151111, 'documento'), ('Melissa', 'Alvarado', 734114144, 10, 87421312, 'dolor'), ('Pedro', 'Castro', 4372124141, 2, 99313131, 'dolor')]
    


```python
# notemos que la impresión en pantalla está un poco sucia... lo arreglamos
```


```python
for paciente in agenda_hospital:
    print(paciente)
```

    ('Juan', 'Mora', 100103111, 65, 81118811, 'dolor')
    ('Ana', 'Jimenez', 32415116, 50, 46261266, 'consulta')
    ('Sofia', 'Alfaro', 32415116, 36, 51161161, 'consulta')
    ('Carlos', 'Sanchez', 33411151, 15, 41655161, 'dolor')
    ('Felipe', 'Perez', 12243151, 42, 65151111, 'documento')
    ('Melissa', 'Alvarado', 734114144, 10, 87421312, 'dolor')
    ('Pedro', 'Castro', 4372124141, 2, 99313131, 'dolor')
    

## Primera pregunta

Cuantos pacientes llegaron en total?

## Segunda pregunta

Cuantas personas llegaron por dolor?

## Tercera pregunta

Suponga que se atienden con orden de prioridad por edad, empezando por el adulto mayor.
Ordene la lista desde el más adulto al más joven

## Cuarta Pregunta

Cuantos pacientes son mayores de edad? cuantos menores?

## Quinta Pregunta

Suponga que se atienden con orden de prioridad por gravedad de consulta, empezando por los que tienen dolor y luego por edad (mas viejo al joven), empezando por el adulto mayor. Ordene la lista empenzando por los que tienen mayor prioridad.

## Sexta pregunta

Suponga que los que tienen dolor mueren :( Como queda la lista de pacientes vivos por atender ordenados por orden de edad desde el joven al viejo.

# Segunda parte 

1. Escriba un programa que permita crear una lista de palabras. 
Para ello, el programa tiene que pedir un número y luego solicitar ese número de palabras para crear la lista. 
Por último, el programa tiene que escribir la lista.

Funcionamiento sugerido

* Dígame cuántas palabras tiene la lista: 3
* Dígame la palabra 1: Alberto
* Dígame la palabra 2: Benito
* Dígame la palabra 3: Carmen
* La lista creada es: ['Alberto', 'Benito', 'Carmen']
* Dígame cuántas palabras tiene la lista: 0
* ¡Imposible!


2. Escriba un programa que permita crear una lista de palabras y que, a continuación, pida una palabra y diga cuántas veces aparece esa palabra en la lista.

* Dígame cuántas palabras tiene la lista: 4
* Dígame la palabra 1: Carmen
* Dígame la palabra 2: Alberto
* Dígame la palabra 3: Benito
* Dígame la palabra 4: Carmen
* La lista creada es: ['Carmen', 'Alberto', 'Benito', 'Carmen']
* Dígame la palabra a buscar: Carmen
* La palabra 'Carmen' aparece 2 veces en la lista.
* Dígame cuántas palabras tiene la lista: 4
* Dígame la palabra 1: Carmen
* Dígame la palabra 2: Alberto
* Dígame la palabra 3: Benito
* Dígame la palabra 4: Carmen
* La lista creada es: ['Carmen', 'Alberto', 'Benito', 'Carmen']
* Dígame la palabra a buscar: Alberto
* La palabra 'Alberto' aparece una vez en la lista.
* Dígame cuántas palabras tiene la lista: 4
* Dígame la palabra 1: Carmen
* Dígame la palabra 2: Alberto
* Dígame la palabra 3: Benito
* Dígame la palabra 4: Carmen
* La lista creada es: ['Carmen', 'Alberto', 'Benito', 'Carmen']
* Dígame la palabra a buscar: David
* La palabra 'David' no aparece en la lista.


3. Escriba un programa que permita crear una lista de palabras y que, a continuación, pida dos palabras y sustituya la primera por la segunda en la lista.

* Dígame cuántas palabras tiene la lista: 4
* Dígame la palabra 1: Alberto
* Dígame la palabra 2: Carmen
* Dígame la palabra 3: Benito
* Dígame la palabra 4: Carmen
* La lista creada es: ['Alberto', 'Carmen', 'Benito', 'Carmen']
* Sustituir la palabra: Carmen
* por la palabra: David
* La lista es ahora: ['Alberto', 'David', 'Benito', 'David']



4. Escriba un programa que permita crear una lista de palabras y que, a continuación, pida una palabra y elimine esa palabra de la lista.

* Dígame cuántas palabras tiene la lista: 4
* Dígame la palabra 1: Alberto
* Dígame la palabra 2: Carmen
* Dígame la palabra 3: Carmen
* Dígame la palabra 4: Benito
* La lista creada es: ['Alberto', 'Carmen', 'Carmen', 'Benito']
* Palabra a eliminar: Carmen
* La lista es ahora: ['Alberto', 'Benito']


5. Escriba un programa que permita crear dos listas de palabras y que, a continuación, elimine de la primera lista los nombres de la segunda lista.

* Dígame cuántas palabras tiene la lista: 5
* Dígame la palabra 1: Carmen
* Dígame la palabra 2: Carmen
* Dígame la palabra 3: Alberto
* Dígame la palabra 4: Benito
* Dígame la palabra 5: David
* La lista creada es: ['Carmen', 'Carmen', 'Alberto', 'Benito', 'David']
* Dígame cuántas palabras tiene la lista de palabras a eliminar: 3
* Dígame la palabra 1: Benito
* Dígame la palabra 2: Juan
* Dígame la palabra 3: Carmen
* La lista de palabras a eliminar es: ['Benito', 'Juan', 'Carmen']
* La lista es ahora: ['Alberto', 'David']



6. Escriba un programa que permita crear una lista de palabras y que, a continuación, cree una segunda lista igual a la primera, pero al revés (no se trata de escribir la lista al revés, sino de crear una lista distinta).

* Dígame cuántas palabras tiene la lista: 4
* Dígame la palabra 1: Alberto
* Dígame la palabra 2: Carmen
* Dígame la palabra 3: Benito
* Dígame la palabra 4: Daniel
* La lista creada es: ['Alberto', 'Carmen', 'Benito', 'Daniel']
* La lista inversa es: ['Daniel', 'Benito', 'Carmen', 'Alberto']


7. Escriba un programa que permita crear una lista de palabras y que, a continuación, elimine los elementos repetidos (dejando únicamente el primero de los elementos repetidos).

* Dígame cuántas palabras tiene la lista: 4
* Dígame la palabra 1: Alberto
* Dígame la palabra 2: Carmen
* Dígame la palabra 3: Benito
* Dígame la palabra 4: Carmen
* La lista creada es: ['Alberto', 'Carmen', 'Benito', 'Carmen']
* La lista sin repeticiones es: ['Alberto', 'Carmen', 'Benito']


8. Escriba un programa que permita crear dos listas de palabras y que, a continuación, escriba las siguientes listas (en las que no debe haber repeticiones):

Lista de palabras que aparecen en las dos listas.
Lista de palabras que aparecen en la primera lista, pero no en la segunda.
Lista de palabras que aparecen en la segunda lista, pero no en la primera.
Lista de palabras que aparecen en ambas listas.
Nota: Para evitar las repeticiones, el programa deberá empezar eliminando los elementos repetidos en cada lista.

* Dígame cuántas palabras tiene la primera lista: 4
* Dígame la palabra 1: Carmen
* Dígame la palabra 2: Alberto
* Dígame la palabra 3: Benito
* Dígame la palabra 4: Carmen
* La primera lista es: ['Carmen', 'Alberto', 'Benito', 'Carmen']
* Dígame cuántas palabras tiene la segunda lista: 3
* Dígame la palabra 1: Benito
* Dígame la palabra 2: Juan
* Dígame la palabra 3: Carmen
* La segunda lista es: ['Benito', 'Juan', 'Carmen']
* Palabras que aparecen en las dos listas: ['Carmen', 'Benito']
* Palabras que sólo aparecen en la primera lista: ['Alberto']
* Palabras que sólo aparecen en la segunda lista: ['Juan']
* Todas las palabras: ['Carmen', 'Benito', 'Alberto', 'Juan']