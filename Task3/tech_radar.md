# Технический радар "Будущее 2.0"

## Введение

Технический радар показывает текущие и планируемые технологии компании, распределенные по категориям и статусам внедрения. Радар помогает команде понимать, какие технологии следует использовать, изучать или выводить из использования.

---

## Структура радара

### Кольца (статусы):

1. **ADOPT (Принять)** - Технологии готовы к широкому использованию, рекомендуются для новых проектов
2. **TRIAL (Пробовать)** - Технологии проходят пилотирование, подходят для некритичных проектов
3. **ASSESS (Оценить)** - Технологии на стадии изучения и оценки, требуют исследования
4. **HOLD (Отказаться)** - Технологии следует выводить из использования, не использовать в новых проектах

### Квадранты (категории):

1. **Языки и фреймворки**
2. **Платформы и инфраструктура**
3. **Инструменты разработки**
4. **Данные и аналитика**

---

## Технический радар в табличном виде

### Квадрант 1: Языки и фреймворки

| Технология | Статус | Описание | Текущее использование | Целевое использование |
|------------|--------|----------|----------------------|---------------------|
| **Java 17+** | ADOPT | Основной язык для enterprise сервисов | Частично (старые версии) | Medical, Customer, Supply Chain |
| **Python 3.10+** | ADOPT | ML/AI, data processing, микросервисы | AI сервисы | AI Services, Analytics, ETL |
| **Golang** | ADOPT | High-performance микросервисы | Fintech частично | Finance Domain, высоконагруженные сервисы |
| **JavaScript/TypeScript** | ADOPT | Frontend разработка | Ограниченно | Self-Service BI Portal, UI |
| **Spring Boot 3.x** | ADOPT | Java микросервисы фреймворк | Нет | Medical, Customer, Supply Chain API |
| **FastAPI** | ADOPT | Python web framework | AI сервисы | AI Services API |
| **React 18** | ADOPT | Frontend библиотека | Нет | Self-Service BI Portal |
| **Node.js 20 LTS** | TRIAL | Backend для легковесных сервисов | Нет | BFF (Backend for Frontend) |
| **Rust** | ASSESS | Системное программирование, performance | Нет | Потенциально для критичных компонентов |
| **Kotlin** | ASSESS | JVM язык, Android | Нет | Возможно для мобильных приложений |
| **Power Builder** | HOLD | Legacy клиентские приложения | Активно | Полный вывод к концу года |
| **.NET Framework** | HOLD | Устаревшая платформа | Минимально | Миграция на современные технологии |

---

### Квадрант 2: Платформы и инфраструктура

| Технология | Статус | Описание | Текущее использование | Целевое использование |
|------------|--------|----------|----------------------|---------------------|
| **Kubernetes (K8s)** | ADOPT | Оркестрация контейнеров | Нет | Все микросервисы доменов |
| **Docker** | ADOPT | Контейнеризация | Частично | Все приложения |
| **Apache Kafka** | ADOPT | Event streaming платформа | Нет (Apache Camel) | Event-driven интеграция |
| **PostgreSQL 15+** | ADOPT | Реляционная СУБД | Нет | Операционные БД доменов |
| **Redis** | ADOPT | In-memory кэш и очереди | Ограниченно | Кэширование, сессии, rate limiting |
| **AWS / Google Cloud / Azure** | ADOPT | Облачные платформы | Нет (on-premise) | Гибридная инфраструктура |
| **Istio** | TRIAL | Service mesh | Нет | Межсервисная коммуникация, observability |
| **HashiCorp Vault** | TRIAL | Secrets management | Нет | Управление секретами |
| **MongoDB** | TRIAL | Document database | Нет | Medical Domain (медиа файлы) |
| **MinIO / S3** | ADOPT | Object storage | Нет | Data Lake, файловое хранилище |
| **NATS** | ASSESS | Легковесная message платформа | Нет | Альтернатива Kafka для легких случаев |
| **Apache Camel** | HOLD | Legacy ESB | Активно | Замена на Kafka + API Gateway |
| **MS SQL Server 2008** | HOLD | Legacy DWH | Активно | Полная миграция на Modern DWH |

---

### Квадрант 3: Инструменты разработки

