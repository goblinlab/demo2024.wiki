
## Топология сети
![](https://private-user-images.githubusercontent.com/170707279/333490136-10e5478f-9e5a-4f3a-9774-76e2ecfd74c3.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTcyNDk1MDYsIm5iZiI6MTcxNzI0OTIwNiwicGF0aCI6Ii8xNzA3MDcyNzkvMzMzNDkwMTM2LTEwZTU0NzhmLTllNWEtNGYzYS05Nzc0LTc2ZTJlY2ZkNzRjMy5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwNjAxJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDYwMVQxMzQwMDZaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT05YmMyY2Q4ZWVkNDdlYjk2YjliZWQ0ODhkMWU3OTk4MjBjMWIwNDQzZmRiYzYxNzI0OTUwODQxNWE0NDEwOTkzJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.OvtYJli5ODH4obyElemoUI0_OAAlZxh_bQ2McBXNXak)
## Таблица имен

Имя устройства | IPv4 | NIC
-- | -- | --
ISP | DHCP | INTERNET
  | 11.11.11.1/24 | ISP-HQ
  | 22.22.22.1/24 | ISP-BR
  | 33.33.33.1/24 | ISP-CLI
  |   |  
CLI | 33.33.33.33/24 | ISP-CLI
  | 44.44.44.2/24 | CLI-HQ-R
  | DHCP | INTERNET
  |   |  
HQ-R | 11.11.11.11/24 | ISP-HQ
  | 192.168.100.1/26 | HQ-SQ-SRV
  | 44.44.44.1/24 | CLI-HQ
  | 172.16.100.1/24 | TUNNEL
  |   |  
HQ-SRV | 192.168.100.2/26 | HQ-HQ-SRV
  | DHCP | 
  |   |  
BR-R | 22.22.22.22/24 | ISP-BR
  | 192.168.200.1/28 | BR-BR-SRV
  | 172.16.100.2/24 | TUNNEL
  |   |  
BR-SRV | 192.168.200.2/28 | BR-BR-SRV
  |   |  
HQ-CLI | 192.168.100.5/26 (DHCP) | HQ
  |   |  
HQ-AD | 192.168.100.2/26 | HQ

## Маски
<img width="703" alt="Снимок экрана 2024-06-01 в 18 58 01" src="https://github.com/sozornins/demo2024/assets/171429764/5647c15a-38c5-49f3-a341-d38b69aeda11">

## Настройка на HQ-R
<img width="625" alt="Снимок экрана 2024-06-01 в 19 01 57" src="https://github.com/sozornins/demo2024/assets/171429764/2fdf05a0-c84a-46d8-842f-42b4ac6fe3fb">
<br>Вводим команду ip a, смотрим на мак-адреса:<br>
<img width="600" alt="Снимок экрана 2024-06-01 в 19 03 00" src="https://github.com/sozornins/demo2024/assets/171429764/c834abd4-ec4a-467f-b4d8-963546d80b3f">
<br>У этой карты совпадает адрес с интерфейсом ens18. Соответственно, на этот интерфейс ставим адрес, соответствующий подключению, указанному в bridge.<br>
После того, как получилось сопоставить какой карте какой адрес назначить, переходим в настройку адресов:<br>
<img width="417" alt="Снимок экрана 2024-06-01 в 19 05 21" src="https://github.com/sozornins/demo2024/assets/171429764/9dd08f8d-7f91-4273-bf3c-c344b0d3e46d">
<br> Настройка будет выглядеть следующим образом:<br>
<img width="624" alt="Снимок экрана 2024-06-01 в 19 06 17" src="https://github.com/sozornins/demo2024/assets/171429764/16b660c3-1b56-4fed-8af7-8a662ddd534e">
<br>Вводим команду systemctl restart networking<br>
<br> Проверяем, что всё настроилось: <br>
<img width="628" alt="Снимок экрана 2024-06-01 в 19 09 35" src="https://github.com/sozornins/demo2024/assets/171429764/3282d562-15a1-44b8-b4bb-692efcc42309">
<br>Пробуем достучаться до ISP и интернета:<br>
<img width="546" alt="Снимок экрана 2024-06-01 в 19 10 17" src="https://github.com/sozornins/demo2024/assets/171429764/1b1f22c5-fff8-43c7-bc65-275467f138b7">
<br> Далее настроим NAT. Вводим команду nano /etc/nftables.conf <br>
<br>И заполняем файл следующим образом:<br>
<img width="624" alt="Снимок экрана 2024-06-01 в 19 12 01" src="https://github.com/sozornins/demo2024/assets/171429764/3cfa040b-4546-424a-ad62-ca40d71d397d">
<br>Следующий шаг – перезапустить службу и добавить её в автозагрузку. Для этого вводим команду: systemctl enable nftables && systemctl restart nftables <br>
При желании, можно ещё проверить статус службы. Если всё получилось успешно – вывод будет такой же, как на скриншоте<br>
<img width="625" alt="Снимок экрана 2024-06-01 в 19 13 08" src="https://github.com/sozornins/demo2024/assets/171429764/7ac57b46-9fb7-4d3a-8f08-559a4664f50e">
<br>Теперь необходимо настроить пересылку пакетов. Вводим команду nano /etc/sysctl.conf и убираем знак комментария напротив ipv4 (ipv6 НЕ ТРОГАЙ): 
<br>
<img width="625" alt="Снимок экрана 2024-06-01 в 19 14 24" src="https://github.com/sozornins/demo2024/assets/171429764/05b7d51f-c4fb-4edf-94cb-38d83f82eec0">
<br>Необходимо установить утилиту для реализации динамической адресации. Вводим команды: apt update && apt install frr -y<br>
Вводим команду nano /etc/frr/daemons и включаем поддержку для IPv4 и IPv6:<br>
Меняем только первые две строчки:<br>
<img width="627" alt="Снимок экрана 2024-06-01 в 19 15 48" src="https://github.com/sozornins/demo2024/assets/171429764/c1ce1a32-d5cc-40ba-aedf-f3b9b50e5f8f">
<br>После вводим следующую команду:<br>
<img width="630" alt="Снимок экрана 2024-06-01 в 19 23 45" src="https://github.com/sozornins/demo2024/assets/171429764/1470a4be-f42e-414a-ba34-28312572fef8">
<br>Теперь необходимо настроить саму маршрутизацию. Заходим в утилиту frr с помощью команды vtysh
<br>
<br>Последовательно вводим команды со скриншотов<br>
<img width="529" alt="Снимок экрана 2024-06-01 в 19 25 42" src="https://github.com/sozornins/demo2024/assets/171429764/9d6c04de-8e3f-419d-824c-88b8b94af607">
<br>Чтобы выйти из меню настройки роутера, пишем exit<br>
<br>Пока что настройка этого роутера закончена.<br>
<br>
<br>Объяснение протокола выбора маршрутизации:<br>
На сегодняшний день самыми распространенными являются четыре протокола: OSPF, EIGRP, BGP, RIP. Второй проприетарный, используется только на оборудовании Cisco, поэтому его выбрать нельзя. У протокола RIP есть недостаток в виде широковещательной рассылки векторов каждые 30 секунд, что приводит к ухудшению пропускной способности канала. OSPF лучше чем BGP потому что ospf имеет более высокую скорость сходимости и выбирает самый быстрый маршрут, в то время как BGP определяет лучший путь на основании политик.

## Настройка BR-R
Практически аналогично настраивается BR-R <br>
<img width="627" alt="Снимок экрана 2024-06-01 в 19 28 28" src="https://github.com/sozornins/demo2024/assets/171429764/b6dd7540-e695-41f0-9801-8f2118ebd31a">
<br>Переходим в файл nano /etc/network/interfaces <br>
<br>Заполняем следующим образом(не забывая про ip a и сопоставить интерфейсы с подключениями):<br>
<img width="905" alt="Снимок экрана 2024-06-03 в 22 42 52" src="https://github.com/goblinlab/demo2024/assets/171429764/9905cf03-0355-4f47-842c-b4f02390888d">

<br>После настройки вводим systemctl restart networking и проверяем через ip a то, что все адреса установились.<br>
<br>Теперь вводим nano /etc/nftables.conf и настраиваем файл следующим образом:<br>
<img width="596" alt="Снимок экрана 2024-06-01 в 19 30 25" src="https://github.com/sozornins/demo2024/assets/171429764/84cc761f-77d7-4176-bf5b-108c3ef75461">
<br>Следующий шаг – перезапустить службу и добавить её в автозагрузку. Для этого вводим команду: systemctl enable nftables && systemctl restart nftables<br>
<br>Проверяем с помощью команды статус<br>
<img width="622" alt="Снимок экрана 2024-06-01 в 19 31 53" src="https://github.com/sozornins/demo2024/assets/171429764/6afb2135-210d-4455-84af-d1d8656b07c6">
<br>Теперь необходимо настроить пересылку пакетов. Вводим команду nano /etc/sysctl.conf и убираем знак комментария напротив двух строк: <br>
<img width="620" alt="Снимок экрана 2024-06-01 в 19 33 10" src="https://github.com/sozornins/demo2024/assets/171429764/201ef16f-cae6-425b-93b3-1c9b1f3758d3">
<br>Необходимо установить утилиту для реализации динамической адресации. Вводим команды: apt update && apt install frr -y <br>
<br>Вводим команду nano /etc/frr/daemons и включаем поддержку для IPv4 и IPv6:<br>
<br>Должно получиться вот так:<br>
<img width="627" alt="Снимок экрана 2024-06-01 в 19 34 22" src="https://github.com/sozornins/demo2024/assets/171429764/12cd4c4e-c8f8-4b63-83cd-fcf8629c0b4f">
<br>Делаем вот так: <br>
<img width="629" alt="Снимок экрана 2024-06-01 в 19 35 04" src="https://github.com/sozornins/demo2024/assets/171429764/9b3eefe2-01e1-4c5c-abba-e1dd624bdf21">
<br>Теперь необходимо настроить саму маршрутизацию. Заходим в утилиту frr с помощью команды vtysh <br>
<br>Последовательно вводим команды со скриншотов:<br>
<img width="560" alt="Снимок экрана 2024-06-01 в 19 36 04" src="https://github.com/sozornins/demo2024/assets/171429764/37e890f6-f101-4486-87e7-67cbfe615a7c">
<br>Пока что настройка этого роутера закончена.<br>
<br>На этой же виртуальной машине вводим команды ping, вывод должен быть следующим:<br>
<img width="555" alt="Снимок экрана 2024-06-01 в 19 36 58" src="https://github.com/sozornins/demo2024/assets/171429764/f2969f79-8cd2-42bb-8942-a335b2f534d2">
<br>Добавляем вторую сетевую карту на BR-SRV (ISP-BR), перезагружаем виртуальную машину полностью. Теперь установим адрес на виртуальную машину BR-SRV, заходим в nano /etc/network/interfaces и вводим следующее:<br>
<img width="627" alt="Снимок экрана 2024-06-01 в 19 38 19" src="https://github.com/sozornins/demo2024/assets/171429764/8359c52e-70c3-4d4a-b166-7f7895db5fc6">
<br>Перезапускаем сервис systemctl restart networking и проверяем с помощью ip a что адрес установился:<br>
<img width="435" alt="Снимок экрана 2024-06-01 в 19 40 19" src="https://github.com/sozornins/demo2024/assets/171429764/c1bf3214-b51f-4e5a-b691-3641735c2a95">
<br>Не забываем переименовать: hostnamectl set-hostname br-srv.demo.prof<br>
<br>Проверяем, есть ли связь до 8.8.8.8 и, если есть, то ставим пакеты ssh, dnsmasc, chrony. После этого комментим настройку ens19 а настройк ens18 – раскоменчиваем.<br>
<br>Команды для установки пакетов (ssh, dnsmasq, без chrony):<br>
<img width="623" alt="Снимок экрана 2024-06-01 в 19 43 46" src="https://github.com/sozornins/demo2024/assets/171429764/64cb45bd-ad8a-424a-8c22-d5927865c8f1">
<br>Вторую машину (HQ-SRV), пробуем настроить по аналогии (добавляем вторую сетевую карту – назначаем соединение IPS-HQ, ставим адрес 11.11.11.12, шлюз – 11.11.11.1), устанавливаем те же пакеты (ssh, днс, хрони), после установки пакетов – стираем настройку интерфейса и переходим к следующему шагу.<br>
## Настройка HQ-R
<br>Вводим команду apt install isc-dhcp-server<br>
<br>Вводим команду nano /etc/init.d/isc-dhcp-server<br>
<br>В файл записываем строчку, выделенную красным:<br>
<img width="620" alt="Снимок экрана 2024-06-01 в 19 47 19" src="https://github.com/sozornins/demo2024/assets/171429764/33ae216e-75df-4533-bbce-5e6514f38ec1">
<br>Вводим команду nano /etc/dhcp/dhcpd.conf<br>
<br>В открывшемся фашз йле вносим следующую настройку:<br>
<img width="545" alt="Снимок экрана 2024-06-01 в 19 48 44" src="https://github.com/sozornins/demo2024/assets/171429764/3c1a19d3-33ac-4e36-baf3-9fc8a5b1a70f">
<br>То, что подчеркнуто красным – мак адрес сетевки сервера, его нужно посмотреть в настройках и внести (будет отличаться от того, что на скриншоте). Также обрати внимание на netmask и range. У тебя в задании они будут другие (смотри таблицу)<br>
<br>После этого вводим команду systemctl restart isc-dhcp-server.service и systemctl status isc-dhcp-server.service<br>
<br>Если видим что процесс выделен зеленым, запущенный (running)и всего два предупреждения (warning), то всё ок. Если всё красное – ищем опечатки. <br>
<br>Теперь на виртуальной машине HQ-SRV заходим в файл nano /etc/network/interfaces<br>
<br>Настраиваем интерфейс следующим образом:<br>
<img width="623" alt="Снимок экрана 2024-06-01 в 19 59 47" src="https://github.com/sozornins/demo2024/assets/171429764/db3197d7-45a7-4bb3-a111-a8214f13c3f4">
<br>Вводим команду systemctl restart networking <br>
<br>ip a<br>
<br>Вывод должен быть следующим:<br>
<img width="503" alt="Снимок экрана 2024-06-01 в 20 00 54" src="https://github.com/sozornins/demo2024/assets/171429764/fb03a8a3-4773-4fda-baa7-d4b5c82a862d">
<br>И, не выходя из машины, меняем ей имя: <br>
<img width="632" alt="Снимок экрана 2024-06-01 в 20 01 27" src="https://github.com/sozornins/demo2024/assets/171429764/a1fca0ab-6dfc-4e3a-be46-b60276c5531c">
<br>Далее создаём необходимых пользователей:<br>
<img width="641" alt="Снимок экрана 2024-06-01 в 20 03 06" src="https://github.com/sozornins/demo2024/assets/171429764/4eb1421f-7d9d-4649-959f-76eb2efaf65f">
<img width="646" alt="Снимок экрана 2024-06-01 в 20 03 32" src="https://github.com/sozornins/demo2024/assets/171429764/02715507-7b6b-4e35-8e1e-c5262c6a3fad">
## CLI
<br>Открываем "Пуск" -> открываем "Центр управления"также в поиске можно ввести cca)<br>
<img width="625" alt="Снимок экрана 2024-06-01 в 20 06 30" src="https://github.com/sozornins/demo2024/assets/171429764/d2abc9ed-1274-4408-9312-bf437d1a6de9">
<br>Выбираем "Центр управления системой" -> вводим пароль пользователя "root" -> нажимаем "ОК"<br>
<img width="622" alt="Снимок экрана 2024-06-01 в 20 07 13" src="https://github.com/sozornins/demo2024/assets/171429764/c5e27714-38a4-477d-b73c-bfac39866efc">
<br>Выбираем интерфейс "ens33" ->нажимаем "Дополнительно" -> в качестве сетевой подсистемы выбираем "NetworkManager (native)", чтобы далее выполнять настройки через значок в трее -> нажимаем "ОК"<br>
<img width="628" alt="Снимок экрана 2024-06-01 в 20 13 49" src="https://github.com/sozornins/demo2024/assets/171429764/cd7927e9-c8d7-42da-aa27-7ac63507319a">
<br>аналогичные действия выполняем и для интерфейса "ens35"<br>
<br>ens33 - в сторону ISP для доступа в Интернет<br>
<br>ens35 - для временного подключения с офисом HQ<br>
<br>ПКМ нажимаем на иконку в трее -> выбираем "Параметры соединений"<br>
<img width="246" alt="Снимок экрана 2024-06-01 в 20 15 21" src="https://github.com/sozornins/demo2024/assets/171429764/7c43524d-40dd-4828-87f1-b29611d21d27">
<br>Выбираем необходимое "Проводное соединение" -> нажимаем "Изменение проводного соединения"<br>
<img width="479" alt="Снимок экрана 2024-06-01 в 20 16 48" src="https://github.com/sozornins/demo2024/assets/171429764/b3ead7e9-cd59-41a7-87d8-8b59090a6c2a">
<br>При необходимости задаём понятное "Имя соединения" -> переходим на вкладку "Параметры IPv4" -> выбираем необходимый "Метод" -> отмечаем чек-бокс "Требовать адресацию IPv4 для этого соединения" <br>
<img width="629" alt="Снимок экрана 2024-06-01 в 20 18 24" src="https://github.com/sozornins/demo2024/assets/171429764/5f4b5504-1904-4ef6-bf34-8054233b099c">
<br>Также заходим в “Routes…” и прописываем следующее:<br>
<img width="454" alt="Снимок экрана 2024-06-01 в 20 19 47" src="https://github.com/sozornins/demo2024/assets/171429764/55a7de6d-01d9-4d73-9863-7bd141980f61">
<br>Ok -> Save <br>
<br>Выполняем аналогичные действия для настройки временного подключения к офису ISP:<br>
<img width="629" alt="Снимок экрана 2024-06-01 в 20 22 11" src="https://github.com/sozornins/demo2024/assets/171429764/100a2aef-7c6b-426c-9330-e3e5508694b1">
<br>ля того чтобы применить изменения необходимо "Отключить" и "Включить" необходимые проводные соединения, через иконку в трее:<br>
<img width="272" alt="Снимок экрана 2024-06-01 в 20 23 28" src="https://github.com/sozornins/demo2024/assets/171429764/ddad03e5-d5ab-4c1e-81c8-60481a69a4b3">
<br>Не забываем переименовать. Для этого в консоли пишем su, чтобы перейти в рута. <br>
<img width="630" alt="Снимок экрана 2024-06-01 в 20 24 50" src="https://github.com/sozornins/demo2024/assets/171429764/452bc09a-4ab3-41bb-8d30-8c5cd048e20a">
<br> <br>Создаем нового юзера <br>
<br>На клиенте создать необходимого пользователя можно через ЦУС -> выбрав вкладку "Локальные учётные записи"<br>
<img width="623" alt="Снимок экрана 2024-06-01 в 20 26 08" src="https://github.com/sozornins/demo2024/assets/171429764/1af46045-9f93-4ce0-96ce-ea4afc55afe1">
<br>вводим пароль пользователя "root" -> нажимаем "ОК"<br>
<br>Переходим "Локальные учётные записи":<br>
<img width="624" alt="Снимок экрана 2024-06-01 в 20 27 18" src="https://github.com/sozornins/demo2024/assets/171429764/fea73f69-e2b0-4fde-95d0-731d353e5595">
<br>В качестве "Новая учётная запись" пишим имя пользователя -> нажимаем "Создать"<br>
<br>т.к. нельзя создать пользователя с загланой буквы как указано в таблице 2 -> в "Комментарий:" можно указать "Admin" как в таблице 2 -> также задаём пароль и подтверждаем его -> нажимаем "Применить":<br>
<img width="626" alt="Снимок экрана 2024-06-01 в 20 28 14" src="https://github.com/sozornins/demo2024/assets/171429764/67f4a30e-07e1-4ed6-a447-900972a1cb21">
## Iperf3 HQ-R
<br>Необходимо установить пакет "iperf3" для проверки пропускной способности сети между серверами:<br>
<br>apt install -y iperf3<br>
<br>Выполнить запуск службы iperf3:<br>
<br>systemctl enable --now iperf3<br>
<br>запустим iperf3 в режиме клиента, используя флаг -c, и укажем хост, на котором работает сервер -> ISP (11.11.11.1):<br>
<br>iperf3 -c 11.11.11.1<br>
<img width="621" alt="Снимок экрана 2024-06-01 в 20 35 50" src="https://github.com/sozornins/demo2024/assets/171429764/cebd90c7-a388-4f31-b500-891811644d8a">
<br>Примерно такой же скрин надо приложить в отчет <br
<br> На всякий случай, установи сейчас на HQ-R chrony (apt install -y chrony)<br>

