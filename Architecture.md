<html>
<body>
<!--StartFragment--><h1><span>Архитектура Star Bank Recommendation</span></h1><h2><span>Обзор</span></h2><p><span>Приложение построено как Spring Boot backend. REST-контроллеры и Telegram-обработчик используют общий сервис рекомендаций. Сервис загружает метрики клиента из read-only H2 через JdbcTemplate, проверяет фиксированные наборы правил и динамические правила из PostgreSQL. При совпадении динамического правила увеличивается его счётчик.</span></p><h2><span>Component Diagram</span></h2><pre><code><span>flowchart LR
    User[User]
    Manager[Manager]
    TelegramPlatform[Telegram Platform]
    H2[(H2 source DB\nread-only)]
    PostgreSQL[(PostgreSQL\nrules and stats)]

    subgraph App[Spring Boot application]
        RC[RecommendationController]
        DC[DynamicRuleController]
        MC[ManagementController]
        IC[ManagementInfoController]
        TH[TelegramUpdateHandler]
        RS[RecommendationService]
        StaticRules[Static Rule Sets\nInvest 500 / Top Saving / Simple Credit]
        DRService[DynamicRuleService]
        Engine[DynamicRuleEngine]
        Stats[RuleStatsService]
        Repo[RecommendationRepository]
        Cache[Caffeine metrics cache]
        UserRepo[TelegramUserRepository]
        CacheAdmin[CacheManagementService]
        BuildInfo[BuildProperties]
    end

    User --&gt;|GET /recommendation/{user_id}| RC
    Manager --&gt;|POST /rule, GET /rule, DELETE /rule/{id}| DC
    Manager --&gt;|GET /rule/stats| DC
    Manager --&gt;|POST /management/clear-caches| MC
    Manager --&gt;|GET /management/info| IC
    TelegramPlatform &lt;--&gt;|Updates / SendMessage| TH
    RC --&gt; RS
    TH --&gt; UserRepo
    TH --&gt; RS
    UserRepo --&gt; H2
    RS --&gt; StaticRules
    RS --&gt; DRService
    RS --&gt; Engine
    RS --&gt; Stats
    RS --&gt; Repo
    Repo --&gt; Cache
    Cache --&gt; H2
    DRService --&gt; PostgreSQL
    Stats --&gt; PostgreSQL
    MC --&gt; CacheAdmin
    CacheAdmin --&gt; Repo
    IC --&gt; BuildInfo</span></code></pre><h2><span>Activity Diagram: формирование рекомендаций</span></h2><pre><code><span>flowchart TD
    A([GET /recommendation/{user_id}]) --&gt; B[Load customer metrics]
    B --&gt; C{Metrics in Caffeine cache?}
    C --&gt;|Yes| D[Use cached metrics]
    C --&gt;|No| E[Read aggregates from H2]
    E --&gt; F[Put metrics into cache]
    F --&gt; D
    D --&gt; G[Evaluate all static rule sets]
    G --&gt; H[Add matching static recommendations]
    H --&gt; I[Load dynamic rules from PostgreSQL]
    I --&gt; J{More dynamic rules?}
    J --&gt;|No| R[Build RecommendationResponse]
    J --&gt;|Yes| K[Evaluate each condition]
    K --&gt; L[Apply negate to condition result]
    L --&gt; M{All conditions true (AND)?}
    M --&gt;|No| J
    M --&gt;|Yes| N[Add dynamic recommendation]
    N --&gt; O[Increment rule hit counter]
    O --&gt; J
    R --&gt; S([HTTP 200 response])</span></code></pre><h2><span>Компоненты</span></h2>
Компонент | Ответственность
-- | --
RecommendationController | REST endpoint получения рекомендаций
RecommendationService | Оркестрация статических и динамических правил
RecommendationRepository | Агрегация транзакций в H2 и кеширование метрик
RecommendationRuleSet | Контракт фиксированного правила
DynamicRuleController | CRUD динамических правил и выдача статистики
DynamicRuleService | Хранение и чтение динамических правил
DynamicRuleEngine | Проверка типов условий, аргументов, AND и negate
RuleStatsService | Атомарный учёт срабатываний и чтение статистики
CacheManagementService | Очистка всех компонентов, реализующих CacheClearable
ManagementInfoController | Выдача Maven artifactId и version из BuildProperties
TelegramUpdateHandler | Обработка /recommend username с проверкой allowlist
TelegramUserRepository | Поиск единственного пользователя в read-only H2

<h2><span>Хранилища и внешние системы</span></h2><ul><li><p><span>H2 содержит исходные таблицы клиентов, продуктов и транзакций. Приложение подключается к ней в режиме read-only.</span></p></li><li><p><span>PostgreSQL хранит динамические правила и статистику. Структура создаётся Liquibase.</span></p></li><li><p><span>Telegram Bot API доставляет updates и принимает исходящие сообщения. Бот запускается только при наличии токена.</span></p></li><li><p><span>Caffeine хранит агрегированные метрики клиента в памяти процесса; TTL 10 минут, максимальный размер 10 000 записей.</span></p></li></ul><h2><span>Потоки данных</span></h2><p><span>REST и Telegram используют один RecommendationService. Telegram не вычисляет правила самостоятельно. Доступ Telegram к поиску клиентов и рекомендациям разрешён только sender ID, перечисленным в TELEGRAM_BOT_ALLOWED_USER_IDS. Пустой список означает запрет доступа всем отправителям.</span></p><!--EndFragment-->
</body>
</html>