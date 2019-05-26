# Carreras de vehículos

## Objetivo: determinar el vehículo ganador y la eficiencia de los vehículos.

En una carrera de vehículos se tiene una la línea de salida:

1. Un camión

1. Un tractor

1. un sedan

1. Un bus


Cada uno de ellos tienen un rendimiento de avance en metros diferente según sea su tipo:

1. Un camión: 2 * (fuerza del motor) + 1

1. Un tractor: log(base 2) (fuerza del motor)

1. un sedan: 3 * (fuerza del motor)**2

1. Un bus: 5 * (fuerza del motor)

Donde las unidades de (fuerza del motor) son generadas **aleatoriamente** en un rango del 0 al 9.

La dinámica es la siguiente:

En el momento de salida (de la línea de inicio) cada vehículo individualmente calcula la (fuerza del motor) -aleatoriamente- y avanza según corresponda su fórmula de rendimiento en metros pero sólo se permiten avances en cantidades exactas -enteras- de longitud ( por ejemplo 3m , 6m , 1m, 0m) haciendo redondeo hacia abajo y de cantidad mínima permitida es de 0m.

Todos los vehículos se mueven según corresponda su rendimiento de movimiento con la siguiente secuencia (ciclos del orden de vehículos: 1 -> 2 -> 3 -> 4 ).

Lo anterior se repite todas las veces necesarias hasta cruzar la línea de meta que está a 1000 metros.
Sería: Se calcula individualmente cada (fuerza del motor) aleatoriamente y se avanza según corresponda la fórmula de rendimiento y se vuelve a repetir el ciclo hasta aún vehículo alcanza la meta.

### Consideraciones en la llegada de la meta.

1. La verificación o obtención del ganador se obtiene o calcula al terminar cada ciclo: si ningún vehículo ha ganado se continua con el siguiente ciclo.

1. En caso de empate: Gana el vehículo que ha avanzado más.

### Resultados esperados

1. Primer y segundo lugar

1. Eficiencia de avance máxima por vehículo

1. Número de intentos por vehículo

### Requerimientos de desarrollo

* Escrito en Python (Sea en cualquier editor como Pycharm o Jupyter Notebook)

* Utilización de los conceptos de clases, herencia, creación de funciones lambda y funciones creadas por el desarrollador.

* Sobrecarga de métodos

* Envio a pantalla el estado de la carrera

* Para el reporte y la obtención de resultados DEBE utilizarse Pandas DataFrames



