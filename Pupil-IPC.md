# Intro

This page outlines the way Pupil Capture and Pupil Service do their IPC and how to read and write to Pupil Capture and Service.

This page defines the message protocol for that is used by Pupil Capture and Pupil Service



## The IPC Backbone
Pupil Capture uses a ZMQ PUBSUB Proxy as its messaging bus. We call it the IPC Backbone. The IPC Backbone runs as a thread in the main process. (Note that the main process does not do any CPU heavy work. It only run the proxy, launches other processes and does a few other light tasks.)

### IPC Backbone use by Pupil Capture and Service 
The IPC Backbone has a SUB and a PUB address. Both are bound to a random port on app launch and known to all components of the app. All processes and threads within the app use the IPC backbone to communicate.
 - Using a ZMQ PUB socket other actors in the app connect to the PUB port and publish messages to the IPC Backbone.
 - Using a ZMQ SUB socket other actors connect to the SUB port to subscribe the parts of the message stream.

Example: The eye process sends pupil data onto the IPC Backbone. The gaze mappers in the world process receive this data, generate gaze data and publish it on the IPC Backbone. World, Launcher and Eye exchange control messages on the bus for coordination.

### Connecting to the Backbone via Pupil Remote
If you want to tap into the backbone you will not only need the IP address but also the session unique port. You can get these by talking to Pupil Remote:
```python
import zmq
ctx = zmq.Context()
# The requester talks to Pupil remote and receives the session unique IPC SUB PORT
requester = ctx.socket(zmq.REQ)
# If you talk to a different machine use its IP.
# The port defaults to 50020 but can be set in the GUI of Pupil Capture.
requester.connect('tcp://localhost:50020') 
requester.send('SUB_PORT')
ipc_sub_port = requester.recv()
```

### Reading from the Backbone
subscribe to desired topics and receive all relevant messages (Meaning messages that match the topic, see ZMQ subscriptions for more details on matching.).


### Writing to the Backbone from outside 



### Writing to the Backbone directly

### Delivery Guarantees PUBSUB
ZMQ PUB SUB will make no guarantees for delivery. Reasons for dropped messages are:
 - `Async connect`: PUB sockets sending messages before connecting (connections are async). *1 
 - `The Late joiner`: SUB Sockets will only receive messages that have been sent after they connect.
 - `The Snail`: If SUB sockets do not consume delivered messages fast enough they start dropping them. *2

*1 In Pupil we prevent this by waiting until a connection has been made. See zmq_tools.
*2 In Pupil we pay close attention to be fast enough or to subscribe only to low volume topics. Dropping messages in this case is by design. It is better than stalling producers of data when queues fill up. 


### Delivery Guarantees REQREP
When writing to the Backbone via REQREP we will get confirmations/replys for every message sent. REPREQ requires lockstep communication that is always initiated from the actor connecting to Pupil Capture/Service. It does not suffer the above issues. 

### Delivery Guarantees in general
We use TCP in zmq, it is generally a reliable transport. The app communicates to the IPC Backbone via localhost loopback, this is *very* reliable. I have not been able to produce a dropped message for network reasons on localhost. 
However, unreliable, congested networks (wifi with many actors.) can cause problems when talking and listning to Pupil Capture/Service from a different machine. If using a unreliable network we will need to design our scripts and apps so that interfaces are able to deal with dropped messages.



