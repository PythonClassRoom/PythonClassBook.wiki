# Introducción

La clase más sencilla que se puede crear en Python es la siguiente:

    class First:
        pass
Una vez que se tiene la clase definida, se crea objeto utilizando la siguiente línea de código:

    a = First()
  Para definir el la clase con su constructor quedaría de la siguiente forma:
  

    class First:
        def __init__(self):
            print('Constructor ejecutado')
         
 Al crear una nueva instancia de la clase, es decir un nuevo objeto, se imprime el mensaje:
 

    >>>f=First():
    Constructor ejecutado

Para agregar un método

    def nuevo(self):
        print('Soy nuevo')