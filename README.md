# Лабораторна робота 4. Мережевий рівень

| Поле | Значення |
|---|---|
| ПІБ | Магомедов Ельдар (по батькові не вказано) |
| Група | ІПЗ-2 |
| Ідентифікатор | s20 |
| Дата виконання | 13.12.2026 |
| Середовище | GitHub Codespaces, Docker, термінал pc |

## Параметри варіанта

| Параметр | Значення |
|---|---|
| srv | 203.0.113.45 |
| vpn | 192.168.91.197 |
| Корпоративна мережа | 172.24.0.0/16 |
| intra | 172.24.131.209 |
| Службова адреса стенда | 192.168.91.254 |
| T1 … T6 | T1: 203.0.113.122; T2: 203.0.113.158; T3: 203.0.113.120; T4: 203.0.113.246; T5: 192.0.2.221; T6: 203.0.113.216 |

## Завдання 1. Власна адреса і таблиця маршрутів

Вивід кроків 1.1, 1.3 і 1.4:

```text
root@pc:/lab/work# ip route
default via 192.168.91.1 dev eth0
192.168.91.0/24 dev eth0 proto kernel scope link src 192.168.91.70
root@pc:/lab/work# ip -br -4 addr
lo               UNKNOWN        127.0.0.1/8
eth0@if15        UP             192.168.91.70/24
root@pc:/lab/work# ip route get $VPN
ip route get $SRV
ip route get $INTRA
ping -c 2 $VPN
ping -c 2 $SRV
192.168.91.197 dev eth0 src 192.168.91.70 uid 0
    cache
203.0.113.45 via 192.168.91.1 dev eth0 src 192.168.91.70 uid 0
    cache
172.24.131.209 via 192.168.91.1 dev eth0 src 192.168.91.70 uid 0
    cache
PING 192.168.91.197 (192.168.91.197) 56(84) bytes of data.
64 bytes from 192.168.91.197: icmp_seq=1 ttl=64 time=0.069 ms
64 bytes from 192.168.91.197: icmp_seq=2 ttl=64 time=0.055 ms

--- 192.168.91.197 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1032ms
rtt min/avg/max/mdev = 0.055/0.062/0.069/0.007 ms
PING 203.0.113.45 (203.0.113.45) 56(84) bytes of data.
64 bytes from 203.0.113.45: icmp_seq=1 ttl=62 time=0.125 ms
64 bytes from 203.0.113.45: icmp_seq=2 ttl=62 time=0.070 ms

--- 203.0.113.45 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1022ms
rtt min/avg/max/mdev = 0.070/0.097/0.125/0.027 ms
root@pc:/lab/work# lg home addr; lg home route
lg isp addr; lg isp route
lo               UNKNOWN        127.0.0.1/8
lan0@if16        UP             192.168.91.1/24
wan0@if17        UP             100.87.78.162/29
default via 100.87.78.161 dev wan0
100.87.78.160/29 dev wan0 proto kernel scope link src 100.87.78.162
192.168.91.0/24 dev lan0 proto kernel scope link src 192.168.91.1
lo               UNKNOWN        127.0.0.1/8
dc0@if18         UP             203.0.113.1/24
cust0@if19       UP             100.87.78.161/29
100.87.78.160/29 dev cust0 proto kernel scope link src 100.87.78.161
192.0.2.0/24 via 203.0.113.45 dev dc0
203.0.113.0/24 dev dc0 proto kernel scope link src 203.0.113.1
```

Розрахунок (крок 1.2): префікс /24 залишає 8 біт для адрес вузлів. Маска 255.255.255.0. Адреса мережі — 192.168.91.0, остання адреса — 192.168.91.255. Кількість адрес вузлів: 2⁸ − 2 = 254.

