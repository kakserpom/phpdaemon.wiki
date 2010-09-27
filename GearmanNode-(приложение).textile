h3. Описание

Это приложение представляет клиент к [[Gearman|http://gearman.org/]].

h3. Требования

Требуется установленный модуль [[pecl/gearman|http://pecl.php.net/package/gearman]].

h3. Опции

*Замечание:* всегда используйте префикс _mod-gearmannode-_ перед названием опции. Примр: _mod-gearmannodei-listen_.

* *enable* (_0_)
Включает приложение.
* *servers* (_127.0.0.1)
Какие сервера использовать, через запятую.
Допустимый формат: _1.2.3.4[:65535]_.
* *port* (_4730_)
Порт по-умолчанию.

h3. Использование

В вашем приложении вам следует получить объект GearmanClient из @Daemon::$appResolver->getInstanceByAppName('GearmanNode')->client@
и объект GearmanWorker из @Daemon::$appResolver->getInstanceByAppName('GearmanNode')->worker@.
Вы можете работать с этими объектами как описано по адресу [php.net/gearman|http://php.net/gearman]].