### Описание
Это приложение обеспечивает получение информации о состоянии демона по протоколу HTTP. Необходимо добавить в phpd.conf: 
```
ServerStatus {
    enable    1;
}
HTTP {
    enable 1;
    privileged;
}
```

Пример ответа:
```
Uptime: 1 day. 11 hour. 33 min. 51 sec.
State of workers:
        Total: 4
        Idle: 4
        Busy: 0
        Shutdown: 20
        Pre-init: 0
        Wait-init: 0
        Init: 0
```