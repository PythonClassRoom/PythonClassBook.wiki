

```python
import pandas as pd
```


```python
fruits = ['apple', 'orange', 'pear', 'grape']
```


```python
cookies = ['alfajor', 'biscuit', 'biscocho', 'pecan']
```

## Mediante una simple lista


```python
pd.DataFrame(words)
```



<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>0</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>apple</td>
    </tr>
    <tr>
      <th>1</th>
      <td>orange</td>
    </tr>
    <tr>
      <th>2</th>
      <td>pear</td>
    </tr>
    <tr>
      <th>3</th>
      <td>grape</td>
    </tr>
  </tbody>
</table>
</div>



## Mediante una lista de 2 listas


```python
pd.DataFrame([fruits, cookies])
```

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>0</th>
      <th>1</th>
      <th>2</th>
      <th>3</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>apple</td>
      <td>orange</td>
      <td>pear</td>
      <td>grape</td>
    </tr>
    <tr>
      <th>1</th>
      <td>alfajor</td>
      <td>biscuit</td>
      <td>biscocho</td>
      <td>pecan</td>
    </tr>
  </tbody>
</table>
</div>



## Mediante una lista de 2 tuplas


```python
pd.DataFrame([('apple', 'orange', 'pear', 'grape'), ('alfajor', 'biscuit', 'biscocho', 'pecan')])
```




<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>0</th>
      <th>1</th>
      <th>2</th>
      <th>3</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>apple</td>
      <td>orange</td>
      <td>pear</td>
      <td>grape</td>
    </tr>
    <tr>
      <th>1</th>
      <td>alfajor</td>
      <td>biscuit</td>
      <td>biscocho</td>
      <td>pecan</td>
    </tr>
  </tbody>
</table>
</div>



## Mediante una lista de diccionarios.
Cada diccionario tiene la información correspondiente a cada fila


```python
pd.DataFrame([
    {'apple':  1,  'orange' : 2 ,  'pear' : 3 ,  'grape': 4 },
    {'apple':  'a',  'orange' : 'b' ,  'pear' : 'c' ,  'grape': 'd' },
])
```


<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>apple</th>
      <th>grape</th>
      <th>orange</th>
      <th>pear</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>1</td>
      <td>4</td>
      <td>2</td>
      <td>3</td>
    </tr>
    <tr>
      <th>1</th>
      <td>a</td>
      <td>d</td>
      <td>b</td>
      <td>c</td>
    </tr>
  </tbody>
</table>
</div>



## Mediante un diccionario de listas.
El diccionario continue múltiples llaves que las va asignar como columnas


```python
pd.DataFrame(
    {'apple' : [1,2,3,4,5,6],
    'orange' : ['a','b','c','d','e','f'] }
)
```


<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>apple</th>
      <th>orange</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>1</td>
      <td>a</td>
    </tr>
    <tr>
      <th>1</th>
      <td>2</td>
      <td>b</td>
    </tr>
    <tr>
      <th>2</th>
      <td>3</td>
      <td>c</td>
    </tr>
    <tr>
      <th>3</th>
      <td>4</td>
      <td>d</td>
    </tr>
    <tr>
      <th>4</th>
      <td>5</td>
      <td>e</td>
    </tr>
    <tr>
      <th>5</th>
      <td>6</td>
      <td>f</td>
    </tr>
  </tbody>
</table>
</div>



## Mediante un diccionario de tuplas.
El diccionario continue múltiples llaves que las va asignar como columnas


```python
pd.DataFrame(
    {'apple' : (1,2,3,4,5,6),
    'orange' : ('a','b','c','d','e','f') }
)
```





<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>apple</th>
      <th>orange</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>1</td>
      <td>a</td>
    </tr>
    <tr>
      <th>1</th>
      <td>2</td>
      <td>b</td>
    </tr>
    <tr>
      <th>2</th>
      <td>3</td>
      <td>c</td>
    </tr>
    <tr>
      <th>3</th>
      <td>4</td>
      <td>d</td>
    </tr>
    <tr>
      <th>4</th>
      <td>5</td>
      <td>e</td>
    </tr>
    <tr>
      <th>5</th>
      <td>6</td>
      <td>f</td>
    </tr>
  </tbody>
</table>
</div>


