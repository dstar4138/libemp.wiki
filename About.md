# Lib EMP #

Building distributed systems is hard, it's worse without knowing all the trade offs you are implicitly making ahead of time. LibEMP targets a set of distributed systems for handling event processing, and attempts to both ease their creation as well as making these design decisions apparent and easier to make.

## Use Cases ##

EMP stands for Extensible Monitoring Platform, and LibEMP is the core dynamic plug-in framework for event generation, routing, and processing. It handles the fault-tolerance, scaling, and abstractions involved for building your own event generators, routers, and processors.

EMP builds on top of LibEMP to provide a dynamic subscription language, a clean user interfacing mechanism, and an Interface and Plug-in repository (for different event sources). Its goals are to be a personalizable monitoring platform that can scale from a single laptop, to a cloud spare machines spread over the globe.

LibEMP however does not share these goals exclusively. It attempts to stay out of the way for the parent application to make these goals. For example, a high speed and high throughput message router can benefit from LibEMP abstractions to become distributed. Wrapping multiple instances as LibEMP 'Sinks' not only allows for easier producer routing, but also provides fault-tolerance and faster scaling possibilities.

On the other hand, in the "internet-of-things" world, an easy to wrap interface for all APIs (the LibEMP 'Monitor') can lower the work involved in monitoring and responding to events from things as unique as your toaster or the autonomous drone that patrols your yard's airspace.

## Functionality ##

There are three main points of functionality LibEMP provides:

### Plug-and-Play Event Streams ###

//TODO: language agnostic, runtime loadable/unloadable, automatic crash handling, restarts, distribution across clusters.

### Stackable Interfaces ###

// TODO: SInks/Buffers can stack and be networked. Distribution via neurons.

### Easy System Configuration ###

// TODO: Wiring up Monitors to Buffers to Sinks within and across Nodes. 