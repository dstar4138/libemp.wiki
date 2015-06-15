Composing event sinks is an interesting topic. 

Let's say for the sake of example you have two event sinks `f` and `g`, and suppose they look similar to the following (ignoring my abhorrent syntax for functions and term unification):

```
   f : X -> {P,Y}, where X = [a,b]
   g : Z -> {Q,W}, where Z = [b,c]
```

Namely, `f` will match events of types `a` or `b`, and `g` will match events of type `b` or `c`. Both unify over these events and produce a process (`P` or `Q`), and some mutation to the original event (i.e. set `Y` could equal set `X` and `f` just passes the event through, or it could update the type, etc.). For sake of generality and to account for concurrency, `P` and `Q` could of course just run then and there or scheduled later. Additionally however, it could be the null process, `STOP`, which means it wants to explicitly drop it. 

This generalization makes it easier to tease out the potential choices one can make when composing these two sinks:

```
   (f ∘ g)(z) = f(g(z))
```

### Non-deterministic Concurrency ###

The first option is to treat sink composition like a set and just unify on all sinks, ignoring order of composition, and ignoring their output. This would look like:

```
   (f ∘ g)(z) -> f(z)|g(z) = {[P,Q],_}
```


### Stack based Short-Circuit ###

``` 
   (f ∘ g)(z) -> f(z) iff g(z) != {STOP,_}
```

### Pass-through Mutations ###

```
   (f ∘ g)(z) -> g(z) = {Q,y}, f(y) = {P,_} and Q|P
```

Q and P do not have to be ordered, just the composition dictates that their results must pass through.

A short circuit can be produced here if `y` does not exist in `X`.