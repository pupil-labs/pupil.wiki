# Intro

This page outlines the way Pupil Capture and Pupil Service do their IPC and how to read and write to Pupil Capture and Service.

This page defines the message protocol for that is used by Pupil Capture and Pupil Service


## The IPC Backbone
Pupil Capture uses a ZMQ PUBSUB Proxy as its messaging bus. We call it the IPC Backbone. The IPC Backbone runs as a thread in the main process. (Note that the main process does not do any CPU heavy work. It only run the proxy, launches other processes and does a few other light tasks.)

### Connecting to the Backbone
The IPC Backbone has a SUB and a PUB address. Both are bound to a random port on app launch and known to all components of the app. 
Using a ZMQ PUB socket other actors in the app connect to the PUB port and publish messages to the IPC Backbone. Using a ZMQ SUB socket other actors connect to the SUB port, subscribe to desired topics and receive all relevant messages (Meaning messages that match the topic, see ZMQ subscriptions for more details on matching.).

### Delivery Guarantees
ZMQ PUB SUB will make no guarantees for delivery. Reasons for dropped messages are:
 - `Async connect`: PUB sockets sending messages before connecting (connections are async). *1 
 - `The Late joiner`: SUB Sockets will only receive messages that have been sent after they connect.
 - `The Snail`: If SUB sockets do not consume delivered messages fast enough they start dropping them. *2
 - `` Network connection problems *3.

*1 In Pupil we prevent this by waiting until a connection has been made. See zmq_tools.
*2 In Pupil we pay close attention to be fast enough or subscribe only to low volume topics.

*3 We use TCP in zmq, it is generally a reliable transport. The app communicates to the IPC Backbone via localhost loopback, this is IMHO very reliable. I have not been able to produce a dropped message for network reasons on localhost. If using a unreliable network we will need to design that interfacing parts to be able to deal with dropped messages.





