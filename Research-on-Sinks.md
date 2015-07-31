The following are potential implementations for the LibEMP Sink component architecture. We are separating these possible implementations as separate branches off of Master so as to keep these decisions open for posterity after we make ours. These should be easy to swap in via a checkout/rebase and out using minimal updates to Master (Developer Note: depending on how far in the future this is read, this may not be the case any more).

## `sinkTest1`: Pre-Wired Sink Stacks

The `sinkTest1` branch provides an implementation of a [Composable Event Sink](https://github.com/dstar4138/libemp/wiki/Notes-on-Composing-Event-Sinks) which both eases fault-tolerance and scalability, but also easy to develop (at least in Erlang, not much testing has been done at this point to check its' language agnosticism; however it should be straight forward to NIF/Port-ize). 

This implementation adds a level of indirection to the Event Sink by way of an Event Processor. Instead of the looping logic being in the Sink itself or encapsulated in a generic behaviour, the Processor is the looping and construction logic. It is given a "Sink Stack" or a list of Sinks in the order they need to be composed and a link to the buffer to pull events from. This composition is provided via a wiring diagram prior to system startup. 

The Processor acts as the unit of parallelism for the Sink mechanism. By this I mean we can scale up Processors as a worker pool, or create X number of unique Event Stacks for A/B style event processing. These Processors have a one-to-many relationship with Buffers, in that a buffer could have many Processors, but a Processor may only link to one Buffer. Thus a priority queue buffer setup could have separate Processors, thereby improving the flexibility of this abstraction.

### Implementation

The Event Processor starts up a separate supervisory tree under the primary `libemp_sup`. This tree starts up all the Processors required (defined by configuration). On start up, a Processor links itself to its Buffer, so if a Buffer goes down, the Processor linked to it goes down as well. Also on startup, the Processor constructs and builds its own Event Sink Stack. This stack is used to record the order to allow the Event Sinks to process an incoming event. The processor at this point will know how pure the Sinks are by noting how many require State maintained (note: purity here also hopes to provide future optimizations for caching/memoization).

![Figure 1](https://github.com/Empd/emp-website/raw/master/images/design/SinkTest1ApplicationLayout.png "Figure 1: Application Layout")

Additional key points about the Event Sink Stack is that a Processor can easily record its current state for processing as long as the Sinks are contained in small enough chunks. Part of Processor start up can be extended to allow for alternative mechanisms of fault-tolerance such that if a Sink fails to process an incoming event, the Processor could rerun the sink or rerun the whole stack, etc.

The `libemp_sink` behaviour for this implementation only requires a single function at minimum, but three at maximum: 

```erlang
%%% State Initialization: 
%%%   Optional callbacks for state initialization; i.e. if the sink is a pure
%%%   function, it may require no startup or teardown. However, if you require
%%%   a particular module loaded, you can verify and still remain pure (just
%%%   return 'ok').
-optional_callbacks([setup/1, destroy/2]).

%%% Initialize your sink.
-callback setup( Args :: term() ) -> 
    ok |                        % Setup successful and the sink is pure.
    {ok, State :: term()} |     % Setup successful and the sink requires state.
    {stop, Reason :: term()} |  % Setup failed, return an Error.
    ignore.                     % Setup failed, become a passthrough if stacked.

%%% Shutdown your sink.
-callback destroy( Reason :: (normal |             % LibEMP shutdown
                              {shutdown, term()} | % System failure
                              term()),             % Unknown error
                    State :: term() ) -> 
    term(). % Return ignored.

%%% Required Behaviour for all Sinks:

%%% Process the events from the attached buffer. 
%%%   Sinks can be stacked in a synchronous form; they can affect downstream 
%%%   sinks by altering the event that was generated and can even convert it
%%%   into another one. Additionally, it can go ahead and drop the event before
%%%   the rest of the stack can process it. Great for pre-pruning datasets. 
-callback process( Event :: libemp_event(), 
                   BufferRef :: term(), 
                   State :: term() ) -> 
    next |
    {next, NewState :: term()} |
    {next, NewEvent :: libemp_event(), NewState :: term()} |
    drop |
    {drop, NewState :: term()}.
```

Note the comments for, and the return types of, the `process/3` callback. The Sink may alter the incoming event and can also drop it completely, effectively firewalling it from further computation. Figure 2 shows this Event Processing loop.

![Figure 2](https://github.com/Empd/emp-website/raw/master/images/design/SinkTest1ProcessorFunction.png "Figure 2: Processor Layout")

While it is entirely possible to just implement a single Sink for all of your business logic, this is just one potential use case. Additional use-cases may be to dynamically introduce filters for DoS prevention, or injectors which provide additional context based on saved data (e.g. lookup account information to inject into the event). We do not want our implementation to get in the way, we just need to experiment with how much information we need to provide as much benefit as possible (e.g. is the sink a pure function? can I memoize it's output and cache it for quick lookups?).

While this has not been tested completely, having composable Sinks also opens up a level of customizability in terms of implementation language too. Being able to use the right tool for the job, can make all the difference. It also allows for use of pre-existing business logic usage so it can be patched in with minimal effort (i.e. a sink to convert the event into something consumable, then a sink which wraps the external code base).