| Показник | Значення |
|---|---|
| Адреса і префікс pc | 192.168.91.70/24 |
| Маска | 255.255.255.0 |
| Адреса мережі | 192.168.91.0 |
| Широкомовна адреса | 192.168.91.255 |
| Кількість адрес вузлів | 254 |
| Чи належить мережі адреса vpn | Так |
| Чи належить мережі службова адреса | Так |
| Шлюз за замовчуванням | 192.168.91.1 |

| Адреса | Маршрут, обраний ядром | Наступний вузол | TTL у відповіді ping |
|---|---|---|---|
| vpn | 192.168.91.0/24, eth0 | 192.168.91.197 (напряму) | 64 |
| srv | default via 192.168.91.1 | home | 62 |
| intra | default via 192.168.91.1 | home | — (не перевірявся на цьому кроці) |

| Маршрутизатор | Інтерфейс | Адреса і префікс | Мережа |
|---|---|---|---|
| home | lan0 | 192.168.91.1/24 | 192.168.91.0/24 |
| home | wan0 | 100.87.78.162/29 | 100.87.78.160/29 |
| isp | dc0 | 203.0.113.1/24 | 203.0.113.0/24 |
| isp | cust0 | 100.87.78.161/29 | 100.87.78.160/29 |

**Відповіді на питання**

1. vpn знаходиться в моїй локальній мережі, тому пакет іде напряму. srv знаходиться в іншій мережі, тому потрібен шлюз via 192.168.91.1.
2. 64 − 62 = 2 маршрутизатори: isp і home.
3. 254 − 4 = 250 вільних адрес, якщо врахувати тільки відомі зайняті адреси: pc (.70), home (.1), vpn (.197) і службову адресу (.254).

## Завдання 2. Шлях пакета

Вивід кроків 2.1 і 2.2:

```text
root@pc:/lab/work# for t in 1 2 3; do ping -c 1 -W 2 -t $t $SRV | sed -n 2p; done
traceroute -n $SRV
From 192.168.91.1 icmp_seq=1 Time to live exceeded
From 100.87.78.161 icmp_seq=1 Time to live exceeded
64 bytes from 203.0.113.45: icmp_seq=1 ttl=62 time=0.075 ms
traceroute to 203.0.113.45 (203.0.113.45), 30 hops max, 60 byte packets
 1  192.168.91.1  0.038 ms  0.015 ms  0.015 ms
 2  100.87.78.161  0.056 ms  0.023 ms  0.015 ms
 3  203.0.113.45  0.041 ms  0.031 ms  0.032 ms
```

| Крок | Адреса з трасування | Маршрутизатор або вузол | Інтерфейс |
|---|---|---|---|
| 1 | 192.168.91.1 | home | lan0 |
| 2 | 100.87.78.161 | isp | cust0 |
| 3 | 203.0.113.45 | srv | eth0 (припущення, назву інтерфейсу srv не перевірено) |

**Відповіді на питання**

1. isp надсилає відповідь у бік home через cust0, тому в трасуванні видно адресу цього інтерфейсу.
2. Після двох маршрутизаторів у пакета залишається TTL 1. Він доходить до сервера, і сервер відповідає.
3. vpn не є шлюзом за замовчуванням. Маршрут до srv проходить через home та isp.

## Завдання 3. Статичний маршрут і перетин підмереж

Вивід кроків 3.1 і 3.2:

