# Types

```python
type Point(x, y);
```

```python
type Rectangle(x, y, w, h) as this:
    x1 = x
    y1 = y
    x2 = x + w
    y2 = y + h
```

```python
type Circle2x{T}(x:T, y:T, r:T) as self:
    r = r * 2

    def area() -> T:
        3.1415 * self.r * r
```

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