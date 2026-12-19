# Взлом
**У нас уже всё готово для взлома, осталось главное - запустить kaiHEN на Свитч 2, и не получить брик.**

**Пункты кликабельны - нажмите чтобы узнать подробнее**


## Последняя проверка
- Перед активацией взлома, убедитесь, что у вас подходящая версия HOS - 23.0.1, если это не так, обновите консоль до этой версии по инструкции из раздела ``Подготовка`` (пока не готово)
- Для некоторых способов взлома требуется локальная сеть/wifi - без доступа к интернету, чтобы не получить SuperNAG
- Можно воспользоваться 90DNS, если вы достаточно рискованный/смелый/безбашенный
- Для некоторых способов установки требуется [Python3](https://www.python.org/downloads/) и [Node.js](https://nodejs.org/en/download) на ПК
- Вам стоит создать отдельный профиль на консоли для сохранения с эксплоитом. Так он надёжнее срабатывает, и вы его не затрёте используя разные хоумбрю для запуска дампов
- Кнопки в гайдах подписываются так: (X) - икс, (+) - плюс, (-) - минус и так далее


<br>

# Установка взлома
**Выберите подходящий вам вариант. Выбор варианта зависит от подготовленного сохранения, наличия/отсутствия SuperNAG, и наличия/отсутствия друзей на аккаунте в консоли.**

## Civilization VII
- Самый популярный метод, так как только его возможно использовать на голой консоли, без перенесённых сохранений/добавленных друзей.<br>
- Если консоль хоть раз подключалась к интернету после 10.11.26, этот метод становится недоступен из-за SuperNAG, впрочем, если взломать консоль другим методом, SuperNAG можно снять через специальное хоумбрю.
- Так же, взлом срабатывает лучше, если вы используете настоящий картридж Civ7 вместо Mig Switch, и если у вас стоит MicroSD Express вместо обычной.
- Консоль не должна быть в "режиме полёта", и игра работает стабильнее при подключении к сети/wifi - СТРОГО без доступа к интернету

<br>

<details>
<summary>Установка через прошитый Switch 1</summary>
<br>

1. Скачиваем сборку [UltraNX2](https://github.com/Ultra-NX/UltraNX2/releases/latest/) и распаковываем содержимое архива на MicroSD вашего Свитч 2 (Или скачайте [kaiHEN](https://github.com/SeanHeuc/kaihen/releases/latest))
1. Закидываем хоумбрю [Civ-Autoloader-S1](https://github.com/SeanHeuc/Civ-Autoloader/releases/latest/) на прошитый Свитч 1, в папку /switch 
1. Запускаем на Свитч 2 картридж/Mig Switch с Civilization VII, Заходим в сетевую игру - беспроводная - RS (Нажатие на правый стик) - (+) (кнопка плюс)
1. Заходим в ХБ Меню на прошитом Свитч 1 через R+Альбом - открываете Civ-Autoloader-S1, нажимаете "R"
1. Должна начаться передача сохранения с эксплоитом, ждите надписи "Install finished", и переходите к "Активации Взлома"

<br>

</details>



<details>
<summary>Установка через ESP32-S3</summary>
<br>

1. Скачиваем сборку [UltraNX2](https://github.com/Ultra-NX/UltraNX2/releases/latest/) и распаковываем содержимое архива на MicroSD вашего Свитч 2 (Или скачайте [kaiHEN](https://github.com/SeanHeuc/kaihen/releases/latest))
1. Скачиваете и достаёте папку с прошивкой для ESP32-S3 [Civ-Autoloader-esp32](https://github.com/SeanHeuc/Civ-Autoloader/releases/latest/)
1. Помещаем ваш файл "prod.keys" в эту папку с прошивкой для ESP32-S3<br>
(если вы скачаете его из интернета - ниндзя Нинтендо вас накажут)
1. Подключаем ESP32-S3 по USB к ПК
1. Заходим в папку с прошивкой для ESP32-S3, нажимаете shift + ПКМ по пустому месту - открыть в терминале
1. Вводим по очереди две команды

    ```sh
    py -m pip install esptool
    py -3 flash_prebuilt.py --keys .\prod.keys
    ```
    Команды для MAC/Linux
    ```sh
    python3 -m pip install esptool
    python3 flash_prebuilt.py --keys ./prod.keys
    ```
1. Запускаем на Свитч 2 картридж/Mig Switch с Civilization VII, выбрав отдельный профиль для эксплоита
1. Заходим в сетевую игру - беспроводная - RS (Нажатие на правый стик) - (+) (кнопка плюс)
1. С подключенным питанием к ESP32-S3 (можно не отключать от пк после установки прошивки выше), нажимаете на кнопку на плате
1. Должна начаться передача сохранения с эксплоитом, ждите надписи "Install finished", и переходите к "Активации Взлома"

<br>

</details>



<details>
<summary>Установка через Linux</summary>
<br>

Требуется полноценный Linux, с Wifi модулем. WSL под Windows не подойдёт из-за ограничений доступа к низкоуровневому Wi-Fi.<br>

1. Скачиваем сборку [UltraNX2](https://github.com/Ultra-NX/UltraNX2/releases/latest/) и распаковываем содержимое архива на MicroSD вашего Свитч 2 (Или скачайте [kaiHEN](https://github.com/SeanHeuc/kaihen/releases/latest))
1. Если у вас не стоит пароль sudo - задайте его командой passwd в терминале (вводимые символы будут невидимыми, не ошибайтесь, сбросить пароль будет очень сложно)

1. Скачиваем репозиторий Civ-Autoloader, и устанавливаем окружение

    ```sh
    cd ~
    git clone --recursive "https://github.com/SeanHeuc/Civ-Autoloader"
    cd Civ-Autoloader
    (cd third_party/CivSwitchFS && npm ci)
    (cd packages/userland && npm ci)
    cd packages/installer/linux
    npm install
    ```

1. Помещаем ваш файл "prod.keys" в папку: ~/Civ-Autoloader/packages/installer/linux/<br>
(если вы скачаете его из интернета - ниндзя Нинтендо вас накажут)
1. Запускаем на Свитч 2 картридж/Mig Switch с Civilization VII, выбрав отдельный профиль для эксплоита
1. Заходим в сетевую игру - беспроводная - RS (Нажатие на правый стик) - (+)
1. Вводим команды

    ```sh
    cd ~/Civ-Autoloader/packages/installer/linux
    node index.js --verbose
    ```
1. Должна начаться передача сохранения с эксплоитом, ждите надписи "Install finished", и переходите к "Активации Взлома"

<br>

</details>

<br>



## SmileBASIC 4 (Demo)
- Взлом доступен, если вы скачали "игру" заранее, и у вас нет SuperNAG - игра полноценно запускается

<br>

<details>
<summary>Установка через прошитый Switch 1</summary>
<br>

1. Скачиваем сборку [UltraNX2](https://github.com/Ultra-NX/UltraNX2/releases/latest/) и распаковываем содержимое архива на MicroSD вашего Свитч 2 (Или скачайте [kaiHEN](https://github.com/SeanHeuc/kaihen/releases/latest))
1. Закидываем хоумбрю [ezBasic](https://github.com/StonedModder/ezBasic/releases/latest/) на прошитый Свитч 1, в папку /switch 
1. Запускаем на Свитч 2 игру SmileBASIC 4, нажимаем "Make new program" - (X)
1. Заходим в ХБ Меню на прошитом Свитч 1 через R+Альбом - открываете ezBasic, подключаете type-c - type-c проводом к Свитч 2, нажимаете "A"
1. Должен начаться ввод bootstrap.bas, ждите надписи "Complete!"
1. Далее надо сохранить этот bootstrap, нажмите (X) - потом (-) и введите команду.<br>
Для работы тача, отключите "улучшение портативного режима" если у вас оно включено

    - Если у вас полная версия
  
        ```sh
        SAVE "TXT:NS2",0
        ```

    - Если у вас Demo
  
        ```sh
        PRGEDIT 0:C$="":FOR I=0 TO PRGSIZE(0)-1:C$=C$+PRGGET$() :NEXT:SAVEV "TXT:NS2",C$
        ```
1. Подтвердите через Enter или (A). Должно вылезти окно с сохранением файла, если его не появилось, а был только звук - нажмите стрелку вверх, и подтвердите ввод ещё раз на (A)
1. Закройте игру, и переходите к "Активации Взлома"

<br>

</details>



<details>
<summary>Установка через ESP32-S3</summary>
<br>

**WORK IN PROGRESS - В ПРОЦЕССЕ РАБОТЫ!**

<br>

</details>



<details>
<summary>Установка через Linux</summary>
<br>

**WORK IN PROGRESS - В ПРОЦЕССЕ РАБОТЫ!**

<br>

</details>

<br>



## Minecraft Bedrock
- Единственная надежда для тех, кто поймал SuperNAG, кто не скачивал другие игры заранее, не переносил в них сохранения
- Требует наличия на консоли аккаунта с хотя бы 1 добавленным другом

**WORK IN PROGRESS - В ПРОЦЕССЕ РАБОТЫ!**

<br>

<details>
<summary>Установка через прошитый Switch 1</summary>
<br>

**WORK IN PROGRESS - В ПРОЦЕССЕ РАБОТЫ!**

<br>

</details>

<br>

<details>
<summary>Установка через Linux</summary>
<br>
Требуется полноценный Linux, с Wifi модулем. WSL под Windows не подойдёт из-за ограничений доступа к низкоуровневому Wi-Fi.<br><br>

**WORK IN PROGRESS - В ПРОЦЕССЕ РАБОТЫ!**

<br>

</details>



## SeedSow Lullaby (Demo)
- Взлом доступен, если вы скачали "игру" заранее, и перенесли в игру сохранение через "Nintendo Switch Online"
    - Или перенесли сейв через JKSV-NX2, если уже взломали приставку другим методом, и хотите создать запасной вход
- Для установки взлома в эту игру, вам понадобится локальная сеть/wifi - без доступа к интернету


<br>

<details>
<summary>Установка через ПК</summary>
<br>

1. Скачиваем сборку [UltraNX2](https://github.com/Ultra-NX/UltraNX2/releases/latest/) и распаковываем содержимое архива на MicroSD вашего Свитч 2 (Или скачайте [kaiHEN](https://github.com/SeanHeuc/kaihen/releases/latest))
1. Скачиваем [seedsow-semi-untethered](https://gitlab.com/rushinz/seedsow-semi-untethered) и распаковываем в удобном месте
1. Запускаем на Свитч 2 игру SeedSow Lullaby, нажимаем (Y)
1. Заходим в папку seedsow-semi-untethered-main, открываем терминал (Shift + ПКМ - Открыть в Терминале)
1. Вводим команду, IPv4 вашего Switch 2 можно посмотреть в настройках - интернет на консоли

    ```sh
    node tools/upload-semi-untethered.cjs --host <SWITCH_2_IP>
    ```
1. Закройте игру, и переходите к "Активации Взлома"

<br>

</details>

<br>



## Jinki Resurrection (Demo)
- Взлом доступен, если вы скачали "игру" заранее, и перенесли в игру сохранение через "Nintendo Switch Online"
    - Или перенесли сейв через JKSV-NX2, если уже взломали приставку другим методом, и хотите создать запасной вход
    - Можно найти на картридже/на Mig Switch
- Для установки взлома в эту игру, вам понадобится локальная сеть/wifi - без доступа к интернету


<br>

<details>
<summary>Установка через ПК</summary>
<br>

1. Скачиваем сборку [UltraNX2](https://github.com/Ultra-NX/UltraNX2/releases/latest/) и распаковываем содержимое архива на MicroSD вашего Свитч 2 (Или скачайте [kaiHEN](https://github.com/SeanHeuc/kaihen/releases/latest))
1. Скачиваем репозиторий [Jinkies](https://github.com/cpypwn/Jinkies) - (Code - Download ZIP) и распаковываем в удобном месте
1. Запускаем на Свитч 2 игру Jinki Resurrection, нажимаем (Y)
1. Заходим в папку Jinkies-main, открываем терминал (Shift + ПКМ - Открыть в Терминале)
1. Вводим команду, IPv4 вашего Switch 2 можно посмотреть в настройках - интернет на консоли

    ```sh
    node tools/upload-semi-untethered.cjs --host <SWITCH_2_IP>
    ```
1. Закройте игру, и переходите к "Активации Взлома"

<br>

</details>

<br>







<br>

# Активация взлома