# S21_SimpleDocker

## Part1. Ready-made docker

* Возьмемо официальный docker-образ с nginx и выкачаем его при помощи команды `docker pull nginx`\
![pull_nginx](images/1.jpg)

* Далее удостоверимся в наличии образа через команду `docker images`\
![docker_images](images/2.jpg)

* Наконец, запустим docker-образ через команду `docker run -d [image_id|repository]`\
![docker_run_nginx](images/3.jpg)
```
-d: это флаг, который указывает Docker на запуск контейнера в фоновом режиме (detached mode). Это означает, что контейнер будет работать в фоновом режиме, и командная строка будет освобождена для дальнейшего использования.
```

* Удостоверимся, что контейнер успешно запустился через команду `docker ps`\
![docker_ps_1](images/4.jpg)

* Теперь посмотрим информацию о контейнере через команду `docker inspect [container_id|container_name]`\
![docker_inspect](images/5.jpg)

* Выведем размер контейнера

```docker inspect [container_id|container_name] --size | grep -i -e Size```\
![grep_size](images/6.jpg)

* А теперь - список замапленных портов 

```docker inspect [container_id|container_name] --size | grep -A 2 -i -e Exposed```\
![mapped_ports](images/7.jpg)

* И, наконец, IP контейнера

```docker inspect [container_id|container_name] --size | grep -i -e ipAddress```\
![docker_ipaddress](images/8.jpg)

* Остановим docker-образ командой `docker stop [container_id|container_name]` и проверим, что образ успешно остановился через уже знакомую команду `docker ps`\
![docker_stop](images/9.jpg)

* Теперь запустим docker-образ с портами 80:80 и 443:443 через команду 

`docker run -d -p 80:80 -p 443:443 nginx` 
 
 -p позволяет вам сопоставить порт на хост-машине с портом в контейнере, чтобы обеспечить доступ к приложению, запущенному в контейнере, извне контейнера\
![docker_run_8080](images/10.jpg))

* Удостоверимся, что все работает, открыв в браузере страницу по адресу `localhost`\
![docker_localhost](images/11.jpg)

* Наконец, перезапустим контейнер через команду `docker restart [container_id|container_name]` и проверим, что контейнер снова запустился командой `docker ps`\
![docker_restart](images/12.jpg)

# Part2. Operations with container

* Для начала прочтем конфигурационный файл `nginx.conf` внутри docker-контейнера через команду `docker exec`

```docker exec [container_id|container_name] cat /etc/nginx/nginx.conf```\
![docker_restart](images/13.jpg)

* Теперь создадим локальный файл `nginx.conf` при помощи команды `touch nginx.conf` и настроем в нем выдачу страницы-статуса сервера по пути `/status`\
![docker2_myconf](images/14.jpg)

* Наконец, перенесем созданный файл внутрь docker-образа командой `docker cp`

```docker cp nginx.conf [container_id|container_name]:/etc/nginx.conf```\
![docker2_cp](images/15.jpg)

* И перезапустим nginx внутри docker-образа командой

 `docker exec [container_id|container_name] nginx -s reload` 

-s является флагом для команды nginx, который указывает на то, что нужно отправить сигнал.reload (SIGHUP) процессу nginx, чтобы он перезагрузил конфигурацию.\
![docker2_exec_nginx](images/16.jpg)

* Убедимся, что все работает, проверив страницу по адресу `localhost/status`\
![docker2_new_conf](images/17.jpg))

* Теперь экспортируем наш контейнер в файл `container.tar` командой `docker export`\
![docker2_tar](images/18.jpg)

* Затем удалим образ командой `docker rmi -f [image_id|repository]`, не удаляя перед этим контейнеры\
![docker2_remove_nginx](images/19.jpg)

* После чего удалим остановленный контейнер командой

`docker rm [container_id|container_name]`\
![docker2_remove_container](images/20.jpg)

* Теперь импортируем контейнер обратно командой `docker import` и запустим импортированный контейнер уже знакомой командой `docker run` 

```docker import -c 'CMD ["nginx", "-g", "daemon off;"]' ./container.tar ngnix:import```\
![docker2_import](images/21.jpg)