```text
root@pc:/lab/work# ping -c 2 -W 2 $INTRA
traceroute -n -m 4 $INTRA

ip route add 172.24.0.0/16 via $VPN
ip route
ip route get $INTRA
ping -c 2 $INTRA
traceroute -n $INTRA
curl -s http://$INTRA/
PING 172.24.131.209 (172.24.131.209) 56(84) bytes of data.
From 100.87.78.161 icmp_seq=1 Destination Net Unreachable
From 100.87.78.161 icmp_seq=2 Destination Net Unreachable

--- 172.24.131.209 ping statistics ---
2 packets transmitted, 0 received, +2 errors, 100% packet loss, time 1039ms

traceroute to 172.24.131.209 (172.24.131.209), 4 hops max, 60 byte packets
 1  192.168.91.1  0.048 ms  0.014 ms  0.012 ms
 2  * * *
 3  * * *
 4  * * *
default via 192.168.91.1 dev eth0
172.24.0.0/16 via 192.168.91.197 dev eth0
192.168.91.0/24 dev eth0 proto kernel scope link src 192.168.91.70
172.24.131.209 via 192.168.91.197 dev eth0 src 192.168.91.70 uid 0
    cache
PING 172.24.131.209 (172.24.131.209) 56(84) bytes of data.
64 bytes from 172.24.131.209: icmp_seq=1 ttl=63 time=0.070 ms
64 bytes from 172.24.131.209: icmp_seq=2 ttl=63 time=0.066 ms

--- 172.24.131.209 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1004ms
rtt min/avg/max/mdev = 0.066/0.068/0.070/0.002 ms
traceroute to 172.24.131.209 (172.24.131.209), 30 hops max, 60 byte packets
 1  192.168.91.197  0.075 ms  0.019 ms  0.014 ms
 2  172.24.131.209  0.032 ms  0.022 ms  0.026 ms
intra 172.24.131.209
```

Вивід кроку 3.3:

```text
root@pc:/lab/work# ip link add ov0 type veth peer name ov1
ip addr add 203.0.113.200/24 dev ov0
ip link set ov0 up; ip link set ov1 up
ip route
ip route get $SRV
ping -c 3 -W 4 $SRV
ping -c 1 $INTRA | sed -n 2p
curl -sS -m 5 http://$SRV/
default via 192.168.91.1 dev eth0
172.24.0.0/16 via 192.168.91.197 dev eth0
192.168.91.0/24 dev eth0 proto kernel scope link src 192.168.91.70
203.0.113.0/24 dev ov0 proto kernel scope link src 203.0.113.200
203.0.113.45 dev ov0 src 203.0.113.200 uid 0
    cache
PING 203.0.113.45 (203.0.113.45) 56(84) bytes of data.
From 203.0.113.200 icmp_seq=1 Destination Host Unreachable
From 203.0.113.200 icmp_seq=2 Destination Host Unreachable
From 203.0.113.200 icmp_seq=3 Destination Host Unreachable

--- 203.0.113.45 ping statistics ---
3 packets transmitted, 0 received, +3 errors, 100% packet loss, time 2074ms
pipe 3
64 bytes from 172.24.131.209: icmp_seq=1 ttl=63 time=0.057 ms
curl: (7) Failed to connect to 203.0.113.45 port 80 after 3062 ms: Couldn't connect to server
root@pc:/lab/work# ip link del ov0
ping -c 1 $SRV | sed -n 2p
64 bytes from 203.0.113.45: icmp_seq=1 ttl=62 time=0.073 ms
```

| Показник | До маршруту (3.1) | Після маршруту (3.2) | З інтерфейсом ov0 (3.3) |
|---|---|---|---|
| Маршрут до intra за ip route get | via 192.168.91.1 (з кроку 1.3) | via 192.168.91.197 | — |
| Результат ping до intra | 100% втрат | 0% втрат, TTL 63 | Є відповідь, TTL 63 |
| Хто надіслав повідомлення ICMP (якщо було) | isp (100.87.78.161) | Помилки немає | Помилки до intra немає; до srv — pc (203.0.113.200) |
| Маршрут до srv за ip route get | — | — | dev ov0 src 203.0.113.200 |
| Результат ping до srv | — | — | 100% втрат, Destination Host Unreachable |

Команда додавання маршруту: `ip route add 172.24.0.0/16 via $VPN`.

Адреса ov0: 203.0.113.200/24. Вона належить мережі srv і не збігається з адресами з картки.

**Відповіді на питання**

