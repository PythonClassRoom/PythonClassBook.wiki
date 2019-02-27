
# Classes and heritage

## Use case

### Hibrid roses creation

In this example, let's create a simple flower with some methods and attributes. That flower structure may be used as template to create a specific type of flower like a rose.
That rose can be mixed with another one to get a hibrid rose as a mix of lemma's color from their original creators.

![text](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcR-p58gOpazW84KsEZoJ6h0f_UYpX_M-9hpVnUSkPyAYGU6IuI9yg)

A misc class is create to handle generic behavior of str and repr methods to enable correct representation in case of prints statements.


```python
# Misc classes
class misc:
    def __repr__(self):
        # return the clase name
        return self.__class__.__name__

    def __str__(self):
        # return the clase name
        return self.__class__.__name__
```

Create flower components such as lemma, pedicel, stigma and filament


```python
# Define lemma class
class lemma(misc):
    def __init__(self):
        self.color = None
```


```python
# Define pedicel class
class pedicel(misc):
    def __init__(self):
        self.color = None
```


```python
# Define stigma class
class stigma(misc):
    def __init__(self):
        self.color = None
```


```python
# Define filament class
class filament(misc):
    def __init__(self):
        self.color = None
```

The generic flower class can be initializated with a few components eg. a list of lemmas.


```python
# Define simple flower class
class flower(misc):
    def __init__(self, n_lemma=1, n_stigmas=1, n_filaments=1):
        self.n_lemma = n_lemma
        self.lemmas = [lemma() for i in range(self.n_lemma)]
        self.pedicel = pedicel()
        self.n_stigmas = n_stigmas
        self.stigmas = [stigma() for i in range(self.n_stigmas)]
        self.n_filaments = n_filaments
        self.filaments = [filament() for i in range(self.n_filaments)]

    def grow(self):
        print(f'The {self.__str__()} is growning')

    def dead(self):
        print(f'The {self.__str__()} was gone')

    def __add__(self, other):
        # In case of addition, create a self's like class instance
        a_flower = self.__class__()
        # Compose list of lemmas based on their sources, self and other objects
        a_flower.lemmas = self.lemmas[::2] + other.lemmas[1::2]
        a_flower.n_lemma = len(a_flower.lemmas)
        # filaments and stigmas as self has.
        a_flower.filaments = self.filaments
        a_flower.stigmas = self.stigmas
        return a_flower
```

Create a specific flower as a rose with speficilizaded logic or attributes.


```python
class rose(flower):

    def __init__(self, lemma_color='red',
                 stigma_color='green',
                 filament_color ='yellow',
                 n_lemma=1, n_stigmas=1, n_filaments=1):
        super().__init__(n_lemma, n_stigmas, n_filaments)
        for lemma in self.lemmas:
            lemma.color = lemma_color

        for stigma in self.stigmas:
            stigma.color = stigma_color

        for filament in self.filaments:
            filament.color = filament_color
```

Two colored roses were created.


```python
my_rose_orange = rose('orange',n_lemma=6)
my_rose_blue = rose('blue',n_lemma=6)
```

Perform a combination of attributes by calling and specific definition of the addition. A possible implementation of additions may be a mix of lemmas.


```python
hibrid_rose = my_rose_blue + my_rose_orange
```


```python
[lemma.color for lemma in hibrid_rose.lemmas]
```




    ['blue', 'blue', 'blue', 'orange', 'orange', 'orange']



The filament color of hibrid rose:


```python
[filament.color for filament in hibrid_rose.filaments]
```




    ['yellow']



The stigma color of hibrid rose:


```python
[stigma.color for stigma in hibrid_rose.stigmas]
```




    ['green']



The hibrid rose can call method defined on flower class. Please note, the rose class doesn't contain any method but the flower does.


```python
hibrid_rose.grow()
```

    The rose is growning
    


```python
hibrid_rose.dead()
```

    The rose was gone
    
