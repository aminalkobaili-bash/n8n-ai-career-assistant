# AI Career Assistant on n8n

Собрал четыре автоматизации для карьерной подготовки и обучения. Главный результат — Telegram-ментор, который согласует учебный план, сохраняет прогресс и выдаёт материалы по следующей теме.

**Стек** · n8n · GigaChat 2 Max · Telegram Bot API · Tavily · JavaScript · RSS · HTTP API

```mermaid
flowchart LR
    Chat["Сообщения и кнопки Telegram"] --> Mentor["Персональный ментор"]
    Chat --> Assistant["Диалоговый помощник"]
    Schedule["Расписание n8n"] --> Jobs["Анализ вакансий"]
    Schedule --> RSS["RSS-дайджест"]
    Mentor --> Output["Результаты в Telegram"]
    Assistant --> Output
    Jobs --> Output
    RSS --> Output
```

| Сценарий | Что получает пользователь |
|---|---|
| [Персональный ментор](docs/workflows/personal-mentor.md) | Учебный план на подтверждение и материалы по темам с сохранением прогресса |
| [Анализ вакансий](docs/workflows/vacancy-analysis.md) | Разбор вакансий, полученных по заданным параметрам поиска |
| [RSS-дайджест](docs/workflows/news-digest.md) | Одну сводку по трём RSS-лентам |
| [Диалоговый помощник](docs/workflows/chat-assistant.md) | Ответ с учётом последних реплик диалога |

Схемы восстановлены по связям четырёх экспортов n8n. Публичные страницы содержат описание архитектуры и результатов. Повторный запуск требует исходных workflows и собственных credentials.