* Наконец проверим, что по адресу `localhost/status` выдается страничка со статусом сервера nginx\
![docker2_localhost8080](images/22.jpg)

## Part3. Mini web server

* Чтобы создать свой мини веб-сервер, необходимо создать .c файл, в котором будет описана логика сервера (в нашем случае - вывод сообщения `Hello World!`), а также конфиг `nginx.conf`, который будет проксировать все запросы с порта 81 на порт 127.0.0.1:8080\
![docker3_server](images/23.jpg)\
![docker3_conf](images/24.jpg)

* Теперь выкачаем новый docker-образ и на его основе запустим новый контейнер 

```docker rin -d -p 81:81 nginx```\
![docker3_new_nginx](images/25.jpg)

* После перекинем конфиг и логику сервера в новый контейнер\
![docker3_copied](images/26.jpg)

* Затем установим требуемые утилиты для запуска мини веб-сервера на FastCGI, в частности `spawn-fcgi` и `libfcgi-dev` 

```apt-get install -y gcc spawn-fcgi lib-fcgi-dev ```\
![docker3_install](images/27.jpg)

* Наконец скомпилируем и запустим наш мини веб-сервер через команду `spawn-fcgi` на порту 8080\
![docker3_start_server](images/28.jpg)

* Чтобы удостовериться, что все работает корректно, проверим, что в браузере по адресу `localhost:81` отдается написанная нами страница\
![docker3_hello_world](images/29.jpg)


## Part4. Your own docker

* Напишем свой docker-образ, который собирает исходники 3-й части, запускает на порту `80`, после копирует внутрь написанный нами `nginx.conf` и, наконец, запускает `nginx` (ниже приведены файлы `run.sh` и `Dockerfile`, файлы `nginx.conf` и `server.c` остаются с 3-й части)

![docker4_runsh](images/30.jpg)\
![docker4_dockerfile](images/31.jpg)

* Соберем написанный docker-образ через команду `docker build`, при этом указав имя и тэг нашего контейнера\
![docker4_build.png](images/32.jpg)

* Теперь удостоверимся, что все собралось, проверив наличие соответствующего образа командой `docker images`\
![docker4_images.png](images/33.jpg)

* После запустим собранный docker-образ с мапингом порта `81` на порт `80` локальной машины, а также мапингом папки `./nginx` внутрь контейнера по адресу конфигурационных файлов nginx'а, и проверим, что страничка написанного сервера по адресу\
![docker4_run_server.png](images/34.jpg)


## Part5. Dockle

```
!!Примечание!!
Перед выполнением данного шага необходимо установить утилиту [dockle], инструкция по установке [https://github.com/goodwithtech/dockle]
```
```curl -L -o dockle.deb https://github.com/goodwithtech/dockle/releases/download/v0.4.14/dockle_0.4.14_Linux-64bit.deb```

```sudo dpkg -i dockle.deb```

* Просканируем docker-образ из предыдущего задания на предмет наличия ошибок командой `dockle [image_id|repository]`\
![part5_troubles.png](images/35.jpg)

* Далее исправим конфигурационные файлы docker-образа так, чтобы при проверке через утилиту `dockle` не возникало ошибок и предупреждений (для Part5 я создал отдельный контейнер с тэгом `part5`, куда подгрузил измененные конфиги)\
![part5_new_build.png](images/36.jpg)\
![part5_check_build.png](images/37.jpg)\
![part5_success.png](images/38.jpg)

## Part6. Basic Docker Compose


* Для начала остановим все запущенные контейнеры командой `docker stop`\
![docker6_remove.png](images/39.jpg)

* Затем изменим конфигурационные файлы (их можно найти в папке `src/part6_compose`)

* Теперь сбилдим контейнер командой `docker-compose build`\
![part6_build.png](images/40.jpg) 

* После необходимо поднять сбилженный контейнер командой `docker compose up`\
![part6_dockerup.png](images/41.jpg) 

*  Удостоверимся, что по адресу `localhost` отдается страничка с надписью `Hello World!`\
![part6_success.png](images/42.jpg)