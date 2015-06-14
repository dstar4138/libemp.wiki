Composing event sinks is an interesting topic. 

Let's say for the sake of example you have two event sinks **_f_** and **_g_**, suppose they look similar to the following (ignoring my abhorrent syntax for term unification):

```
   f : X -> {P,Y}, where X = { {event, T} | T <- [a,b]}
   g : Z -> {Q,W}, where Z = { {event, T} | T <- [b,c]}
```

Namely, **_f_** will match events of types **_a_** or **_b_**, and **_g_** will match events of type **_b_** or **_c_**. Both unify over these events and produce a process _P_ or _Q_ (for sake of generality and to account for concurrency, of course it could just run the process then and there), and some mutation to the original event (i.e. set Y could equal set X and **_f_** just passes the event through, or it could update the type, etc.).

This generalization makes it easier to tease out the potential choices one can make when composing these two sinks:

   (f ∘ g)(x) = f(g(x))



