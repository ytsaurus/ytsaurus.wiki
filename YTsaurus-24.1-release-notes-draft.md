
YTsaurus 24.1 release notes:

### Scheduler and GPU
Features:

Fixes:

### Queue Agent
Features:

Fixes:

### Proxy
Features:

Fixes:

### Dynamic Tables
Features:

Fixes:
  
### MapReduce
Features:

Fixes:

### Master Server
Features:


Fixes:


### Misc
Features:

Fixes:




### Драфт из тикета

Предварительная дата отведения ветки – 2024.01.26

Хочется тут собрать короткий дайджест фичей, которые появятся в этой ветке по сравнению с 23.2. Фичи, которые еще не доделаны и которые планируется потом черри-пикать лучше как-то явно разметить.

Ниже очень примерную разбивку сделал по компонентам.

==== Мастера и дата-ноды

==== Планировщик, агенты и exe-ноды

 - Exec node changes
   - Major changes and refactoring of config and orchid in exec nodes
   - Separate jobs from allocations
   - Write interruption info to archive
 - Scheduler changes
   - Finally replace jobs with allocations in scheduler
   - Optimizations in scheduler to improve processing controller agents' heartbeats
   - Enrichment of jobs information in structured log
 - Controller agent changes
   - Optimizations in JobTracker
   - Node <-> CA protocol optimizations
   - Support graceful abort instead of failing jobs

==== Динтаблицы

 - Улучшения QL
   - операторы case, like, like, like
   - фикс group by (есть запросы, которые сейчас не работают, у пользователей пока workaround YT-16482)
   - Композитные типы (поддержка на уровне синтаксиса)
   - Поддержка web assembly
    - Предварительные изменения, в том числе поддержка wasm в сборке
    - **[на pr]** Использование wasm в качестве бекенда ql
   - Оптимизации для мастера отчётов
     - Поддержана возможность чтения только части ключевых колонок (для таблиц с большим числом ключевых колонок)
     - Поддержали array join
     - Поддержали режим чтения без мержа
 - Вторичные индексы
   - Поддержка в сортированных и реплицированных заново созданных таблицах. В запросах нужно указывать with index
   - **[DONE]** индекс для списка значений
   - **[PR]** partial индекс
   - **[PR]** (в разработке, возможно успеем сделать cherry-pick) оффлайн построение индекса
 - **[DONE]** Дайджесты компакшна (автоматическое удаление старых строк по ttl без необходимости periodic compaction и с уменьшением write amplification)
 - **[PR, cherry]** Селекты, в которых видны timestamps значений
 - **[DONE]** поддержка динтабличных бекапов на rpc proxy
 - **[PR, cherry]** поставка динтабличных ошибок с нод в топик логброкера
 - **[влит основной код]** Плавный переезд таблетов (в базовом варианте)
 - Возможность создавать упоряченные таблицы с указанием стартовых префиксов для реплицированных таблиц
 - **[финальный pr в доработке]** Словари компрессии
 - Hunk storage
    - Разные фиксы, поддержка multicell и erasure
 - **[на pr]** ограничение памяти на rpc proxy для лукапов
 - Дисковые лимиты
   - ограничение для записи journals
   - **[ещё нет, но можем успеть]** ограничение записи в blobs
 - Хаос
   - Фиксы обнаруженных расхождений
   - **[надеемся успеть, есть pr]** решардирование упорядоченных таблиц в хаосе

==== Мастер
- Переделки в репликации транзакций с Хайва на 2PC (нужно для Секвойи; включается флажком в динконфиге)
- Переделки в Hydra persistence для таблетных селлов (история по отселение активости по обслуживанию журналов на вторичный селл)
- Секвенсер транзакций в мастере
- Очереди записи в динтаблицы из мастерных мутаций
- Добавление мастерных селлов без даунтайма всех нод
- Масса секвойного кода (в основном с Cypress proxy)

==== MapReduce
- Чтение из удалённого кластера

==== Nodes
- Nodes (inlcuding dat and tablet) synchronously fetch dynamic config from Cypress before they actually start
