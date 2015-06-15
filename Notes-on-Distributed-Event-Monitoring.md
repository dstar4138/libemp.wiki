LibEMP will need to maintain two levels of "distributed" computing. The first level takes care of itself, keeping track of where to load each component, etc. The second level takes care of how events propagate from one level to another.

* Level One: Relies on Erlang OTP,
* Level Two: There are two mechanisms I'm turning over in my head (Monitor based, or Buffer based).


### Monitor Based Event Distribution ###

LibEMP would provide a "Neuron" Monitor which listens to each attached node. Neurons on other nodes can push events to the others using the Sink.

```
  _____________        _____________
 /             \      /             \
| .. -> B -> S -+~~~~+---> N -> B    |
|               |    |               |
 \_____________/      \_____________/
```

### Buffer Based Event Distribution ###

LibEMP would provide a Buffer which acts like a portal for sinks spread across nodes. 


```
  _____________        _____________
 /             \      /             \
|    M -> B    -+~~~~+    B -> S     |
|               |    |               |
 \_____________/      \_____________/
```
