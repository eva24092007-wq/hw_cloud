# hw_cloud

**ФИО:** Хомколова Ева Викторовна
**Ожидаемое количество баллов:** 6

## Выполненные шаги

1. Зарегистририровалась в Yandex Cloud.
2. Вошла в консоль управления.
   ![](./screenshots/network_subnet.png) 
4. Создала собственную виртуальную сеть `ipr-hw4-network`.
   ![](./screenshots/network_subnet.png) 
6. Cоздала в ней подсеть `ipr-hw4-subnetwork`.
   ![](./screenshots/network_subnet.png) 
8. Создала Linux-ВМ и подключила ее к созданной подсети.
9. Подключилась к ВМ по SSH в Cloud Shell.
10. Выполнила команды `hostname` и `ip -brief address`.
    ![](./screenshots/network_subnet.png) 

## Параметры ВМ

*   **Диапазон подсети:** `192.168.100.0/24`
*   **Внутренний IP ВМ:** `192.168.100.26`
*   **Внешний IP ВМ:** `62.84.112.57`
