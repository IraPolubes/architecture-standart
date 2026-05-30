@startuml
!include <C4/C4_Component>

title C4 Component — сервис ставок и публикация в кол-центры

Person(ratesManager, "Сотрудник бэк-офиса", "Ведёт ставки")
Person(callManager, "Менеджер кол-центра банка", "Консультирует клиентов")
Person(partnerOperator, "Оператор партнёрского кол-центра", "Консультирует клиентов")

Container_Ext(callCenter, "Система кол-центра банка", "Существующая система", "Показывает ставки менеджеру")
Container_Ext(partnerCallCenter, "Система партнёрского кол-центра", "Внешняя система", "Получает ставки файлами")
Container_Ext(sftp, "SFTP / файловый шлюз", "Файловый обмен", "Защищённая передача файла со ставками")

Container_Boundary(rateService, "Сервис ставок") {
    Component(ratesUi, "Интерфейс управления ставками", "UI", "Позволяет бэк-офису вести ставки")
    Component(ratesApi, "API чтения ставок", "API", "Предоставляет актуальные ставки внутреннему кол-центру")
    Component(exportJob, "Выгрузка ставок в файл", "Scheduled job", "Формирует файл для партнёрского кол-центра")
    Component(deliveryLog, "Журнал выгрузок", "Component", "Хранит статусы формирования и передачи файлов")
    ComponentDb(ratesDb, "БД ставок", "MS SQL / Oracle", "Хранит депозитные ставки и признаки актуальности")
}

Rel(ratesManager, ratesUi, "Ведёт ставки", "HTTPS/TLS")
Rel(ratesUi, ratesDb, "Сохраняет ставки")

Rel(callManager, callCenter, "Смотрит ставки")
Rel(callCenter, ratesApi, "Запрашивает актуальные ставки", "Защищённый API / TLS")
Rel(ratesApi, ratesDb, "Читает актуальные ставки")

Rel(exportJob, ratesDb, "Читает актуальные ставки")
Rel(exportJob, sftp, "Передаёт файл со ставками", "SFTP")
Rel(exportJob, deliveryLog, "Записывает статус выгрузки")
Rel(sftp, partnerCallCenter, "Передаёт файл со ставками", "SFTP")
Rel(partnerOperator, partnerCallCenter, "Смотрит ставки из файла")

@enduml