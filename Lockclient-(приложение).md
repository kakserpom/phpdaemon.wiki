### Описание
Клиент для работы с LockServer. Необходимо добавить 
```
LockServer {
	privileged;
}
в phpd.conf
```
Объект можно получить так:
```php
<?php
$this->LockClient = Daemon::$appResolver->getInstanceByAppName('LockClient');
?>
```
И далее вызвав вызвав метод _job()_, указав в нем идентификатор выполняемой работы и функции обратного вызова.
```php
<?php
$appInstance = $this;
$this->LockClient->job('Test',true,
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
	},
	function($r) {
                // Успешно завершена (номер процесса не передается)
                // DONE
		Daemon::$process->log($r);
	},
	function($r) {
                // Завершена с ошибкой (номер процесса не передается)
                // FAILED
		Daemon::$process->log($r);
	}
);
?>
```
Чтобы снять блокировку вызываем метод done() или failed(). В примере ниже через две секунды снимается блокировка с успешным завершением работы:
```php
<?php
Daemon_TimedEvent::add(function($event) use ($appInstance) {
	$appInstance->LockClient->done(__CLASS__);
	$event->finish();
}, 1e6 * 2);
```



