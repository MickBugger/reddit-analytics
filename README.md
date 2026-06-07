Reddit Trend Tracker
A system for collecting, analyzing, and visualizing trends from Reddit, built on Java 21 + Spring Boot 3.x.
It ingests posts from selected subreddits, mines comments for sentiment, surfaces keywords and topics in near real time, and renders everything on a web dashboard.
Features
Collects `hot` / `top` / `rising` / `new` posts from configured subreddits
Analyzes comments to estimate sentiment
Extracts keywords and topics on a rolling basis
Detects emerging, peaking, and declining trends via velocity/momentum metrics
Visualizes trends through a live web dashboard with WebSocket updates
Architecture
```mermaid
graph TB
    subgraph "Reddit Trend Tracker"
        direction TB

        subgraph "Collection Layer"
            SCH["@Scheduled<br/>Cron Jobs"]
            RC["RedditClient<br/>(HttpClient + Jackson)"]
            RL["RateLimiter<br/>(Bucket4j)"]
            SCH --> RC
            RC --> RL
        end

        subgraph "Processing Layer"
            Q["Task Queue<br/>(LinkedBlockingQueue)"]
            AW["@Async Workers<br/>(ThreadPoolTaskExecutor)"]
            DEDUP["Deduplicator<br/>(Redis / In-Memory)"]
            Q --> AW
            AW --> DEDUP
        end

        subgraph "Analysis Layer"
            NLP["NLP Service"]
            KW["Keyword Extractor<br/>(TF-IDF / OpenNLP)"]
            SA["Sentiment Analyzer<br/>(Stanford CoreNLP / LLM)"]
            TM["Topic Modeler<br/>(MALLET LDA)"]
            NLP --> KW
            NLP --> SA
            NLP --> TM
        end

        subgraph "Storage Layer"
            PG["PostgreSQL"]
            CACHE["Cache<br/>(Caffeine)"]
        end

        subgraph "API & UI Layer"
            REST["REST API<br/>(Spring MVC)"]
            WS["WebSocket<br/>(Live Updates)"]
            DASH["Dashboard<br/>(Thymeleaf + HTMX)"]
        end
    end

    REDDIT["Reddit API<br/>oauth.reddit.com"] --> RC
    RL --> Q
    DEDUP --> NLP
    NLP --> PG
    PG --> REST
    PG --> CACHE
    CACHE --> REST
    REST --> DASH
    WS --> DASH

    style REDDIT fill:#FF4500,color:#fff
    style PG fill:#336791,color:#fff
```
Module Structure (Multi-Module Maven)
```
reddit-trend-tracker/
├── pom.xml                          # Parent POM
├── reddit-tracker-core/             # Shared models, utilities, configuration
│   └── src/main/java/
│       └── kz/tracker/core/
│           ├── model/               # Entities, DTOs, enums
│           ├── config/              # Shared configuration
│           └── util/                # Utilities (JSON, Date, Text)
│
├── reddit-tracker-collector/        # Reddit API data collection
│   └── src/main/java/
│       └── kz/tracker/collector/
│           ├── client/              # RedditClient, OAuth2TokenManager
│           ├── scheduler/           # Scheduled collection jobs
│           ├── ratelimit/           # Rate limiter (Bucket4j)
│           └── mapper/              # Reddit JSON → Entity mapping
│
├── reddit-tracker-processor/        # Processing & NLP analysis
│   └── src/main/java/
│       └── kz/tracker/processor/
│           ├── pipeline/            # Processing pipeline
│           ├── dedup/               # Post deduplication
│           ├── nlp/                 # NLP services
│           │   ├── keyword/         # TF-IDF, keyword extraction
│           │   ├── sentiment/       # Sentiment analysis
│           │   └── topic/           # LDA topic modeling
│           └── trend/               # Trend detector
│
├── reddit-tracker-api/              # REST API + WebSocket
│   └── src/main/java/
│       └── kz/tracker/api/
│           ├── controller/          # REST controllers
│           ├── websocket/           # WebSocket for live updates
│           ├── dto/                 # API DTOs (request/response)
│           └── security/            # API keys, CORS
│
├── reddit-tracker-dashboard/        # Web dashboard
│   └── src/main/
│       ├── java/kz/tracker/dashboard/
│       │   └── controller/          # Thymeleaf controllers
│       └── resources/
│           ├── templates/           # Thymeleaf HTML
│           ├── static/css/          # Styles
│           └── static/js/           # Chart.js, HTMX
│
└── reddit-tracker-app/              # Entry point, assembly
    └── src/main/java/
        └── kz/tracker/
            └── Application.java
```
Data Model
```mermaid
erDiagram
    SUBREDDIT {
        bigint id PK
        varchar name UK
        varchar display_name
        int subscribers
        text description
        boolean active
        timestamp created_at
    }

    REDDIT_POST {
        bigint id PK
        varchar reddit_id UK "Reddit fullname (t3_xxxxx)"
        bigint subreddit_id FK
        varchar title
        text selftext
        varchar author
        varchar url
        varchar permalink
        int score
        int num_comments
        float upvote_ratio
        varchar post_type "hot | top | rising | new"
        varchar flair
        timestamp reddit_created_utc
        timestamp collected_at
    }

    REDDIT_COMMENT {
        bigint id PK
        varchar reddit_id UK "Reddit fullname (t1_xxxxx)"
        bigint post_id FK
        varchar author
        text body
        int score
        int depth
        varchar parent_id
        timestamp reddit_created_utc
        timestamp collected_at
    }

    KEYWORD_SNAPSHOT {
        bigint id PK
        bigint subreddit_id FK
        varchar keyword
        int frequency
        float tf_idf_score
        varchar source "title | body | comment"
        timestamp snapshot_time "Hourly snapshot time"
    }

    SENTIMENT_SCORE {
        bigint id PK
        bigint post_id FK "Nullable"
        bigint comment_id FK "Nullable"
        bigint subreddit_id FK
        float score "-1.0 .. +1.0"
        varchar label "positive | negative | neutral"
        timestamp analyzed_at
    }

    TREND {
        bigint id PK
        bigint subreddit_id FK
        varchar keyword
        float velocity "Growth rate"
        float momentum "Acceleration"
        int post_count
        int comment_count
        float avg_sentiment
        varchar status "emerging | peaking | declining | stable"
        timestamp detected_at
        timestamp window_start
        timestamp window_end
    }

    COLLECTION_JOB {
        bigint id PK
        bigint subreddit_id FK
        varchar job_type "hot | top | rising | comments"
        varchar status "running | completed | failed"
        int items_collected
        text error_message
        timestamp started_at
        timestamp finished_at
    }

    SUBREDDIT ||--o{ REDDIT_POST : "has"
    SUBREDDIT ||--o{ KEYWORD_SNAPSHOT : "tracks"
    SUBREDDIT ||--o{ SENTIMENT_SCORE : "measures"
    SUBREDDIT ||--o{ TREND : "detects"
    SUBREDDIT ||--o{ COLLECTION_JOB : "runs"
    REDDIT_POST ||--o{ REDDIT_COMMENT : "has"
    REDDIT_POST ||--o{ SENTIMENT_SCORE : "analyzed"
    REDDIT_COMMENT ||--o{ SENTIMENT_SCORE : "analyzed"
```
Components
Reddit API Client
A custom HTTP client is used because there are no maintained Java wrappers (JRAW is dead).
```java
// Illustrative API — the final implementation will be more complete
@Component
public class RedditClient {

    private final HttpClient httpClient;
    private final ObjectMapper objectMapper;
    private final OAuth2TokenManager tokenManager;
    private final RedditRateLimiter rateLimiter;

    // Fetch hot posts
    public List<RedditPostDto> getHotPosts(String subreddit, int limit) {
        rateLimiter.acquire();
        String token = tokenManager.getAccessToken();
        HttpRequest request = HttpRequest.newBuilder()
            .uri(URI.create("https://oauth.reddit.com/r/" + subreddit + "/hot?limit=" + limit))
            .header("Authorization", "Bearer " + token)
            .header("User-Agent", "java:reddit-tracker:1.0 by /u/your_username")
            .GET()
            .build();
        // ... parse response
    }
}
```
Concern	Decision
HTTP	`java.net.http.HttpClient` (Java 21, virtual threads)
JSON	Jackson `ObjectMapper`
OAuth2	Custom `OAuth2TokenManager` with token auto-refresh
Rate limiting	Bucket4j — 100 QPM, tracked via response headers
Retry	Resilience4j — exponential backoff on 429/5xx
Pagination	`after` / `before` cursor, up to 100 records per request
Collection Scheduler
```yaml
# application.yml
reddit:
  collector:
    subreddits:
      - programming
      - technology
      - worldnews
      - science
    schedule:
      hot-posts: "0 */15 * * * *"      # every 15 minutes
      top-posts: "0 0 * * * *"          # every hour
      rising-posts: "0 */10 * * * *"    # every 10 minutes
      comments: "0 */30 * * * *"        # every 30 minutes
      trend-analysis: "0 0 * * * *"     # every hour
    limits:
      posts-per-request: 100
      comments-per-post: 50
      max-comment-depth: 3
```
Processing Pipeline
```mermaid
flowchart LR
    A["Raw Reddit<br/>JSON"] --> B["Parse &<br/>Map to Entity"]
    B --> C{"Duplicate?"}
    C -- Yes --> D["Update Score<br/>& Comments"]
    C -- No --> E["Save New Post"]
    D --> F["NLP Pipeline"]
    E --> F
    F --> G["Keyword<br/>Extraction"]
    F --> H["Sentiment<br/>Analysis"]
    G --> I["Trend<br/>Detection"]
    H --> I
    I --> J["Persist<br/>Trends"]
    J --> K["WebSocket<br/>Notify"]
```
NLP Strategy (phased)
Stage	Task	Technology	Complexity
MVP	Tokenization, stop-words, TF-IDF	Apache OpenNLP + custom TF-IDF	Low
v2	Topic modeling (LDA)	MALLET	Medium
v3	Sentiment analysis	Stanford CoreNLP or LLM API (OpenAI/Gemini)	Medium
v4	Semantic clustering	Python microservice + BERTopic	High
> **Tip:** OpenNLP + TF-IDF is enough for the MVP. An LLM API gives better results on Reddit slang but adds an external dependency and cost.
Trend Detector
```
velocity = (count_current_window - count_previous_window) / count_previous_window
momentum = velocity_current - velocity_previous

Status:
  emerging  → velocity > 0.5  AND momentum > 0
  peaking   → velocity > 0    AND momentum < 0
  declining → velocity < 0
  stable    → |velocity| < 0.1
```
Window: 1 hour (configurable)
Noise threshold: minimum 5 mentions per window
Z-score: used to detect anomalous spikes
Tech Stack
Category	Technology	Rationale
Language	Java 21 (Virtual Threads)	High I/O concurrency
Framework	Spring Boot 3.3+	Scheduler, Async, Data JPA, MVC, WebSocket
HTTP client	`java.net.http.HttpClient`	Built-in, async, virtual threads
JSON	Jackson	Spring Boot standard
Rate limiting	Bucket4j	Lightweight, flexible
Resilience	Resilience4j	Circuit breaker, retry, bulkhead
NLP	Apache OpenNLP + MALLET	JVM-native, no external dependencies
Database	PostgreSQL 16	Start plain, add TimescaleDB as it grows
Cache	Caffeine	Fastest in-process cache for the JVM
Migrations	Flyway	Schema versioning
UI	Thymeleaf + HTMX + Chart.js	Server-side rendering, no SPA framework
Monitoring	Micrometer + Prometheus + Grafana	Metrics, alerts
Build	Maven Multi-Module	
Tests	JUnit 5 + Testcontainers	Integration tests against real PostgreSQL
Getting Started
Prerequisites
JDK 21+
Maven 3.9+
PostgreSQL 16
A registered Reddit API application (`client_id` / `client_secret`). Create one at https://www.reddit.com/prefs/apps as a "script" app to obtain credentials.
Configuration
Provide your Reddit OAuth2 credentials and database connection (via `application.yml` or environment variables):
```yaml
reddit:
  oauth:
    client-id: ${REDDIT_CLIENT_ID}
    client-secret: ${REDDIT_CLIENT_SECRET}
    user-agent: "java:reddit-tracker:1.0 by /u/your_username"

spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/reddit_tracker
    username: ${DB_USER}
    password: ${DB_PASSWORD}
```
Build & Run
```bash
# Build all modules
mvn clean install

# Run the application
mvn spring-boot:run -pl reddit-tracker-app
```
REST API
```
GET    /api/v1/trends                          # Current trends (with filters)
GET    /api/v1/trends/{id}                      # Trend details
GET    /api/v1/trends/timeline?keyword=X        # Keyword timeline

GET    /api/v1/subreddits                       # Tracked subreddits
POST   /api/v1/subreddits                       # Add a subreddit
DELETE /api/v1/subreddits/{id}                  # Remove a subreddit

GET    /api/v1/posts?subreddit=X&sort=score     # Collected posts
GET    /api/v1/posts/{id}/comments              # Post comments

GET    /api/v1/keywords?subreddit=X             # Top keywords
GET    /api/v1/keywords/cloud?subreddit=X       # Word cloud data

GET    /api/v1/sentiment?subreddit=X            # Average sentiment
GET    /api/v1/sentiment/timeline               # Sentiment over time

GET    /api/v1/jobs                             # Collection job status
GET    /api/v1/health                           # Healthcheck

WS     /ws/trends                               # WebSocket — live trends
```
Dashboard
Page	Content
Overview	Top-trend cards, live feed, summary metrics
Trends	Velocity/momentum charts, table of emerging trends
Keywords	Word cloud, TF-IDF table, frequency-over-time charts
Sentiment	Sentiment charts by subreddit, heatmap
Subreddits	Manage the list of tracked subreddits
Jobs	Collection job status and history
Roadmap
```mermaid
gantt
    title Reddit Trend Tracker — Development Phases
    dateFormat YYYY-MM-DD
    axisFormat %d %b

    section Phase 1: Foundation
    Project structure (Maven)        :f1, 2026-06-06, 1d
    Data models + Flyway             :f2, after f1, 2d
    Reddit OAuth2 client             :f3, after f1, 2d

    section Phase 2: Collection
    Scheduled post collectors        :c1, after f3, 2d
    Comment collector                :c2, after c1, 1d
    Deduplication                    :c3, after c1, 1d
    Rate limiter + Resilience        :c4, after f3, 1d

    section Phase 3: Analysis
    Keyword extraction (TF-IDF)      :a1, after c3, 2d
    Trend detection algorithm        :a2, after a1, 2d
    Sentiment (OpenNLP / LLM)        :a3, after a2, 2d

    section Phase 4: API & Dashboard
    REST API                         :d1, after a1, 2d
    WebSocket live updates           :d2, after d1, 1d
    Dashboard (Thymeleaf + Chart.js) :d3, after d1, 3d

    section Phase 5: Polish
    Monitoring (Micrometer)          :p1, after d3, 1d
    Tests (Testcontainers)           :p2, after d3, 2d
    Documentation                    :p3, after p2, 1d
```
Testing
```bash
# Unit tests (JUnit 5 + Mockito)
mvn test

# Integration tests with Testcontainers (PostgreSQL)
mvn verify -Pintegration
```
The Reddit client is tested against a mocked Reddit API using WireMock.
Manual verification
Run `mvn spring-boot:run` and confirm data collection in the logs
Exercise the REST API via Swagger UI or `curl`
Visually verify the dashboard in a browser
Monitor rate-limit usage through Actuator endpoints
License
TBD.
