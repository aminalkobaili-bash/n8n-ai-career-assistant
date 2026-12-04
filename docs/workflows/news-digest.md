# RSS-дайджест

**Что сделано.** Подключил три RSS-ленты к запуску по расписанию. Записи объединяются и агрегируются перед передачей модели.

**Инструменты.** Schedule Trigger, RSS Read, Merge, Aggregate, GigaChat, Telegram Bot API.

```mermaid
flowchart LR
    A["Расписание"] --> R1["RSS 1"]
    A --> R2["RSS 2"]
    A --> R3["RSS 3"]
    R1 --> M["Merge"]
    R2 --> M
    R3 --> M
    M --> G["Aggregate"]
    G --> D["GigaChat: сводка"]
    D --> T["Дайджест в Telegram"]
```

**Результат.** Записи из трёх источников собираются в один дайджест и отправляются в Telegram.
