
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
<br>Теперь необходимо настроить пересылку пакетов. Вводим команду nano /etc/sysctl.conf и убираем знак комментария напротив двух строк: 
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
<img width="592" alt="Снимок экрана 2024-06-01 в 19 29 28" src="https://github.com/sozornins/demo2024/assets/171429764/8bb27526-3ba6-4681-84da-14b98c7cb1d9">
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


##Настройка HQ-R
