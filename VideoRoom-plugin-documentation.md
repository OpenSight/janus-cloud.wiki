This is a plugin implementing a videoconferencing SFU (Selective Forwarding Unit) cluster of the Janus server. It tries to keep almost the same API with the videoroom plugin of Janus-gateway server, and scale it out by distributing different publishers to different backend Janus server, to make Janus-proxy can support mduore publishers in one videoconferencing room than the single Janus server. 

# Topology

The following diagram shows how the Videoroom plugin works. 

```
      +-----------------------------------------------------+
      |                                                     |
      |                +----------------------------------------------------+
      |                |                                    |               |
      |                |                                    |               |
      |       +--------+-------+                   +--------+-------+       |
      |       |                |  WS           WS  |                |       |
      |       |     JanusA     +<----+        +--->+    JanusB      |       |
      |       |                |     |        |    |                |       |
      |       +--------+-------+     |        |    +--------+-------+       |
 Bob  |                ^             |        |             ^               | Alice
Media |                |             |        |             |               | Media
      |                |             |        |             |               |
      |                |        +----+--------+---+         |               |
      |                |        |                 |         |               |
      |                |        |   Janus-proxy   |         |               |
      |                |        |                 |         |               |
      |          Alice |        +----+--------+---+         |  Bob          |
      |          Media |             ^        ^             | Media         |
      |                |             |        |             |               |
      |                |           WS|        |WS           |               |
      |        +-------+-------+     |        |    +--------+------+        |
      +------->+    Alice      +-----+        +----+       Bob     +<-------+
               +---------------+                   +---------------+


```

Alice(from browser) make the WS connction with janus-proxy, attaches a videoroom handle and join a room as a publisher, Janus-proxy select one of the backend Janus server (e.g. JanusA) according to its selection algorithm, then attach a new handle, create an exclusive video room and join into this room as the only publisher on behave of Alice.So Alice make the peerconnection with JanusA and send his media to it. Bob joins later, so does for him by Janus-proxy except select JanusB as his backend server. So Bob make the peerconnection with JanusB and send his media to it. When Alice is aware of Bob's attendance, he attaches a new handle with Janus-proxy and join as a subscriber to Bob, Janux-proxy attaches a new handle with the JanusB(Bob's backend server), joins the Bob's room as subscriber on behave of Alice, so that Alice make the peerconnection with JanusB and receive Bob's media from it. So does for Bob.

finally, Janus-proxy distribute all the publishers among the backend Janus server and balance the media traffic load, so that the Janus server can be scale out.

# Feature details

# Admin API

Besides the business API which is kept the same with janus-gateway (by WebSockets), the videoroom plugin also provides a set of RESTful APIs for efficient administration, by HTTP. The user's backend service can make use of them to convinently manage the videoroom plugin of janus-proxy, as well as the user's frontend client(like browser) make use of the business API for the normal funciton. 

The host address and port of URL of these REST APIs are indicated by the janus-proxy's configuration file, so that only the path would be provided for each API. 

## plugin info

### get the plugin info

* Http Method: GET
* URL Path: /plugins/videoroom
* Params: 

```
No
```

* Response Content

```
{
    'package': <the plugin's unique package name, i.e. janus.plugin.videoroom>,
    'version': <version number>,
    'version_str': <version string>,
    'name': <the plugin's text name, i.e. JANUS VideoRoom plugin>,
    'author': <the plugin's author>,
    'description': <the plugin's description>,
    'handles': <number of the current handles>,
    'rooms': <number of the current rooms>
}

```




## room management

## participant management

## token management

## forwarder management

