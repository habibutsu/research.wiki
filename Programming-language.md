YAPL - Yet another programming language

* optional typing

###  Functions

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