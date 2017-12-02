# Установка средств виртуализации

Для настройки гипервизора KVM в CentOS 7 необходимо установить всего 
несколько пакетов, которые не входят в базовую установку системы. 

Используйте команду ниже чтобы выполнить установку недостающих пакетов:

`yum install qemu-kvm libvirt libvirt-python libguestfs-tools virt-install`

Включаем автозапуск службы libvirtd:

`systemctl enable libvirtd && systemctl start libvirtd`

Далее необходимо выполнить перезагрузку системы. Теперь проверьте загрузились ли модули ядра kvm и kvm_intel (только процессоры Intel). Для этого выполните команду:

```
# lsmod | grep kvm
kvm_intel             162153  0
kvm                   525259  1 kvm_intel
```

В случае успеха, у вас результат выполнения команды должен быть 
аналогичен моему. Для проверки подключения к KVM выполните команду:

`virsh sysinfo`

# Создание хранилища для ВМ

Выполним команду для создания представления пула хранения данных:

```
# virsh pool-define-as storage dir - - - - "/ storage"
Pool images defined
```

Для примера я использовал каталог `/images`. Вам нужно указать свой путь к каталогу для хранения файлов образов гостевых систем.

Проверим есть ли в списке добавленный нами пул хранения данных:

```
# virsh pool-list --all
Name State Autostart
-------------------------------------------
storage inactive no
```

Запускаем хранилище:

```
# virsh pool-start storage
Pool images started
```

# Закидываем образ CentOS на сервер

С помощью WinSCP (для Windows) по адресу `/var/lib/libvirt/boot/`
Для доступа к `/boot` – потребуется root-права. (Как вариант, подключаться WinSCP из под root’a) .

# Установка SPICE для подключения к ВМ 

[источник(1)](https://www.server-world.info/en/note?os=CentOS_7&p=kvm&f=5)
[источник(2)](https://www.server-world.info/en/note?os=CentOS_7&p=kvm&f=6)

_Installing Spice_

_1. If you have a KVM Virtual Machine that is currently using VNC as the console (the old default), after upgrading to version 0.9.4-23 (or higher) for libvirt, install the following RPMS on the host: _

_# yum install spice-server spice-client spice-protocol_

_With CentOS 6.3 and later, you may also want to install virt-viewer. _

_2. If the host machine is a fully graphical install, you might also want to install the following optional RPMS: _

_yum install cairo-spice ffmpeg-spice-libs ngspice pixman-spice spice-glib spice-gtk spice-gtk-python spice-gtk-tools spice-xpi_


