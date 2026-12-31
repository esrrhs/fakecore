# java-game-core

[![License](https://img.shields.io/github/license/esrrhs/java-game-core)](https://github.com/esrrhs/java-game-core)
[![Language](https://img.shields.io/github/languages/top/esrrhs/java-game-core)](https://github.com/esrrhs/java-game-core)
[![Maven Central](https://img.shields.io/maven-central/v/com.github.esrrhs/java-game-core)](https://central.sonatype.com/artifact/com.github.esrrhs/java-game-core)
[![Build Status](https://github.com/esrrhs/java-game-core/actions/workflows/maven.yml/badge.svg?branch=master)](https://github.com/esrrhs/java-game-core/actions)

Card/board game server framework with networking, config, storage, and pluggable table management.

**Languages:** [English](README.md) (primary) · [中文](README_CN.md)

---

## Overview

**java-game-core** is a Java library for building card and board game servers. It provides TCP and WebSocket networking (Netty preferred), JSON config loading, file helpers, MySQL (HikariCP) and Redis access, codecs, and a pluggable table/room model.

Current release: **2.0.0** (requires **Java 17**; CI builds with JDK 17 Temurin).

## Modules

| Area | What you get |
|------|----------------|
| **Network** | TCP (`TcpServer` / `TcpClient`); WebSocket via `NettyWSServer` / `NettyWSClient` (legacy Java-WebSocket types are `@Deprecated`); message codecs; processor pool |
| **Config / Args / File** | JSON config, CLI/JSON args, file helpers |
| **MySQL** | HikariCP pool through `MySQLMgr`, optional `MySQLConn` wrapper |
| **Redis** | Jedis pool with path / password / pool overrides |
| **Table** | Room/table lifecycle on striped shared executors, timers, `GamePlugin` hooks |
| **Codec / Util** | Base64 / RC4 / encrypt (commons-codec), optional GeoIP, mail helpers |

## Installation

### Maven

```xml
<dependency>
    <groupId>com.github.esrrhs</groupId>
    <artifactId>java-game-core</artifactId>
    <version>2.0.0</version>
</dependency>
```

### Gradle

```groovy
implementation 'com.github.esrrhs:java-game-core:2.0.0'
```

## Build, test, and coverage

```bash
# Unit tests only (no Docker, MySQL, or Redis required)
./mvnw clean test

# Unit tests + integration tests (real temporary MySQL and Redis)
./mvnw verify

./mvnw package
```

- Unit tests: **JUnit Jupiter 6** + Surefire (`*Test.java`). These always run without Docker or live data stores.
- Integration tests: Failsafe (`*IT.java`), executed by `./mvnw verify`. They connect to **real** temporary MySQL 8 and Redis 7, not mocks. A failure fails the build; tests are never treated as passed when the services cannot start.
- How temporary services are started:
  1. **Testcontainers** when Docker is available (`mysql:8.0.43`, `redis:7.4-alpine`). This is what GitHub Actions uses.
  2. Otherwise, official `mysqld` / `redis-server` processes bound only to `127.0.0.1` on freshly allocated ports, with unique data directories. Existing services on `3306` / `6379` are never used.
- Process-fallback binaries (optional, only when Docker is absent): set `JAVA_GAME_CORE_IT_MYSQL_BASEDIR` (MySQL generic Linux basedir containing `bin/mysqld`), `JAVA_GAME_CORE_IT_REDIS_SERVER`, and if needed `JAVA_GAME_CORE_IT_LIBAIO_DIR`. The helper also looks under `target/it-deps/`, `~/.cache/java-game-core-it/`, `/tmp/java-game-core-it-deps/`, and already-extracted official tarballs one level under `/tmp` (executables only). Flags: `-Djava-game-core.it.forceDocker=true` or `-Djava-game-core.it.forceProcess=true`.
- Coverage: **JaCoCo** unit report at `target/site/jacoco/` after `test`; combined unit+IT report at `target/site/jacoco-merged/` after `verify` (soft LINE floor **45%** in `pom.xml`, applied to unit tests)
- Demo (no Redis/MySQL): [`examples/demo-table`](examples/demo-table)

## CI

GitHub Actions workflow [`.github/workflows/maven.yml`](.github/workflows/maven.yml):

- Triggers: `push` and `pull_request`
- JDK 17 (Temurin) + Maven cache
- Runs `./mvnw -B clean verify` (unit tests, package, and integration tests)
- Ubuntu runners provide Docker, so integration tests use Testcontainers; an IT failure fails the job
- Uploads JaCoCo HTML (unit and merged) as artifact `jacoco-report`

Dependabot watches Maven and GitHub Actions. Publishing to Maven Central is [`.github/workflows/publish.yml`](.github/workflows/publish.yml).

## Config samples

### redis.json

Default path: `./bin/config/redis.json`. Override with system property `java-game-core.redis.config`, env `JAVA_GAME_CORE_REDIS_CONFIG`, ArgsMgr key `redisConfig`, or `RedisMgr.init("/path/to/redis.json")`.

```json
{
  "ip": "127.0.0.1",
  "port": 6379,
  "password": "",
  "timeout": 2000,
  "maxTotal": 16,
  "maxIdle": 8,
  "minIdle": 0,
  "database": 0
}
```

### MySQL

```java
MySQLInfo info = new MySQLInfo();
info.setUrl("jdbc:mysql://127.0.0.1:3306/game?useSSL=false&serverTimezone=UTC");
info.setUser("root");
info.setPasswd("secret");
MySQLMgr.init(10, info);

try (Connection c = MySQLMgr.getConnection()) {
    // ...
}

// Legacy wrapper: close() returns the connection to Hikari
try (MySQLConn conn = MySQLMgr.getConn()) {
    conn.executeQuery("SELECT 1");
}
```

## GamePlugin sketch

```java
public class MyGame implements GamePlugin {
    public void construct(Table table) {
        table.addState(1, new TableState(table) { /* ... */ });
        table.addState(99, new TableState(table));
        table.setExceptionStateId(99);
    }
    public boolean init(TablePlayerInfo creator, Object param) { return true; }
    // Optional defaults: onPlayerEnter/Leave, onPlayerDisconnect/Reconnect, onDestroy
}
```

## Network notes

- Prefer **`NettyWSServer` / `NettyWSClient`** (+ `NettyWSHandler`). Lifecycle: `ini` → send → `stop` / `close`, similar to TCP.
- `WSServer` / `WSClient` (Java-WebSocket) still compile but are **`@Deprecated`**.

## GeoIP

`GeoLite2-Country.mmdb` is **not** in the default jar. Copy it from [`optional-resources/`](optional-resources/) onto the classpath to enable lookups. `GeoIPUtil.getCountryCode` returns `null` when the DB is missing.

## Migration notes

### 1.0.18 → 1.1.0

- **`Table` no longer extends `Thread`** — loops run on shared striped executors (`TableScheduler`). `TableMgr` entry points unchanged.
- **MySQLMgr** → HikariCP; prefer `getConnection()`. `getFree()` deprecated.
- **RedisMgr** — path override, password, timeout, pool sizing (default path kept).
- Jedis 4.4.x; mysql-connector-j 8.x; Base64 via commons-codec; Netty WebSocket added; GeoIP DB optional.

### 1.1.0 → 1.1.1

- **fastjson → fastjson2** (`com.alibaba.fastjson2`). Callers must switch imports (`com.alibaba.fastjson.*` → `com.alibaba.fastjson2.*`), including `ArgsMgr.getJsonObject()`.
- Dependency refresh on the Java 8 line (Netty 4.1.x, Jedis 4.4.x, logback 1.3.x, Commons, JUnit 5.14.x, plugins).
- Left alone for Java 8 / API safety: HikariCP 4.0.3, Java-WebSocket 1.5.x, javax.mail, Jedis 5+, logback 1.4+, geoip2 3+, Netty 4.2.

### 1.1.1 → 1.1.2

- Broader pure unit tests; JaCoCo line coverage raised; soft LINE gate **45%**.


### 1.1.2 → 1.2.0

- **Java baseline raised to 17** (bytecode `maven.compiler.source/target=17`). Java 8/11 no longer supported.
- **Jedis 4.4.x → 8.0.2** — `RedisMgr` now builds the pool with `HostAndPort` + `DefaultJedisClientConfig`. Public helpers (`init` / `getJedis` / `shutdown` / config path resolution) are unchanged; callers that constructed `JedisPool` themselves should adopt the Jedis 5+ client-config API.
- **javax.mail → Jakarta Mail** (`org.eclipse.angus:jakarta.mail`). Update imports: `javax.mail.*` → `jakarta.mail.*` (`GMailUtil` / `NeteaseMailUtil`).
- **geoip2 2.x → 5.2.0** (needs Java 17). `GeoIPUtil.getCountryCode` / `isAvailable` behaviour unchanged when the optional MMDB is present.
- **Netty 4.1.x → 4.2.20.Final**, **logback 1.3 → 1.6.6**, **mysql-connector-j 8.4 → 26.10.0**, HikariCP stays on 7.1.0.
- Plugin / tooling refresh: Surefire 3.6.1, resources 3.5.0, central-publishing 0.12.0. GitHub Actions already on checkout@v7 / setup-java@v6 / upload-artifact@v7; Maven Wrapper remains Apache Maven 3.10.0.
- `fakescript-java` left at **1.0.16** (no newer release on Maven Central).

### 1.2.0 → 2.0.0

- **Breaking rename:** `fakecore` is now `java-game-core`. Change the Maven dependency from `com.github.esrrhs:fakecore` to `com.github.esrrhs:java-game-core` and update imports from `com.github.esrrhs.fakecore` to `com.github.esrrhs.javagamecore`.
- Redis configuration now uses `java-game-core.redis.config` / `JAVA_GAME_CORE_REDIS_CONFIG`; table stripe count uses `java-game-core.table.stripes`.

## Publishing

When the version in `pom.xml` on `master` changes (or on `workflow_dispatch`), [publish.yml](.github/workflows/publish.yml) builds, signs, and publishes via the Sonatype Portal. Secrets: `GPG_PRIVATE_KEY`, `CENTRAL_USERNAME`, `CENTRAL_TOKEN`.

## License

MIT License. See [LICENSE](LICENSE).
