# Azure Service Bus topics, subscriptions, and dead-lettering

This project demonstrates asynchronous publish/subscribe messaging with Azure Service Bus. A publisher sends a JSON job to a topic, while a consumer reads from a subscription and dead-letters simulated failures.

## Topology

- Topic: `ai-jobs`
- Subscription: `transcription-sub`
- Message subject: `ai-job`
- Failure behavior: approximately 30% of messages are intentionally dead-lettered with reason `ProcessingFailed`

## Prerequisites

- Python 3.10 or later
- An Azure Service Bus namespace (Standard or Premium for topics)
- The topic and subscription listed above
- A connection string with the required send/listen permissions

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install azure-servicebus
export SERVICE_BUS_CONNECTION_STRING="<connection-string>"
```

## Run

Publish one job:

```bash
python sb_publisher.py
```

Consume available jobs:

```bash
python sb_consumer.py
```

Run the publisher several times to observe both successful processing and deliberate failures. Inspect the subscription's dead-letter queue in the Azure portal or Service Bus Explorer.

## Concepts illustrated

Completing a message removes it from the subscription. Dead-lettering preserves a failed message and records diagnostic metadata so it can be inspected or replayed. In production, failures should be based on real exception handling rather than randomness, and transient failures may be abandoned for retry before dead-lettering.

## Security and cleanup

Prefer managed identity with **Azure Service Bus Data Sender** or **Data Receiver** roles for hosted workloads. If using shared access policies, separate send and listen credentials. Remove the demo topic/subscription when finished if they are not needed.
