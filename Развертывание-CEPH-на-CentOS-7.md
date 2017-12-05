[Источник1](https://www.dmosk.ru/instruktions.php?object=ceph-centos7)


# Настройка фаервола

Начинаем с `sudo yum update`

Для корректной работы монитора Ceph требуется открыть порты. Это делается следующими командами:

`sudo firewall-cmd --zone=public --add-port=80/tcp --permanent`

`sudo firewall-cmd --zone=public --add-port=2003/tcp --permanent`

`sudo firewall-cmd --zone=public --add-port=4505-4506/tcp --permanent`

`sudo firewall-cmd --zone=public --add-port=6789/tcp --permanent `

`sudo firewall-cmd --zone=public --add-port=6800-7300/tcp --permanent `

`sudo firewall-cmd --zone=public --add-service=ceph-mon --permanent`

`sudo firewall-cmd --zone=public --add-service=ceph --permanent`

Чтобы изменения вступили в силу, вводим команду:

`sudo firewall-cmd --reload`

# Синхронизация времени
Для корректной работы Ceph требуется, чтобы на нодах кластера было одинаковое время, поэтому на всех серверах настраиваем синхронизацию последнего.

Для этого сначала установим ntp следующей командой:

`sudo yum install ntp`

Теперь открываем на редактирование cron:

`crontab -e`

И добавляем следующую строку:

`0 0 * * * /sbin/ntpdate 172.16.4.11` _в данной настройке cron каждую ночь в 00:00 будет выполняться синхронизация времени с сервером 172.16.4.11_

Чтобы не ждать ночи, разово актуализируем время:

`sudo ntpdate 172.16.4.11`

Чтобы время не сбивалось после перезагрузки, настроим аппаратное время:

`sudo hwclock --systohc  `

# Установка CEPH

Подключаемся к серверу CentOS 7, с которого будем устанавливать Ceph. Это может быть одна из нод кластера или отдельный компьютер. **Все последующие команды выполняем с него.**

## Установка Ceph-deploy

Распространение Ceph на все узлы кластера происходит при помощи Ceph-deploy. Чтобы его установить, создаем следующий файл:

`sudo vi /etc/yum.repos.d/ceph.repo`

и добавляем в него следующее:

```
[ceph-noarch]
name=Ceph noarch packages
baseurl=http://download.ceph.com/rpm-luminous/el7/noarch
enabled=1
gpgcheck=1
type=rpm-md
gpgkey=https://download.ceph.com/keys/release.asc" >> /etc/yum.repos.d/ceph.repo
```

Обновляем список пакетов:

`sudo yum update`

Теперь можно установить ceph-admin следующей командой:

`sudo yum install ceph-deploy`

Чтобы заранее обойти ошибку «_[ceph_deploy][ERROR ] RuntimeError: NoSectionError: No section: 'ceph'_», переименовываем наш репозиторий ceph:

`mv /etc/yum.repos.d/ceph.repo /etc/yum.repos.d/ceph-deploy.repo`

## Установка Ceph и создание кластера на всех нодах 

Создаем рабочий каталог следующей командой:

`mkdir ceph-admin`

и переходим в него:

`cd ceph-admin`

**Все последующие команды по управлению кластером стоит выполнять, находясь в нем.**

Создаем новый кластер

`ceph-deploy new --cluster-network 172.17.3.0/24 --public-network 172.17.2.0/24 cluster31 cluster32 cluster33`

Устанавливаем Ceph на все узлы кластера:

`ceph-deploy install --release luminous cluster31 cluster32 cluster33`

Так как ceph-deploy не всегда устанавливает свежую версию ceph, обновим каждую ноду:

```
ssh cluster31 'sudo yum update -y'
ssh cluster32 'sudo yum update -y'
ssh cluster33 'sudo yum update -y'
```

потом

`ceph-deploy gatherkeys cluster31 cluster32 cluster33`

далее 

`ceph-deploy osd create cluster31:vdb cluster31:vdc cluster31:vdd cluster32:vdb cluster32:vdc cluster32:vdd cluster33:vdb cluster33:vdc cluster33:vdd`


## Настройка кластера Ceph

### Создание и запуск мониторов

Выполним начальную настройку сервера монитора Ceph:

`ceph-deploy mon create-initial`

### Подготовка дисков

Диски, доступные на сервере можно посмотреть следующей командой:

`ceph-deploy disk list cluster31 cluster32 cluster33`




# Удалить Ceph-deploy:

`ceph-deploy uninstall cluster31 cluster32 cluster33`

`sudo yum remove ceph-deploy`

` rm /ceph-admin`

