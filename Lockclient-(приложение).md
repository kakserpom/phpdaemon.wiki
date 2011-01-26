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
$this->LockClient->job(__CLASS__,true,
	function($jobname) use ($appInstance) {
                // Работа выполняется в воркере Daemon::$process->pid
                // RUN
		Daemon::$process->log($jobname);
	},
	function($r) {
                Успешно завершена (номер процесса не передается)
                // DONE
		Daemon::$process->log($r);
	},
	function($r) {
                Завершена с ошибкой (номер процесса не передается)
                // FAILED
		Daemon::$process->log($r);
	}
);
?>
```




