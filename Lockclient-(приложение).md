### Описание
Клиент для работы с LockServer. Необходимо добавить в phpd.conf:
```
LockServer {
	privileged;
}
```
Объект можно получить так:
```php
<?php
$this->lockClient = Daemon::$appResolver->getInstanceByAppName('LockClient');
?>
```
И далее вызвав вызвав метод _job()_, указав в нем идентификатор выполняемой работы и функции обратного вызова:
```php
<?php
$appInstance = $this;
$this->lockClient->job('Test',true,
	function($jobname,$command,$client) use ($appInstance) {
                // Работа выполняется в воркере Daemon::$process->pid
                // RUN
		Daemon::$process->log($jobname);
                // Test
		Daemon::$process->log($command);
                // LockClient
		Daemon::$process->log(get_class($client));
                // Можно завершить так:
                $client->done($jobname);
                // Можно завершить так:
                $client->failed($jobname);
                // Можно завершить так:
                $appInstance->lockClient->done('Test');
	},
	function($jobname,$command,$client) {
                // Успешно завершена (номер процесса не передается)
                // DONE
		Daemon::$process->log($jobname);
                // Test
		Daemon::$process->log($command);
                // LockClient
		Daemon::$process->log(get_class($client));
	},
	function($jobname,$command,$client) {
                // Завершена с ошибкой (номер процесса не передается)
                // FAILED
		Daemon::$process->log($jobname);
                // Test
		Daemon::$process->log($command);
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



