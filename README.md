### Лабораторная работа 3 AWS - Работа с сетью.
## Шаг 1. Подготовка среды
1. Нужно войти в AWS Management Console.
2. Убедиться, что регион установлен на Frankfurt (eu-central-1). 
3. В строке поиска нужно ввести VPC и откройте консоль.
![vpc-console](https://i.imgur.com/Cl2VcbN.png)
---
### Шаг 2. Создание VPC
1. В панели использую Your VPCs → Create VPC
![create-vpc](https://i.imgur.com/JjZMrEG.png)
2. Ввожу нужные данные <br/>
    2.1 Name tag - student-vpc-k20
    <br/>
    2.2 IPv4 CIDR block - 10.20.0.0/16
    <br/>
    2.3 Tenancy - default
3. После нажатия на кнопку создается VPC
![data-vpc](https://i.imgur.com/pml3tuV.png)
(K заменяется на 20)
---

### Шаг 3. Создание Internet Gateway (IGW)
1. В панеле выбирается пункт internet gateways
![igw-create](https://i.imgur.com/cce1DSw.png)
2. Имя IGW - student-igw-k20
3. Прикрепляем IGW <br />
    3.1 Нажимаем на Attach -> Attach to VPC <br>
    3.2 Выбирается нужное, затем подтвердить
![attach-igw](https://i.imgur.com/TqCeBlm.png)
---

### Шаг 4.1. Создание публичной подсети
1. Нужно нажать на кнопку create subnet
2. Ввести нужные данные: <br>
    2.1 VPC ID - выбрать student-vpc-k20
    <br> 
    2.2 Subnet name - public-subnet-k20
    <br>
    2.3 Availability Zone - us-central-1a
    <br>
    2.4 IPv4 CIDR block - 10.20.1.0/24
![public-vpc](https://i.imgur.com/xX4mlKw.png)
---
### Шаг 4.2. Создание приватной подсети
1. Нужно нажать на кнопку create subnet
2. Ввести нужные данные: <br>
    2.1 VPC ID - выбрать student-vpc-k20
    <br> 
    2.2 Subnet name - private-subnet-k20
    <br>
    2.3 Availability Zone - Любая другая
    <br>
    2.4 IPv4 CIDR block - 10.20.2.0/24
![public-vpc](https://i.imgur.com/xX4mlKw.png)
---
### Шаг 5.1. Создание публичной таблицы маршрутов
1. В панели выбирается Route Tables
2. Name tag - public-rt-k20
3. VPC - student-vpc-k20
4. Нужно нажать Create route table
![create-table](https://i.imgur.com/soYqmnW.png)
1. Edit routes 
6. Нажать add route затем ввести данные
![pub](https://i.imgur.com/ojtUjCA.png)

## Шаг 5.2. Создание приватной таблицы маршрутов
1. В панели выбирается Route Tables
2. Name tag - private-rt-k20
3. VPC - student-vpc-k20
4. Не нужно создавать путь, поэтому вводится только ассоциация
---
## Шаг 6.1. Создание Elastic IP
1. В левой панели выберите Elastic IPs → Allocate Elastic IP address.
2. Нажмите Allocate.
![elastic](https://i.imgur.com/uZSTav1.png)

## Шаг 6.2. Создание NAT Gateway
1. Выбирается в панеле NAT
2. Name tag - nat-gateway-k20
3. Subnet - выбрать нужно публичную которую создали
4. Connectivity type - public
5. Elastic IP allocation ID - созданный ip
![NAT](https://i.imgur.com/FzLtWwv.png)
Требуется 2–3 минуты, пока статус изменится с Pending на Available тогда NAT будет работать.
## Шаг 6.3. Изменение приватной таблицы маршрутов
Тут надо вернутся в созданую таблицу маршутов и
изменить на nat
![nat-private](https://i.imgur.com/CsACUAV.png)
---
## Шаг 7. Создание Security Groups
1. В панеле выбирается secutity Groups
2. Security group name - 
3. Description - Security group for web server
4. VPC - student-vpc-k20
5. Inbound rules - HTTP TCP 80 0.0.0/0  HTTPS TCP 443 0.0.0/0
И так еще 2 для двух групп
![1group](https://i.imgur.com/QhRHW3e.png)
![2group](https://i.imgur.com/s0Woqwm.png)
![3group](https://i.imgur.com/1TsdvUw.png)
---

## Шаг 8. Создание EC2-инстансов
Создаются 3 инстанса которые в дальнейшем будут работать.
![instaces](https://i.imgur.com/s5zHSya.png)
---

## Шаг 9. Проверка работы
1. Веб сервер - ![wbs](https://i.imgur.com/nJ8xDPE.png)
2. Проверяем бастион, он дает нам подключится к бд
3. БД отдает нам сигнал

После всего удаляем созданные данные
---


## Контрольные вопросы
1. Что обозначает маска /16? И почему нельзя использовать, например, /8? <br/>
    /8 дает слишком большую сеть поэтому
AWS накладывает ограничения на большие диапазоны для приватных VPC, чтобы не расходовать адресное пространство.

2. Является ли подсеть "публичной" на данный момент? Почему?

Нет, так как у нее еще нет маршута в интернет черезе Internet Gateway, даже если и публичный IP, они все равно не имеют доступ

3. Является ли подсеть "приватной" на данный момент? Почему?

Да, на данный момент подсеть приватная, потому что нет маршрута через Internet Gateway. Ресурсы внутри неё не могут напрямую выходить в Интернет, даже если у них есть публичный IP.

4. Как работает NAT Gateway?

Можно сказать это роутер который помогает приватной подсети выходит в сеть под elastic ip, он дает доступ к сети меняя айпи адрес, но запросы он не принимает

5. Что такое Bastion Host и зачем он нужен в архитектуре с приватными подсетями?

Bastion в архитектуре VPC можно сказать пост. Через него администратор попадает внутрь приватной сети, не открывая прямой доступ из интернета.
