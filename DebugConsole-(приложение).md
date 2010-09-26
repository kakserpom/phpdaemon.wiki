h3. Описание

Это транспортное приложение предоставляет интерактивную отладочную консоль для phpDaemon.

h3. Настройки

*Заметка:* всегда используйте префикс _mod-debugconsole-_ перед названием опции. Пример: _mod-debugconsole-listen_.

* *enable* (_0_)
Включает приложение.
* *listen* (_tcp://0.0.0.0_)
 Список адресов которые слушает сервер. Разделяются запятой.
Допустимые форматы: _1.2.3.4[:65535]_ or _unix://path/to/file_
* *listen-port* (_8818_)
Порт IP.
* *passphrase* (_secret_)
Пароль для аутентификации.

h3. Использование

[root@gf-home-server ~]# telnet 127.0.0.1 8818
Trying 127.0.0.1...
Connected to 127.0.0.1.
Escape character is '^]'.
Welcome! DebugConsole for phpDaemon.

login secret
OK.
eval echo 123;
123