1. Повідомлення надіслав isp (100.87.78.161). У home є маршрут за замовчуванням до isp, а в isp немає маршруту до 172.24.0.0/16.
2. Пакет проходить через один маршрутизатор vpn. Тому у traceroute два кроки, а TTL відповіді дорівнює 64 − 1 = 63.
3. pc вважає srv локальним вузлом через ov0. Він не може знайти його MAC-адресу через ARP, тому сам повідомляє про недоступність.
4. Маршрут 203.0.113.0/24 через ov0 має довший префікс за маршрут за замовчуванням. intra та інші адреси поза цією мережею використовують свої попередні маршрути.
5. Можна додати маршрут `ip route add 203.0.113.45/32 via 192.168.91.1 dev eth0`. Маршрут /32 буде пріоритетнішим за /24 за правилом найдовшого префікса. Це запропоноване рішення, окремо його не перевіряв.

## Завдання 4. Трансляція адрес

Вивід кроків 4.1 і 4.2:

```text
curl -s -w "local %{local_ip}:%{local_port}\n" http://$SRV/whoami
lg home conntrack | grep "dport=80 "
lg home nat
client 100.87.78.162:60568
server 203.0.113.45:80
local 192.168.91.70:60568
tcp      6 119 TIME_WAIT src=192.168.91.70 dst=203.0.113.45 sport=60568 dport=80 src=203.0.113.45 dst=100.87.78.162 sport=80 dport=60568 [ASSURED] mark=0 use=1
-P PREROUTING ACCEPT
-P INPUT ACCEPT
-P OUTPUT ACCEPT
-P POSTROUTING ACCEPT
-A PREROUTING -i wan0 -p tcp -m tcp --dport 2366 -j DNAT --to-destination 192.168.91.70:2366
-A POSTROUTING -o wan0 -j MASQUERADE
```

Вивід кроку 4.3:

```text
root@pc:/lab/work# P=2366
timeout 8 tcpdump -ni eth0 "tcp[tcpflags] & tcp-syn != 0 and (port $P or port $((P+1)))" > t4.txt 2>/dev/null &
sleep 1
timeout 6 nc -l $P > nc1.txt &
timeout 6 nc -l $((P+1)) > nc2.txt &
sleep 0.5
curl -s "http://$SRV/connect?port=$P"
curl -s "http://$SRV/connect?port=$((P+1))"
wait
echo "nc1: $(cat nc1.txt)"; echo "nc2: $(cat nc2.txt)"
cat t4.txt
[1] 100
[2] 103
[3] 104
connect 100.87.78.162:2366: connected
connect 100.87.78.162:2367: refused
[2]-  Done                    timeout 6 nc -l $P > nc1.txt
[1]-  Exit 124                timeout 8 tcpdump -ni eth0 "tcp[tcpflags] & tcp-syn != 0 and (port $P or port $((P+1)))" > t4.txt 2> /dev/null
[3]+  Exit 124                timeout 6 nc -l $((P+1)) > nc2.txt
nc1: srv 4ce86d85
nc2:
21:58:38.199275 IP 203.0.113.45.57426 > 192.168.91.70.2366: Flags [S], seq 485132485, win 64240, options [mss 1460,sackOK,TS val 4220928676 ecr 0,nop,wscale 7], length 0
21:58:38.199285 IP 192.168.91.70.2366 > 203.0.113.45.57426: Flags [S.], seq 2519937382, ack 485132486, win 65160, options [mss 1460,sackOK,TS val 4070736220 ecr 4220928676,nop,wscale 7], length 0
```

| Показник | Значення |
|---|---|
| Адреса і порт клієнта за curl (локально) | 192.168.91.70:60568 |
| Адреса і порт клієнта за srv | 100.87.78.162:60568 |
| Що змінено при трансляції | IP-адреса відправника, порт не змінився |
| Переадресований порт P | 2366 |
| Результат /connect на порт P | connected |
| Рядок, отриманий nc на порту P | srv 4ce86d85 |
| Результат /connect на порт P + 1 | refused (2367) |

