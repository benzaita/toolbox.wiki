# Messaging Stacks

The following is what I managed to understand about in-process, inter-process, and inter-machine messaging frameworks, while feeling a bit lost on the subject. It is meant to merely identify and classify some libraries that provide messaging services.

I'd appreciate any feedback.

# Scope

* In-process messaging (between threads)
* Inter-process messaging (between processes on the same machine)
* Inter-machine messaging (between processes on different machines)

# Overview

Similar to the TCP/IP stack, this "messaging stack" consists of several layers:

* Transport: defines how data is being transferred. For example: UNIX sockets, shared memory, TCP, ...
* Networking: defines how the "conversation" flows. For example: a BUS pattern, PUBLISH-SUBSCRIBE pattern, REQUEST-RESPONSE, ...
* Serialization: defines how data is serialized and deserialized. For example: JSON, XML, proprietary binary format, ...

# Classification

| Library     | Transport | Networking | Serialization | RPC |
|-------------|:---------:|:----------:|:-------------:|:---:|
| protobuf    |           |     Yes    |      Yes      | Yes |
| Thrift      |    Yes    |     Yes    |      Yes      | Yes |
| MessagePack |           |            |      Yes      |     |
| zeromq      |    Yes    |     Yes    |               |     |
| nanomsg     |    Yes    |     Yes    |               |     |
| gRPC        |    Yes    |     Yes    |      Yes      | Yes |
| DBus        |    Yes    |     Yes    |      Yes      | Yes |
| MQTT        |           |     Yes    |      Yes      |     |