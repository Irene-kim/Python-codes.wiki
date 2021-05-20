1. numpy.ravel
<details>
takes a multi-dimensional array and returns its contents inside of a 1D vector

``` 
a = np.array([[1,2],[3,4]])
print(a)
print(a.ravel())

#Output:
#a
[[1 2]
[3 4]]
#a.ravel()
[1 2 3 4]
```
</details>

2. Breaking strings to character 

<details>

* More about lists: https://docs.python.org/3/tutorial/datastructures.html#list-comprehensions
```
str = 'I want to go home'
list_chr = [c for c in str]

# Output
print(list_chr)
['I', ' ', 'w', 'a', 'n', 't', ' ', 't', 'o', ' ', 'g', 'o', ' ', 'h', 'o', 'm', 'e']
```
</details>