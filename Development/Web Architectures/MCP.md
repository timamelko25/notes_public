Model Contex Protocol - API, разработанный для LLM. Использование такого подхода убирает необходимость в преобразовании данных (to JSON), обработки аутентификации/лимитов запросов и главное это запоминание контекста между запросами

```
// [Запрос + Предыдущий контекст] → [Ответ + Обновленный контекст]

SEARCH_FLIGHTS to=Paris date=next_week
// Система помнит, что вы в NYC из контекста

BOOK_FLIGHT flight=AF123
// Система знает, что это вы, помнит контекст поиска
```

Пример манифеста для обращения к модели
```
tools:
  - name: search_flights
    description: "Найти доступные рейсы"
    params:
      - name: destination
        type: string
      - name: date
        type: date
        
  - name: book_flight
    description: "Забронировать конкретный рейс"
    params:
      - name: flight_id
        type: string
```
