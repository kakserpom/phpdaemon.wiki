Установить PHPDaemon в Gentoo можно через "специальный оверлей":http://github.com/silentroach/layman-phpdaemon.

Для добавления оверлея необходимо добавить файл с его описанием в layman.cfg:

bc. http://github.com/silentroach/layman-phpdaemon/raw/master/layman.xml

В итоге эта секция файла будет выглядеть примерно так:

bc. overlays  : http://www.gentoo.org/proj/en/overlays/repositories.xml
            http://github.com/silentroach/layman-phpdaemon/raw/master/layman.xml

Получаем список доступных оверлеев:

```console
sudo layman -L
```

И добавляем оверлей:

```console
sudo layman -a phpdaemon
```

Для установки PHPDaemon теперь остается только выполнить:

```console
emerge phpdaemon
```

На стабильных ветках дистрибутива некоторые пакеты придется размаскировать в связи с отсутствием их версионных архивов.