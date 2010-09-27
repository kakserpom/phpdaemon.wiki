h3. Описание

Это просто приложение предоставляет Flashpolicy сервер для phpDaemon. 

h3. Опции

*Замечание:* всегда используйте префикс _mod-flashpolicy-_ перед названием опции. Например: _mod-flashpolicy-listen_.

* *enable* (_0_)
Включает приложение.
* *listen* (_tcp://127.0.0.1,unix:/tmp/phpdaemon.fcgi.sock_)
 What to listen by server. Values are delimited by comma.
 Allowed formats: _1.2.3.4[:65535]_ or _unix://path/to/file_
* *listen-port* (_843_)
Порт по-умолчанию.
* *file* (dir_of_phpdaemon/conf/crossdomain.xml)
Путь к crossdomain.xml.

h3. Использование

...