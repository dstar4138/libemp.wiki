There are two mechanisms I'm turning over in my head (Monitor based, or Buffer based). I am completely discarding [Distributed Erlang Nodes](http://erlang.org/doc/reference_manual/distributed.html) as a mechanism for Distributed Event Capture in LibEMP for a number of reasons:

1. Security between nodes is nearly non-existent. As soon as one is owned, all others are.
2. Deployment with Containers would be a chore (e.g. Docker). Containers run on their own subnet with port mapping, [EPMD](http://erlang.org/doc/man/epmd.html) is not designed with that in mind, we would have to ship with [Erlang-in-Docker](https://github.com/taotaotheripper/Erlang-In-Docker) support (which mimics EPMD with the Docker Daemon instead). But then we'd also have to consider other Container mechanisms (like raw LXC).
3. Strict deployment configuration should be a requirement. I don't want fluid process load balancing for LibEMP. Lines between fault-lines should be explicit. This works for task-based load balancing but not when the system is extremely structured (i.e. a Monitor process may be assuming devices on the host which wouldn't exist elsewhere like a [webcam](http://www.erlang-factory.com/sfbay2014/frank-hunleth)).
4. DENs require full mesh-net connections. This drastically cuts down on our ability to use periodically connecting or low-powered embedded systems. Things rasberry-pi are about as low tech as we would be able to go. I want the ability to pull in much smaller devices.

While Distributed Erlang Nodes would provide us with a layer of fault tolerance, we could also provide this via Docker Swarm or any of the other Container Cluster implementations. I'm instead talking of Distributed Event Capture, which DENs don't make easy. Imagine a node on your phone capturing GPS, Accelerometer and miscellaneous task/calendar/app events, this node would need to keep a heartbeat connection open to the mesh net. Instead I'd like the installed node to know how to handle buffered even broadcasts back to the home system.

Instead we should push for either Distributed Buffers or Node Monitors:

### Node Monitors ###

LibEMP would provide a "Neuron" Monitor which listens to each attached node. Neurons on other nodes can push events to the others using the Sink. If a node crashes, that Monitor recognizes it via a lost connection (this could mean heartbeats like Distributed Erlang, or something more complex).

```
  _____________        _____________
 /             \      /             \
| .. -> B -> S -+~~~~+---> N -> B    |
|               |    |               |
 \_____________/      \_____________/
```

### Distributed Buffers ###

LibEMP would provide a Buffer which acts like a portal for sinks spread across nodes. 
See [Application Layout: Distributed LibEMP Applications](https://github.com/dstar4138/libemp/wiki/Application-Layout#distributed-libemp-applications), for more information on how this will work.

```
  _____________        _____________
 /             \      /             \
|     M -> B -~~+~~~~+---> B -> S    |
|               |    |               |
 \_____________/      \_____________/
```