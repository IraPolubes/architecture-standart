@startuml
!include <C4/C4_Context>

title C4 Context — MVP открытия депозитов

Person(newClient, "Новый клиент", "Потенциальный клиент банка")
Person(client, "Клиент банка", "Существующий клиент интернет-банка")
Person(callManager, "Менеджер кол-центра", "Обрабатывает заявки новых клиентов")
Person(backOfficeManager, "Менеджер бэк-офиса", "Подтверждает условия депозита")
Person(ratesManager, "Сотрудник бэк-офиса", "Работает со ставками")

System(site, "Сайт банка", "Просмотр депозитов и подача заявки новым клиентом")
System(callCenter, "Система кол-центра", "Обработка заявок новых клиентов")
System(branch, "Отделение банка", "Очная идентификация нового клиента")
System(internetBank, "Интернет-банк", "Открытие депозита существующим клиентом")
System(rateService, "Сервис ставок", "Управляемый источник ставок вместо XLS")
System(integration, "Интеграция интернет-банка с АБС", "Передача заявки без прямой работы интернет-банка с API АБС")
System(abs, "АБС", "Согласование ставки и открытие депозита")
System(sms, "СМС-шлюз", "СМС-коды и уведомления")

Rel(newClient, site, "Смотрит депозиты и подаёт заявку")
Rel(site, rateService, "Получает актуальные ставки")
Rel(site, callCenter, "Передаёт заявку")

Rel(callManager, callCenter, "Изучает заявку")
Rel(callManager, newClient, "Звонит клиенту")
Rel(newClient, branch, "Проходит идентификацию")

Rel(client, internetBank, "Смотрит депозиты и подаёт заявку")
Rel(internetBank, rateService, "Получает актуальные и персонализированные ставки")
Rel(internetBank, sms, "Подтверждает заявку СМС-кодом")
Rel(internetBank, integration, "Передаёт подтверждённую заявку")
Rel(integration, abs, "Передаёт заявку в АБС")

Rel(backOfficeManager, abs, "Подтверждает условия депозита")
Rel(abs, sms, "Инициирует уведомления")
Rel(sms, client, "Доставляет СМС")

Rel(ratesManager, rateService, "Ведёт ставки")

@enduml