# ActiveMQ and the Message Bridge Pattern

> **Group:** 09 · Real-Time Streaming: Kafka and ActiveMQ · **Lesson 4 of 5** · **Study time:** about 40 minutes
>
> **You will learn:**
> - what ActiveMQ and JMS are, and how queues, topics and durable subscriptions work
> - how persistence, acknowledgment modes, redelivery and the dead letter queue keep messages safe
> - how to send and receive ActiveMQ messages from Python with `stomp.py`
> - what a message bridge is, and the design of a reliable bridge between ETL pipelines and ActiveMQ

## 1. The big picture, in plain words

**Apache ActiveMQ** is an open-source **message broker** written in Java. Many large companies use it so that their business systems, such as ordering, warehouse and replenishment systems, can send each other messages reliably. There are two versions: **ActiveMQ Classic**, the long-established broker, and **ActiveMQ Artemis**, the newer, faster design. Both use the same ideas.

Kafka is built for huge event streams that consumers can replay. ActiveMQ is built for reliable delivery of business messages: a message waits in a queue until a consumer processes it, and then it is removed.

Your CV says you built a bridge between ETL pipelines and ActiveMQ. This lesson teaches ActiveMQ first, then the bridge design. The project story is in [Project: ActiveMQ message bridge](../13_Your_Projects_Explained/05_Project_ActiveMQ_Message_Bridge.md).

## 2. JMS in plain words

**JMS** (Java Message Service, now called Jakarta Messaging) is a standard Java interface for sending and receiving messages. A Java program written for JMS can work with any broker that supports it, and ActiveMQ is one of them. The main JMS pieces are:

| JMS piece | What it is |
|---|---|
| Connection | The link from your program to the broker |
| Session | A working context for sending and receiving; it sets the acknowledgment mode |
| Destination | A queue or a topic |
| Producer / consumer | The objects that send and receive messages |
| Message | Headers (such as a message ID) plus a body (text, often JSON) |

Python programs do not use JMS. They talk to ActiveMQ over a simple protocol such as STOMP (section 8), but every idea in this lesson stays the same.

## 3. Queues, topics and durable subscriptions

ActiveMQ has both kinds of destinations you met in lesson 1:

- A **queue** delivers each message to exactly one consumer. It is the right choice for commands such as "start the pipeline for 2025-03-01", which must run once.
- A **topic** delivers a copy of each message to every subscriber that is connected at that moment.

> 💡 **Analogy:** A message queue is like the token system at a bank counter: each token is served by exactly one clerk. A topic is like a radio broadcast: everyone tuned in hears the same message.

A normal topic subscriber misses messages sent while it is offline. A **durable subscription** fixes that: the broker remembers the subscriber and keeps its messages until it comes back. It works like a newspaper subscription: if you are away, the papers wait in your mailbox.

## 4. Persistent and non-persistent messages

A **persistent** message is saved to disk by the broker (in ActiveMQ Classic, in its KahaDB store), so it survives a broker restart. A **non-persistent** message is kept only in memory: faster, but lost if the broker stops.

JMS producers send persistent messages by default. STOMP clients do not: in ActiveMQ, a STOMP message is persistent only if you add the header `persistent: true`. For business messages, always make them persistent.

## 5. Acknowledgment modes

An **acknowledgment** (ack) is the consumer telling the broker, "I have handled this message; you can delete it." Until then, the broker keeps the message. *When* you acknowledge decides your delivery guarantee.

| JMS mode | When the message counts as handled | Risk |
|---|---|---|
| `AUTO_ACKNOWLEDGE` | Automatically, once the message is received | A crash during processing loses it |
| `CLIENT_ACKNOWLEDGE` | When your code calls `acknowledge()`; it covers all earlier messages of the session too | You must remember to ack |
| `DUPS_OK_ACKNOWLEDGE` | Lazily, in groups | Duplicates are possible; faster |
| `SESSION_TRANSACTED` | When the session commits; a rollback returns the messages | Slower, but sends and receives become one unit |

STOMP has three matching modes: `auto`, `client` (one ack covers all earlier messages) and `client-individual` (each ack covers one message). For a bridge, use `client-individual` and ack only after the work succeeded. That gives at-least-once delivery.

> 📌 **Remember:** Ack after success, never before. If the consumer crashes before the ack, the broker delivers the message again, so nothing is lost.

## 6. Redelivery and the dead letter queue

