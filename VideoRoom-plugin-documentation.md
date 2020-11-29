This is a plugin implementing a videoconferencing SFU (Selective Forwarding Unit) cluster of the Janus server. It tries to keep almost the same API with the videoroom plugin of Janus-gateway server, and scale it out by distributing different publishers to different backend Janus server, to make Janus-proxy can support mduore publishers in one videoconferencing room than the single Janus server. 

# Principle & Topology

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

Finally, Janus-proxy distribute all the publishers among the backend Janus server and balance the media traffic load, so that the Janus server can be scale out.

# Features

In this chaper, some interesting features of this Videoroom plugin would be described below, about What, Why, How.

## Room DB

As for Janus-gateway videoroom plugin, the room configuration is stored by a config file which is suitables for the case of tens of rooms. But Janus-cloud is designed for the cluster application, which need to deal with thousands of the video-conferencing rooms, including rapidly creation and deletion. So the database approach is chosen as the room persistence solution by Janus-cloud. As so far, VideoRoom plugin of Janus-cloud supports memory DB to store the room config info, and is going to support redis DB in the near future.

## Room auto destroy

For the original Janus-gateway videroom plugin, the room can only be destroyed dynamically by API so that the client must call the room-destroy API by manual to free the room's resources . But for the Internet environment, clients may disappear at anytime, which may result into the leak of the room resources. To solve this problem, Janus-cloud's videoroom plugins supports the room auto-destroy feature. When a room is idle for a specific time, this room would be destroyed automatically and the related resources would be reclaimed by system. This feature can ease the room management for client system effectly, and prevent from long-running resource leak.

## Backend sweeper


# Admin API

Besides the business API which is kept the same with janus-gateway (by WebSockets), the videoroom plugin also provides a set of RESTful APIs for efficient administration, by HTTP. The user's backend service can make use of them to convinently manage the videoroom plugin of janus-proxy, as well as the user's frontend client(like browser) make use of the business API for the normal funciton. 

The host address and port of URL of these REST APIs are indicated by the janus-proxy's configuration file, so that only the path would be provided for each API. 

## Plugin info

### Get the plugin info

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




## Room management

## Participant management

## Token management

## Forwarder management

