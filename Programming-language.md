YAPL - Yet another programming language

* optional typing

### Basic types

```elixir
> 1                  # int
> 0x32               # int
> 1.0                # float
> 'some atom'        # atom/symbol (the string that cached in memory)
> "string"           # str
> t = {"a", "b", "c"}    # tuple
> t[0]
"a"
> point = {'x': 10, 'y': 20} # named tuple
> point.x
10
> l = [1, 2, 3]          # list
> l[1]
2
> d = ["key": "value"]   # dict
> d["key"]
"value"
```

#### Bytes literal

```python3
> b"{97, 98, 99, 100}"
b"abcd"
> b"{a, b}" = 'asdf'
> a
97
> b
b"sdf"

> "value = {v}".format(v=123)
"value = 123"
> "value = {w}" = "value = 321"
> w
"321
```
### Operators

```
> 
```

### Variables

By default all variables - immutable

```
> a = 1
> a = 2
** (MatchError) no match of right hand side value: 2
```

But you can rebind name

```
> a = 1
> a := 2
> a
2
```


```elixir
> ok_result = {:ok, "some value"}
> error_result = {:error, "some reason"}
> {:ok, v} = ok_result
> v
"some value"
> 
```
## Control structures

### Loops

```python
while i in range(1, 10):
    pass

while i < 10:
    pass

while true:
    pass
```

### List Comprehensions

```
> [a + 1 while a in range(1, 2)]
[2,3]
```

##  Functions

```python
def square(value: int) -> int:
    return value * value
```
Or equivalent without types

```python
def square(value):
    return value * value

# that is correspond
def square{T}(value: T) -> T:
    return value * value
```

### Types

```python
type Functor{a,b} as f:

    #def fmap :: (a -> b) -> f a -> f b
    def fmap(fn: (a->b), arg: a) -> b: pass

#fmap _ Nothing       = Nothing
# fmap f (Just a)      = Just (f a)

type Maybe{T}(Functor):
    v :: {T|Nothing}

    def fmap(f: (a->b)): pass
```

## Libraries

* http://libevent.org/
* http://libuv.org/
* https://www.actor-framework.org/
* http://libcds.sourceforge.net/  (https://habrahabr.ru/post/195770/)

## Articles & links

* [Let's Write an LLVM Specializer for Python!](http://dev.stephendiehl.com/numpile/)
* [Code generation to LLVM IR](http://llvm.org/docs/tutorial/LangImpl3.html)
* [Implementing a code generator with libclang](https://github.com/sztomi/code-generator)