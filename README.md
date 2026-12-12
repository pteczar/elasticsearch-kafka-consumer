# Kafka → Elasticsearch consumer (2020 learning project)

A single-class Java consumer I wrote in 2020 while learning Kafka: it reads tweets from a Kafka topic and indexes them into Elasticsearch, de-duplicating by tweet id.

## Security note — and a thank-you

`ElasticSearchConsumer.java` contains a username and password for a Bonsai-hosted Elasticsearch cluster created for this exercise in 2020.

**That cluster no longer exists.** The endpoint now answers `404 Cluster not found`, so the pair has been inert for years. It was never a credential to anything but a throwaway free-tier index of tweets — there is nothing behind it to protect, and nothing to rotate.

It stays in the source on purpose. This repository is a time capsule of learning Kafka, and rewriting the history would erase the lesson instead of fixing anything.

Thanks to whoever noticed it and reported it. If you are scanning this repo: you are right that it is a hardcoded credential, and you are also right that it is worthless. Please spend your report budget on something live.

## What's here

| File | Purpose |
|---|---|
| `src/main/java/.../ElasticSearchConsumer.java` | Kafka consumer + Elasticsearch indexing, duplicate removal by tweet id |
| `pom.xml` | Kafka clients 2.0.0, Elasticsearch REST high-level client 7.6.1, Gson, SLF4J |

## How to run

Requirements: JDK 8+, Maven, a running Kafka broker with a topic of tweets, and an Elasticsearch endpoint of your own.

```bash
mvn clean package
java -cp target/classes:$(mvn -q dependency:build-classpath -Dmdep.outputFile=/dev/stdout) \
  com.github.pteczar.kafka.elasticsearch_consumer.ElasticSearchConsumer
```

Point `hostname`, `username` and `password` in `createClient()` at your own cluster. As shipped it points at the dead Bonsai instance described above, so indexing will fail until you change it.

## Status

Archived learning code from 2020. Not maintained, not a service, no tests.