If a message is not acknowledged, for example because the consumer crashed, rolled back or rejected it, the broker delivers it again. The **redelivery policy** controls how: how many times, and how long to wait between attempts. For ActiveMQ Classic's JMS client, the default is up to 6 redeliveries. Delays can grow with each attempt (exponential backoff).

A message that fails every time is a **poison message**, for example one with broken JSON. Retrying it forever would block other work. So after the last attempt, ActiveMQ moves it to a **dead letter queue (DLQ)**. In ActiveMQ Classic, the default DLQ is named `ActiveMQ.DLQ`. Someone can inspect the message there, fix the cause, and send it again.

> 💡 **Analogy:** A dead letter queue is like the post office's "undeliverable letters" box.

A STOMP client rejects a message with a **NACK** frame. ActiveMQ then moves it to the DLQ, or, if redelivery is configured on the broker, first redelivers it the set number of times with a delay. One more detail: by default, ActiveMQ does not send non-persistent messages to the DLQ, which is one more reason to send persistent messages.

## 7. Protocols and the web console

ActiveMQ speaks several **protocols** (languages for talking to the broker):

| Protocol | Default port | Typical client |
|---|---|---|
| OpenWire | 61616 | ActiveMQ's own Java JMS client |
| STOMP | 61613 | Simple text protocol; Python (`stomp.py`) and many other languages |
| AMQP | 5672 | Open standard, many languages |
| MQTT | 1883 | Small devices (IoT) |

The **web console** runs on port 8161 (for Classic, `http://localhost:8161/admin`). It lists every queue with its pending messages, consumers, and counts of messages enqueued and dequeued. You can browse, move or delete messages, which is how you inspect `ActiveMQ.DLQ`. Change the default admin password on any real broker.

## 8. Sending and receiving from Python with stomp.py

`stomp.py` is a Python library for the STOMP protocol (`pip install stomp.py`). In STOMP, queue names start with `/queue/` and topic names with `/topic/`. This example listens on a queue and sends one message to it.

```python
import json
import os
import time

import stomp

class PrintListener(stomp.ConnectionListener):
    def __init__(self, conn):
        self.conn = conn

    def on_message(self, frame):
        print(f"received: {frame.body}")
        # client-individual: acknowledge this one message, after handling it
        self.conn.ack(frame.headers["message-id"], frame.headers["subscription"])

conn = stomp.Connection([("localhost", 61613)])
conn.set_listener("printer", PrintListener(conn))
conn.connect(os.environ["MQ_USER"], os.environ["MQ_PASSWORD"], wait=True)
conn.subscribe(destination="/queue/etl.job.status", id="1", ack="client-individual")

status = {"job_name": "daily-sales-job", "business_date": "2025-03-01", "status": "SUCCESS"}
conn.send(destination="/queue/etl.job.status", body=json.dumps(status),
          content_type="application/json", headers={"persistent": "true"})

time.sleep(2)        # the listener runs in a background thread; give it time
conn.disconnect()
```

**Example output (yours may look slightly different):**

```text
received: {"job_name": "daily-sales-job", "business_date": "2025-03-01", "status": "SUCCESS"}
```

The user name and password come from environment variables, never from the code.

## 9. The message bridge pattern

A **message bridge** is a small service that connects two systems that cannot talk to each other directly, and translates between them in both directions.

> 💡 **Analogy:** A message bridge is like a translator at a meeting who passes messages between two people who speak different languages.

Here the two "languages" are very different. The ETL world speaks in files, buckets, clusters and job runs. The enterprise world speaks in ActiveMQ messages. Without a bridge, a replenishment system has no reliable way to know that today's curated data is ready, and an upstream system has no clean way to ask for a pipeline run.

### The design: outbound status, inbound triggers

The bridge in your project does two jobs:

- **Outbound:** when a pipeline run ends, the bridge publishes a JSON **status message** to the queue `etl.job.status`. The last step of every run, scheduled or triggered, calls the bridge's publish function with the run summary. Downstream systems, such as the replenishment system, start their work only after they receive `SUCCESS`.
- **Inbound:** the bridge listens on the queue `etl.job.trigger` for messages from upstream systems, such as "files for 2025-03-01 are ready" or "re-run 2025-03-01". It validates each message and starts the matching pipeline run.

The diagram below shows the whole design.

```mermaid
flowchart LR
    U["Upstream systems"] -->|"trigger messages"| T["Queue<br/>etl.job.trigger"]
    T --> BR["Message bridge<br/>Python and stomp.py"]
    BR -->|"starts run"| W["Pipeline run<br/>Dataproc"]
    W -->|"run summary"| BR
    BR -->|"status messages"| S["Queue<br/>etl.job.status"]
    S --> D["Downstream systems<br/>such as replenishment"]
    T -.->|"poison messages"| Q["ActiveMQ.DLQ"]
```