| Технология | Статус | Описание | Текущее использование | Целевое использование |
|------------|--------|----------|----------------------|---------------------|
| **GitLab / GitHub** | ADOPT | Git платформа, CI/CD | Частично | Все репозитории, CI/CD pipelines |
| **Terraform** | ADOPT | Infrastructure as Code | Нет | Управление облачной инфраструктурой |
| **ArgoCD** | ADOPT | GitOps для Kubernetes | Нет | Continuous Deployment |
| **SonarQube** | ADOPT | Code quality & security | Ограниченно | Все проекты |
| **Grafana + Prometheus** | ADOPT | Мониторинг и визуализация | Нет | Observability stack |
| **ELK Stack (Elasticsearch, Logstash, Kibana)** | ADOPT | Централизованное логирование | Нет | Все микросервисы |
| **Jaeger / Zipkin** | ADOPT | Distributed tracing | Нет | Трассировка запросов |
| **JUnit 5 / pytest** | ADOPT | Unit testing фреймворки | Частично | 80%+ code coverage |
| **Testcontainers** | ADOPT | Integration testing | Нет | Тестирование с реальными БД |
| **Newman / Postman** | TRIAL | API тестирование | Частично | Автоматизация API тестов |
| **K6 / Gatling** | TRIAL | Performance testing | Нет | Load testing |
| **Backstage** | ASSESS | Developer portal | Нет | Внутренний developer portal |
| **Jenkins** | HOLD | Legacy CI/CD | Активно | Миграция на GitLab CI |

---

### Квадрант 4: Данные и аналитика

| Технология | Статус | Описание | Текущее использование | Целевое использование |
|------------|--------|----------|----------------------|---------------------|
| **Apache Airflow** | ADOPT | Workflow orchestration | Нет | ETL/ELT оркестрация |
| **dbt (data build tool)** | ADOPT | Data transformation | Нет | SQL трансформации в DWH |
| **Snowflake / BigQuery / Redshift** | ADOPT | Cloud Data Warehouse | Нет | Modern DWH |
| **ClickHouse** | ADOPT | OLAP database | Нет | Real-time analytics |
| **Apache Flink / Spark Streaming** | ADOPT | Stream processing | Нет | Потоковая обработка событий |
| **Looker / Tableau / Power BI** | ADOPT | BI инструменты | Power BI (limited) | Self-Service BI |
| **Great Expectations** | ADOPT | Data quality testing | Нет | Валидация данных |
| **Apache Iceberg / Delta Lake** | TRIAL | Table format для Data Lake | Нет | ACID в Data Lake |
| **Metabase** | TRIAL | Open-source BI | Нет | Легковесная аналитика |
| **TensorFlow / PyTorch** | ADOPT | ML фреймворки | TensorFlow | AI Models |
| **MLflow** | ADOPT | ML lifecycle management | Нет | Управление ML моделями |
| **Feast** | TRIAL | Feature store | Нет | ML feature management |
| **Trino (PrestoSQL)** | ASSESS | Distributed SQL engine | Нет | Федеративные запросы |
| **Apache Druid** | ASSESS | Real-time OLAP | Нет | Альтернатива ClickHouse |
| **Power Builder DW** | HOLD | Legacy reporting | Активно | Полная миграция |

---

## Визуализация радара

```
                    ADOPT
                      |
    Языки         Инфраструктура
      ╱             |             ╲
     ╱              |              ╲
  HOLD ─────────────┼───────────── TRIAL
     ╲              |              ╱
      ╲             |             ╱
   Инструменты      |       Данные
                    |
                  ASSESS
```

---

## Детальное описание по квадрантам

### 1. Языки и фреймворки - Ключевые решения

#### ADOPT
- **Java 17+** - Long-term support, современные features (records, pattern matching)
- **Python 3.10+** - Typing, structural pattern matching, лучшая производительность
- **Golang** - Идеален для высоконагруженных API, легковесные бинарники
- **Spring Boot 3.x** - Java 17+, native compilation, reactive programming
- **FastAPI** - Высокая производительность Python API, автоматическая документация

#### HOLD
- **Power Builder** - Устаревший, сложно найти специалистов, миграция на web

---

### 2. Платформы и инфраструктура - Ключевые решения

#### ADOPT
- **Kubernetes** - Стандарт индустрии для оркестрации контейнеров
- **Apache Kafka** - Надежная event streaming платформа, масштабируемость
- **PostgreSQL 15+** - Современная РСУБД, JSON support, production-ready
- **Cloud Platforms** - Гибридная модель: критичные данные on-premise, аналитика в облаке

#### TRIAL
- **Istio** - Service mesh для сложных микросервисных архитектур
- **MongoDB** - Для документов и медиа файлов в Medical Domain

#### HOLD
- **Apache Camel** - Заменяется на Kafka + API Gateway для лучшей масштабируемости
- **MS SQL Server 2008** - Нет поддержки, риски безопасности, ограничения производительности

---

### 3. Инструменты разработки - Ключевые решения

#### ADOPT
- **GitLab/GitHub** - Git + CI/CD в одном, автоматизация процессов
- **Terraform** - Infrastructure as Code, multi-cloud
- **Observability Stack** - Prometheus + Grafana + ELK + Jaeger для полной наблюдаемости

#### ASSESS
- **Backstage** - Spotify developer portal, унификация инструментов

---