## Backup HQ-R
<br>Создаём файл по пути nano backup-script.sh:<br>
<img width="622" alt="Снимок экрана 2024-06-01 в 20 39 35" src="https://github.com/sozornins/demo2024/assets/171429764/c29e261c-a86f-482d-9b60-6c14d8d135e4">
<br>1. Задаём права на исполнение скрипту<br>
<br>2. Запускаем<br>
<br>3. Проверяем<br>
<img width="625" alt="Снимок экрана 2024-06-01 в 20 41 13" src="https://github.com/sozornins/demo2024/assets/171429764/f7a0ac11-b258-469a-b04e-8f5667f25ae0">
<br>Делаем то же самое на другой машине (BR-R).<br>

## SSH на HR-SRV
<br>Меняем порт на тот, что в задании (/etc/ssh/sshd_config) <br>
<img width="633" alt="Снимок экрана 2024-06-01 в 20 45 34" src="https://github.com/sozornins/demo2024/assets/171429764/ebf9a265-f77d-417a-839f-add5ab694ae5">
<br> Поправить файл nano /etc/hosts.allow
<img width="880" alt="Снимок экрана 2024-06-02 в 21 42 34" src="https://github.com/sozornins/demo2024/assets/171429764/ebf96627-7d4a-44a9-a8c4-3add5172cb24">
<br>Правим nftables на HQ-R. Учитываем. порт по заданию <br>
![photo1717346108](https://github.com/sozornins/demo2024/assets/171429764/a0b32dd0-770d-495a-a66b-0986d91a52e2)
<br>Следующий шаг – перезапустить службу и добавить её в автозагрузку. Для этого вводим команду: systemctl enable nftables && systemctl restart nftable<br>
<br>При желании, можно ещё проверить статус службы. Если всё получилось успешно – вывод будет такой же, как на скриншоте<br>
<br>Проверяем на BR-R (дополнительно пишем -p 3035 (или порт из задания):<br>
<img width="627" alt="Снимок экрана 2024-06-01 в 20 50 08" src="https://github.com/sozornins/demo2024/assets/171429764/dfdd6107-c99f-4c8b-8243-4cdb90475f2f">
## DNSMASQ на HQ-SRV
<br>Открываем конфигурационный файл dnsmasq<br>
<img width="315" alt="Снимок экрана 2024-06-01 в 20 52 10" src="https://github.com/sozornins/demo2024/assets/171429764/6002dba0-fa16-4d4b-8283-3575b2bb220f">
<br>В самом конце (чтобы быстрее до него добраться нажимаем ctrl+end) добавляем следующее<br>
<img width="438" alt="Снимок экрана 2024-06-01 в 20 52 49" src="https://github.com/sozornins/demo2024/assets/171429764/f6674b9b-6742-4c74-85e2-352a84275d0a">
<br>Теперь открываем скрипт-инициализации сервиса dnsmasq<br>
<img width="307" alt="Снимок экрана 2024-06-01 в 20 53 27" src="https://github.com/sozornins/demo2024/assets/171429764/095807db-b05d-407c-aedb-7e26f88ee33f">
<br>с ищем строчку DNSMASQ_OPTS<br>
<img width="565" alt="Снимок экрана 2024-06-01 в 20 54 09" src="https://github.com/sozornins/demo2024/assets/171429764/8d6e6e81-3eb7-4748-8a2b-6d0d222ebf1e">
<br>Сохраняем, выходим из конфигурационного файла и перезагружаем сервис dnsmasq<br>
<img width="398" alt="Снимок экрана 2024-06-01 в 20 55 47" src="https://github.com/sozornins/demo2024/assets/171429764/81cb0215-e6f2-4f2f-b74b-eaa9eab60dbb">
<br>Проверяем работу<br>
<img width="455" alt="Снимок экрана 2024-06-01 в 20 56 21" src="https://github.com/sozornins/demo2024/assets/171429764/e950be96-a819-4d07-9aee-5ebc9ce60d1e">
<br>Теперь на каждой виртуальной машине (HQ-R, BR-R, BR-R SRV, CLI) заходим в файл /etc/resolv.conf и пишем следующее:<br>
<img width="322" alt="Снимок экрана 2024-06-01 в 20 56 58" src="https://github.com/sozornins/demo2024/assets/171429764/317d66d5-00a0-4d4b-8e14-148f068e416d">
## Настройка NTP сервера на HQ-R
<br>apt install -y chrony<br>
<br>Приводим конфигурационный файл Chrony к следующему виду:<br>
<img width="630" alt="Снимок экрана 2024-06-01 в 20 58 37" src="https://github.com/sozornins/demo2024/assets/171429764/47f3c981-bf7d-436c-ae2f-ce5e8f3bd026">
<br>где<br>
<br>server 127.0.0.1 iburst prefer - указываем сервером синхронизации самого себя, опция «iburst» принудительно отправляет сразу несколько пакетов для точности синхронизации, опция «prefer» говорит о том, что это будет предпочитаемый сервер;<br>
<br>local stratum 5 - устанавливаем для себя значение по stratum = 5;<br>
<br>allow - кому разрешается подключаться к серверу и запрашивать время: чтобы не перечеслять все используемые в задании IPv4 и IPv6 сети, используется 0/0 и ::/0; (закомментированный блок писать не надо, как пример описание всех используемых в задании сетей) <br>
<br>Запускаем и добавляем в автозагрузку службу chrony: И не забываем рестартать сервис<br>
<img width="627" alt="Снимок экрана 2024-06-01 в 21 01 09" src="https://github.com/sozornins/demo2024/assets/171429764/586932be-8eb7-4ebf-9f30-23cc77118aeb">
<br>Проверяем и настраиваем московский часовой пояс timedatectl set-timezone Europe/Moscow <br>
<img width="902" alt="Снимок экрана 2024-06-03 в 21 47 43" src="https://github.com/goblinlab/demo2024/assets/171429764/8446f98a-66d8-4813-ad42-3de4845f7933">
<br><br>Настройка NTP клиентов на примере HQ-SRV<br>
<br>Настроим московский часовой пояс (UTC +3):<br>
<br>timedatectl set-timezone Europe/Moscow<br>
<br>Установим Chrony, если еще нет<br>
<br>apt install -y chrony<br>
<br>Приводим конфигурационный файл Chrony к следующему виду:
<img width="636" alt="Снимок экрана 2024-06-01 в 21 06 08" src="https://github.com/sozornins/demo2024/assets/171429764/fbc47ff5-9673-4ce8-9d03-bd13661c4877">
<br>где:<br>
<br>192.168.100.1 - IPv4 адрес HQ-R;<br>
<br>Запускаем и добавляем в автозагрузку службу chronyd:<br>
<img width="626" alt="Снимок экрана 2024-06-01 в 21 07 52" src="https://github.com/sozornins/demo2024/assets/171429764/a667885d-40cb-480b-b380-d89980a2aeef">
<br>Проверяем:<br>
<img width="628" alt="Снимок экрана 2024-06-01 в 21 08 48" src="https://github.com/sozornins/demo2024/assets/171429764/59174034-e501-437e-ad41-17d0a0fc88a6">
<br>
<br>
<br>Для CLI команды для ввода времени немного другие <br>
<img width="462" alt="Снимок экрана 2024-06-03 в 22 09 55" src="https://github.com/goblinlab/demo2024/assets/171429764/c3602494-56c1-44f1-8a5b-160600cbc7a7">
<br>
<img width="455" alt="Снимок экрана 2024-06-03 в 22 10 17" src="https://github.com/goblinlab/demo2024/assets/171429764/22fde5e1-d373-432a-ac1a-9a98ae5ca0ee">

[Отчет.docx](https://github.com/user-attachments/files/15524537/default.docx)
<br> Запасной nftables для hq-r для ssh<br>
<img width="899" alt="Снимок экрана 2024-06-03 в 22 13 36" src="https://github.com/goblinlab/demo2024/assets/171429764/be3e70ef-e7a1-48d2-ab44-8ad4699f497d">