Запис таблиці трансляцій з кроку 4.1:

| Четвірка | Адреса відправника | Порт відправника | Адреса одержувача | Порт одержувача |
|---|---|---|---|---|
| Перша | 192.168.91.70 | 60568 | 203.0.113.45 | 80 |
| Друга | 203.0.113.45 | 80 | 100.87.78.162 | 60568 |

**Відповіді на питання**

1. Перша четвірка описує початкове з'єднання від pc до srv, друга — зворотний напрямок після NAT. За другою home знаходить потрібне з'єднання і повертає відповідь на pc.
2. Адресу змінено на home у PREROUTING за правилом DNAT для TCP-порту 2366.
3. Для порту 2367 немає правила DNAT. Пакет не доходить до pc, а home відмовляє у з'єднанні, бо на ньому цей порт не прослуховується.
4. Це діапазон адрес для CGNAT. Така адреса не є публічною адресою інтернету, тому для вхідних з'єднань потрібні додаткові налаштування у провайдера або публічна адреса.

## Завдання 5. Діагностика за повідомленнями ICMP

Вивід кроку 5.1:

```text
root@pc:/lab/work# for t in $T1 $T2 $T3 $T4 $T5 $T6; do
  echo "=== $t"
  ping -c 3 -W 4 $t | grep -vE '^$|^PING|^rtt'
  curl -sS -o /dev/null --connect-timeout 5 -m 6 -w 'code=%{http_code} total=%{time_total}\n' http://$t/ 2>&1
  traceroute -n -q 1 -w 1 -m 6 $t | tail -n +2
done
=== 203.0.113.122
--- 203.0.113.122 ping statistics ---
3 packets transmitted, 0 received, 100% packet loss, time 2086ms
curl: (28) Failed to connect to 203.0.113.122 port 80 after 5002 ms: Timeout was reached
code=000 total=5.002685
 1  192.168.91.1  0.061 ms
 2  100.87.78.161  0.047 ms
 3  *
 4  *
 5  *
 6  *
=== 203.0.113.158
From 100.87.78.161 icmp_seq=1 Packet filtered
From 100.87.78.161 icmp_seq=2 Packet filtered
From 100.87.78.161 icmp_seq=3 Packet filtered
--- 203.0.113.158 ping statistics ---
3 packets transmitted, 0 received, +3 errors, 100% packet loss, time 2078ms
curl: (7) Failed to connect to 203.0.113.158 port 80 after 0 ms: Couldn't connect to server
code=000 total=0.000136
 1  192.168.91.1  0.041 ms
 2  100.87.78.161  0.035 ms
 3  100.87.78.161  0.025 ms !X
=== 203.0.113.120
From 100.87.78.161 icmp_seq=1 Destination Host Unreachable
From 100.87.78.161 icmp_seq=2 Destination Host Unreachable
From 100.87.78.161 icmp_seq=3 Destination Host Unreachable
--- 203.0.113.120 ping statistics ---
3 packets transmitted, 0 received, +3 errors, 100% packet loss, time 2036ms
pipe 3
curl: (7) Failed to connect to 203.0.113.120 port 80 after 3063 ms: Couldn't connect to server
code=000 total=3.063176
 1  192.168.91.1  0.050 ms
 2  100.87.78.161  0.038 ms
 3  *
 4  *
 5  *
 6  *
=== 203.0.113.246
--- 203.0.113.246 ping statistics ---
3 packets transmitted, 0 received, 100% packet loss, time 2066ms
code=200 total=0.000795
 1  192.168.91.1  0.034 ms
 2  100.87.78.161  0.021 ms
 3  203.0.113.246  0.027 ms
=== 192.0.2.221
From 100.87.78.161 icmp_seq=1 Time to live exceeded
From 100.87.78.161 icmp_seq=2 Time to live exceeded
From 100.87.78.161 icmp_seq=3 Time to live exceeded
--- 192.0.2.221 ping statistics ---
3 packets transmitted, 0 received, +3 errors, 100% packet loss, time 2065ms
curl: (7) Failed to connect to 192.0.2.221 port 80 after 0 ms: Couldn't connect to server
code=000 total=0.000363
 1  192.168.91.1  0.041 ms
 2  100.87.78.161  0.031 ms
 3  203.0.113.45  0.038 ms
 4  100.87.78.161  0.034 ms
 5  203.0.113.45  0.038 ms
 6  100.87.78.161  0.039 ms
=== 203.0.113.216
64 bytes from 203.0.113.216: icmp_seq=1 ttl=62 time=0.101 ms
64 bytes from 203.0.113.216: icmp_seq=2 ttl=62 time=0.080 ms
64 bytes from 203.0.113.216: icmp_seq=3 ttl=62 time=0.086 ms
--- 203.0.113.216 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2034ms
code=200 total=0.000764
 1  192.168.91.1  0.035 ms
 2  100.87.78.161  0.024 ms
 3  203.0.113.216  0.027 ms
```