The two message formats look like this. An inbound trigger:

```json
{
  "message_id": "trg-20250302-0001",
  "type": "FILES_READY",
  "job_name": "daily-sales-job",
  "business_date": "2025-03-01"
}
```

An outbound status message (the row count here is from the practice data):

```json
{
  "message_id": "status-20250302-0200",
  "job_name": "daily-sales-job",
  "business_date": "2025-03-01",
  "status": "SUCCESS",
  "row_count": 4,
  "output_path": "gs://retail-curated-data/daily_store_sku_sales/sale_date=2025-03-01/",
  "run_id": "20250302-0200"
}
```

The sequence diagram below follows one trigger from start to finish.

```mermaid
sequenceDiagram
    participant U as Upstream system
    participant Q as ActiveMQ
    participant B as Bridge
    participant P as Pipeline
    participant D as Downstream system
    U->>Q: FILES_READY for 2025-03-01 on etl.job.trigger
    Q->>B: deliver the trigger
    B->>B: validate and check message_id
    B->>P: start daily-sales-job for 2025-03-01
    B->>Q: ACK the trigger
    P->>B: run finished with row count and output path
    B->>Q: SUCCESS on etl.job.status
    Q->>D: deliver the status
    D->>D: start replenishment work
```

### What makes the bridge reliable

| Feature | How | Why it matters |
|---|---|---|
| Persistent messages | Header `persistent: true` | Messages survive a broker restart |
| Ack after success | `ack="client-individual"`, ack only when the run has started | A crash means redelivery, not loss |
| Retries with backoff | Up to 3 attempts, waiting 2 s, then 4 s | Short outages pass without flooding the target |
| Redelivery and DLQ | NACK on failure; poison messages end in `ActiveMQ.DLQ` | One bad message never blocks the queue |
| Idempotency | Remember every processed `message_id`; ignore repeats | A resent trigger never starts a second run |
| Validation | Known job, valid date, known type | A bad trigger never starts a wrong run |
| Structured logs | `key=value` log lines for every message | Any message can be traced from end to end |

> ⚠️ **Common mistake:** Acknowledging a message as soon as it arrives "to keep the queue clean". If the bridge then fails before starting the run, the trigger is gone and nobody knows. Ack only after the work has succeeded.

## 10. A Python bridge skeleton

Here is the core of such a bridge. The first part holds the helpers: settings, starting a run, and retries.

```python
import json
import logging
import os
import time
from datetime import date

import stomp

logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(message)s")
log = logging.getLogger("etl-bridge")

KNOWN_JOBS = {"daily-sales-job"}
processed_ids = set()  # in production: a small database table, so it survives restarts


def start_pipeline(job_name, business_date):
    """Start the run, for example by instantiating the Dataproc workflow template."""
    log.info("event=run_started job=%s business_date=%s", job_name, business_date)


def with_retries(func, *args, attempts=3, base_delay=2):
    """Call func; after a temporary error, wait 2 s, then 4 s, then give up."""
    for attempt in range(1, attempts + 1):
        try:
            return func(*args)
        except ConnectionError:
            if attempt == attempts:
                raise
            time.sleep(base_delay * 2 ** (attempt - 1))
```

The second part is the inbound listener, the outbound publisher and the connection.

```python
class TriggerListener(stomp.ConnectionListener):
    def __init__(self, conn):
        self.conn = conn

    def on_message(self, frame):
        broker_id = frame.headers["message-id"]
        sub_id = frame.headers["subscription"]
        try:
            msg = json.loads(frame.body)
            if msg["message_id"] in processed_ids:  # idempotency
                log.info("event=duplicate_ignored message_id=%s", msg["message_id"])
            else:
                if msg["job_name"] not in KNOWN_JOBS:  # validation
                    raise ValueError(f"unknown job {msg['job_name']}")
                date.fromisoformat(msg["business_date"])  # raises if not a valid date
                with_retries(start_pipeline, msg["job_name"], msg["business_date"])
                processed_ids.add(msg["message_id"])
            self.conn.ack(broker_id, sub_id)  # ack only after success
        except Exception as exc:
            log.error("event=message_failed broker_id=%s error=%s", broker_id, exc)
            self.conn.nack(broker_id, sub_id)  # broker redelivers, then moves it to the DLQ


def publish_status(conn, status):
    """Outbound: the last step of every pipeline run calls this with the run summary."""
    conn.send(destination="/queue/etl.job.status", body=json.dumps(status),
              content_type="application/json", headers={"persistent": "true"})


conn = stomp.Connection([("localhost", 61613)], heartbeats=(10000, 10000))
conn.set_listener("triggers", TriggerListener(conn))
conn.connect(os.environ["MQ_USER"], os.environ["MQ_PASSWORD"], wait=True)
conn.subscribe(destination="/queue/etl.job.trigger", id="1", ack="client-individual")
while True:          # the listener works in a background thread; keep the service alive
    time.sleep(60)
```

