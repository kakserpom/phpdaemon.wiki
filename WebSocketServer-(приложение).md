h3. Описапние

Это транспортное приложение представляет WebSocket сервер для phpDaemon.

h3. Опции

* *enable* (_0_)
Включает приложение.
* *listen* (_tcp://0.0.0.0_)
 Список адресов которые слушает сервер. Разделяются запятой.
 Допустимые форматы: _tcp://1.2.3.4[:65535]_ или _unix:/path/to/file_.
* *listen-port* (_8047_)
Порт по-умолчанию.
* *max-allowed-packet* (_16k_)
Максимально допустимый размер пакета.

h3. Использование

Ваше приложение должно получать ссылку на экземпляр WebSocketServer и вызывать addRoute() для добавления своих путей. Callback-функция пути должна возвращать новый экземпляр вашего класса, который наследуется от WebSocketRoute и определяет метод onFrame. Внутри метода onFrame мы можете обращаться к $this->client->sendFrame() для отправки пакетов клиенту.

Посмотрите [[Example of usage|http://github.com/kakserpom/phpdaemon/blob/master/app-examples/ExampleWebSocket.php]].