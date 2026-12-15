<div align="center">
  <h1>Pulse</h1>
  <p><strong>📨 Receive text messages from a Kafka topic and log each one with Spring Boot.</strong></p>
  <p>
    <a href="#configure">⚙️ Configure</a> ·
    <a href="#run-and-build">▶️ Run and build</a> ·
    <a href="src/main/java/com/zufar/pulse/KafkaConsumerService.java">🎧 Listener</a> ·
    <a href="https://github.com/Sunagatov/Pulse/issues">🐛 Issues</a>
  </p>
  <p>
    <a href="build.gradle"><img alt="Java 17" src="https://img.shields.io/badge/Java_17-B45309?style=flat-square"></a>
    <a href="build.gradle"><img alt="Spring Kafka" src="https://img.shields.io/badge/Spring_Kafka-357A38?style=flat-square"></a>
  </p>
  <p>
    <a href="https://github.com/Sunagatov/Pulse/releases/latest"><img src="https://img.shields.io/github/v/release/Sunagatov/Pulse?style=flat-square&amp;logo=github&amp;label=Release" alt="Latest release"></a>
    <a href="https://github.com/users/Sunagatov/packages/container/package/pulse"><img src="https://img.shields.io/badge/GHCR-Linux%20AMD64-2563A5?style=flat-square&amp;logo=docker&amp;logoColor=white" alt="Linux AMD64 container packages"></a>
  </p>
  <p>
    <a href="https://buymeacoffee.com/lucky_1uck">
      <img src="https://img.shields.io/badge/Support_the_project-FFDD00?style=for-the-badge&amp;logo=buymeacoffee&amp;logoColor=black" alt="Support the project" width="260" height="40">
    </a>
  </p>
</div>

<a name="release-files"></a>

## 📦 Release downloads

[Release notes and files](https://github.com/Sunagatov/Pulse/releases/latest) · [Image digests](https://github.com/Sunagatov/Pulse/releases/download/v2026.12.15/images.lock.json) · [SHA256SUMS](https://github.com/Sunagatov/Pulse/releases/download/v2026.12.15/SHA256SUMS)

[Linux AMD64 image](https://github.com/users/Sunagatov/packages/container/package/pulse) · [Executable JAR](https://github.com/Sunagatov/Pulse/releases/download/v2026.12.15/pulse-2026.12.15.jar)

```sh
docker pull ghcr.io/sunagatov/pulse:2026.12.15
```

Pass the environment settings listed under [Configure](#configure) at runtime. Use synthetic messages for testing.

## 🔍 Check one delivery

1. Configure a test topic and a dedicated consumer group in the [environment settings](#configure).
2. Start the consumer and wait for its partition assignment. Use your existing Kafka producer to send one distinctive value such as `pulse-demo-01`.
3. Find that value in the application logs. If it is missing, compare the topic and group in [the configuration](src/main/resources/application.yml) with the [listener](src/main/java/com/zufar/pulse/KafkaConsumerService.java).

Use synthetic text for this check because the listener logs the message content.

## What it does

[KafkaConsumerService](src/main/java/com/zufar/pulse/KafkaConsumerService.java)
subscribes to a configurable topic and consumer group using `@KafkaListener`.
It logs each received message. Custom processing, metrics persistence and an
HTTP API are not implemented in this starter.

## Stack

Java 17 · Spring Boot 3.4.4 · Spring Kafka 3.3.4 · Gradle · Lombok

## Configure

Set these environment variables before starting the application:

| Variable | Purpose |
| --- | --- |
| `KAFKA_BOOTSTRAP_SERVERS` | Broker bootstrap addresses |
| `KAFKA_CONSUMER_GROUP` | Consumer group ID |
| `KAFKA_TOPIC` | Topic to subscribe to |
| `KAFKA_API_KEY` | SASL username/API key |
| `KAFKA_API_SECRET` | SASL password/API secret |
| `APP_PORT` | Value referenced by the existing root `port` setting |

The checked-in Kafka configuration expects `SASL_SSL` with `PLAIN`
authentication. A plaintext local broker requires a corresponding configuration
override. The root `port` property is not Spring Boot's `server.port`; this
consumer has no web starter.

## Run and build

Install JDK 17 and a Gradle version compatible with Spring Boot 3.4. There is no
Gradle wrapper in this repository.

```bash
gradle bootRun
gradle build
```

Dependency versions are collected in [gradle.properties](gradle.properties).
Application configuration lives in [application.yml](src/main/resources/application.yml).
