# Sudhanshu Ratna Thakur

**Java & Spring · Event-driven systems · Applied AI**

I build Java and Spring services that process events reliably, and AI tools that help people verify answers against source documents.

[Connect on LinkedIn](https://www.linkedin.com/in/sudhanshuratna/) · [Portfolio](https://sudhanshu-ratna-thakur.vercel.app/)

## Shipped engineering work

- **OpenTelemetry Java Instrumentation** — Made Spring Rabbit listener failures visible on the message-processing span, including when an error handler handles the failure. [Merged PR #20178](https://github.com/open-telemetry/opentelemetry-java-instrumentation/pull/20178) · [Maintainer approval](https://github.com/open-telemetry/opentelemetry-java-instrumentation/pull/20178#pullrequestreview-5234040415) · [v2.32.0 release notes](https://github.com/open-telemetry/opentelemetry-java-instrumentation/releases/tag/v2.32.0)
- **Spring for Apache Kafka** — Enabled Kafka share consumers to use an application-configured record converter. Spring Kafka maintainer Soby Chacko applied the fix upstream and thanked me in the PR. [PR #4652](https://github.com/spring-projects/spring-kafka/pull/4652) · [Upstream commit](https://github.com/spring-projects/spring-kafka/commit/51aa7edd8b1f409b8720a19f3aff3ed60618e02a) · [v4.2.0&nbsp;release](https://github.com/spring-projects/spring-kafka/releases/tag/v4.2.0)&nbsp;·&nbsp;[Commit&nbsp;in&nbsp;v4.2.0](https://github.com/spring-projects/spring-kafka/compare/51aa7edd8b1f409b8720a19f3aff3ed60618e02a...v4.2.0) · [Maintainer comment](https://github.com/spring-projects/spring-kafka/pull/4652#issuecomment-5638794965)
- **Spring Cloud Stream** — Fixed Kafka Streams binder startup when a shared broker list is configured in YAML. [PR #3310](https://github.com/spring-cloud/spring-cloud-stream/pull/3310) · [Upstream commit](https://github.com/spring-cloud/spring-cloud-stream/commit/0a23c7b59a5810fb6d14a87271a2423ffef67494) · [v5.1.0&nbsp;release](https://github.com/spring-cloud/spring-cloud-stream/releases/tag/v5.1.0)&nbsp;·&nbsp;[Commit&nbsp;in&nbsp;v5.1.0](https://github.com/spring-cloud/spring-cloud-stream/compare/0a23c7b59a5810fb6d14a87271a2423ffef67494...v5.1.0)

<details>
<summary>Implementation and regression tests</summary>

**OpenTelemetry Java Instrumentation.** I moved Java agent instrumentation from `invokeListener()` to `executeListener()` so custom error handlers could use the active message-processing span. The regression test covers both simple and direct listener containers. The PR merged on 24 September 2026. [Issue #11545](https://github.com/open-telemetry/opentelemetry-java-instrumentation/issues/11545) · [Regression test](https://github.com/open-telemetry/opentelemetry-java-instrumentation/blob/a43806bc8d9ebf687a70c0b4eb2d26513b616b3c/instrumentation/spring/spring-rabbit-1.0/javaagent/src/test/java/io/opentelemetry/javaagent/instrumentation/spring/rabbit/v1_0/SpringRabbitMqTest.java#L517)

**Spring for Apache Kafka.** I passed the configured `RecordMessageConverter` from `ShareKafkaListenerContainerFactory` to `KafkaListenerEndpoint`. Tests verify that the endpoint receives the configured converter and the factory keeps its default behaviour when no converter is set. Soby Chacko applied my commit upstream on 11 September 2026. [Issue #4394](https://github.com/spring-projects/spring-kafka/issues/4394) · [Regression test](https://github.com/spring-projects/spring-kafka/blob/51aa7edd8b1f409b8720a19f3aff3ed60618e02a/spring-kafka/src/test/java/org/springframework/kafka/listener/ShareKafkaMessageListenerContainerUnitTests.java#L317) · [v4.2.0-M2 release notes](https://github.com/spring-projects/spring-kafka/releases/tag/v4.2.0-M2)

**Spring Cloud Stream.** I changed the binder to accept YAML lists while preserving comma-separated values and priority for the explicit Kafka Streams broker setting. An embedded Kafka test verifies startup using the shared list. Oleg Zhurakousky applied my commit upstream on 26 October 2026. [Issue #3307](https://github.com/spring-cloud/spring-cloud-stream/issues/3307) · [Regression test](https://github.com/spring-cloud/spring-cloud-stream/blob/0a23c7b59a5810fb6d14a87271a2423ffef67494/binders/kafka-binder/spring-cloud-stream-binder-kafka-streams/src/test/java/org/springframework/cloud/stream/binder/kafka/streams/bootstrap/KafkaStreamsBinderBootstrapTest.java#L89)

</details>

## Languages and Tools

- **Languages** —
  <kbd><img src="https://raw.githubusercontent.com/devicons/devicon/54cfe13ac10eaa1ef817a343ab0a9437eb3c2e08/icons/java/java-original.svg" width="16" height="16" alt="" />&nbsp;Java</kbd>,
  <kbd><img src="https://raw.githubusercontent.com/devicons/devicon/54cfe13ac10eaa1ef817a343ab0a9437eb3c2e08/icons/python/python-original.svg" width="16" height="16" alt="" />&nbsp;Python</kbd>,
  <kbd><img src="https://raw.githubusercontent.com/devicons/devicon/54cfe13ac10eaa1ef817a343ab0a9437eb3c2e08/icons/typescript/typescript-original.svg" width="16" height="16" alt="" />&nbsp;TypeScript</kbd>,
  SQL
- **Backend and messaging** —
  <kbd><img src="https://raw.githubusercontent.com/devicons/devicon/54cfe13ac10eaa1ef817a343ab0a9437eb3c2e08/icons/spring/spring-original.svg" width="16" height="16" alt="" />&nbsp;Spring&nbsp;Boot</kbd>,
  <kbd><img src="https://cdn.simpleicons.org/apachekafka/6E7781" width="16" height="16" alt="" />&nbsp;Apache&nbsp;Kafka</kbd>,
  Kafka Streams,
  RabbitMQ
- **Applied AI** —
  Model Context Protocol (MCP),
  retrieval-augmented generation (RAG),
  OCR,
  <kbd><img src="https://raw.githubusercontent.com/devicons/devicon/54cfe13ac10eaa1ef817a343ab0a9437eb3c2e08/icons/fastapi/fastapi-original.svg" width="16" height="16" alt="" />&nbsp;FastAPI</kbd>,
  Streamlit
- **Web and data** —
  <kbd><img src="https://raw.githubusercontent.com/devicons/devicon/54cfe13ac10eaa1ef817a343ab0a9437eb3c2e08/icons/react/react-original.svg" width="16" height="16" alt="" />&nbsp;React</kbd>,
  Next.js,
  <kbd><img src="https://raw.githubusercontent.com/devicons/devicon/54cfe13ac10eaa1ef817a343ab0a9437eb3c2e08/icons/postgresql/postgresql-original.svg" width="16" height="16" alt="" />&nbsp;PostgreSQL</kbd>
- **Observability, testing and CI** —
  <kbd><img src="https://raw.githubusercontent.com/devicons/devicon/54cfe13ac10eaa1ef817a343ab0a9437eb3c2e08/icons/opentelemetry/opentelemetry-original.svg" width="16" height="16" alt="" />&nbsp;OpenTelemetry</kbd>,
  JUnit 5,
  pytest,
  Gradle,
  Maven,
  GitHub Actions

## Issue investigation

I traced a Spring Cloud Stream partitioning failure to a cache key collision in `StreamBridge` and identified the fix already on `main`. Spring Cloud Stream maintainer Oleg Zhurakousky ran the regression test before and after the fix and thanked me for checking `main` and following up. [My analysis](https://github.com/spring-cloud/spring-cloud-stream/issues/3242#issuecomment-5694688559) · [Maintainer verification](https://github.com/spring-cloud/spring-cloud-stream/issues/3242#issuecomment-7104365797)

## Applied AI

### ASM MCP Materials Platform

Compare `Fe2O3` and `LiFePO4` using Materials Project data and export the results as CSV or JSON.

[Source](https://github.com/sudhanshubliz/asm-mcp-materials-platform) · [Try it](https://asm-mcp-materials-platform.streamlit.app/Compare) · [Tests](https://github.com/sudhanshubliz/asm-mcp-materials-platform/tree/main/tests)

<details>
<summary>Architecture and comparison results</summary>

```mermaid
flowchart LR
    ui["Streamlit"] -->|"MCP over HTTP"| server["FastAPI / FastMCP"]
    server --> materialsApi["Materials Project API"]
```

![Fe2O3 and LiFePO4 comparison results with CSV and JSON export buttons](assets/asm-materials-comparison.jpg)

</details>

### Paperwake · Document AI Lab

Paperwake helps bid teams trace tender requirements to supporting evidence. The public Lab uses a synthetic supplier policy to demonstrate page citations and human review.

[Paperwake site](https://paperwake.vercel.app/) · [Source](https://github.com/sudhanshubliz/paperwake-document-ai-lab) · [Try it locally](https://github.com/sudhanshubliz/paperwake-document-ai-lab#run-locally) · [Contribute via Issues](https://github.com/sudhanshubliz/paperwake-document-ai-lab/issues)

<details>
<summary>Cited answer and reviewer note</summary>

The synthetic policy sets Net 45 as the default for supplier invoices. The Lab cites page 2, where the reviewer can verify the terms. [Sample policy](https://github.com/sudhanshubliz/paperwake-document-ai-lab/blob/main/sample_data/sample_policy.txt)

<img src="assets/paperwake-cited-answer.jpg" alt="Paperwake Lab cites page 2 for Net 45 payment terms and shows the reviewer’s verification note" width="520">

</details>

## Developer community

I joined CoderLegion’s Developer Spotlight to discuss Kafka, backend reliability, and building applications with AI. [Read the interview](https://coderlegion.com/34654/built-application-with-prompts-meet-sudhanshu-ratna-thakur-coderlegion-developer-spotlig) · [CoderLegion profile](https://coderlegion.com/user/Sudhanshu.thakur)

<a href="https://coderlegion.com/user/Sudhanshu.thakur">
  <img src="https://coderlegion.com/codercard/Sudhanshu.thakur.svg" alt="Sudhanshu Ratna Thakur’s CoderLegion profile card" width="420">
</a>
