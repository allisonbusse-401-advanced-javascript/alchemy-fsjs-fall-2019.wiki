HTTP is a stateless communication protocol that occurs between a host and a client using a request and response pair. The client submits a request message via a URL that communicates the host and the action.

HTTP request actions are GET, POST, PUT, and DELETE. Some lesser used actions are HEAD, TRACE and OPTIONS. Once the request is sent, the server response with a status and message payloads. Status codes are grouped as:
* 1xx: informational messages
* 2xx: success messages
* 3xx: redirection messages
* 4xx: client error messages
* 5xx: server error messages

The ExpressJS framework uses the following methods mostly commonly for HTTP communications:
* req.body
* req.query
* req.originalUrl
* req.host
* req.accepts
* req.get
* res.status
* res.set
* res.send
* res.sendFile
* res.render
* res.redirect