### 4. Данные и аналитика - Ключевые решения

#### ADOPT
- **Apache Airflow** - Стандарт для оркестрации data pipelines
- **Modern DWH (Snowflake/BigQuery/Redshift)** - Cloud-native, масштабируемость, производительность
- **ClickHouse** - Быстрая OLAP база для real-time analytics
- **dbt** - SQL-first подход к трансформациям, версионирование, тестирование

#### TRIAL
- **Apache Iceberg/Delta Lake** - ACID транзакции для Data Lake, time travel

#### HOLD
- **Power Builder DW** - Миграция на современный Self-Service BI

---

## Стратегические направления

### 1. Cloud-Native Transformation
**Цель:** Переход на облачные технологии и микросервисную архитектуру

**Ключевые технологии:**
- Kubernetes для оркестрации
- Docker для контейнеризации
- Cloud platforms (AWS/GCP/Azure)
- Service mesh (Istio)

**Преимущества:**
- Эластичность и масштабируемость
- Pay-as-you-go модель
- Высокая доступность
- Быстрое развертывание

---

### 2. Event-Driven Architecture
**Цель:** Асинхронная интеграция доменов

**Ключевые технологии:**
- Apache Kafka
- Event sourcing patterns
- CQRS

**Преимущества:**
- Слабая связанность доменов
- Масштабируемость
- Отказоустойчивость
- Возможность replay событий

---

### 3. Modern Data Stack
**Цель:** Построение современной платформы данных

**Ключевые технологии:**
- Cloud Data Warehouse
- Data Lake (MinIO/S3)
- Apache Airflow
- dbt
- ClickHouse

**Преимущества:**
- Быстрая аналитика (минуты vs часы)
- Self-service возможности
- Масштабируемость
- Cost efficiency

---

### 4. DevOps & Platform Engineering
**Цель:** Автоматизация процессов разработки и операций

**Ключевые технологии:**
- GitLab CI/CD
- Terraform
- ArgoCD
- Observability stack

**Преимущества:**
- Быстрое развертывание
- Стабильность систем
- Прозрачность процессов
- Снижение MTTR

---

### 5. AI/ML Industrialization
**Цель:** Промышленная эксплуатация ML моделей

**Ключевые технологии:**
- MLflow
- Feature store (Feast)
- Model serving platforms
- Automated retraining

**Преимущества:**
- Версионирование моделей
- Воспроизводимость экспериментов
- Мониторинг качества моделей
- Быстрая итерация

---

## Критерии выбора технологий

### 1. Зрелость технологии
- Наличие production deployments
- Активное сообщество
- Стабильные релизы

### 2. Экосистема
- Интеграция с другими инструментами
- Наличие библиотек и плагинов
- Документация и примеры

### 3. Компетенции команды
- Возможность найма специалистов
- Кривая обучения
- Наличие сертификаций

### 4. Vendor lock-in
- Open-source vs proprietary
- Возможность миграции
- Стоимость владения

### 5. Compliance и безопасность
- Сертификации (SOC2, HIPAA)
- Security track record
- Enterprise support

---

## Процесс обновления радара

### Периодичность
- **Квартальный review** - оценка статусов технологий
- **Ежегодный пересмотр** - стратегические изменения

### Процесс изменения статуса

**ASSESS → TRIAL:**
- Проведен POC
- Положительный фидбек от команды
- Identified use case

**TRIAL → ADOPT:**
- Успешное использование в 2+ проектах
- Доказанная стабильность
- Команда обучена
- Документация готова

**ADOPT → HOLD:**
- Появилась лучшая альтернатива
- Технология устарела
- Высокая стоимость владения

### Ответственность
- **Tech Lead Council** - принятие решений
- **Architecture Guild** - оценка и рекомендации
- **Команды доменов** - фидбек с проектов

---

## Метрики успеха

### Технологические метрики
- % проектов на современном стеке
- Время внедрения новой технологии
- Уровень удовлетворенности разработчиков

### Бизнес-метрики
- Скорость разработки (velocity)
- Time to market
- Стоимость инфраструктуры
- Availability / Uptime

---

## Ключевые выводы

1. **Переход на микросервисы** - Java/Python/Go вместо монолита
2. **Cloud-native** - Kubernetes + облачные платформы
3. **Event-driven** - Kafka вместо синхронных интеграций
4. **Modern data stack** - Cloud DWH + ClickHouse вместо SQL Server 2008
5. **DevOps автоматизация** - GitLab CI + Terraform + ArgoCD
6. **Observability** - Полный стек мониторинга и логирования

Эти изменения позволят достичь целей:
- **Time to market**: сокращение на 60-80%
- **Производительность**: улучшение в 10-100x
- **Масштабируемость**: горизонтальная, эластичная
- **Затраты**: оптимизация на 30-50%