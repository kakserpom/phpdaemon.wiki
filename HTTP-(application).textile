h3. Description

This application provides HTTP server for phpDaemon. Incoming Websocket connections will be transferred to WebsocketServer application.

h3. Options

* *enable* (_0_)
 Enables application
* *listen* (_tcp://0.0.0.0_)
 What to listen by server. Values are delimited by comma.
 Allowed formats: _1.2.3.4[:65535]_ or _unix://path/to/file_
* *listen-port* (_80_)
 What port to listen.
* *allowed-clients* (_127.0.0.1_)
 IP addresses (separated by comma) allowed to make requests. CIDR-masks are supported
* *sendfile* (_0_)
 When turned on, response body is written into temporary file. The name of temporary file is passed to webserver with _X-Sendfile_ header. This behaviour is supported by lighttpd. FastCGI parameter _DONT_USE_SENDFILE_ deactives the option even if set to 1.
* *sendfile-dir* (_/dev/shm_)
 Path to store temporary files.
* *sendfile-prefix* (_fcgi-_)
 Temporary files prefix.
* *sendfile-only-by-command* (_0_)
 If sendfile is 1, enable sendfile behaviour only by FastCGI parameter _USE_SENDFILE_.
* *keep-alive* (_0s_)
Idle timeout before closing keep-alive connection. WARNING: When setting value other than 0, be aware that nginx and some other web-servers DO NOT SUPPORT keep-alive connections with FastCGI backends.

h3. Usage

HTTP server shall try to determine application through _AppResolver_, remember to configure it.