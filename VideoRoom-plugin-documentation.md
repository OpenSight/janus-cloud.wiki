This is a plugin implementing a videoconferencing SFU (Selective Forwarding Unit) cluster of the Janus server. It tries to keep almost the same API with the videoroom plugin of Janus-gateway server, and scale it out by distributing different publishers to different backend Janus server, to make Janus-proxy can support more publishers in one videoconferencing room than the single Janus server. 

# Topology

# Feature details

# Admin API

Besides the business API which is kept the same with janus-gateway (by WebSockets), the videoroom plugin also provides a set of RESTful APIs for efficient administration, by HTTP. The user's backend service can make use of them to convinently manage the videoroom plugin of janus-proxy, as well as the user's frontend client(like browser) make use of the business API for the normal funciton. 

The host address and port of URL of these REST APIs are indicated by the janus-proxy's configuration file, so that only the path would be provided for each API. 

## plugin info

### get the plugin info

* Http Method: GET
* URL Path: /plugins/videoroom
* Params: No
* Response Content

```
{
    'package': <>,
    'version': <>,
    'version_str': <>,
    'name': <>,
    'author': <>,
    'description': <>,
    'handles': <number of the current handles>,
    'rooms': <number of the current rooms>
}

```




## room management

## participant management

## token management

## forwarder management

