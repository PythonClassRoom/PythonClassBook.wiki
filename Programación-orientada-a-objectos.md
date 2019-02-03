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

# Ejemplo de instanciación de objeto

En este ejemplo se defina una clase que llamamos Duck 'pato', a dicho pato se le puede definir 2 acciones o funciones -métodos- que puede realizar cualquier pato tales como: decir quak o caminar -walk-


	class Duck:
		def quack(self):
			print('Quaaack!')

		def walk(self):
			print('Walks like a duck.')

	def main():
                # Nace un pato llamado donald
		donald = Duck()
                # Donald dice quack y camina
		donald.quack()
		donald.walk()

	if __name__ == '__main__': main()

Al final, puede crearse una instancia de pato llamado donald. Para que donald pueda decir quack y caminar.

