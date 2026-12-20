# Project: ActiveMQ Message Bridge

> **Group:** 13 · Your Projects Explained · **Lesson 5 of 8** · **Study time:** about 35 minutes
>
> **You will learn:**
> - how to explain the message bridge in 30 seconds and in 2 minutes
> - the outbound and inbound flows, with sequence diagrams and the JSON messages
> - the bridge code, and how to test its logic without a broker
> - the reliability features, and answers to 12 follow-up questions

## 1. The project in one line

A small Python service that connects the ETL pipelines with the client's ActiveMQ messaging: it publishes job status messages when runs end, and turns trigger messages from other systems into pipeline runs.

## 2. Your 30-second answer

> "Fairway Stores' enterprise systems, like the replenishment system, talk to each other through ActiveMQ. I built an end-to-end message bridge between our ETL pipelines and ActiveMQ. Outbound, when a pipeline run ends, the bridge publishes a JSON status message to a queue, and downstream systems start only after they receive SUCCESS. Inbound, it listens for trigger messages, like 'files are ready' or 're-run this date', validates them and starts the matching pipeline run. It is a Python service using STOMP, with persistent messages, acknowledgment only after success, retries, a dead letter queue and duplicate protection."

## 3. Your 2-minute answer

> "Our pipelines write curated data to Cloud Storage, but the client's other systems, such as the replenishment system, work through ActiveMQ messaging. They needed a reliable signal that the data for a date was ready, and upstream systems needed a way to request runs. So I built a message bridge, a small Python service using the STOMP protocol with the stomp.py library.
>
> Outbound: when a pipeline run ends, the bridge publishes a JSON status message to the queue `etl.job.status`, with the job name, business date, status, row count, output path and run id. Downstream systems start their work only after they receive SUCCESS.
>
> Inbound: the bridge listens on `etl.job.trigger` for messages from upstream systems, for example 'files for 2025-03-01 are ready' or 're-run 2025-03-01'. It validates each message and starts the matching pipeline run.
>
> Reliability was the main design goal. Messages are persistent, so they survive a broker restart. The bridge uses client acknowledgment and acks a message only after it has processed it successfully. Temporary errors get retries with backoff. Poison messages go through ActiveMQ's redelivery policy to the dead letter queue. Every message carries an ID, so duplicates are ignored, and structured logs let us trace every message. The volume is small, tens of messages a day, but each one matters."

## 4. Business context

The ETL world speaks in files, buckets and job runs. The client's enterprise world speaks in ActiveMQ messages. Without a bridge:

- the replenishment system cannot know reliably when a day's curated data is complete and validated, so it might start too early or wait too long;
- upstream systems have no clean way to say "the files are ready" or "please re-run this date".

The bridge translates in both directions. The messaging concepts (queues, acknowledgments, redelivery, the DLQ) and the bridge pattern itself are taught in [ActiveMQ and the message bridge pattern](../09_Real_Time_Streaming_Kafka_and_ActiveMQ/04_ActiveMQ_And_The_Message_Bridge_Pattern.md).

> 💡 **Analogy:** A message bridge is like a translator at a meeting who passes messages between two people who speak different languages.

## 5. Architecture

The bridge has an outbound flow and an inbound flow. The first diagram shows a normal daily run, from the schedule to the replenishment system.

```mermaid
sequenceDiagram
    participant S as Cloud Scheduler
    participant P as Pipeline run
    participant B as Bridge
    participant Q as ActiveMQ
    participant R as Replenishment system
    S->>P: start daily-sales-job at about 2 AM
    P->>P: process, write and validate
    P->>B: run summary with status SUCCESS
    B->>Q: JSON status on etl.job.status
    Q->>R: deliver the status
    R->>R: start replenishment work
```

The second diagram shows an inbound trigger, such as a re-run request.

```mermaid
sequenceDiagram
    participant U as Upstream system
    participant Q as ActiveMQ
    participant B as Bridge
    participant W as Dataproc workflow
    U->>Q: RERUN 2025-03-01 on etl.job.trigger
    Q->>B: deliver the trigger
    B->>B: validate and check message_id
    B->>W: start daily-sales-job for 2025-03-01
    B->>Q: ACK the trigger
    Note over B,Q: on failure the bridge sends NACK, then redelivery and DLQ
```

