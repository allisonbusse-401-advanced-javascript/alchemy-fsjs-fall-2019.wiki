In Socket.io we have the ability to namespace sockets, meaning we can assign them different paths. This helps to keep communication channels separate and minimize the number of TCP connections being used at the same time. 
You can set up a custom namespace by calling the _of_ function and providing a name after the default slash. Then on the server side, you tell the client to connect to that namespace. 

Within these namespaces, there's also the ability to define channels or rooms that sockets can join or leave. Once you join a room, you can target an event to the room with _to_ or _in_.