| Адреса | Результат ping | Помилка curl і total | Останній крок traceroute | Хто надіслав ICMP | Спосіб поведінки |
|---|---|---|---|---|---|
| T1 | 100% втрат | 28, 5.002685 с | 6: * (останній видимий вузол — isp) | Повідомлення про недоступність немає | Пакети відкидаються без повідомлення |
| T2 | Packet filtered | 7, 0.000136 с | 3: 100.87.78.161 !X | isp | Пакети відхиляються з ICMP |
| T3 | Destination Host Unreachable | 7, 3.063176 с | 6: * (останній видимий вузол — isp) | isp | Вузла немає в мережі |
| T4 | 100% втрат | HTTP 200, 0.000795 с | 3: 203.0.113.246 | Немає відповіді на ping; traceroute — вузол T4 | Вузол працює, але не відповідає на ping |
| T5 | Time to live exceeded | 7, 0.000363 с | 6: 100.87.78.161 | isp | Петля маршрутизації |
| T6 | 0% втрат, TTL 62 | HTTP 200, 0.000764 с | 3: 203.0.113.216 | Вузол T6 | Вузол працює |

Маршрут, що спричиняє петлю (з таблиці isp):

```text
192.0.2.0/24 via 203.0.113.45 dev dc0
```

**Відповіді на питання**

1. Для T4 curl показав code=200, а для T1 — тайм-аут. Тому T4 працює, а пакети до T1 відкидаються.
2. Для T3 маршрутизатор isp намагається дізнатися MAC-адресу вузла через ARP. Приблизно через 3 с після невдалих спроб він повідомляє про помилку. Для T2 правило фільтрації одразу повертає ICMP.
3. Початковий TTL дорівнює 64. На home він зменшується до 63, на першому проході через isp — до 62, на srv — до 61, на наступному isp — до 60. Далі TTL зменшується по черзі: srv отримує парні TTL, isp — непарні після обробки home, тобто на вході в isp TTL 63, 61, 59, …, 1. Саме на isp TTL стає 0, тому всі повідомлення надходять від нього.
4. Звичайний traceroute у Linux надсилає UDP-проби і визначає досягнення вузла за ICMP Port Unreachable. ping використовує ICMP Echo, який T4 не пропускає.

## Завдання 6. MTU шляху

Вивід кроків 6.1 і 6.2:

```text
root@pc:/lab/work# ping -c 1 -M do -s 1472 $SRV
ip route get $SRV
tracepath -n $SRV
lg home link
PING 203.0.113.45 (203.0.113.45) 1472(1500) bytes of data.
From 192.168.91.1 icmp_seq=1 Frag needed and DF set (mtu = 1480)

--- 203.0.113.45 ping statistics ---
1 packets transmitted, 0 received, +1 errors, 100% packet loss, time 0ms

203.0.113.45 via 192.168.91.1 dev eth0 src 192.168.91.70 uid 0
    cache expires 599sec mtu 1480
 1?: [LOCALHOST]                      pmtu 1500
 1:  192.168.91.1                                          0.050ms
 1:  192.168.91.1                                          0.019ms
 2:  192.168.91.1                                          0.018ms pmtu 1480
 2:  100.87.78.161                                         0.183ms
 3:  203.0.113.45                                          0.066ms reached
     Resume: pmtu 1480 hops 3 back 3
lo               mtu 65536 UNKNOWN
wan0             mtu 1480  UP
lan0             mtu 1500  UP
root@pc:/lab/work# ping -c 1 -M do -s 1452 $SRV | sed -n 2p
ping -c 1 -M do -s 1453 $SRV
ping -c 2 -W 1 -M do -s 1472 $INTRA
printf '%s: ' 1400; ping -c 1 -W 1 -M do -s 1400 $INTRA | grep -c 'bytes from'
ip route get $INTRA
tracepath -n -m 4 $INTRA
lg vpn link
lg vpn filter
1460 bytes from 203.0.113.45: icmp_seq=1 ttl=62 time=0.101 ms
PING 203.0.113.45 (203.0.113.45) 1453(1481) bytes of data.
ping: local error: message too long, mtu=1480

--- 203.0.113.45 ping statistics ---
1 packets transmitted, 0 received, +1 errors, 100% packet loss, time 0ms

PING 172.24.131.209 (172.24.131.209) 1472(1500) bytes of data.

--- 172.24.131.209 ping statistics ---
2 packets transmitted, 0 received, 100% packet loss, time 1020ms

1400: 0
172.24.131.209 via 192.168.91.197 dev eth0 src 192.168.91.70 uid 0
    cache
 1?: [LOCALHOST]                      pmtu 1500
 1:  192.168.91.197                                        0.070ms
 1:  192.168.91.197                                        0.026ms
 2:  no reply
 3:  no reply
 4:  no reply
     Too many hops: pmtu 1500
     Resume: pmtu 1500
lo               mtu 65536 UNKNOWN
corp0            mtu 1340  UP
lan0             mtu 1500  UP
-P INPUT ACCEPT
-P FORWARD ACCEPT
-P OUTPUT ACCEPT
-A OUTPUT -p icmp -m icmp --icmp-type 3/4 -j DROP
root@pc:/lab/work# for s in 1300 1350 1325 1312 1313; do
  printf '%s: ' "$s"
  ping -c 1 -W 1 -M do -s "$s" $INTRA | grep -c 'bytes from'
done
1300: 1
1350: 0
1325: 0
1312: 1
1313: 0
```

Спроби пошуку межі для intra:

| № | Обсяг даних -s | Відповідь отримано (1 / 0) |
|---|---|---|
| 1 | 1400 | 0 |
| 2 | 1300 | 1 |
| 3 | 1350 | 0 |
| 4 | 1325 | 0 |
| 5 | 1312 | 1 |
| 6 | 1313 | 0 |

Розрахунок: 20 байтів заголовка IPv4 + 8 байтів ICMP = 28 байтів. Для srv: 1452 + 28 = 1480. Для intra: 1312 + 28 = 1340.

| Показник | srv | intra |
|---|---|---|
| Найбільший обсяг даних, що проходить | 1452 | 1312 |
| MTU шляху | 1480 | 1340 |
| Вузол, на якому шлях звужується | home, wan0 | vpn, corp0 |
| Чи надійшло повідомлення Fragmentation Needed | Так | Ні |
| Значення mtu у ip route get після перевірки | 1480 | Не зазначено, tracepath показав 1500 |