The two messages, with the names used in this material:

```json
{
  "message_id": "trg-20250302-0001",
  "type": "FILES_READY",
  "job_name": "daily-sales-job",
  "business_date": "2025-03-01"
}
```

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

(The row count of 4 comes from the practice data for 2025-03-01.)

## 6. What you built, step by step

1. **Defined the message formats:** the trigger types (`FILES_READY`, `RERUN`) and the status fields.
2. **Outbound publishing:** every pipeline run ends by publishing its status, `SUCCESS` or `FAILED`, as a persistent JSON message to `etl.job.status`.
3. **Inbound listening:** a STOMP subscription on `etl.job.trigger` with `client-individual` acknowledgment.
4. **Validation:** known job name, valid business date, known message type.
5. **Starting runs:** the bridge starts the matching run, for example by instantiating the Dataproc workflow template for that date.
6. **Reliability:** ack only after success, retries with backoff for temporary errors, NACK for failures so ActiveMQ's redelivery policy and the dead letter queue (`ActiveMQ.DLQ`) handle poison messages, and idempotency by `message_id`.
7. **Structured logs** in `key=value` form for every message, so any message can be traced.

## 7. Code walkthrough

Here is the bridge as one file, `bridge.py`. The listener logic is the same as in lesson 09/04; this version adds `run_and_report` for the outbound side and keeps the connection code in `main()`, so tests can import the module without a broker.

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


def run_and_report(conn, job_name, business_date, run_id, run_pipeline):
    """Outbound: run the pipeline, then always publish its final status."""
    status = {"message_id": f"status-{run_id}", "job_name": job_name,
              "business_date": business_date, "run_id": run_id}
    try:
        row_count, output_path = run_pipeline(business_date)   # the Spark job and its validation
        status.update(status="SUCCESS", row_count=row_count, output_path=output_path)
    except Exception:
        status.update(status="FAILED", row_count=0, output_path=None)
        raise
    finally:
        publish_status(conn, status)


def main():
    conn = stomp.Connection([("localhost", 61613)], heartbeats=(10000, 10000))
    conn.set_listener("triggers", TriggerListener(conn))
    conn.connect(os.environ["MQ_USER"], os.environ["MQ_PASSWORD"], wait=True)
    conn.subscribe(destination="/queue/etl.job.trigger", id="1", ack="client-individual")
    while True:      # the listener works in a background thread; keep the service alive
        time.sleep(60)


if __name__ == "__main__":
    main()
```

The `finally` block in `run_and_report` is the key to the outbound side: whether the run succeeds or fails, a status message goes out, so downstream systems are never left guessing.

### Testing the logic without a broker

Because the connection is passed in, a fake connection can stand in for ActiveMQ. Save the code above as `bridge.py` (with `stomp.py` installed) and run this test next to it:

```python
import json
import logging
import sys

from bridge import TriggerListener, publish_status, run_and_report

handler = logging.getLogger().handlers[0]       # print the bridge's logs here, without timestamps
handler.setStream(sys.stdout)
handler.setFormatter(logging.Formatter("%(levelname)s %(message)s"))


class FakeConn:
    """Stands in for a stomp.py connection and prints what the bridge does."""
    def ack(self, id, subscription):
        print(f"ACK  {id}")

    def nack(self, id, subscription):
        print(f"NACK {id}")

    def send(self, destination, body, content_type=None, headers=None):
        msg = json.loads(body)
        print(f"SEND {destination} status={msg['status']} persistent={headers['persistent']}")


class FakeFrame:
    def __init__(self, n, body):
        self.headers = {"message-id": f"ID:broker-{n}", "subscription": "1"}
        self.body = json.dumps(body)


conn = FakeConn()
listener = TriggerListener(conn)
trigger = {"message_id": "trg-20250302-0001", "type": "FILES_READY",
           "job_name": "daily-sales-job", "business_date": "2025-03-01"}
