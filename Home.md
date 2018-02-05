## Описание

ruantiblock - решение позволяющее использовать выборочную проксификацию (посредством tor либо VPN-соединения) для доступа к заблокированным ресурсам из блэклиста с сайтов [http://antizapret.info](http://antizapret.info) или [http://rublacklist.net](http://rublacklist.net). При этом доступ к остальным ресурсам осуществляется напрямую. Написано на shell, "по мотивам" статьи [https://habrahabr.ru/post/270657](https://habrahabr.ru/post/270657). Включает в себя, помимо текстового парсера, функции управления правилами iptables и списками ipset. Можно включать и отключать в любой момент, не нуждается в перезагрузке роутера при обновлении блэклиста (принудительно перезапускает dnsmasq). Может работать как с tor, так и с VPN конфигурацией. Парсер написан на awk и не требует установки дополнительных пакетов. Из зависимостей только tor (если используется tor-конфигурация) и, опционально, idn для преобразования кириллических доменов в punycode.

Решение создавалось для домашнего роутера с прошивкой от Padavan'а ([https://bitbucket.org/padavan/](https://bitbucket.org/padavan/)), хотя ни что не мешает использовать и в других Linux, при изменении некоторых настроек конфигурации...


## Требования

+   Прошивка с ipset (любые сборки Padavan, кроме nano)
+   Развёрнутый репозиторий Entware


## Зависимости

+   Установленный и настроенный tor (для конфигурации с его использованием)
+   Конвертор idn (для преобразования кириллических доменов в punycode)


## Установка

**1. Установка пакетов из репозитория Entware:**

    opkg install idn tor tor-geoip

**2. Скрипт ruantiblock.sh необходимо скачать в `/opt/usr/bin` и разрешить выполнение:**

    mkdir -p /opt/usr/bin
    wget --no-check-certificate -O /opt/usr/bin/ruantiblock.sh https://raw.githubusercontent.com/gSpotx2f/ruantiblock/master/opt/usr/bin/ruantiblock.sh
    chmod +x /opt/usr/bin/ruantiblock.sh

**3. Также стартовый скрипт S40ruantiblock необходимо скачать в `/opt/etc/init.d` и разрешить выполнение:**

    wget --no-check-certificate -O /opt/etc/init.d/S40ruantiblock https://raw.githubusercontent.com/gSpotx2f/ruantiblock/master/opt/etc/init.d/S40ruantiblock
    chmod +x /opt/etc/init.d/S40ruantiblock

**4. Далее, заменить файл конфигурации torrc `/opt/etc/tor/torrc`:**

    mv -f /opt/etc/tor/torrc /opt/etc/tor/torrc.default
    wget --no-check-certificate -O /opt/etc/tor/torrc https://raw.githubusercontent.com/gSpotx2f/ruantiblock/master/opt/etc/tor/torrc

В файле `/opt/etc/tor/torrc` в параметре `TransListenAddress 192.168.0.1` ip-адрес LAN интерфейса роутера должен быть актуальным.

Файлы, создаваемые скриптом в процессе работы, будут располагаться в директории `/opt/var/ruantiblock/` (будет создана автоматически при первом запуске скрипта).


## Настройка скрипта ruantiblock.sh

По умолчанию скрипт работает в tor-конфигурации (`PROXY_MODE=1`) и, обычно, не требует настройки. Единственная переменная, на которую стоит обратить внимание - это `BLOCK_MODE`. Она определяет способ обхода блокировок: ip - все заблокированные ip адреса сразу загружаются в список ipset (жесткий вариант блокировки - провайдер просто дропает пакеты на все ip адреса из реестра, и заблокированными оказываются все сайты висящие на одном ip); FQDN - список ipset формирует dnsmasq, записи добавляются и удаляются динамически на основе DNS-запросов и таймаута (работает с провайдерами выполняющими блокировку по FQDN или URL). По умолчанию используется второй вариант - `BLOCK_MODE=2`. Если же ваш провайдер выполняет блокировку по ip, то необходимо изменить на `BLOCK_MODE=1`. Также отключение разрешения DNS-имен через альтернативный DNS-сервер значительно уменьшает размер итогового конфига dnsmasq (если Ваш провайдер не использует DNS-спуфинг): `ALT_NSLOOKUP=0`.

В конфигурации с использованием VPN нужно включить поддержку VPN: переменная `PROXY_MODE=2`. А также, разумеется, необходимо настройть VPN-соединение в веб-интерфейсе прошивки.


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

По завершении настройки перезагрузите роутер. После первого старта ruantiblock.sh автоматически начнется обновление блэклиста. Поскольку сразу после запуска роутера конфигурационный файл `/opt/var/ruantiblock/ruantiblock.dnsmasq` отсутствует, то dnsmasq не сможет запуститься до конца обновления ruantiblock.sh и будет сильно ругаться в лог. Когда процесс обновления завершится, файл `/opt/var/ruantiblock/ruantiblock.dnsmasq` будет создан и dnsmasq начнет нормально функционировать...

Или можно без перезагрузки роутера. Просто выполните в консоли:

    modprobe ip_set
    modprobe ip_set_hash_ip
    modprobe ip_set_hash_net
    modprobe ip_set_list_set
    modprobe xt_set
    /opt/etc/init.d/S35tor start
    /opt/etc/init.d/S40ruantiblock start

Обновление блэклиста с antizapret.info (только FQDN) занимает порядка 4-х минут на "чистом" RT-N56U B1 при стандартной конфигурации скрипта. Если использовать полный блэклист с rublacklist.net, то обновление длится около 10-ти минут. Скрипт ест около 50% CPU во время работы и где-то 15Мб. RAM под конец обработки списка...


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


## Установка ruantiblock в основную память роутера (для VPN-конфигурации)

В данной конфигурации скрипт будет размещаться в `/etc/storage/ruantiblock.sh`, а директория с данными в `/tmp/var/ruantiblock`. Нужно иметь в виду, что в данной конфигурации обновление блэклиста будет выполняться каждый раз при перезагрузке роутера, сразу после запуска.

**1. Скрипт ruantiblock.sh нужно скачать в `/etc/storage/ruantiblock.sh` и разрешить выполнение (после не забудьте записать хранилище во флеш-память):**

    wget --no-check-certificate -O /etc/storage/ruantiblock.sh https://raw.githubusercontent.com/gSpotx2f/ruantiblock/master/opt/usr/bin/ruantiblock.sh
    chmod +x /etc/storage/ruantiblock.sh


**2. В скрипте `/etc/storage/ruantiblock.sh` необходимо изменить следующие переменные:**

    USE_IDN=0                   # idn отключаем, ибо нужно ставить из entware (теряем ~200 русскоязычных FQDN в блэклисте)
    USE_HTML_STATUS=0           # отключаем страницу статуса в /opt/share/www/custom
    DATA_DIR="/tmp/var/${NAME}" # DATA_DIR в /tmp/var/ruantiblock
    INIT_SCRIPT="$0"            # это костыль для post_iptables_script.sh


**3. На странице `Персонализация -> Скрипты` в поле `Выполнить после перезапуска правил брандмауэра:` (или в `/etc/storage/post_iptables_script.sh`) добавьте следующие строки:**

    RUAB="/etc/storage/ruantiblock.sh"
    [ -f "$RUAB" ] && $RUAB renew-ipt


**4. На странице `LAN -> DHCP Server` в поле `Пользовательский файл конфигурации "dnsmasq.conf"` (или в `/etc/storage/dnsmasq/dnsmasq.conf`) добавьте следующую строку:**

    conf-file=/tmp/var/ruantiblock/ruantiblock.dnsmasq


**5. На странице `Персонализация -> Скрипты` в поле `Выполнить после полного запуска маршрутизатора:` (или в `/etc/storage/started_script.sh`) добавьте следующие строки:**

    mkdir -p /tmp/var/ruantiblock
    echo "" > /tmp/var/ruantiblock/ruantiblock.dnsmasq
    /etc/storage/ruantiblock.sh start
    /etc/storage/ruantiblock.sh update

*Запуск ruantiblock при старте роутера. Костыль: echo создаёт пустой конфиг, чтобы dnsmasq смог запуститься сразу без ошибок, не дожидаясь окончания обновления.*


**6. Задание для обновления в Cron. На странице `Администрирование -> Сервисы` включите Cron (`Сервис Cron (планировщик)?`) и в поле `Задания планировщика (Crontab):` (или в `/etc/storage/cron/crontabs/admin`) добавьте следующую строку:**

    0 5 */5 * * /etc/storage/ruantiblock.sh update


Также должен быть выполнен пункт 1 из раздела "Настройка прошивки" (раскомментировать строки с modprobe)...


При вычислении памяти, необходимой для итоговых файлов конфигурации dnsmasq и ipset (ruantiblock.dnsmasq и ruantiblock.ip), нужно умоножать на 2, поскольку скрипт при обработке блэклиста сначала пишет во временный файл, в это время текущие файлы (предыдущего обновления) также присутствуют, а потом перемещает в основной. Это сделано для того, чтобы если в процессе обновления блэклиста произойдут изменения в сетевой конфигурации (ppp-соединение дропнется или перезапустится dnsmasq и пр.), конфиги были загружены корректно. На данный момент, при BL_UPDATE_MODE=1 и BLOCK_MODE=2 (т.е. реестр с antizapret.info, только домены и конфигурация с dnsmasq), необходимо не менее 6 Мб. свободного места для DATA_DIR (в /tmp) и сам скрипт весит 36 Кб (/etc/storage).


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
    ruantiblock.sh status-html     # Обновление html-страницы статуса

Инфо можно увидеть по URL: [http://my.router/custom/ruantiblock.html](http://my.router/custom/ruantiblock.html), либо в консоли: `/opt/usr/bin/ruantiblock.sh status` или `/etc/storage/ruantiblock.sh status`, в зависимости от конфигурации.

После изменения конфигурации ruantiblock.sh необходимо обязательно выполнить удаление всех сетов и правил, а также обновление (если оно не запустилось автоматически):

    /opt/usr/bin/ruantiblock.sh destroy
    /opt/usr/bin/ruantiblock.sh start
    /opt/usr/bin/ruantiblock.sh update

или при установке в основную память:

    /etc/storage/ruantiblock.sh destroy
    /etc/storage/ruantiblock.sh start
    /etc/storage/ruantiblock.sh update


## Источники

Основная идея взята из статьи: [https://habrahabr.ru/post/270657](https://habrahabr.ru/post/270657). Всё, что относится к VPN отсюда: [https://github.com/DontBeAPadavan/rublock-via-vpn](https://github.com/DontBeAPadavan/rublock-via-vpn).
