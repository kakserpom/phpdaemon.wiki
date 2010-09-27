h3. Description

This web-application provides abstract transport layer for WebSocketServer using long-polling and COMET.

h3. Options

*Note:* always use prefix _mod-fastcgi-_ before option name. Example: _mod-fastcgi-listen_.

* *enable* (_0_)
 Enables application
* *ipc-path* (_/tmp/WsOverComet-%s.sock_)
Path to IPC-socket.

h3. Usage

You should use HTTP/FastCGI transport to open access this application from the outside.
*Note:* you SHOULD turn off proxy buffering if you want to use proxying web-server. In case of nginx, use @proxy_buffering off;@.

Then, you should use javascript connector named [[WebSocketConnection]]


