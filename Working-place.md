## Файлы настроек

- /home/etc/owner - определяет имя пользователя владельца
- /home/etc/rc.local - специфичные настройки

## Cкрипт запуска системы

- установить имя хоста (хак для Afanasy)
- запустить /home/data/tools/mount_links.sh
- запустить syncthing
- запустить /home/etc/rc.local

## Прочие настройки

- /etc/rsyncd.conf.rescue - файл-шаблон для клонирования системы с текущего устройства
- /etc/rsyncd.pass.rescue - пароль к нему
- 

## Пользователи

- konstantin - 1111
- morevna - 2222
- nikolai - 1000
- anim - 1001
- nastya - 1002
- vocal - 1003

## Набор программ

```
apt-get install bindfs docker geany homebank jekyll filelight krdc shutter smartmontools smplayer

 git-lfs

syncthing

obs-studio

TurboVNC

```