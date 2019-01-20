## Описание

ruantiblock - решение позволяющее использовать выборочную проксификацию (посредством tor либо VPN-соединения) для доступа к заблокированным ресурсам из блэклиста с сайтов [http://antizapret.info](http://antizapret.info) или [http://rublacklist.net](http://rublacklist.net). При этом доступ к остальным ресурсам осуществляется напрямую. Написано на основе статьи [https://habrahabr.ru/post/270657](https://habrahabr.ru/post/270657). Включает в себя, помимо текстового парсера, функции управления правилами iptables и списками ipset. Можно включать и отключать в любой момент, не нуждается в перезагрузке роутера при обновлении блэклиста (принудительно перезапускает dnsmasq). Может работать как с tor, так и с VPN конфигурацией. При использовании VPN и awk-модуля не требует дополнительных пакетов и может быть установлено во внутреннюю память роутера.

Решение создавалось для домашнего роутера с прошивкой от Padavan'а ([https://bitbucket.org/padavan/](https://bitbucket.org/padavan/)), хотя ни что не мешает использовать и в других Linux, при изменении некоторых настроек конфигурации...


## Требования

+   Прошивка с ipset (любые сборки Padavan, кроме nano)


## Зависимости (для стандартной установки в /opt)

+   Развёрнутый репозиторий Entware
+   Установленный и настроенный tor (для конфигурации с его использованием)
+   Конвертор idn (для преобразования кириллических доменов в punycode)
+   Lua, luasocket, ltn12


## Установка

**1. Установка пакетов из репозитория Entware:**

    opkg install lua luasocket idn tor tor-geoip

**2. Модуль ltn12.lua необходимо скачать в `/opt/lib/lua`:**

    mkdir -p /opt/lib/lua
    wget --no-check-certificate -O /opt/lib/lua/ltn12.lua https://raw.githubusercontent.com/diegonehab/luasocket/master/src/ltn12.lua

**3. Скрипт ruantiblock.sh и модули необходимо скачать в `/opt/usr/bin` и разрешить выполнение:**

    mkdir -p /opt/usr/bin
    wget --no-check-certificate -O /opt/usr/bin/ruantiblock.sh https://raw.githubusercontent.com/gSpotx2f/ruantiblock/master/opt/usr/bin/ruantiblock.sh
    wget --no-check-certificate -O /opt/usr/bin/ruab.az-rbl.all.lua https://raw.githubusercontent.com/gSpotx2f/ruantiblock/master/opt/usr/bin/ruab.az-rbl.all.lua
    wget --no-check-certificate -O /opt/usr/bin/ruab.az.fqdn.sh https://raw.githubusercontent.com/gSpotx2f/ruantiblock/master/opt/usr/bin/ruab.az.fqdn.sh
    wget --no-check-certificate -O /opt/usr/bin/ruab.az-rbl.all.sh https://raw.githubusercontent.com/gSpotx2f/ruantiblock/master/opt/usr/bin/ruab.az-rbl.all.sh
    chmod +x /opt/usr/bin/ruantiblock.sh
    chmod +x /opt/usr/bin/ruab*

**4. Также стартовый скрипт S40ruantiblock необходимо скачать в `/opt/etc/init.d` и разрешить выполнение:**

    wget --no-check-certificate -O /opt/etc/init.d/S40ruantiblock https://raw.githubusercontent.com/gSpotx2f/ruantiblock/master/opt/etc/init.d/S40ruantiblock
    chmod +x /opt/etc/init.d/S40ruantiblock

**5. Далее, заменить файл конфигурации torrc `/opt/etc/tor/torrc`:**

    mv -f /opt/etc/tor/torrc /opt/etc/tor/torrc.default
    wget --no-check-certificate -O /opt/etc/tor/torrc https://raw.githubusercontent.com/gSpotx2f/ruantiblock/master/opt/etc/tor/torrc

В файле `/opt/etc/tor/torrc` в параметре `TransPort 192.168.1.1:9040` ip-адрес LAN интерфейса роутера должен быть актуальным.

Файлы, создаваемые скриптом в процессе работы, будут располагаться в директории `/opt/var/ruantiblock/` (будет создана автоматически при первом запуске скрипта).


## Настройка скрипта ruantiblock.sh и модулей

Обновление блэклиста может выполняться в 3-х режимах:

1. Режим ip - в этом режиме модули загружают из блэклиста все ip-адреса и диапазоны CIDR, которые содержатся в записях, и они сразу помещаются в соответствующие ipset'ы. Это жесткий вариант блокировки, когда провайдер просто дропает пакеты на все ip адреса из реестра, и заблокированными оказываются множество доменов висящих на одном ip.

2. Режим fqdn - в этом режиме из блэклиста извлекаются только записи, находящиеся в полях FQDN. Также в этих записях встречается некоторое кол-во ip адресов (сайты с ip-адресом вместо домена, типа: http://192.168.0.1, в блэклист попадают как домен 192.168.0.1). FQDN записи заносятся в конфиг dnsmasq и, далее, dnsmasq формирует временный список ipset по мере обращения к этим доменам - записи добавляются и удаляются динамически на основе DNS-запросов и таймаута. Этот вариант работает с провайдерами выполняющими блокировку по FQDN или URL.

3. Режим hybrid - этот режим работает так же как и fqdn, но из записей блэклиста в которых отсутствует доменное имя, в ipset'ы добавляются ip-адреса и CIDR диапазоны. Т.е. домены обрабатывает dnsmasq, а CIDR-подсети и ip-адреса без доменов помещаются сразу в ipset. Это режим по умолчанию.

В модулях-парсерах `ruab.az-rbl.all.lua` и `ruab.az-rbl.all.sh` режим работы определяет переменная `BLOCK_MODE` (ip, fqdn, hybrid). Модуль `ruab.az.fqdn.sh` работает только в режиме fqdn.

Изначально скрипт работает в tor-конфигурации (`PROXY_MODE=1`) и использует lua-модуль (`ruab.az-rbl.all.lua`). Shell-модули (awk) предназначены для тех случаев, когда нет возможности использовать lua (например, при установке ruantiblock во внутреннюю память роутера).

Модули-парсеры:

`ruab.az-rbl.all.lua` - универсальный модуль, работает с antizapret.info и rublacklist.net. Перменная `BL_UPDATE_MODE` определяет источник блэклиста: `antizapret` - antizapret.info, `rublacklist` - rublacklist.net. Это стандартный модуль, работает быстро, но требует установки lua из entware.

`ruab.az-rbl.all.sh` - универсальный модуль, работает с antizapret.info и rublacklist.net. Перменная `BL_UPDATE_MODE` определяет источник блэклиста: `antizapret` - antizapret.info, `rublacklist` - rublacklist.net. Написан на awk, не требует зависимостей и даже наличия entware на роутере. Работает значительно медленнее предыдущего парсера если используется awk из прошивки роутера (`/usr/bin/awk`). Однако, при использовании awk из entware (`/opt/bin/awk`) скорость работы значительно возрастает.

`ruab.az.fqdn.sh` - модуль только для списка FQDN с antizapret.info (http://api.antizapret.info/group.php?data=domain). Это опциональный упрощённый awk-модуль, работает немного быстрее чем `ruab.az-rbl.all.sh` в режиме fqdn.

В главном скрипте `ruantiblock.sh` используемый модуль определяется переменной `BLLIST_MODULE_CMD`.

Отключение разрешения DNS-имен через альтернативный DNS-сервер значительно уменьшает размер итогового конфига dnsmasq (если Ваш провайдер не использует DNS-спуфинг). Переменная `ALT_NSLOOKUP=0` в модулях-парсерах.

Для конфигурации с использованием VPN нужно включить поддержку VPN в `ruantiblock.sh`: переменная `PROXY_MODE=2`. А также, разумеется, необходимо настройть VPN-соединение в веб-интерфейсе прошивки.


## Настройка прошивки

**1. В веб-интерфейсе роутера на странице `Персонализация -> Скрипты` в поле `Выполнить после полного запуска маршрутизатора:` (или в `/etc/storage/started_script.sh`) раскомментируйте следующие строки:**

    modprobe ip_set
    modprobe ip_set_hash_ip
    modprobe ip_set_hash_net
    modprobe ip_set_list_set
    modprobe xt_set

**2. На странице `Персонализация -> Скрипты` в поле `Выполнить после перезапуска правил брандмауэра:` (или в `/etc/storage/post_iptables_script.sh`) добавьте следующие строки:**

    RUAB="/opt/usr/bin/ruantiblock.sh"
    [ -f "$RUAB" ] && $RUAB renew-ipt

**3. На странице `LAN -> DHCP Server` в поле `Пользовательский файл конфигурации "dnsmasq.conf"` (или в `/etc/storage/dnsmasq/dnsmasq.conf`) добавьте следующую строку:**

    conf-file=/opt/var/ruantiblock/ruantiblock.dnsmasq

**4. Также можно добавить задание для обновления в Cron (прим.: обновление списка каждый 5-й день в 05:00). На странице `Администрирование -> Сервисы` включите Cron (`Сервис Cron (планировщик)?`) и в поле `Задания планировщика (Crontab):` (или в `/etc/storage/cron/crontabs/admin`) добавьте следующую строку:**

    0 5 */5 * * /opt/usr/bin/ruantiblock.sh update

По завершении настройки перезагрузите роутер и выполните обновление:

    /opt/usr/bin/ruantiblock.sh update


Или можно без перезагрузки роутера. Просто выполните в консоли:

    modprobe ip_set
    modprobe ip_set_hash_ip
    modprobe ip_set_hash_net
    modprobe ip_set_list_set
    modprobe xt_set
    /opt/etc/init.d/S35tor start
    /opt/etc/init.d/S40ruantiblock start
    /opt/usr/bin/ruantiblock.sh update


## Настройки прошивки для VPN-конфигурации

(взято с [https://github.com/DontBeAPadavan/rublock-via-vpn/wiki](https://github.com/DontBeAPadavan/rublock-via-vpn/wiki))

**1. В веб-интерфейсе роутера на странице `VPN клиент` в поле `Расширенная конфигурация OpenVPN` допишите следующую команду:**

    route-noexec

Параметр `Направлять весь трафик через VPN интерфейс?` должен быть выставлен в `нет`.

**2. Содержимое поля `Выполнить скрипт после подключения/отключения к VPN-серверу:` приведите к следующему виду:**

    #!/bin/sh

    func_ipup()
    {
        echo 0 > /proc/sys/net/ipv4/conf/$IFNAME/rp_filter
        ip route flush table 1
        ip rule del table 1
        ip rule add fwmark 1 table 1 priority 1000
        ip route add default via $route_vpn_gateway table 1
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


## Установка ruantiblock во внутреннюю память роутера (для VPN-конфигурации)

В данной конфигурации скрипт будет размещаться в `/etc/storage/ruantiblock.sh`, а директория с данными в `/tmp/var/ruantiblock`. Нужно иметь в виду, что в данной конфигурации обновление блэклиста будет выполняться каждый раз при перезагрузке роутера, сразу после запуска.

**1. Скрипт ruantiblock.sh и необходимые модули нужно скачать в `/etc/storage` и разрешить выполнение:**

    wget --no-check-certificate -O /etc/storage/ruantiblock.sh https://raw.githubusercontent.com/gSpotx2f/ruantiblock/master/opt/usr/bin/ruantiblock.sh
    wget --no-check-certificate -O /etc/storage/ruab.az.fqdn.sh https://raw.githubusercontent.com/gSpotx2f/ruantiblock/master/opt/usr/bin/ruab.az.fqdn.sh
    wget --no-check-certificate -O /etc/storage/ruab.az-rbl.all.sh https://raw.githubusercontent.com/gSpotx2f/ruantiblock/master/opt/usr/bin/ruab.az-rbl.all.sh
    chmod +x /etc/storage/ruantiblock.sh
    chmod +x /etc/storage/ruab*


**2. В скрипте `/etc/storage/ruantiblock.sh` необходимо изменить следующие переменные:**

    PROXY_MODE=2                                            # режим VPN
    HTML_INFO=0                                             # отключаем страницу статуса в /opt/share/www/custom
    DATA_DIR="/tmp/var/${NAME}"                             # DATA_DIR в /tmp/var/ruantiblock
    INIT_SCRIPT="$0"                                        # это костыль для post_iptables_script.sh
    MODULES_DIR="/etc/storage"                              # директория в которой находятся модули для получения и обработки блэклиста
    BLLIST_MODULE_CMD="${MODULES_DIR}/ruab.az-rbl.all.sh"   # модуль ruab.az-rbl.all.sh


**3. В скрипте `/etc/storage/ruab.az-rbl.all.sh` необходимо изменить следующие переменные:**

    USE_IDN=0                   # отключаем idn (нет в прошивке)
    DATA_DIR="/tmp/var/${NAME}" # DATA_DIR в /tmp/var/ruantiblock


**4. На странице `Персонализация -> Скрипты` в поле `Выполнить после перезапуска правил брандмауэра:` (или в `/etc/storage/post_iptables_script.sh`) добавьте следующие строки:**

    RUAB="/etc/storage/ruantiblock.sh"
    [ -f "$RUAB" ] && $RUAB renew-ipt


**5. На странице `LAN -> DHCP Server` в поле `Пользовательский файл конфигурации "dnsmasq.conf"` (или в `/etc/storage/dnsmasq/dnsmasq.conf`) добавьте следующую строку:**

    conf-file=/tmp/var/ruantiblock/ruantiblock.dnsmasq


**6. На странице `Персонализация -> Скрипты` в поле `Выполнить после полного запуска маршрутизатора:` (или в `/etc/storage/started_script.sh`) добавьте следующие строки:**

    /etc/storage/ruantiblock.sh start
    /etc/storage/ruantiblock.sh update

*Запуск ruantiblock при старте роутера.*


**7. Задание для обновления в Cron. На странице `Администрирование -> Сервисы` включите Cron (`Сервис Cron (планировщик)?`) и в поле `Задания планировщика (Crontab):` (или в `/etc/storage/cron/crontabs/admin`) добавьте следующую строку:**

    0 5 */5 * * /etc/storage/ruantiblock.sh update


Также должен быть выполнен пункт 1 из раздела ["Настройка прошивки"](https://github.com/gSpotx2f/ruantiblock/wiki#%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-%D0%BF%D1%80%D0%BE%D1%88%D0%B8%D0%B2%D0%BA%D0%B8) (раскомментировать строки с modprobe)...

После установки не забудьте записать хранилище `/etc/storage` во флеш-память перед перезагрузкой роутера.

На данный момент, при использовании модуля `ruab.az-rbl.all.sh` (т.е. реестр с antizapret.info и конфигурация с dnsmasq) и разрешении имен через альтернативный DNS (`ALT_NSLOOKUP=1`), необходимо не менее 7 Мб. свободного места для DATA_DIR (в /tmp) и сами скрипты весят ~50 Кб (/etc/storage).


## Пользовательские записи в блэклисте

Можно добавлять собственные записи к списку блокировок (не заблокированные сайты на которые необходимо всегда ходить через прокси). Эта функция включается переменной `ADD_USER_ENTRIES=1` в основном скрипте `ruantiblock.sh`. Нужно создать текстовый файл с записями (ip, CIDR или FQDN, одна на строку) `/opt/var/ruantiblock/user_entries`, либо при установке во внутреннюю память: `/etc/storage/user_entries` (также необходимо изменить переменную `USER_ENTRIES_FILE="/etc/storage/user_entries"` в `ruantiblock.sh`). В записях FQDN можно задать DNS-сервер для разрешения данного домена (через пробел). Также можно комментировать строки (#).

Пример файла `user_entries`:

    # FQDN
    domain.net
    # FQDN с DNS-сервером
    sub.domain.com 8.8.8.8
    # FQDN с DNS-сервером и портом
    sub.domain.com 8.8.8.8#53
    # ip
    74.125.131.19
    # CIDR
    74.125.0.0/16


## Параметры запуска:

    ruantiblock.sh start           # Включение ruantiblock. Создаются списки ipset, правила iptables и пр. При первом запуске выполняется обновление блэклиста
    ruantiblock.sh stop            # Выключение ruantiblock. Очищаются все списки ipset, удаляются правила iptables. Трафик идет стандартным способом, tor или VPN не используется
    ruantiblock.sh destroy         # То же, что и stop + удаление всех списков ipset
    ruantiblock.sh restart         # Рестарт
    ruantiblock.sh update          # Обновление блэклиста и списков ipset
    ruantiblock.sh force-update    # Принудительное обновление блэклиста (может потребоваться в случае если предыдущее обновление выполнено некорректно или было прервано в процессе выполнения)
    ruantiblock.sh data-files      # Создание файлов ruantiblock.dnsmasq и ruantiblock.ip, без обновления сетевой конфигурации
    ruantiblock.sh total-proxy-on  # Включение режима полного прокси. Весь трафик всегда идёт через прокси (tor или VPN), списки блокировок не используются для фильтрации (работает при включенном ruantiblock)
    ruantiblock.sh total-proxy-off # Выключение режима полного прокси (работает при включенном ruantiblock)
    ruantiblock.sh status          # Вывод текущего статуса, а также общей инфо (кол-во записей в списках ipset, дату последнего обновления и пр.)
    ruantiblock.sh html-info       # Обновление html-страницы статуса

Инфо можно увидеть по URL: [http://my.router/custom/ruantiblock.html](http://my.router/custom/ruantiblock.html), либо в консоли: `/opt/usr/bin/ruantiblock.sh status` или `/etc/storage/ruantiblock.sh status`, в зависимости от установки.

После изменения конфигурации ruantiblock.sh необходимо обязательно выполнить удаление всех сетов и правил iptables, а также обновление:

    /opt/usr/bin/ruantiblock.sh destroy
    /opt/usr/bin/ruantiblock.sh start
    /opt/usr/bin/ruantiblock.sh update

или при установке в основную память:

    /etc/storage/ruantiblock.sh destroy
    /etc/storage/ruantiblock.sh start
    /etc/storage/ruantiblock.sh update


## Источники

Основная идея взята из статьи: [https://habrahabr.ru/post/270657](https://habrahabr.ru/post/270657). Всё, что относится к VPN, отсюда: [https://github.com/DontBeAPadavan/rublock-via-vpn](https://github.com/DontBeAPadavan/rublock-via-vpn).
