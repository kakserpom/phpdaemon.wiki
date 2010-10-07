### Описание
[[Asterisk|http://www.asterisk.org]] - это АТС с открытым исходным кодом. AMI - программный интерфейс (API) Asterisk для управления системой, который позволяет разработчикам отправлять команды на сервер, считывать результаты их выполнения, а так же получать уведомления о происходящих событиях в реальном времени. Приложение AsteriskDriver обеспечивает высокоуровневый интерфейс к AMI, позволяющий разработчикам контролировать сервер Asterisk из приложений асинхронного демона-фреймворка phpDaemon.

### Опции 
* enable (_0_) 
Включает приложение.
* server (_tcp://127.0.0.1_)
Какой сервер использовать, по-умолчанию.
 Допустимый формат: tcp://[_имя пользователя_[:_пароль_]]@_хост_[:_порт_].
* *port* (_5038_)
Порт по-умолчанию. 

### Использование
Перед тем как посылать команды и получать события с сервера, нужно получить сессию(сессии) соединения(соединений) в вашем приложении. 
В вашем приложении вы получаете объект AsteriskDriver посредством:
```php
<?php
$this->pbxDriver = Daemon::$appResolver->getInstanceByAppName('AsteriskDriver');
?>
```
#### Соединение
Далее получаете объект AsteriskDriverSession посредством:
```php
<?php
$session = $this->pbxDriver->getConnection();
// или
foreach($this->pbxConnections as $addr => $conn) {
    $session = $this->pbxDriver->getConnection($addr);
   // что-нибудь делаем...
}
?>
```
Добавляете (композиция) в него текущий контекст соединения посредством:
```php
<?php
$session->context = $this;
?>
```
При соединении:
```php
<?php
$session->onConnected(function($session, $status) {
    // ваш код, в зависимости от соединения
});
?>
```
При разрыве: 
```php
<?php
$session->onFinish(function($session) {
    // возможно запустить интервал реконнекта...
});
?>
```
Предположим у вас несколько серверов Asterisk с которых вы хотите получать события(events) и на которые вы хотите отправлять команды(actions).
Так же вы хотите отслеживать падение соединения(connection failed), и осуществлять реконнект:
_текст будет позже_

#### Немного о формате ввода-вывода
Хотя протокол AMI является строковым, драйвер при вводе-выводе работает с ассоциативными массивами. При получении ответа на действие или события все заголовки и их значения приводятся к нижнему регистру, если значение не содержит информацию, для которой важен регистр - например имя пира.

#### Отправка команд и получение ответа
Для отправки команды и получения ответа вы можете воспользоваться либо методом-помощником, который снабжен подробным комментарием из документации Asterisk, либо универсальным методом:
```php
<?php
action($action, $callback, array $params = null, array $assertion = null);
?>
```
В любом случае для каждой команды вы определяете функцию обратного вызова, в которую будет передан объект сессии соединения и ассоциативный массив пар заголовок-значение ответа. 
```php
<?php
$session->getSipPeers(function($session, $packet) {
    // $session->addr содержит адрес соединения
    // $session->context содержит контекст вызова (если был установлен)
    // $packet - это массив пар заголовок-значение ответа
    // что-нибудь делаем
})
// или
$session->getConfig('chan_dahdi.conf', array($this, 'doSomething'));
public function doSomething($session, $packet) {

}
// или
$session->action('Ping', function($session, $packet) {
    if($packet['response'] == 'success' && $packet['ping'] == 'pong') {
        // успешно сыграли в пинг-понг
    }    
});
// или
// $channel содержит канал из события
$session->redirect(array(
    'Channel' => $channel,
    'Context' => 'internal',
    'Exten' => '116',
    'Priority' => 1
), function($session, $packet) {
  // узнаем успешно или нет из ответа сервера содержащегося в ассоциативном массиве $packet
});
?>
```

Драйвер корректно обрабатывает, что порядок следования пакетов ответа не определен, корректно собирает составные пакеты ответа.

#### Получение событий сервера
Функция обратного вызова при наступлении события в данном соединении определяется один раз и передается методу onEvent():
```php
<?php
$session->onEvent(array($this, 'onPbxEvent'));
?>
```
Когда запущено несколько воркеров, чтобы не получилось, что события **канала**(характеризуются наличием уникального идентификатора(uniqueid) канала) кратны количеству воркеров(workers) можно воспользоваться таблицей блокировки. Вот пример, когда в качестве таблицы блокировки используется MongoDB коллекция(collection), которая позволяет ставить уникальный индекс на документ:
```php
<?php
$session->onEvent(array($this, 'onPbxEvent'));
// db.events.ensureIndex({"event": 1, "addr": 1}, {unique: true});
public function onPbxEvent($session, $event) {
	if(method_exists('Controller_PbxEventDispatcher', "{$event['event']}Handler")) {
		$handler = "{$event['event']}Handler";
		if(isset($event['uniqueid']) || isset($event['uniqueid1'])) {
			$appInstance = $this;
			$this->db->events->insert(
				array(
						'ts' => microtime(true),
						'event' => $event,
						'addr' => $session->addr
				),
				function($result) use ($appInstance, $session, $event) {
					if($result['err'] === null) {
						$handler = "{$event['event']}Handler";
						Controller_PbxEventDispatcher::$handler($appInstance, $session, $event);
					}
				}
			);
		}
		else {
			Controller_PbxEventDispatcher::$handler($this, $session, $event);
		}
	}
}
?>
```