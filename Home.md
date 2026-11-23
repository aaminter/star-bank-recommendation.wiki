<html>
<body>
<!--StartFragment--><h1><span>Star Bank Recommendation</span></h1><h2><span>1. О проекте</span></h2><p><span>Star Bank Recommendation — командный учебный backend-проект на Java и Spring Boot.</span></p><p><span>Приложение формирует персонализированные рекомендации банковских продуктов на основании транзакционных данных клиентов, фиксированных и динамически настраиваемых правил.</span></p><h2><span>2. Технологический стек</span></h2>
Технология | Назначение
-- | --
Java 17 | Язык программирования
Spring Boot 4.1.2 | Фреймворк приложения
Spring Web MVC | REST API
H2 | Исходная база данных в режиме только для чтения
PostgreSQL | Хранение динамических правил и статистики
JDBC / JdbcTemplate | Чтение исходных данных
Spring Data JPA | Доступ к PostgreSQL
Liquibase | Управление изменениями схемы БД
Caffeine | Кеширование метрик в памяти
JUnit | Автоматизированное тестирование
GitHub Actions | Непрерывная интеграция (CI)

<p><span>Полная спецификация API: </span><a href="https://github.com/aaminter/star-bank-recommendation/blob/main/docs/openapi.yaml"><span>OpenAPI 3.0.3</span></a><span>.</span></p><h2><span>9. Требования к развёртыванию</span></h2><p><span>Для запуска приложения необходимы:</span></p><ul><li><p><span>Java 17.</span></p></li><li><p><span>PostgreSQL с доступом по JDBC.</span></p></li><li><p><span>Существующая исходная база H2.</span></p></li><li><p><span>Настроенные переменные окружения для подключения к базам данных.</span></p></li><li><p><span>Доступ к Telegram Bot API при включённой интеграции с Telegram.</span></p></li></ul><p><span>Сборка и тестирование:</span></p><pre><code><span>./mvnw clean verify</span></code></pre><p><span>Подготовка JAR-файла:</span></p><pre><code><span>./mvnw package</span></code></pre><p><span>Запуск:</span></p><pre><code><span>java -jar target/star-bank-recommendation-0.0.1-SNAPSHOT.jar</span></code></pre><p><span>В Windows PowerShell вместо </span><code><span>./mvnw</span></code><span> используется </span><code><span>mvnw.cmd</span></code><span>.</span></p><p><span>Подробная инструкция: </span><a href="https://github.com/aaminter/star-bank-recommendation/blob/main/docs/deployment.md"><span>Руководство по развёртыванию</span></a><span>.</span></p><h2><span>10. Управление проектом</span></h2><p><span>Для управления задачами и отслеживания реализации требований используются GitHub Issues и Pull Requests.</span></p><p><span>Предусмотрены следующие статусы задач:</span></p><p><strong><span>To Do → In Progress → Done</span></strong></p><p><span>Задача считается выполненной после слияния соответствующего Pull Request и успешного прохождения проверок CI.</span></p><p><span>Репозиторий проекта: </span><a href="https://github.com/aaminter/star-bank-recommendation"><span>aaminter/star-bank-recommendation</span></a></p><!--EndFragment-->
</body>
</html># Star Bank Recommendation

## 1. О проекте

Star Bank Recommendation — командный учебный backend-проект на Java и Spring Boot.

Приложение формирует персонализированные рекомендации банковских продуктов на основании транзакционных данных клиентов, фиксированных и динамически настраиваемых правил.

## 2. Технологический стек

| Технология | Назначение |
|---|---|
| Java 17 | Язык программирования |
| Spring Boot 4.1.2 | Фреймворк приложения |
| Spring Web MVC | REST API |
| H2 | Исходная база данных в режиме только для чтения |
| PostgreSQL | Хранение динамических правил и статистики |
| JDBC / JdbcTemplate | Чтение исходных данных |
| Spring Data JPA | Доступ к PostgreSQL |
| Liquibase | Управление изменениями схемы БД |
| Caffeine | Кеширование метрик в памяти |
| JUnit | Автоматизированное тестирование |
| GitHub Actions | Непрерывная интеграция (CI) |

## 3. Основные возможности

- Формирование рекомендаций банковских продуктов на основании транзакционных данных клиента.
- Три фиксированных правила: Invest 500, Top Saving, Простой кредит.
- Создание, получение и удаление динамических правил.
- Проверка динамических правил с использованием условий AND, negate и четырёх типов запросов.
- Ведение статистики срабатываний динамических правил.
- Кеширование метрик с помощью Caffeine и централизованная инвалидация кеша.
- Telegram-бот для поиска рекомендаций оператором по имени пользователя.
- Управляющие REST-методы для очистки кешей и получения информации о сборке приложения.

## 4. Акторы и сценарии использования

| Актор | Сценарии использования |
|---|---|
| User | Запрос рекомендаций для клиента |
| Manager | Создание, получение и удаление динамических правил |
| Manager | Просмотр статистики срабатываний правил |
| Manager | Очистка кешей приложения |
| Manager | Получение информации о сборке приложения |
| External system | Передача обновлений Telegram |
| External system | Предоставление транзакционных данных и хранение динамических правил |

### Основные сценарии