Вивід кроків 6.3 і 6.4:

```text
root@pc:/lab/work# head -c 1000000 /dev/zero > up.bin
for u in http://$SRV/ http://$INTRA/; do
  curl -sS -m 10 --data-binary @up.bin -w "code=%{http_code} sent=%{size_upload} time=%{time_total}\n" $u
done

ip route change 172.24.0.0/16 via $VPN mtu 1340
ip route
curl -sS -m 10 --data-binary @up.bin -w "code=%{http_code} sent=%{size_upload} time=%{time_total}\n" http://$INTRA/
srv: received 1000000 bytes
code=200 sent=1000000 time=0.002625
curl: (28) Operation timed out after 10002 milliseconds with 0 bytes received
code=000 sent=65536 time=10.002732
default via 192.168.91.1 dev eth0
172.24.0.0/16 via 192.168.91.197 dev eth0 mtu 1340
192.168.91.0/24 dev eth0 proto kernel scope link src 192.168.91.70
intra: received 1000000 bytes
code=200 sent=1000000 time=0.002660
```

**Відповіді на питання**

1. MTU інтерфейсу wan0 маршрутизатора home — 1480. Це видно в рядку `wan0 mtu 1480 UP`.
2. Ядро вже знало MTU шляху 1480. Пакет з 1453 байтами даних має загальний розмір 1481 байт, тому через DF ядро одразу повідомило про помилку.
3. На vpn є правило `-A OUTPUT -p icmp -m icmp --icmp-type 3/4 -j DROP`, яке блокує ICMP Fragmentation Needed.
4. Для srv працює визначення MTU шляху. TCP може передавати дані меншими сегментами з урахуванням MTU 1480, тому весь файл було передано.
5. Після встановлення MTU 1340 на маршруті TCP використовує менші сегменти, які проходять через corp0. На vpn краще дозволити ICMP Fragmentation Needed або налаштувати TCP MSS clamping (до 1300 байтів для IPv4 без додаткових заголовків). Перший спосіб дозволяє працювати PMTUD, другий допомагає TCP-з'єднанням без ручних змін на клієнтах.

## Висновки

**Що виявилося несподіваним.** Вузол T4 не відповідав на ping, але HTTP працював: `code=200 total=0.000795`. Також до intra звичайний ping проходив, але передача файлу не працювала до зміни MTU.

**Яке питання залишилося без відповіді.** Чому у виводі curl до intra перед тайм-аутом було саме `sent=65536`? Перевірено MTU і повторне надсилання після зміни маршруту. Передача стала успішною, але точну причину значення 65536 окремо не досліджено.

## Декларація використання ШІ

Використовувалися інструменти ШІ: так.

| № | Інструмент | Промпт (дослівно) | Що використано у звіті і що змінено самостійно |
|---|---|---|---|
| 1 | ChatGPT | помоги так же само с лабораторной работой | Покрокові пояснення, команди, розрахунки та допомога з оформленням звіту. Команди виконував у своєму стенді самостійно. |
| 2 | ChatGPT | где найти? | Допомога з відкриттям термінала Codespaces. |
| 3 | ChatGPT | я не вижу | Допомога з пошуком вкладки Ports. |
| 4 | ChatGPT | нет,давай как раньеш всё вместе | Команди об'єднано у блоки для виконання. |
| 5 | ChatGPT | [Скріншоти термінала та текстові виводи команд, надіслані в чат; без окремих текстових запитів] | Перевірка фактичних результатів, заповнення таблиць та формулювання відповідей. Виводи отримано під час самостійного виконання команд. |
| 6 | ChatGPT | [https://github.com/Cominer123/opism-pr4-ip/edit/main/README.md](https://github.com/Cominer123/opism-pr4-ip/edit/main/README.md) на этот делай отчёт | Оформлення та внесення звіту в README.md. Відповіді на контрольні питання сформульовані за допомогою ШІ. |

