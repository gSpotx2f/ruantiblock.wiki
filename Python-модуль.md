Дополнительный модуль-парсер, написан на Python3. Более экономно расходует оперативную память и, в целом, работает стабильнее чем lua. Не использует внешних утилит для преобразования текста (iconv, idn). Предпочтителен в ситуации нехватки оперативной памяти - скорость работы почти такая же как у lua-модуля, но системных ресурсов потребляет меньше, в условиях большого объёма данных...

## Подключение python-модуля

**1. Установка пакетов из репозитория Entware:**

    opkg install python3 python3-setuptools python3-openssl

**2. Модуль ruab_parser.py необходимо скачать в `/opt/usr/bin`:**

    wget --no-check-certificate -O /opt/usr/bin/ruab_parser.py https://raw.githubusercontent.com/gSpotx2f/ruantiblock/master/opt/usr/bin/ruab_parser.py

**3. Включить модуль в конфигурационном файле `/opt/etc/ruantiblock/ruantiblock.conf`:**

    BLLIST_MODULE_CMD="python3 /opt/usr/bin/ruab_parser.py"