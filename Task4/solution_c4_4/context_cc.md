@startuml
!include <C4/C4_Context>

title C4 Context — доступ кол-центров к актуальным ставкам

Person(client, "Клиент", "Звонит в кол-центр для уточнения условий депозита")
Person(callManager, "Менеджер кол-центра банка", "Консультирует клиентов по ставкам")
Person(partnerOperator, "Оператор партнёрского кол-центра", "Консультирует клиентов по ставкам")
Person(ratesManager, "Сотрудник бэк-офиса", "Ведёт депозитные ставки")

System(rateService, "Сервис ставок", "Управляемый источник актуальных депозитных ставок")
System(callCenter, "Система кол-центра банка", "Показывает менеджеру актуальные ставки")
System(fileExchange, "Файловый обмен / SFTP", "Передаёт файл со ставками партнёрскому кол-центру")
System_Ext(partnerCallCenter, "Система партнёрского кол-центра", "Внешняя система, принимает файл со ставками")

Rel(client, callManager, "Звонит за консультацией")
Rel(callManager, callCenter, "Смотрит актуальные ставки")
Rel(callCenter, rateService, "Получает ставки", "Защищённый API / TLS")

Rel(ratesManager, rateService, "Ведёт ставки")
Rel(rateService, fileExchange, "Формирует и передаёт файл со ставками", "SFTP")
Rel(fileExchange, partnerCallCenter, "Передаёт файл со ставками", "SFTP")
Rel(partnerOperator, partnerCallCenter, "Смотрит ставки из полученного файла")
Rel(client, partnerOperator, "Звонит за консультацией")

@enduml