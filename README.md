# Работа с NFS
    
Цель: научится самостоятельно разворачивать сервис NFS и подключать к нему клиентов

## Содержание

- [Подготовка](#подготовка)
- [Создание и экспорт директории](#создание-и-экспорт-директории)
- [Настройка клиента NFS](#настройка-клиента-nfs)
- [Проверка роботоспособности](#проверка-роботоспособности)

## Подготовка
ифыр
1. Запускаем две виртальные машины Ubuntu 24. Одна - для сервера, вторая - для клиента.

   сервер у нас получает IP 192.168.3.38, клиент - 192.168.3.39

2. На сервере устанавливам NFS server:

   bash:
   ```
   apt install nfs-kernel-server
   ```

3. Проверим активные порты. Нас интересуют tcp и udp порты 111 и 2049
   
   bash:
   ```
   ss -tunpl | grep -e 111 -e 2049
   ```
   получен результат:
   ```
   udp   UNCONN 0      0                  0.0.0.0:111        0.0.0.0:*    users:(("rpcbind",pid=1314,fd=5),("systemd",pid=1,fd=195))
   udp   UNCONN 0      0                     [::]:111           [::]:*    users:(("rpcbind",pid=1314,fd=7),("systemd",pid=1,fd=199))
   tcp   LISTEN 0      4096               0.0.0.0:111        0.0.0.0:*    users:(("rpcbind",pid=1314,fd=4),("systemd",pid=1,fd=188))
   tcp   LISTEN 0      64                 0.0.0.0:2049       0.0.0.0:*
   tcp   LISTEN 0      4096                  [::]:111           [::]:*    users:(("rpcbind",pid=1314,fd=6),("systemd",pid=1,fd=198))
   tcp   LISTEN 0      64                    [::]:2049          [::]:*
   ```

## Создание и экспорт директории

1. На сервере создаем директорию и задаем права
   
   bash:
   ```
   mkdir -p /srv/share/upload 
   chown -R nobody:nogroup /srv/share 
   chmod 0777 /srv/share/upload
   ```

3. Создаем правило, которое позволит экспортировать директорию

   bash
   ```
   cat << EOF > /etc/exports 
   /srv/share 192.168.3.39/32(rw,sync,root_squash)
   EOF
   ```

4. Делаем экспорт созданной выше директории

   bash:
   ```
   exportfs -r
   ```

   И проверяем командой `exportfs -s`:

   ```
   /srv/share  192.168.3.39/32(sync,wdelay,hide,no_subtree_check,sec=sys,rw,secure,root_squash,no_all_squash)
   ```
   
## Настройка клиента NFS

1. На клиентской машине устанавливаем NFS-клиента

   bash:
   ```
   apt install nfs-common
   ```

2. Прописываем fstab

   bash:
   ```
   echo "192.168.3.38:/srv/share/ /mnt nfs vers=3,noauto,x-systemd.automount 0 0" >> /etc/fstab
   ```

   и принудительно инициируем обновление сетевых файловых систем, прописанных в /etc/fstab

   bash:
   ```
   systemctl daemon-reload
   systemctl restart remote-fs.target
   ```

3. Теперь нужно обратиться к каталогу /mnt/ чтобы произошло автоматическое монтирование

   bash:
   ```
   cd /mnt/
   ```
   после чего можно проверить успешность монтирования:

   bash:
   ```
   mount | grep mnt
   ```
   результат:
   ```
   systemd-1 on /mnt type autofs (rw,relatime,fd=70,pgrp=1,timeout=0,minproto=5,maxproto=5,direct,pipe_ino=47817)
    192.168.3.38:/srv/share/ on /mnt type nfs (rw,relatime,vers=3,rsize=262144,wsize=262144,namlen=255,hard,proto=tcp,timeo=600,retrans=2,sec=sys,mountaddr=192.168.3.38,mountvers=3,mountport=36908,mountproto=udp,local_lock=none,addr=192.168.3.38)
   ```

## Проверка роботоспособности

1. На NFS-сервере

   В каталоге /srv/share/upload создаем тестовый файл

   bash:
   ```
   cd /srv/share/upload
   touch check_file
   ```

2. На NFS-клиенте

   Смотрим содержимое каталога /mnt/upload

   bash:
   ```
   ll /mnt/upload
   ```

   результат:
   ```
   -rw-r--r-- 1 root   root       0 Dec 14 10:52 check_file
   ```
3. Проверяем, что клиент подключится после перезагрузки

   bash:
   ```
   ll /mnt/upload
   ```

   результат:
   ```
   -rw-r--r-- 1 root   root       0 Dec 14 10:52 check_file
   ```

4. Проверяем работу сервера после перезапуска

   Проверяем наличие фалов в каталоге /srv/share/upload

   bash:
   ```
   root@nfss:~# ll /srv/share/upload/
   ```
   ```
   -rw-r--r-- 1 root   root       0 Dec 14 10:52 check_file
   ```

   Проверяем экспорты:

   bash:
   ```
   exportfs -s
   ```
   ```
   /srv/share  192.168.3.39/32(sync,wdelay,hide,no_subtree_check,sec=sys,rw,secure,root_squash,no_all_squash)
   ````

   Проверяем работу RPC

   bash:
   ```
   showmount -a 192.168.3.38
   ```
   ```
   All mount points on 192.168.3.38:
   192.168.3.39:/srv/share
   ```

5. Еще раз проверяем клиент:

   Перезагружаем машину с клиентом и проверяем RPC
   
   bash:
   ```
   showmount -a 192.168.3.38
   ```

   ```
   All mount points on 192.168.3.38:
   192.168.3.39:/srv/share
   ```

   Проверяем монтирование:

   bash:
   ```
   cd /mnt/
   mount | grep mnt
   ```

   результат:
   ```
   systemd-1 on /mnt type autofs (rw,relatime,fd=58,pgrp=1,timeout=0,minproto=5,maxproto=5,direct,pipe_ino=4130)
   192.168.3.38:/srv/share/ on /mnt type nfs (rw,relatime,vers=3,rsize=262144,wsize=262144,namlen=255,hard,proto=tcp,timeo=600,retrans=2,sec=sys,mountaddr=192.168.3.38,mountvers=3,mountport=39733,mountproto=udp,local_lock=none,addr=192.168.3.38)
   ```

   Проверяем ранее созданные файлы
   
   bash:
   ```
   ll upload/
   ```
   ```
   -rw-r--r-- 1 root   root       0 Dec 14 10:52 check_file
   ```

   Создаем еще один тестовый файл и проверяем результат

   bash:
   ```
   touch upload/final_check
   ll upload/
   ```

   результат:
   ```
   -rw-r--r-- 1 root   root       0 Dec 14 10:52 check_file
   -rw-r--r-- 1 nobody nogroup    0 Dec 14 11:34 final_check
   ```

   >Вывод: NFS успешно запущен и работает


   

## Структура проекта
* `README.md` — документация проекта.
* `nfss.log` — скрипт исполнения команд в терминале сервера
* `nfsc.log` — скрипт исполнения команд в терминале клиента
