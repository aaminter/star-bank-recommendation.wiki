<html>
<body>
<!--StartFragment--><h1><span>Star Bank Recommendation</span></h1><p><span>Командный учебный backend-проект на Java и Spring Boot. Сервис формирует персональные рекомендации банковских продуктов на основе транзакционных данных клиента, фиксированных и динамических правил.</span></p><h2><span>Технологический стек</span></h2><ul><li><p><span>Java 17</span></p></li><li><p><span>Spring Boot 4.1.2</span></p></li><li><p><span>Spring Web MVC</span></p></li><li><p><span>Maven</span></p></li><li><p><span>H2, JDBC / JdbcTemplate</span></p></li><li><p><span>PostgreSQL, Spring Data JPA, Liquibase</span></p></li><li><p><span>Caffeine</span></p></li><li><p><span>JUnit, Spring Boot Test</span></p></li><li><p><span>Telegram Bot API</span></p></li></ul><h2><span>Основные возможности</span></h2><ul><li><p><span>Получение рекомендаций банковских продуктов по идентификатору клиента.</span></p></li><li><p><span>Фиксированные правила: Invest 500, Top Saving, Простой кредит.</span></p></li><li><p><span>Создание, просмотр и удаление динамических правил.</span></p></li><li><p><span>Поддержка условий AND и negate.</span></p></li><li><p><span>Кеширование метрик клиента.</span></p></li><li><p><span>Статистика срабатываний динамических правил.</span></p></li><li><p><span>Telegram-бот для операторского поиска рекомендаций.</span></p></li><li><p><span>Управление кешами и получение информации о сборке приложения.</span></p></li><li><p><span>Автоматическая проверка проекта через GitHub Actions.</span></p></li></ul><h2><span>Документация проекта</span></h2><ul><li><p><a href="Architecture"><span>Architecture</span></a><span> — архитектура системы, диаграммы компонентов и алгоритма рекомендаций.</span></p></li><li><p><a href="Requirements"><span>Requirements</span></a><span> — User Stories, нефункциональные требования и трассировка требований к Issues.</span></p></li><li><p><a href="Deployment"><span>Deployment</span></a><span> — требования к окружению, конфигурация и запуск приложения.</span></p></li><li><p><a href="API"><span>API</span></a><span> — спецификация REST API в формате OpenAPI.</span></p></li></ul><h2><span>REST API</span></h2>
Метод | Endpoint | Назначение
-- | -- | --
GET | /recommendation/{user_id} | Получить рекомендации клиента
POST | /rule | Создать динамическое правило
GET | /rule | Получить список динамических правил
DELETE | /rule/{id} | Удалить динамическое правило
GET | /rule/stats | Получить статистику срабатываний
POST | /management/clear-caches | Очистить кеши
GET | /management/info | Получить информацию о приложении

<h2><span>Архитектурные ограничения</span></h2><ul><li><p><span>Исходная H2 база используется только для чтения.</span></p></li><li><p><span>Динамические правила и статистика хранятся отдельно в PostgreSQL.</span></p></li><li><p><span>Фиксированные и динамические правила работают совместно.</span></p></li><li><p><span>Telegram-бот использует общий сервис рекомендаций.</span></p></li><li><p><span>Доступ к рекомендациям через Telegram ограничен allowlist операторских ID.</span></p></li><li><p><span>Секреты и пароли передаются через переменные окружения.</span></p></li></ul><h2><span>Локальная проверка</span></h2><p><span>Требуются JDK 17 и доступная PostgreSQL БД.</span></p><pre><code><span>./mvnw clean verify
./mvnw package
java -jar target/star-bank-recommendation-0.0.1-SNAPSHOT.jar</span></code></pre><p><span>В Windows PowerShell используйте </span><code><span>mvnw.cmd</span></code><span> вместо </span><code><span>./mvnw</span></code><span>.</span></p><h2><span>Репозиторий</span></h2><p><a href="https://github.com/aaminter/star-bank-recommendation"><span>GitHub: aaminter/star-bank-recommendation</span></a></p><p><span>Проект является учебным и не предназначен для использования в качестве production-системы.</span></p><!--EndFragment-->
</body>
</html># Star Bank Recommendation

Командный учебный backend-проект на Java и Spring Boot. Сервис формирует персональные рекомендации банковских продуктов на основе транзакционных данных клиента, фиксированных и динамических правил.

## Технологический стек

- Java 17
- Spring Boot 4.1.2
- Spring Web MVC
- Maven
- H2, JDBC / JdbcTemplate
- PostgreSQL, Spring Data JPA, Liquibase
- Caffeine
- JUnit, Spring Boot Test
- Telegram Bot API

## Основные возможности

- Получение рекомендаций банковских продуктов по идентификатору клиента.
- Фиксированные правила: Invest 500, Top Saving, Простой кредит.
- Создание, просмотр и удаление динамических правил.
- Поддержка условий AND и negate.
- Кеширование метрик клиента.
- Статистика срабатываний динамических правил.
- Telegram-бот для операторского поиска рекомендаций.
- Управление кешами и получение информации о сборке приложения.
- Автоматическая проверка проекта через GitHub Actions.

## Документация проекта

- [[Architecture](https://github.com/aaminter/star-bank-recommendation/wiki/Architecture)](Architecture) — архитектура системы, диаграммы компонентов и алгоритма рекомендаций.
- [[Requirements](https://github.com/aaminter/star-bank-recommendation/wiki/Requirements)](Requirements) — User Stories, нефункциональные требования и трассировка требований к Issues.
- [[Deployment](https://github.com/aaminter/star-bank-recommendation/wiki/Deployment)](Deployment) — требования к окружению, конфигурация и запуск приложения.
- [[API](https://github.com/aaminter/star-bank-recommendation/wiki/API)](API) — спецификация REST API в формате OpenAPI.

## REST API

| Метод | Endpoint | Назначение |
|---|---|---|
| GET | `/recommendation/{user_id}` | Получить рекомендации клиента |
| POST | `/rule` | Создать динамическое правило |
| GET | `/rule` | Получить список динамических правил |
| DELETE | `/rule/{id}` | Удалить динамическое правило |
| GET | `/rule/stats` | Получить статистику срабатываний |
| POST | `/management/clear-caches` | Очистить кеши |
| GET | `/management/info` | Получить информацию о приложении |

## Архитектурные ограничения

- Исходная H2 база используется только для чтения.
- Динамические правила и статистика хранятся отдельно в PostgreSQL.
- Фиксированные и динамические правила работают совместно.
- Telegram-бот использует общий сервис рекомендаций.
- Доступ к рекомендациям через Telegram ограничен allowlist операторских ID.
- Секреты и пароли передаются через переменные окружения.

## Локальная проверка

Требуются JDK 17 и доступная PostgreSQL БД.

```bash
./mvnw clean verify
./mvnw package
java -jar target/star-bank-recommendation-0.0.1-SNAPSHOT.jar
```

В Windows PowerShell используйте `mvnw.cmd` вместо `./mvnw`.

## Репозиторий

[[GitHub: aaminter/star-bank-recommendation](https://github.com/aaminter/star-bank-recommendation)](https://github.com/aaminter/star-bank-recommendation)

Проект является учебным и не предназначен для использования в качестве production-системы.