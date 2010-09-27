h3. Описание

Это приложение предоставляет простой telnet сервер для phpDaemon.

h3. Опции

*Замечание:* всегда используйте префикс _mod-telnethoneypot-_ перед названием опции. Пример: _mod-telnethoneypot-listen_.

* *enable* (_0_)
 Включает приложение.
* *listen* (_tcp://0.0.0.0_)
Список адресов которые слушает сервер. Разделяются запятой.
Допустимый формат: _tcp://1.2.3.4[:65535]_ или _unix:/path/to/file_
* *listen-port* (_23_)
 Порт по-умолчанию.

h3. Использование

```console
[root@gf-home-server phpdaemon.wiki]# telnet 127.0.0.1 23
Trying 127.0.0.1...
Connected to 127.0.0.1.
Escape character is '^]'.
ping
pong

```

h4. Статус

Застопорено. Приложение нуждается в майнтайнере.