This is a plugin to set up a media server cluster for video call (VOIP), based on Janus-gateway server. It keeps the same API with the videocall plugin of the orginal Janus-gateway except that only the websockets transport is supported by Janus-cloud. The video calls between the caller and callee, are distributed to the backend different Janus-gateway servers by this plugin, so that much more video calls can be processing at the same time.

# Principle & Topology

## single janus-proxy mode

The following diagram shows how the videcall plugin works in single proxy mode

```
                 +----------------+                      +----------------+
                 |                |                      |                |
        +------->+     JanusA     +<---------+           |    JanusB      |
        |        |                |          |           |                |
        |        +--------+-------+          |           +----------------+
        |                 ^                  |
        |                 |                  |
        |                 |                  |
        |                 |WS                |
        |                 |                  |
        |                 |                  |
        |                 |                  |
        |        +--------+--------+         |
        |        |                 |         |
        |        |   Janus-proxy   |         |
        |        |                 |         |
        |        +----+--------+---+         |
        |             ^        ^             |
        |             |        |             |
        |           WS|        |WS           |
+-------+-------+     |        |    +--------+------+
|    Alice      +-----+        +----+       Bob     |
+---------------+                   +---------------+

```

Alice(from browser) make the WS connction with janus-proxy, attaches a videocall handle and register himself. Bob also make the WS connction with janus-proxy, attaches a videocall handle and register himself too. At a moment, Alice make a call to Bob by sending a call request to janus-proxy. Janux-proxy firstly select one of the valid backend Janus server (e.g. JanusA) to deal with this call according its selection algorithm. Before relay the call request, Janux-porxy attach a new videocall handle on behave of Alice and register Alice for this handle. On the other hand, Janus-proxy attach another videocall handle on behave of Bob and register Bob for that handle. After that, Janux-proxy relay the call request to JanusA on behave of Alice, so that Alice makes the peerconnection with JanusA , Bob makes the peerconnection with JanusA, and they change their media through JanusA. 


Finally, Janus-proxy dipatch each video call to the different backend Janus server to scale out.

## multi Janus-proxy mode (In future)

In single Janus-proxy mode, thousands of calls can take effects concurrently, but how if more calls are required, e.g. millions of calls? The following diagram shows how muliti Janus-proxy mode works.

```
+--------------------------------------------------+        +--------------------------------------------------+
|                                                  |        |                                                  |
|                                                  |        |                                                  |
|                                                  |        |                                                  |
|                                                  |        |                                                  |
|                                                  |        |                                                  |
|     +------------------+                      +--v--------v----+                     +------------------+    |
|     |                  |                      |                |                     |                  |    |
|     |      JanusB      |      +-------------->+     JanusA     +<-------------+      |     JanusC       |    |
|     |                  |      |               |                |              |      |                  |    |
|     +------------------+      |               +----------------+              |      +------------------+    |
|                               |                                               |                              |
|                               |                                               |                              |
|                               |                                               |                              |
|                               |                                               |                              |
|                               |                                               |                              |
|                               |               +----------------+              |                              |
|                               |WS             | Redis cluster  |              |WS                            |
|                               |               +---^-------^----+              |                              |
|   Peer                        |                   |       |                   |                    Peer      |
|   Connection                  |                   |       |                   |                    Connection|
|                      +--------+--------+          |       |          +--------+---------+                    |
|                      |                 +----------+       +----------+                  |                    |
|                      |   Janus-proxyA  |                             |  Janus-proxyB    |                    |
|                      |                 +----------------------------->                  |                    |
|                      +----+------------+         Rest API            +----------+-------+                    |
|                           ^                                                     ^                            |
|                         WS|                                                     |WS                          |
|                           |                                                     |                            |
|                     +-----+---------+                                     +-----+---------+                  |
+---------------------+    Alice      |                                     |       Bob     +------------------+
                      +---------------+                                     +---------------+


```



# API compliance 

this APIs is compatible with the videoroom plugin of Janus-gateway util v0.10.7(2020-10-30)