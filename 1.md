# Дз SSH

## 1: Установка и настройка SSH-сервера
- Установил SSH-сервер на VPS.
- Проверил, что сервис запущен:
sudo systemctl status ssh
- Результат: active (running)
![1_ssh_active](screenshots/1_ssh_active.png)

## 2: Подключение к серверу
- Подключился к VPS по SSH:
ssh root@37.46.17.131
- Подключение успешно
![2_ssh_connected](screenshots/2_ssh_connected.png)

## 3: Копирование файлов 
- Скопировал файл на сервер:
scp test.txt root@37.46.17.131:/home
- Скопировал обратно на локальную машину:
scp root@37.46.17.131:/home/test.txt 
- Файл успешно передан
![3_copy_to_vps](screenshots/3_copy_to_vps.png)
![3_1_copy_to_pc](screenshots/3_1_copy_to_pc.png)

## 4: Работа с SSH-ключами
- Сгенерировал ключи:
ssh-keygen -t rsa -b 4096 -C "mykey"
- Публичный ключ добавлен на сервер для безпарольного входа:
type $env:USERPROFILE.ssh\mykey.pub | ssh root@37.46.17.131 "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys"
- Подключение по ключу успешно:
ssh -i $env:USERPROFILE.ssh\mykey root@37.46.17.131
![4_1_create_ssh](screenshots/4_1_create_ssh.png)
![4_3_connection_to_vps](screenshots/4_3_connection_to_vps.png)

---

## Итог
Выполнил 4 кейса, настроил ssh, сервер. Проверил передачу файлов, создал ключ и подключился по нему без пароля.

