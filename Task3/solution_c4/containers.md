@startuml
!include <C4/C4_Container>

title C4 Container — MVP открытия депозитов

Person(newClient, "Новый клиент", "Потенциальный клиент")
Person(client, "Клиент банка", "Существующий клиент")
Person(callManager, "Менеджер кол-центра", "Обрабатывает заявки")
Person(backOfficeManager, "Менеджер бэк-офиса", "Подтверждает условия депозита")
Person(ratesManager, "Сотрудник бэк-офиса", "Работает со ставками")

System_Ext(site, "Сайт банка", "Просмотр депозитов и заявки новых клиентов")
System_Ext(callCenter, "Система кол-центра", "Обработка заявок новых клиентов")
System_Ext(branch, "Отделение банка", "Очная идентификация нового клиента")
System_Ext(rateService, "Сервис ставок", "Управляемый источник ставок вместо XLS")
System_Ext(sms, "СМС-шлюз", "СМС-коды и уведомления")

System_Boundary(ib, "Интернет-банк") {
    Container(ibUi, "Интерфейс интернет-банка", "Web/Mobile UI", "Показывает депозиты, ставки и форму заявки")
    Container(ibBackend, "Бэкенд интернет-банка", "Backend", "Создаёт заявку, инициирует СМС-подтверждение и передачу заявки")
    ContainerDb(ibDb, "БД интернет-банка", "MS SQL / существующая БД", "Хранит заявку и статус")
}

System_Boundary(integrationBoundary, "Интеграционный слой") {
    ContainerQueue(requestQueue, "Очередь заявок на открытие депозита", "Message broker / queue", "Буферизует подтверждённые заявки и сглаживает нагрузку на АБС")
    Container(absConsumer, "Обработчик заявок для АБС", "Integration worker", "Забирает заявки из очереди и передаёт их в АБС с контролируемой скоростью")
}

System_Boundary(absBoundary, "АБС") {
    Container(absUi, "Интерфейс менеджера АБС", "ABS UI", "Рабочее место менеджера бэк-офиса")
    Container(absApp, "Прикладная логика АБС", "ABS application", "Согласование ставки и открытие депозита")
    ContainerDb(absDb, "БД АБС", "Oracle", "Хранит заявки, условия и договоры")
}

Rel(newClient, site, "Смотрит депозиты и подаёт заявку", "HTTPS/TLS")
Rel(site, rateService, "Получает актуальные ставки", "Защищённый API / TLS")
Rel(site, callCenter, "Передаёт заявку", "Защищённый API / TLS")
Rel(callManager, callCenter, "Изучает заявку")
Rel(callManager, newClient, "Звонит клиенту")
Rel(newClient, branch, "Проходит идентификацию")

Rel(client, ibUi, "Смотрит депозиты и подаёт заявку", "HTTPS/TLS")
Rel(ibUi, ibBackend, "Передаёт параметры заявки", "HTTPS/TLS")
Rel(ibBackend, rateService, "Получает актуальные и персонализированные ставки", "Защищённый API / TLS")
Rel(ibBackend, sms, "Отправляет и проверяет СМС-код", "Защищённый API / TLS")
Rel(ibBackend, ibDb, "Сохраняет заявку и статус", "Внутреннее соединение")
Rel(ibBackend, requestQueue, "Публикует подтверждённую заявку", "TLS")
Rel(requestQueue, absConsumer, "Передаёт заявку на обработку", "TLS")
Rel(absConsumer, absApp, "Передаёт заявку в АБС с ограничением нагрузки", "Защищённый внутренний канал")

Rel(backOfficeManager, absUi, "Подтверждает условия депозита")
Rel(absUi, absApp, "Выполняет операции по заявке")
Rel(absApp, absDb, "Читает и сохраняет данные", "Внутреннее соединение")
Rel(absApp, sms, "Инициирует СМС после подтверждения ставки и открытия депозита", "Защищённый API / TLS")
Rel(sms, client, "Доставляет СМС")

Rel(ratesManager, rateService, "Ведёт ставки")

@enduml