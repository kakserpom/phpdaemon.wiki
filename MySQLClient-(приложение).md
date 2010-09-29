h3. Описание

Это приложение предоставляет клиент для самой популярной РСУБД под названием [[MySQL|http://mysql.com/]].

h3. Требования

Ничего не требуется.

h3. Опции

*Замечание:* всегда используйте prefix _mod-mysqlclient-_ перед названием опции. Пример: _mod-mysqlclient-enable_.

* *enable* (_0_)
 Включает приложение.
* *server* (_mysql://root@127.0.0.1_)
 Какие сервера использовать, через запятую.
 Допустимый формат: mysql://[_имя пользователя_[:_пароль_]]@_хост_[:_порт_].
* *port* (_3306_)
Порт по-умолчанию.
* *protologging* (_0_)
ОТЛАДКА: включает логирование сообщений между клиентом и сервером.

h3. Использование

В вашем приложении вам следует получать объект MySQLClient посредством @Daemon::$appResolver->getInstanceByAppName('MySQLClient')@
и использовать как описано ниже.

h4. Подготовка объекта соединения.

```php
/*
  @method getConnection
  @description Establishes connection.
  @param string Optional. Address.
  @return integer Connection's ID.
*/
```

Вам следует получить объект MySQLClientSession посредством метода @$MySQLClient->getConnection()@, затем вы можете положить ваш текущий запрос/сессию/что-нибудь еще в текущий контекст соединения (в свойство context).

Затем используйте:
```php
	$this->sql->onConnected(
				function($sql, $success) {
					if (!$success) {
						return;
					}
					// your connection-dependent code
				}
			);
```

h4. Выполнение запросов

```php
					$sql->query('SHOW VARIABLES', 
						function($sql, $success) {
							$sql->context->queryResult = $sql->resultRows; // save the result
							$sql->context->wakeup(); // wake up the request immediately
						}
					);
```

Когда callback-функция вызвана, @$sql->context@ содержит ваш объект, который вы туда положили перед этим. @$sql->resultRows@ хранит результат в виде массива ассоциативных массивов. @$sql->resultFields@ содержит поля ответа в виде массива ассоциативных массивов.

h4. Примеры

[[ExampleWithMySQL.php|http://github.com/kakserpom/phpdaemon/blob/master/app-examples/ExampleWithMySQL.php]]


