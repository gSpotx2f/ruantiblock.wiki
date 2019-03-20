Эта конфигурация предполагает использование VPN для доступа к заблокированным хостам. Ruantiblock будет установлен во внутреннюю память роутера. Конфигурация не требует зависимостей и развёрнутого репозитория Entware. Скрипты ruantiblock будут размещаться в `/etc/storage`, а директория с данными в `/tmp/var/ruantiblock`. Нужно иметь в виду, что в данной конфигурации обновление блэклиста будет выполняться каждый раз при перезагрузке роутера, сразу после запуска. Перед началом убедитесь, что на роутере настроен и работает VPN-клиент.


## Требования

+   Прошивка с ipset (любые сборки [Padavan](https://bitbucket.org/padavan/), кроме nano)


## Зависимости

+   Настроенный и работающий VPN-клиент


## Установка

**1. Скрипт ruantiblock.sh и необходимые модули нужно скачать в `/etc/storage` и разрешить выполнение:**

    mkdir -p /etc/storage/ruantiblock
    wget --no-check-certificate -O /etc/storage/ruantiblock.sh https://raw.githubusercontent.com/gSpotx2f/ruantiblock/master/opt/usr/bin/ruantiblock.sh
    wget --no-check-certificate -O /etc/storage/ruab_parser.sh https://raw.githubusercontent.com/gSpotx2f/ruantiblock/master/opt/usr/bin/ruab_parser.sh
    wget --no-check-certificate -O /etc/storage/ruantiblock/ruantiblock.conf https://raw.githubusercontent.com/gSpotx2f/ruantiblock/master/opt/etc/ruantiblock/ruantiblock.conf
    chmod +x /etc/storage/ruantiblock.sh
    chmod +x /etc/storage/ruab*

Файлы, создаваемые скриптом в процессе работы, будут располагаться в директории `/tmp/var/ruantiblock/` (будет создана автоматически при первом запуске скрипта).


## Настройка ruantiblock

**1. В конфигурационном файле `/etc/storage/ruantiblock/ruantiblock.conf` необходимо изменить следующие переменные:**

    DATA_DIR="/tmp/var/ruantiblock"                     # DATA_DIR в /tmp/var/ruantiblock
    PROXY_MODE=2                                        # режим VPN
    HTML_INFO=0                                         # отключаем страницу статуса в /opt/share/www/custom
    BLLIST_MODULE_CMD="/etc/storage/ruab_parser.sh"     # модуль ruab_parser.sh
    USE_IDN=0                                           # отключаем idn (нет в прошивке)
    USE_ICONV=0                                         # отключаем iconv (нет в прошивке)

**2. В скрипте `/etc/storage/ruantiblock.sh` необходимо изменить следующие переменные:**

    CONFIG_FILE="/etc/storage/ruantiblock/ruantiblock.conf" # путь к конфигурационному файлу
    INIT_SCRIPT="$0"                                        # костыль для post_iptables_script.sh

**3. В скрипте `/etc/storage/ruab_parser.sh` необходимо изменить следующие переменные:**

    CONFIG_FILE="/etc/storage/ruantiblock/ruantiblock.conf" # путь к конфигурационному файлу


## Настройка прошивки

(параметры для VPN взяты с [https://github.com/DontBeAPadavan/rublock-via-vpn/wiki](https://github.com/DontBeAPadavan/rublock-via-vpn/wiki))

**1. В веб-интерфейсе роутера на странице `Персонализация -> Скрипты` в поле `Выполнить после полного запуска маршрутизатора:` (или в `/etc/storage/started_script.sh`) раскомментируйте следующие строки:**

    modprobe ip_set
    modprobe ip_set_hash_ip
    modprobe ip_set_hash_net
    modprobe ip_set_list_set
    modprobe xt_set

и добавьте добавьте в конец две строки (запуск ruantiblock при старте роутера):

    /etc/storage/ruantiblock.sh start
    /etc/storage/ruantiblock.sh update

**2. На странице `Персонализация -> Скрипты` в поле `Выполнить после перезапуска правил брандмауэра:` (или в `/etc/storage/post_iptables_script.sh`) добавьте следующие строки:**

    RUAB="/etc/storage/ruantiblock.sh"
    [ -f "$RUAB" ] && $RUAB renew-ipt

**3. На странице `LAN -> DHCP Server` в поле `Пользовательский файл конфигурации "dnsmasq.conf"` (или в `/etc/storage/dnsmasq/dnsmasq.conf`) добавьте следующую строку:**

    conf-file=/tmp/var/ruantiblock/ruantiblock.dnsmasq

**4. На странице `VPN клиент` в поле `Расширенная конфигурация OpenVPN` (или в `/etc/storage/openvpn/client`) допишите следующую команду:**

    route-noexec

**5. Параметр `Направлять весь трафик через VPN интерфейс?` должен быть выставлен в `нет`.**

**6. Содержимое поля `Выполнить скрипт после подключения/отключения к VPN-серверу:` (или `/etc/storage/vpnc_server_script.sh`) приведите к следующему виду:**

    #!/bin/sh

    func_ipup()
    {
        echo 0 > /proc/sys/net/ipv4/conf/$IFNAME/rp_filter
        ip route flush table 1
        ip rule del table 1
        ip rule add fwmark 1 table 1 priority 1000
        ip route add default via $IPREMOTE table 1
        return 0
    }

    func_ipdown()
    {
       return 0
    }

    logger -t vpnc-script "$IFNAME $1"

    case "$1" in
    up)
      func_ipup
      ;;
    down)
      func_ipdown
      ;;
    esac

**7. Можно добавить задание для обновления в Cron (прим.: обновление списка каждый 5-й день в 05:00). На странице `Администрирование -> Сервисы` включите Cron (`Сервис Cron (планировщик)?`) и в поле `Задания планировщика (Crontab):` (или в `/etc/storage/cron/crontabs/admin`) добавьте следующую строку:**

    0 5 */5 * * /etc/storage/ruantiblock.sh update


**8. Запишите хранилище `/etc/storage` во флеш-память в web-интерфейсе роутера на странице `Администрирование -> Настройки -> Записать хранилище во флеш-память сейчас:` или в консоли:**

    PATH="/bin:/sbin:/usr/bin:/usr/sbin
    /sbin/mtd_storage.sh save

*Примечание: PATH нужен на случай если установлен Entware, он подсовывает свою утилиту touch вместо прошивочной, что приводит к краху mtd_storage.sh*


## Первый запуск

По завершении настройки выполните перезагрузку. После старта роутера должно начаться обновление блэклиста.

Или можно без перезагрузки роутера. Просто выполните в консоли:

    modprobe ip_set
    modprobe ip_set_hash_ip
    modprobe ip_set_hash_net
    modprobe ip_set_list_set
    modprobe xt_set
    /sbin/restart_vpn_client
    /etc/storage/ruantiblock.sh start
    /etc/storage/ruantiblock.sh update


После всего выше проделанного, попробуйте зайти на какой-нибудь заблокированный сайт с Вашего ПК или др. устройства в домашней сети.

Можно проверить идут ли пакеты через правила iptables (т.е. работает ли фильтрация правильно) в выводе статуса ruantiblock в консоли:

    /etc/storage/ruantiblock.sh status

Блок `Iptables rules:` содержит счётчики правил для ip-адресов, CIDR-диапазонов и ip-адресов, которые добавляет dnsmasq. При запросе заблокированного сайта или ip соответствующие счётчики растут.
