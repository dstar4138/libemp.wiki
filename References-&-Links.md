I want to provide a bunch of links for more information (hopefully I can clean this up later) on message queues, event processing, stream construction, message passing, logging, distributed algorithms, etc.

#### [EMQTT](https://github.com/emqtt/emqttd) ####

A MQTT implementation in Erlang purportedly able to handle 500k+ connections by default. It does some nice tricks with Binary passing to avoid copies by using the shared immutable heap. ETS tables are used for some nice Pub-Sub implementations.

#### [kqueue](https://people.freebsd.org/~jlemon/papers/kqueue.pdf) (PDF) & [libevent](http://libevent.org/) ####

This may be two different sections, but libevent (may recognize it from Node.js or Tor) is an implementation of kqueue (among other mechanisms) for local event buffering and general event loop management (timers, http/rpc request handling, etc).

More Links:
* [kqueue(2)](https://www.freebsd.org/cgi/man.cgi?query=kqueue&apropos=0&sektion=0&format=html)
* [libevent Github](https://github.com/libevent/libevent)
* [libevent API Refrence](http://www.wangafu.net/~nickm/libevent-2.0/doxygen/html/)

#### [RabbitMQ]() ###

A general purpose Message Queue in Erlang, provides fault tolerance etc. 

More Links:
* [RabbitMQ Github](https://github.com/rabbitmq/rabbitmq-server)
* [MQ Comparison S.O.](https://stackoverflow.com/questions/731233/activemq-or-rabbitmq-or-zeromq-or?rq=1)


### [ZeroMQ](http://zguide.zeromq.org/page:all) ###

A general purpose socket wrapper which provides buffering and *casting (multicast, broadcast, etc). They call themselves a concurrency framework as ZMQ sockets can be used as IPC mechanisms or distributed computing (as the sockets will buffer until a consumer comes back online.

### Other MQs ###

ActiveMQ, Sparrow, Starling, Kestrel, Amazon SQS, Beanstalkd, Kafka, IronMQ