listener.on_message(FakeFrame(1, trigger))                         # a normal trigger
listener.on_message(FakeFrame(2, trigger))                         # the same trigger again
listener.on_message(FakeFrame(3, {**trigger, "message_id": "trg-20250302-0002",
                                  "job_name": "unknown-job"}))     # a bad trigger


def good_run(business_date):
    return 4, f"gs://retail-curated-data/daily_store_sku_sales/sale_date={business_date}/"


def failed_run(business_date):
    raise RuntimeError("validation failed")


run_and_report(conn, "daily-sales-job", "2025-03-01", "20250302-0200", good_run)
try:
    run_and_report(conn, "daily-sales-job", "2025-03-01", "20250302-0300", failed_run)
except RuntimeError as err:
    print(f"run failed: {err}")
```

**Output:**

```text
INFO event=run_started job=daily-sales-job business_date=2025-03-01
ACK  ID:broker-1
INFO event=duplicate_ignored message_id=trg-20250302-0001
ACK  ID:broker-2
ERROR event=message_failed broker_id=ID:broker-3 error=unknown job unknown-job
NACK ID:broker-3
SEND /queue/etl.job.status status=SUCCESS persistent=true
SEND /queue/etl.job.status status=FAILED persistent=true
run failed: validation failed
```

Every reliability rule is visible here. The first trigger starts a run and is acked. The repeat is acked without a second run. The bad trigger is rejected with a NACK, which sends it toward the DLQ. A successful run publishes `SUCCESS`, and a failed run still publishes `FAILED` before the error is raised.

## 8. Challenges and how you solved them

- **Never lose a trigger.** Acknowledging only after the run has started means a crash leads to redelivery, not loss.
- **Never run twice by accident.** Triggers can arrive twice (a resend or a redelivery), so processed message IDs are remembered and repeats are acked without a new run. And because the pipeline itself is idempotent, even a rare double start produces the same data.
- **Never block on one bad message.** A poison message is rejected and ends in `ActiveMQ.DLQ` after the redelivery attempts, so the good messages behind it keep flowing.
- **Never leave downstream guessing.** The `finally` block publishes a status for every run, including failed ones.

## 9. Impact

- Downstream systems such as replenishment start exactly when the data is ready and validated, instead of guessing by time or by file.
- Upstream systems can request runs and re-runs in a controlled, validated way.
- Every message is persistent, acknowledged after success, traceable in the logs, and protected against duplicates.

> 🧾 **On your CV:** "Developed an end-to-end message bridge solution that facilitates seamless integration between ETL pipelines and ActiveMQ messaging systems."

## 10. Follow-up questions and answers

### Q1. What is the message bridge, and why was it needed?

It is a small Python service between our ETL pipelines and the client's ActiveMQ messaging. The client's systems, such as the replenishment system, work through ActiveMQ, so they needed a message saying the data was ready, and upstream systems needed a way to request runs. The bridge translates between the two worlds in both directions.

### Q2. Why Python with STOMP?

STOMP is a simple, text-based protocol that ActiveMQ supports out of the box, and `stomp.py` is a mature Python client. Our pipeline code is Python, so the bridge fits the same tools, tests and deployment, without a separate Java service.

### Q3. What is in a status message?

The job name, the business date, the status (`SUCCESS` or `FAILED`), the row count, the output path and the run ID, plus a message ID. It is JSON, sent as a persistent message to `etl.job.status`.

### Q4. How do downstream systems use it?

They start their work only after they receive `SUCCESS` for the business date they need. The message also tells them exactly where the data is and how many rows to expect, so they do not need to guess.

### Q5. How do inbound triggers work?

Upstream systems send messages to `etl.job.trigger`, such as "files for 2025-03-01 are ready" or "re-run 2025-03-01". The bridge validates the job name, the date and the message type, checks the message ID for duplicates, starts the matching pipeline run, and then acknowledges the message.

### Q6. What does "ack after success" mean, and why?

The bridge subscribes with client acknowledgment, `client-individual`, and acknowledges a message only after processing it successfully. If the bridge crashed before that, ActiveMQ would deliver the message again, so a trigger can never be lost.

### Q7. How do you avoid processing a trigger twice?

Every trigger carries a message ID. The bridge remembers the IDs it has processed and acknowledges any repeat without starting a new run. In production, those IDs belong in a small persistent store, so they survive a restart.

### Q8. What happens if the bridge crashes in the middle of a trigger?

The message was not acknowledged, so ActiveMQ redelivers it. If the run had not started, the bridge starts it now. If the run had already started but the ID was not yet saved, a second run could start, and that is still safe, because the pipeline is idempotent: re-running a date gives the same output.

### Q9. How are poison messages handled?

A message that always fails, such as broken JSON or an unknown job, gets a NACK. ActiveMQ's redelivery policy tries it again a limited number of times, then moves it to the dead letter queue, `ActiveMQ.DLQ`. It does not block the other messages, and the team can inspect it in the web console.

### Q10. Why persistent messages?

Persistent messages are written to disk by the broker, so they survive a broker restart. For business signals like "the data is ready", losing a message is not acceptable. Also, ActiveMQ sends only persistent messages to the DLQ by default.

### Q11. Why ActiveMQ, and not Kafka, for this?

The client's enterprise systems already communicate through ActiveMQ, so the bridge joins their existing integration. The messages are few and important, and they need acknowledgments, redelivery and a DLQ, which ActiveMQ provides out of the box. Kafka is a better fit for high-volume event streams.

### Q12. How much traffic does it handle, and what if it grew?

It is small: tens of messages a day. If the volume grew, I would run more than one bridge instance as competing consumers on the queue, keep the processed IDs in a shared database, and keep the same rules of ack after success and idempotency.

## 11. Traps to avoid

- **Saying "seamless" without substance.** Explain what makes it smooth: two queues, clear JSON messages, and the reliability rules.
- **Claiming exactly-once delivery from ActiveMQ.** Delivery is at-least-once; idempotency by message ID gives exactly-once effects.
- **Acknowledging on receipt.** Always say "ack after successful processing".
- **Calling the bridge "real-time streaming".** It is event-driven integration with tens of messages a day, not a stream.
- **Inventing numbers.** The volume is "tens of messages a day"; do not guess latencies or counts you cannot defend.

## Quick recap

- The bridge connects the ETL pipelines with the client's ActiveMQ in both directions.
- Outbound: each run publishes a JSON status to `etl.job.status`; downstream starts only on `SUCCESS`.
- Inbound: triggers on `etl.job.trigger` are validated and start the matching pipeline run.
- Python and STOMP with `stomp.py`; persistent messages; `client-individual` ack after success.
- Retries with backoff for temporary errors; NACK, redelivery and `ActiveMQ.DLQ` for poison messages.
- Idempotency by message ID, structured logs, and a status even for failed runs.

## Check yourself

**1. What are the two queues of the bridge, and what flows through each?**

<details>
<summary>Show answer</summary>

`etl.job.status` (outbound): JSON status messages when pipeline runs end. `etl.job.trigger` (inbound): trigger messages from upstream systems, such as "files ready" or "re-run a date".

</details>

**2. Why does `run_and_report` publish the status in a `finally` block?**

<details>
<summary>Show answer</summary>

So that a status message goes out whether the run succeeds or fails. Downstream systems always learn the outcome, `SUCCESS` or `FAILED`, and are never left waiting without information.

</details>

**3. The same trigger arrives twice. Walk through what the bridge does with the second copy.**

<details>
<summary>Show answer</summary>

It finds the message ID in its processed IDs, logs `duplicate_ignored`, and acknowledges the message without starting a second run.

</details>

**4. A trigger names a job that does not exist. What happens to it?**

<details>
<summary>Show answer</summary>

Validation raises an error, the bridge logs it and sends a NACK. After the redelivery attempts, ActiveMQ moves the message to `ActiveMQ.DLQ`, where the team can inspect it.

</details>

---
⬅️ Previous: [Project: Precision Truncate in the Safety Stock merger](04_Project_Precision_Truncate_Safety_Stock.md) · 🏠 [Group home](README.md) · ➡️ Next: [Project: SQL and PySpark optimization](06_Project_SQL_And_PySpark_Optimization.md)
