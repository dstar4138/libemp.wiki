# Overview

LibEMP is a generic event processing framework. It eases the creation of distributed and fault-tolerant monitoring applications by providing easy to use abstractions and default implementations for many portions of an event processing stack. LibEMP is split up into three types of components, each with different potential goals in mind, but when connected together, streamline the processing of events. The Monitor, the Buffer, and the Sink.

## The Event Monitor

Events can come from many different sources, yet there are many attributes which are fairly common to keep track of: time the event was heard, the order in which they are generated, etc. In fact the types of events you will see are typically well known ahead of time, and will vary very little. 

Event Monitors are LibEMP components for monitoring events from a specific source and letting the platform become aware of them. By registering Monitors with LibEMP, you tell the framework what types of Events can be expected and what actions might be possible to take on that Event Stream. 

Examples of Event Monitor:

1. A Timer: sends an event every N milliseconds, which can be customizable via an add timer function.
2. A "Social Network" Monitor: wrap the API of a social network and pull for events.
3. etc...

_TODO: Link to Event Monitor API._


## The Event Buffer

Events need to be stored, either for later processing or for visualization. 

_TODO: Link to Event Buffer Definition._

## The Event Sink

Events which need processing can be pulled out of the buffer via the Event Sink API.

_TODO: Link to Event Sink Definition._