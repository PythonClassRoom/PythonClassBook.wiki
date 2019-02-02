# Introducción

Creación de función simple:

	def function(n):
		print(n)

	function(47)

# Ejecutar en main
	import platform

	def main():
		message()

	def message():
		print('This is python version {}'.format(platform.python_version()))

	if __name__ == '__main__': main()

## Ejemplo: detector de números primos
	def isprime(n):
		if n <= 1:
			return False
		for x in range(2, n):
			if n % x == 0:
				return False
		else:
			return True

	n = 5
	if isprime(n):
		print(f'{n} is prime')
	else:
		print(f'{n} not prime')

