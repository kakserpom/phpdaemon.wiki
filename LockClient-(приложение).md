### Описание
Клиент для работы с LockServer. Используйте, если необходимо выполнить некоторые действия только в одном рабочем процессе. 

### Опции 
* servers (127.0.0.1) Какие сервера использовать, через запятую.
* port (_833_) Порт по-умолчанию.
* prefix
* protologging (true) включает логирование сообщений между клиентом и сервером.

### Использование
Необходимо добавить в conf/phpd.conf:
```
LockServer {
        protologging on; 
	privileged;
}
```

Объект можно получить так:
```php
<?php
$this->lockClient = Daemon::$appResolver->getInstanceByAppName('LockClient');
?>
```

И далее вызвать метод _job()_, указав в нем идентификатор выполняемой работы и функции обратного вызова. Если второй параметр _true_ - то джобы выстраиваются в очередь на захват лока:
```php
<?php
$appInstance = $this;
$this->lockClient->job('Test',true,
	function($command,$jobname,$client) use ($appInstance) {
                // Работа выполняется в воркере Daemon::$process->pid
                // RUN
		Daemon::$process->log($command);
                // Test
		Daemon::$process->log($jobname);
                // LockClient
		Daemon::$process->log(get_class($client));
                // Можно завершить так:
                $client->done($jobname);
                // А можно завершить так:
                //$client->failed($jobname);
	},
	function($command,$jobname,$client) { // Успешно завершена
                // DONE
                Daemon::$process->log($command);
                // Test
		Daemon::$process->log($jobname);
                // LockClient
		Daemon::$process->log(get_class($client));
	},
	function($command,$jobname,$client) { // Завершена с ошибкой 
                // FAILED
                Daemon::$process->log($command);
                // Test
		Daemon::$process->log($jobname);
                // LockClient
		Daemon::$process->log(get_class($client));
	}
);
?>
```

Чтобы снять блокировку вызываем метод done() или failed(). В примере ниже через две секунды снимается блокировка с успешным завершением работы:
```php
<?php
Daemon_TimedEvent::add(function($event) use ($appInstance) {
	$appInstance->lockClient->done('Test');
	$event->finish();
}, 1e6 * 2);
```



