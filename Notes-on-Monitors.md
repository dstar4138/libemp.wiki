Monitors are perhaps the most complicated portion of LibEMP, merely because I want to make them so simple for users. Monitors should essentially only contain the logic responsible for getting an event from downstream into a buffer. Therefore, I want LibEMP to take care of the:

* Fault-tolerance (handling errors, restarting processes, safely-partitioning failing subsystems, duplicating monitors across clusters without duplicating events, etc), 
* Scaling (across cores/nodes/partitions etc.),


What are some potential Monitor configurations:
- stateless?, can I kill and start you up on another node for load-balancing safely?
- service?, is it wrapping a external service? this has repercussions on having 
    more than one running at a time. Also,
- controlled-backend?, should emp start up an external service (from the VM) 
    which your plugin needs? e.g. webcam driver?
- host-reliant?, requires a particular host on which to run, e.g. only one with
    a webcam.