If an upstream system sends the same trigger twice, and then a trigger for an unknown job, the log looks like this:

**Example output (yours will have timestamps and different broker IDs):**

```text
INFO event=run_started job=daily-sales-job business_date=2025-03-01
INFO event=duplicate_ignored message_id=trg-20250302-0001
ERROR event=message_failed broker_id=ID:broker-3 error=unknown job unknown-job
```

The first trigger starts the run and is acked. The repeat is acked without starting a second run. The bad trigger is rejected with a NACK and ends in the DLQ. The **heartbeats** setting makes client and broker check on each other every 10 seconds, so a dead connection is noticed quickly. A production version also reconnects after a disconnect.

## 11. Where this shows up on your CV

> 🧾 **On your CV:** "Developed an end-to-end message bridge solution that facilitates seamless integration between ETL pipelines and ActiveMQ messaging systems."

"End-to-end" means both directions: triggers come in and start runs, and status messages go out when runs finish. "Seamless integration" means the other systems never need to know about buckets or clusters; they only send and receive messages. When you explain the bridge, name the two queues, show the JSON status message, and list the reliability features from the table above. The full project story, with likely follow-up questions, is in [Project: ActiveMQ message bridge](../13_Your_Projects_Explained/05_Project_ActiveMQ_Message_Bridge.md).

## Quick recap

- ActiveMQ is a Java message broker (Classic and Artemis) for reliable delivery of business messages.
- JMS is the standard Java messaging interface; Python clients use STOMP with the same ideas.
- Queues deliver each message once; topics deliver to every subscriber; durable subscriptions keep messages for offline subscribers.
- Persistent messages survive restarts; STOMP messages need the `persistent: true` header.
- Ack after success with `client-individual`; unacknowledged messages are redelivered.
- Poison messages end in the dead letter queue, `ActiveMQ.DLQ` by default.
- The bridge publishes job status to `etl.job.status` and turns messages on `etl.job.trigger` into pipeline runs.
- Retries with backoff, idempotency with message IDs, validation and structured logs make it reliable.

## Check yourself

**1. What is the difference between a queue and a durable topic subscription?**

<details>
<summary>Show answer</summary>

A queue gives each message to exactly one consumer. A durable subscription is a topic subscription that the broker remembers, so a subscriber that was offline still gets every message published while it was away.

</details>

**2. Why does the bridge acknowledge a trigger only after the pipeline run has started?**

<details>
<summary>Show answer</summary>

If the bridge crashed after acking but before starting the run, the trigger would be lost. Acking after success means a crash leads to redelivery, so the trigger is processed later instead of disappearing.

</details>

**3. An upstream system sends the same "files ready" trigger twice. What does the bridge do?**

<details>
<summary>Show answer</summary>

It finds the `message_id` in its list of processed IDs, logs the duplicate, and acknowledges it without starting a second run. That is idempotency.

</details>

**4. A trigger has broken JSON. What happens to it?**

<details>
<summary>Show answer</summary>

Parsing fails, so the bridge sends a NACK. After any configured redeliveries, ActiveMQ moves it to the dead letter queue `ActiveMQ.DLQ`, where someone can inspect it. It never blocks the other messages.

</details>

**5. Which STOMP header makes a message persistent in ActiveMQ, and why does it matter for the DLQ?**

<details>
<summary>Show answer</summary>

`persistent: true`. Persistent messages survive a broker restart, and by default ActiveMQ sends only persistent messages to the DLQ.

</details>

---
⬅️ Previous: [Spark Structured Streaming with Kafka](03_Spark_Structured_Streaming_With_Kafka.md) · 🏠 [Group home](README.md) · ➡️ Next: [Kafka vs ActiveMQ, and design choices](05_Kafka_vs_ActiveMQ_And_Design_Choices.md)
