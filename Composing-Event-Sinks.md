Composing event sinks is an interesting topic. The point of this document is to discuss the alternative approaches to composable event sinks and look into whether options are missed by choosing one way over another. 

Before we turn this into an abstract discussion, lets talk about something more practical. Namely, what would a composed event processor look like functionally. Jumping straight into python-esque pseudo-code:

```python
ExampleEvent = {'name':'Testing', 'type':2, 'timestamp': 1434330201000, 'value' : 19}

def past_5mins( event ) : 
    threshold = get_current_timestamp() - minutes_to_epoch( 5 )
    if event['timestamp'] > threshold: return event

def record_testing_values( event ):
    if event['name'].lower() in ['test','testing','example']:
        logger.log("value", event['value'])
    return event

def trigger_type2_err_event( event ):
    if event['type'] == 2: 
        emp.trigger_event( PREMADE_ERR_EVENT )
    return event

EP = lambda event: 
        trigger_type2_err_event( record_testing_values( past_5mins( event ) )
```

The issue here, by using a specific language syntax, we recoil in horror at the potential inefficiencies. But this should give you some idea of the types of questions we can ask. For example:

1. Do we want sinks which short-circuit the entire processor (e.g. `past_5mins`)?
2. Can we [memoize](https://en.wikipedia.org/wiki/Memoization) constant functions (e.g. `trigger_type2_err_event`)?
3. How much concurrency can we sneak out of this (i.e. after passing checks, `trigger_type2_err_event` and `record_testing_values` can theoretically run in parallel)?
4. Are there functions which require external state (e.g. `logger` may require file rotation after `N` events)?

We also want to keep in mind that the end goal will be to make a highly fault-tolerant event processor. For example, our processor `EP = (f ∘ g ∘ h)` where `f,g,h` are all event sinks that perform a small specific task on a subset of the potential events; if each sink was broken up as a workflow, where potentially `g` resides on another machine, we have not only introduced complexity, but also potential for more faults.

As such, `EP` should be considered our _Event Processor_, which is made up of composed _Event Sinks_. The Event Processor can then be instantiated as many times as we want to scale out, and run on as many machines as we want to provide fault-tolerance, without introducing the potential for errors. 

_TODO: This makes it look like it's impossible to guarantee 'at least once' semantics for event processing?
(False, this is based on the contract between the event processor and the event buffer. If the buffer wants to guarantee 'at least once' it must wait for the next 'get' message before unlocking the index.)_

## Theory Discussion ##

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

Namely, when that first function application happens:

1. When does `f` perform it's unification (i.e. concurrently to `g`, or strictly after)?
2. What does `f` get as it's parameter?
3. What happens to the result of `g(x)`?
4. Can we [memoize](https://en.wikipedia.org/wiki/Memoization) the results only? What can be said about the resulting processes?

The following get slightly more strict as we go. As a result they provide more guarantees, but also more restrictions:

#### Non-deterministic Concurrency ####

The first option is to treat sink composition like a set and unify on all sinks, this can be with or without order of composition in mind. As a side effect, we would need to ignore the output, or force all sinks to pass the event through unscathed. This would look like:

```
   f : X -> {P,X}, 
   g : X -> {Q,X},
   (f ∘ g)(z) = g(z)|f(z) = Q|P
```

Processes `P` and `Q` are, in effect, run concurrently and there is no mechanism for short-circuiting besides building the check into both `f` and `g`. Perfect concurrency opportunities, as buffers can be treated as a 1 to Many broadcast to all Sinks. Not much customization available, and may lead to functionally large/inefficient Sink implementations.

#### Stack based Short-Circuit ####

Similarly to the above example, but instead, we have a strict order to the computation. 'f(y)' runs if and only if `g(z)` returns and provides a `y` which is in the domain of 'f'.

```
   (f ∘ g)(z) = { Q|f(y) | g(z) = {Q,y} } = Q|{P,_} = Q|P
```

`Q` and `P` do not have to be ordered, just the composition dictates that their results must pass through. They can run concurrently but chances are reduced as order is involved. We additionally get the ability/curse of mutating the event for the next Sink. We can add memoization on a per function basis.

#### Process-based Short-Circuit ####

Same as above, except without the ability/curse of mutating the event for the next Sink. Here: `f(z)` runs if and only if `g(z)` does not return a `STOP` process.

``` 
   (f ∘ g)(z) = f(z) ↔ g(z) = Q|P
```
Processes `P` and `Q` are, in effect, run concurrently but there is a mechanism for short-circuiting, when `g` does not unify. Reduced chances for concurrency as order is involved. Extremely easy full-system memoization is possible given pure Sink implementations. Does not allow for pipelined edits of events.

***

Slight off topic, but I want to get this out of my head in-line:

Short-circuits/assertions/unification, they help guide optimization of a tree-based unifier. It ultimately would be best to have some combination of compositions such that:

```erlang
f( #event{name='testing', value=2} ) -> do_f().
g( #event{name='testing', value=3} ) -> do_g().
h( #event{name='testing'} ) -> do_h().
```
can turn into:

```erlang
fgh( #event{name='testing',value=N} ) -> 
    do_h(), % or even spawn( fun do_h/0 )
    case N of 
        2 -> do_f(); % and cases order can be optimized
        3 -> do_g(); 
        _ -> ignore 
    end.
```

Additionally:
Q: how would we want to do state in this instance? 
A: You can ignore it. Microservices will hold your state, you just call them via their APIs from your Sinks. For example, say you want to log the event locally and then send it to AWS Kinesis. Typically you would need to hold some state for an AWS Kinesis client connection, and logger needs file descriptors, etc...

```erlang
criticalToKinesis( #event{level="critical"} = Event ) ->
    local_logger:info_log(Event, "Sending to Kinesis"),
    aws_kinesis:send_to_partition( Event ).
```

Here, the aws_kinesis module would need an instance of the client running. This can be NIFs or a Port Driver to speed things up a tad.

Is there a better way?