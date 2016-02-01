This road-map is free to change as we discuss the importance of these sub-goals.

## v0.1 - Alpha
Alpha's goal is to be functional for single-project development. There will be broken pieces, but it should have a minimal amount of functionality:

* ~~Node Startup & Wiring~~
  * ~~Empty node Startup~~
  * ~~Single App Startup~~
    * ~~Single Buffer Apps~~
    * ~~Multi Buffer Apps~~
  * ~~Serial processing of events~~
  * ~~Parallel processing of events~~
  * ~~Simple Wiring Configuration~~
* ~~App Shutdown~~
* ~~Node Shutdown~~
* Selective Debug Builds

## v1.0 - First Release
Without committing to a release, but knowing for sure it doesn't belong in alpha, there are a few tasks that need to be investigated and implemented. First release's goal is to be functional for iterative development and live application replacement. Ideally there would be no open issues regarding fault-behaviour, multi-node functionality, or language-agnosticism.

* Application Injection
  * Default Buffer/Processor functionality - *Monitors by default link to a buffer, sink stacks by default would read from it.*
  * Selective stack shutdown - *Stacks on processors should selectively be shutdown by App.*
* Monitor Registration
  * Event Type registration
    * Event validation mechanism
  * Action Registration
    * Automatic Sink-as-Action translation *(i.e. an event type, wire its attributes to action parameters with no code.)*
* Validation Testing:
  * 100% Unit testing for core modules/components.
  * Integration testing mechanisms for component development.
  * Chaos Monkey testing support for system fault handling.
* Easy release management
  * Raw Erlang releases
  * Docker?
* Default/System Applications
  * Node monitoring for system faults (i.e. event on system changes).
  * OS monitoring 
  * ...
* Language Agnostic Components
  * First class (verified) support for: C, C++, Java, Matlab 
* Cluster Wiring
  * Multi-App wiring
  * Multi-Node wiring

## Future Capabilities
The following are nice-to-haves that we are potentially putting off for reasons of complexity:

* **Secure Component Configurations:**
    For example, remote buffers with AWS credentials that need to be distributed and potentially rotated across a cluster of machines.
* **In-Place Application Upgrades:**
    For each component, upgrade paths are necessarily a part of the API. We should be able to hotswap the component and roll back on failures. For example, if I want to push a new implementation of the buffer that should be faster, I don't want to have to take down the entire app, just replace a buffer.
* **Visualization and Management:** 
    We would like to have a management console/cli that allows us to configure the system at both the Application, and Cluster level.
* **Sink State-Sharing in Clusters:**
    Sinks may want to share or consolidate state across a cluster. It is debatable whether LibEMP should event provided this functionality built-in.