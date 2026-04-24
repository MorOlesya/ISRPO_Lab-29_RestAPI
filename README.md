# Лабораторная работа №29. REST API: контроллеры и маршруты

## Автор

**ФИО:** Морозова О. С.

**Группа:** ИСП-231

**Дата:** 22.04.2026

## Изучено

- Принципы архитектуры REST и что делает API «RESTful»;
- Создан первый контроллер с полным набором CRUD-маршрутов;
- Разница между Minimal API и Controller-based API;
- Изучено тестирование API через Swagger UI и расширение REST Client в VS Code;
- Освоен правильные HTTP-статусы и формат ответов.

## Структура проекта

- img
  - gitPushLab29_Morozova.png
  - step2_modelsLab29_Morozova.png
  - step3_swaggerLab29_Morozova.png
  - step4_swaggerTestsLab29_Morozova.png
  - step5_restClientLab29_1_Morozova.png
  - step5_restClientLab29_2_Morozova.png
  - step5_restClientLab29_3_Morozova.png
  - step5_restClientLab29_4_Morozova.png
  - step6_extraRoutesLab29_stats_Morozova.png
  - step6_extraRoutesLab29_High_Morozova.png
  - step7_programLab29_Morozova.png
- TaskApi
  - bin
  - Controllers
    - TasksController.cs
  - Models
    - CreateTaskDto.cs
    - TaskItem.cs
    - UpdateTaskDto.cs
  - UpdateTaskDto.cs
    - launchSettings.json
  - appsettings.Development.json
  - appsettings.json
  - Program.cs
  - requests.http
  - TaskApi.csproj
  - TaskApi.http
- .editorconfig
- .gitignore
- Lab29_RestAPI.sln
- README.md

## Список всех реализованных маршрутов

| Метод  | Маршрут                                  |
| ------ | ---------------------------------------- |
| GET    | /api/tasks                               |
| GET    | /api/tasks?completed=true/false          |
| GET    | /api/tasks/{id}                          |
| GET    | /api/tasks/search?query=текст            |
| GET    | /api/tasks/priority/{level}              |
| GET    | /api/tasks/stats                         |
| GET    | /api/tasks/sorted?by=priority&desc=false |
| POST   | /api/tasks/                              |
| PUT    | /api/tasks/{id}                          |
| PATCH  | /api/tasks/{is}/complete                 |
| DELETE | /api/tasks/{id}                          |

## Итоговая таблица ASP.NET Core Controller-based API

| Аспект                | ASP.NET Core Controllers           |
| --------------------- | ---------------------------------- |
| Маршруты              | [HttpGet] атрибут над методом      |
| Группировка маршрутов | Класс-контроллер                   |
| Базовый URL           | [Route("api/[controller]")]        |
| Параметр пути         | (int id) — параметр метода         |
| Параметр запроса      | [FromQuery] bool? completed        |
| Тело запроса          | [FromBody] CreateTaskDto dto       |
| Ответ 200             | return Ok(data)                    |
| Ответ 201             | return CreatedAtAction(...)        |
| Ответ 404             | return NotFound(...)               |
| Ответ 204             | return NoContent()                 |
| Типизация данных      | Строгая (C#)                       |
| Документация          | Swagger — устанавливается отдельно |

## Главные выводы

1. REST — не протокол, а архитектурный стиль. Те же принципы работают с
   любым языком и фреймворком.
2. Контроллер в ASP.NET Core = Router в Express, только с автоматической
   документацией и строгой типизацией.
3. DTO защищает API от некорректных данных: клиент передаёт только то, что
   сервер разрешает принять.
4. Swagger UI позволяет тестировать API без Postman и без написания тестового
   JavaScript-кода.
5. Правильные HTTP-статусы — часть «контракта» API. Клиент должен
   понимать, что произошло, по коду ответа.
