
YTsaurus 24.1 release notes:

### Scheduler and GPU
Features and changes:
- Support prioritization of pools during strong guarantee adjustment due to insufficient total cluster resources.
- Support prioritization of operations during module assignment stage of the GPU scheduling algorithm.
- Add pool name validation using a configurable regex.
- Support job resource demand restrictions per pool tree.
- Add custom TTL for jobs in operation archive.
- Add user job trace collection in Trace Event Format.
- Refactor exec node config and Orchid.
- Logically separate jobs and allocations.
- Add configurable input data buffer size in jobs for more efficient interrupts.

Fixes and optimizations:
- Fix exec node heartbeat tracing throughout scheduler and controller agents.
- Optimize general allocation scheduling algorithm and fair share computation.
- Optimize scheduler <-> CA and exec node <-> CA heartbeats processing.

### Queue Agent
Features:
- Treat static queue export the same way as vital consumer during queues trimming, so not exported rows will not be trimmed.
- Add functionality for banning queue agent instances via cypress attribute.
- Take cumulative data weight and timestamp from consumer meta for consumer metrics.


Fixes:
- Fix bug in handling of queues/consumers with invalid attributes (e.g. `auto_trim_config`).
- Fix alerts visibility from `@queue_status` attribute.
- Don't ignore consumers higher than queue size.
- Rename `write_registration_table_mapping` -> `write_replicated_table_mapping` in dynamic config.
- Take shared lock instead of exclusive lock on static export destination directories.

### Proxy
Features:
- Implement queue producer handlers for exactly once pushing in queues (`PushQueueProducer`, `CreateQueueProducerSession`).
- Add `queue_consumer` and `queue_producer` object type handler, so they can be created without explicitly schema specification. Example: `yt create queue_consumer <path>`.
- Support retries of cross cell copying.
- Add float and date types in Arrow format.
- Add memory tracking for `read_table` requests.
- Drop heavy requests if there is no more memory.
- Send `bytes_out` and `bytes_in` metrics during request execution.
- Store `cumulative_data_weight` and `timestamp` in consumer meta.
- Rename `PullConsumer` -> `PullQueueConsumer` and `AdvanceConsumer` -> `AdvanceQueueConsumer`. Old handlers continue to exists for now for backward compatibility reasons.

Fixes:
- Fill dictionary encoding index type in Arrow format.
- Fix null, void and optional composite columns in Arrow format.
- Fix `yt.memory.heap_usage` metrics.

### Dynamic Tables
Features:

Fixes:
  
### MapReduce
Features:

Fixes:

### Master Server
Features:


Fixes:
- Fix nullptr dereference in resolution of queue agent and yql agent attributes.



### Misc
Features:
- Add ability to redirect stdout to stderr in user jobs (`redirect_stdout_to_stderr` option in operation spec).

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
   - Implement new mechanism for granular data supply to jobs for more efficient interrupts
   - Changes in resource usage calculating model, aimed to optimize job scheduling.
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