1. Пользователь запрашивает рекомендации по UUID клиента.
2. Приложение загружает метрики клиента из H2 либо получает их из кеша.
3. Выполняется проверка фиксированных и динамических правил.
4. Сформированные рекомендации возвращаются пользователю.
5. Менеджер управляет динамическими правилами и просматривает статистику.
6. Авторизованный оператор Telegram может запросить рекомендации по имени пользователя.

## 5. Пользовательские требования (User Stories)

| ID | Пользовательская история | GitHub Issue |
|---|---|---|
| US-01 | Как пользователь, я хочу получать рекомендации для клиента по UUID | #2 |
| US-02 | Как менеджер, я хочу создавать, получать и удалять динамические правила | #4 |
| US-03 | Как пользователь, я хочу получать рекомендации с учётом динамических и фиксированных правил | #8, #10 |
| US-04 | Как менеджер, я хочу просматривать статистику срабатываний динамических правил | #20, #21 |
| US-05 | Как авторизованный оператор, я хочу запрашивать рекомендации через Telegram | #22 |
| US-06 | Как менеджер, я хочу очищать кеши рекомендаций | #23 |
| US-07 | Как менеджер, я хочу получать информацию о версии приложения | #24 |

## 6. Нефункциональные требования

| ID | Требование |
|---|---|
| NFR-01 | Приложение работает на Java 17 и Spring Boot |
| NFR-02 | Исходная база H2 используется только для чтения |
| NFR-03 | Динамические правила и статистика хранятся отдельно в PostgreSQL |
| NFR-04 | Метрики клиентов кешируются с ограничением времени жизни и максимального размера кеша |
| NFR-05 | Условия динамических правил проверяются с использованием поддерживаемых типов запросов и типизированных аргументов |
| NFR-06 | Секреты и пароли передаются через переменные окружения |
| NFR-07 | Доступ к Telegram ограничивается списком разрешённых идентификаторов отправителей |
| NFR-08 | Счётчики статистики динамических правил обновляются атомарно |
| NFR-09 | Автоматизированные тесты выполняются в GitHub Actions CI |

## 7. Обзор архитектуры

Приложение построено на основе многослойной архитектуры Spring Boot.

REST-контроллеры и обработчик обновлений Telegram используют общий сервис RecommendationService.

RecommendationService координирует работу следующих компонентов:

- Наборы фиксированных правил рекомендаций.
- DynamicRuleService.
- DynamicRuleEngine.
- RuleStatsService.
- RecommendationRepository.

RecommendationRepository считывает транзакционные данные клиента из H2 и использует Caffeine для кеширования агрегированных метрик.

PostgreSQL хранит динамические правила и статистику их срабатываний. Управление изменениями схемы базы данных выполняется посредством Liquibase.

Интеграция с Telegram использует тот же сервис рекомендаций, что и REST API. Доступ ограничивается настроенным списком разрешённых Telegram ID.

### Архитектура и техническая документация

- [[Архитектура, диаграммы компонентов и последовательности действий](https://github.com/aaminter/star-bank-recommendation/blob/main/docs/architecture.md)](https://github.com/aaminter/star-bank-recommendation/blob/main/docs/architecture.md)
- [[Требования, пользовательские истории и трассировка GitHub Issues](https://github.com/aaminter/star-bank-recommendation/blob/main/docs/requirements.md)](https://github.com/aaminter/star-bank-recommendation/blob/main/docs/requirements.md)

## 8. REST API

| Метод | Endpoint | Назначение |
|---|---|---|
| GET | `/recommendation/{user_id}` | Получение рекомендаций клиента |
| POST | `/rule` | Создание динамического правила |
| GET | `/rule` | Получение списка динамических правил |
| DELETE | `/rule/{id}` | Удаление динамического правила |
| GET | `/rule/stats` | Получение статистики срабатываний |
| POST | `/management/clear-caches` | Очистка зарегистрированных кешей |
| GET | `/management/info` | Получение информации о сборке приложения |

Полная спецификация API: [[OpenAPI 3.0.3](https://github.com/aaminter/star-bank-recommendation/blob/main/docs/openapi.yaml)](https://github.com/aaminter/star-bank-recommendation/blob/main/docs/openapi.yaml).

## 9. Требования к развёртыванию

Для запуска приложения необходимы:

- Java 17.
- PostgreSQL с доступом по JDBC.
- Существующая исходная база H2.
- Настроенные переменные окружения для подключения к базам данных.
- Доступ к Telegram Bot API при включённой интеграции с Telegram.

Сборка и тестирование:

```bash
./mvnw clean verify
```

Подготовка JAR-файла:

```bash
./mvnw package
```

Запуск:

```bash
java -jar target/star-bank-recommendation-0.0.1-SNAPSHOT.jar
```

В Windows PowerShell вместо `./mvnw` используется `mvnw.cmd`.

Подробная инструкция: [[Руководство по развёртыванию](https://github.com/aaminter/star-bank-recommendation/blob/main/docs/deployment.md)](https://github.com/aaminter/star-bank-recommendation/blob/main/docs/deployment.md).

## 10. Управление проектом

Для управления задачами и отслеживания реализации требований используются GitHub Issues и Pull Requests.

Предусмотрены следующие статусы задач:

**To Do → In Progress → Done**

Задача считается выполненной после слияния соответствующего Pull Request и успешного прохождения проверок CI.

Репозиторий проекта: [[aaminter/star-bank-recommendation](https://github.com/aaminter/star-bank-recommendation)](https://github.com/aaminter/star-bank-recommendation)