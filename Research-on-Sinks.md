The following are potential implementations for the LibEMP Sink component architecture. We are separating these possible implementations as separate branches off of Master so as to keep these decisions open for posterity after we make ours. These should be easy to swap in via a checkout/rebase and out using minimal updates to Master (Developer Note: depending on how far in the future this is read, this may not be the case any more).

## `sinkTest1`: Pre-Wired Sink Stacks

The `sinkTest1` branch provides an implementation of a composable Event Sink which is easy to develop in Erlang, however not much testing has been done at this point to check its' language agnosticism (however it should be straight forward to NIF/Port-ize). 

This implementation adds a level of indirection to the Event Sink by way of an Event Processor. Instead of the looping logic being in the Sink itself, the Processor is the looper and it is given a "Sink Stack" or a list of Sinks in the order they need to be composed. This composition is provided via a wiring diagram prior to system startup. The Processor acts as the unit of parallelism for the Sink mechanism. By this I mean we can scale up Processors as a worker pool, or create X number of unique Event Stacks for A/B style event processing. These Processors have a one-to-many relationship with Buffers, in that a buffer could have many Processors, but a Processor may only link to one Buffer. Thus a priority queue buffer setup could have separate Processors, thus improving the flexibility of this abstraction.

### Implementation

The Event Processor starts up a separate supervisory tree under the primary `libemp_sup`. This tree starts up all the Processors required (defined by configuration). On start up, a Processor links itself to its Buffer, so if a Buffer goes down, the Processor linked to it goes down as well. Also on startup, the Processor constructs and builds its own Event Sink Stack. The processor at this point will know how pure the Sinks are by noting how many require State maintained (note: purity here also hopes to provide future optimizations for caching/memoization).

![Figure 1](https://github.com/Empd/emp-website/raw/master/images/design/SinkTest1ApplicationLayout.png "Figure 1: Application Layout")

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

Note the comments and the return types of the `process/3` callback. The Sink may alter the incoming event and can also drop it completely, effectively firewalling it from further computation. Figure 2 shows this Event Processing loop.

![Figure 2](https://github.com/Empd/emp-website/raw/master/images/design/SinkTest1ProcessorFunction.png "Figure 2: Processor Layout")

