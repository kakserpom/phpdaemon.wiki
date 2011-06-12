# ExampleWebSocket
## Enabling
If you havn't enabled the `[[WebSocketServer|WebSocketServer-(application)]]`, do so by making a new file in `phpdaemon/conf/conf.d`:

    WebSocketServer {
        enable 1;
        listen-port 8047;
        listen 0.0.0.0;
    }

Now that the WebSocketServer is enabled, you can enable the example that uses it:

    ExampleWebSocket {
        enable 1;
    }

If you want to change the example you can just copy the file from `app-examples/ExampleWebSocket.php` to `applications/<something>.php` and change the classnames within too. And of course change it in the code above. You can have multiple app units running on one server. They just need to register themselves with unique route names.

Your websocket app is available from `ws://ip:<listen-port>/routeName`. I.e. using the configuration from here: `ws://127.0.0.1:8047/exampleApp`
