# Домашнее задание к занятию «Репликация и масштабирование. Часть 1»

### Инструкция по выполнению домашнего задания

1. Сделайте fork [репозитория c шаблоном решения](https://github.com/netology-code/sys-pattern-homework) к себе в Github и переименуйте его по названию или номеру занятия, например, https://github.com/имя-вашего-репозитория/gitlab-hw или https://github.com/имя-вашего-репозитория/8-03-hw).
2. Выполните клонирование этого репозитория к себе на ПК с помощью команды `git clone`.
3. Выполните домашнее задание и заполните у себя локально этот файл README.md:
   - впишите вверху название занятия и ваши фамилию и имя;
   - в каждом задании добавьте решение в требуемом виде: текст/код/скриншоты/ссылка;
   - для корректного добавления скриншотов воспользуйтесь инструкцией [«Как вставить скриншот в шаблон с решением»](https://github.com/netology-code/sys-pattern-homework/blob/main/screen-instruction.md);
   - при оформлении используйте возможности языка разметки md. Коротко об этом можно посмотреть в [инструкции по MarkDown](https://github.com/netology-code/sys-pattern-homework/blob/main/md-instruction.md).
4. После завершения работы над домашним заданием сделайте коммит (`git commit -m "comment"`) и отправьте его на Github (`git push origin`).
5. Для проверки домашнего задания преподавателем в личном кабинете прикрепите и отправьте ссылку на решение в виде md-файла в вашем Github.
6. Любые вопросы задавайте в разделе «Вопросы по заданию» в личном кабинете.

Желаем успехов в выполнении домашнего задания.

---

### Задание 1

На лекции рассматривались режимы репликации master-slave, master-master, опишите их различия.

*Ответить в свободной форме.*

---

### Задание 2

Выполните конфигурацию master-slave репликации, примером можно пользоваться из лекции.

*Приложите скриншоты конфигурации, выполнения работы: состояния и режимы работы серверов.*

---
# Ответ: 

 1. Создаем сеть Docker
docker network create replication
<img width="632" height="34" alt="image" src="https://github.com/user-attachments/assets/22b11f1d-a2b5-4000-8968-e2c9f9c5510c" />

2. Создаем файл конфигурации мастера master.cnf

[mysqld]
server-id=1
log-bin=mysql-bin
binlog_format=ROW


3. Создаем Dockerfile для мастера Dockerfile_master
   

FROM mysql:8.0

COPY ./master.cnf /etc/mysql/conf.d/my.cnf
COPY ./master.sql /docker-entrypoint-initdb.d/start.sql

ENV MYSQL_ROOT_PASSWORD=12345

CMD ["mysqld"]

4. Создем файл инициализации мастера master.sql

CREATE USER 'repl'@'%' IDENTIFIED BY 'slavepass';
GRANT REPLICATION SLAVE ON *.* TO 'repl'@'%';
FLUSH PRIVILEGES;

5. Создаем файл конфигурации слейва slave.cnf

[mysqld]
server-id=2
read_only=1
 
 6. Создаем Dockerfile для слейва Dockerfile_slave
 
FROM mysql:8.0

COPY ./slave.cnf /etc/mysql/conf.d/my.cnf
COPY ./slave.sql /docker-entrypoint-initdb.d/start.sql

ENV MYSQL_ROOT_PASSWORD=12345

CMD ["mysqld"]

7. Создем файл инициализации слейва slave.sql
sql
CHANGE REPLICATION SOURCE TO
  SOURCE_HOST='mysql_master',
  SOURCE_USER='repl',
  SOURCE_PASSWORD='slavepass',
  SOURCE_SSL=1;

START REPLICA;

8. Собераем образы
bash
docker build -t mysql_master -f ./Dockerfile_master .
<img width="754" height="331" alt="image" src="https://github.com/user-attachments/assets/f187f8e4-d383-419b-aecd-383d21b35cc4" />

docker build -t mysql_slave -f ./Dockerfile_slave .
<img width="725" height="313" alt="image" src="https://github.com/user-attachments/assets/521e2e3b-7222-461e-a093-d779e9ed511d" />

Шаг 9. Запускаем контейнеры

sudo docker run --name mysql_master --net replication -p 3307:3306 -d mysql_master
<img width="912" height="29" alt="image" src="https://github.com/user-attachments/assets/b504b24d-b71e-4deb-a994-1a0d38c23db8" />


sudo docker run --name mysql_slave --net replication -p 3308:3306 -d mysql_slave
<img width="898" height="38" alt="image" src="https://github.com/user-attachments/assets/01b93f06-f340-40f8-a9ef-0bd08eecd0ed" />

Шаг 10. Проверяем статус и как работает реплика

 <img width="1113" height="73" alt="image" src="https://github.com/user-attachments/assets/8e6c32f6-9776-49a3-97d7-eaab93efcffb" />


docker exec -it mysql_slave mysql -uroot -p12345
В MySQL:


SHOW REPLICA STATUS\G
<img width="755" height="708" alt="image" src="https://github.com/user-attachments/assets/b3e3ba7d-c1e0-409e-be01-c6a2585014d5" />


## Дополнительные задания (со звёздочкой*)
Эти задания дополнительные, то есть не обязательные к выполнению, и никак не повлияют на получение вами зачёта по этому домашнему заданию. Вы можете их выполнить, если хотите глубже шире разобраться в материале.

---

### Задание 3* 

Выполните конфигурацию master-master репликации. Произведите проверку.

*Приложите скриншоты конфигурации, выполнения работы: состояния и режимы работы серверов.*


### Задание 1 

# Ответ: 
Конифигурация Maste-slave является скорее классической схемой для увеличения производительности чтения и созднаия резервных копии, где все изменения вносятся через узел.
а в схеме maste-master в данном случае обеспечивает большую отказоустойчивость , так какк есть возможность писать на   любой узел, но требующий более четкого контроля, так как могут быть конфликты данный.
 
