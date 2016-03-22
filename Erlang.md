# Всякое о Erlang

Фундаментальной ошибкой ООП является совмещение данных с операциями над ними

Если сущности порождать легко, то операции над ними - сложно и наоборот, если
легко порождать операции, то сложно оперировать сущностями.


```erlang
-module(shapes).

new_circle(R) ->
    {circle, #{radius := R}}.

new_rectangle(L, W) ->
    {rectangle, #{length := L, width := W}}.

get_area({circle, #{radius := R}}) ->
    math:pi() * math:pow(R, 2).

get_area({rectangle, #{length := L, width := W}}) ->
    L * W.
```


```erlang
Shapes = [
    shapes:new_circle(10),
    shapes:new_rectangle(10, 10)
],

lists:map(fun shapes:get_area/1, Shapes).
```

Все выглядит довольно простым и понятным, тем не менее со временем может возрасти как количество операций, так и количество объектов. Кроме того сложность операций и внутренняя структура объектов тоже может меняться не в меньшую сторону.

Далее все может развиваться по нескольким сценариям.



## 1

```erlang
-module(shapes).

new_circle(R) ->
    {circle, #{radius := R}}.

new_rectangle(L, W) ->
    {rectangle, #{length := L, width := W}}.
```

```erlang
-module(shapes_area).

get({circle, #{radius := R}}) ->
    math:pi() * math:pow(R, 2)

get({rectangle, #{length := L, width := W}}) ->
    L * W.
```


```erlang
Shapes = [
    shapes:new_circle(10),
    shapes:new_rectangle(10, 10)
],

lists:map(fun shapes_area:get/1, Shapes).
```


## 2

```erlang
-module(shape_circle).

new(R)
    #{type := circle, radius := R}.

get_area(#{radius := R}) ->
    math:pi() * math:pow(R, 2).
```

```erlang
-module(shape_rectangle).

new(L, W) ->
    #{type := rectangle, length := L, width := W}.

get_area(#{type := rectangle, length := L, width := W}) ->
    L * W.
```


```erlang
Shapes = [
    shape_circle:new(10),
    shape_rectangle:new(10, 10)
],

lists:map(fun(#{type:=Type} = Shape) ->
        Module = binary_to_atom(<<"shape_", (atom_to_binary(Type))/binary>>, utf8),
        Module:get_area(Shape)
    end,
    Shapes)
```


Еще одной важной вещью является проблема дублирования кода.


```erlang
-module(base_module).

handler1() -> 'base_module.handler1'.

handler2() -> 'base_module.handler2'.

handler3() -> 'base_module.handler3'.
```

```erlang
-module(extended_module).

-compile([export_all]).

handler1() -> base_module:handler1().

handler2() -> base_module:handler2().

handler3() -> 'extended_module.handler3'.

```

Либо

```erlang
-module(extended_module).

-compile([export_all]).

-extends(base_module).

handler3() -> 'extended_module.handler3'.
```

```erlang
call(Module, Fn, Args) ->
    case
        erlang:function_exported(Module, Fn, length(Args))
    of
        true -> apply(Module, Fn, Args);
        false ->
            Attrs =  Module:module_info(attributes),
            [BaseModule] = proplists:get_value(extends, Attrs),
            apply(BaseModule, Fn, Args)
    end.
```

К сожалению все вызовы теперь должны идти через **call**

```erlang
1> call(extended_module, handler3, []).
'extended_module.handler3'.
2> call(extended_module, handler2, []).
'base_module.handler2'.
```

Parameterized modules (and *extends*) was as said introduced in OTP R10B, but later has been deprecated
in R16A and completle removed in R17.

https://github.com/erlang/otp/commit/35adf88290339ecdbbcd0a1290032d599bda26c4


A convenience to passing around a set of values for a module one can use the hidden feature of parameterized modules. Proposed by Richard Carlsson in [Inheritance in Erlang](http://www.erlang.se/euc/07/papers/1700Carlsson.pdf) and [here](https://erlangcentral.org/frame/?href=http%3A%2F%2Fciteseerx.ist.psu.edu%2Fviewdoc%2Fdownload%3Fdoi%3D10.1.1.58.79%26rep%3Drep1%26type%3Dpdf). It works as follows.

http://erlang.2086793.n4.nabble.com/about-the-use-of-parametrized-modules-td3216925.html

Thread in maillist: [Is -extends() used in any projects?](http://erlang.org/pipermail/erlang-questions/2013-January/071828.html)

## О декораторах (аннтотациях)

```python
@bar
def foo(a1, a2):
    pass
```

```java
public class Example {
    @Bar
    void foo(int a1, int a2) {
    }
}
```

```erlang

foo(A1, A2) ->
    bar(fun() ->
        ok
    end).
```
# Ссылки

- [Why OO Sucks by Joe Armstrong](http://harmful.cat-v.org/software/OO_programming/why_oo_sucks)
- [Wikipedia / Expression problem](https://en.wikipedia.org/wiki/Expression_problem)
- [The Expression Problem Philip Wadler, 12 November 1998](http://homepages.inf.ed.ac.uk/wadler/papers/expression/expression.txt)
- [Parse transform for parameterized modules](https://github.com/erlang/pmod_transform)
- [Late-binding with Erlang](http://www.lshift.net/blog/2008/05/18/late-binding-with-erlang/)

- [Parameterized Modules](https://erlangcentral.org/wiki/index.php?title=Parameterized_Modules)
- [Extend Module](https://erlangcentral.org/wiki/index.php?title=Extend_Module)
- [Erlang Factory 2013 - Writing Beautiful Code](http://www.gar1t.com/blog/writing-beautiful-code-erlang-factory.html)

- [TP-9649 and further changes](http://erlang.org/pipermail/erlang-questions/2012-January/063668.html)