# Serverless

You give the provider a function; it runs it when something happens, adds copies under load and removes them when idle. This page explains the idea, the traps and when to choose something else.

## Detailed lessons

- [Functions, events, cold starts and concurrency](01-functions-events-and-cold-starts.md): a simulated platform that shows cold starts, warm reuse, throttling and pre-warming
- [Queues, retries and idempotent handlers](02-queues-and-idempotent-handlers.md): visibility timeouts, dead-letter queues, safe redelivery and when not to use serverless

The rest of this page is the concept overview and quick reference.

## 1. What it is

Compare a car you own with a taxi. The car costs money all day; the taxi only when you ride. Serverless is the taxi: there are servers, but choosing, patching and counting them is the provider's job.

| You rent | You manage | You pay for |
|----------|-----------|-------------|
| Virtual machine | Operating system and up | Time it exists |
| Containers on a cluster | Images and settings | Usually the machines underneath |
| Functions | Code and configuration | Usually calls and running time |

The word is also used for managed databases, queues and storage that scale by themselves.

## 2. Events and handlers

An **event** says what happened; a **handler** reacts to it.

```python
def handler(event):
    match event:
        case {"type": "upload", "file": name}:
            return f"thumbnail for {name}"
        case {"type": "timer"}:
            return "nightly cleanup"
        case _:
            return "ignored"

for e in [{"type": "upload", "file": "cat.jpg"}, {"type": "timer"}, {"type": "x"}]:
    print(handler(e))
# thumbnail for cat.jpg
# nightly cleanup
# ignored
```

| Source | Who waits for the answer | On failure |
|--------|--------------------------|-----------|
| HTTP request | The caller | Caller decides to retry |
| Queue message | Nobody | Message is redelivered |
| File or database change | Nobody | Platform may retry |
| Timer | Nobody | May be lost or retried: check |

## 3. Instances, warm and cold

An **instance** is one running copy of your function. If an idle one exists, an event reuses it (**warm**). If not, a new one is created first (**cold start**): fetch the code, start the runtime, run your imports and setup.

```python
def latency(gap_s, keep_alive_s=300, init_ms=700, run_ms=50):
    return run_ms + (init_ms if gap_s > keep_alive_s else 0)

for gap in [1, 60, 3600]:
    print(f"{gap:>4} s since last call: {latency(gap)} ms")
#    1 s since last call: 50 ms
#   60 s since last call: 50 ms
# 3600 s since last call: 750 ms
```

The figures are invented. The pattern is general: quiet functions and sudden bursts feel cold starts most. To reduce them, shrink the package, do less at start-up, create clients lazily, or pay for pre-warmed instances.

## 4. Concurrency

If each instance handles one event at a time (common, though not universal), then:

`instances needed = events per second x seconds per event`

```python
for rate, seconds in [(100, 0.1), (100, 3)]:
    print(f"{rate}/s at {seconds} s each -> {rate * seconds:g} instances")
# 100/s at 0.1 s each -> 10 instances
# 100/s at 3 s each -> 300 instances
```

A slow dependency multiplies the instances. Limits exist to protect you: they cap cost and stop a flood of functions from exhausting database connections. Events over the limit are **throttled**.

## 5. Queues between the parts

A queue lets the producer finish at once while consumers work at their own pace.

1. A worker **receives** a message, which is then hidden for a **visibility timeout**.
2. On success it **deletes** the message.
3. If it does not, the message reappears.
4. After too many attempts it moves to a **dead-letter queue** for a person to inspect.

## 6. Idempotent handlers

Delivery is usually **at-least-once**, so the same event can arrive twice. A handler is **idempotent** if a repeat changes nothing.

```python
seen, total = set(), 0

def add_payment(event):
    global total
    if event["id"] in seen:
        return total
    seen.add(event["id"])
    total += event["amount"]
    return total

for e in [{"id": "p1", "amount": 30}, {"id": "p1", "amount": 30}, {"id": "p2", "amount": 5}]:
    print(add_payment(e))
# 30
# 30
# 35
```

A `set` in memory only shows the idea: instances do not share memory. In a real system the id goes into a database, under a unique constraint, in the same transaction as the effect. Lesson 2 builds that.

## 7. Choosing it, or not

| Fits well | Fits badly |
|-----------|-----------|
| Spiky or rare work | Steady heavy load |
| Glue between services, file processing | Long computations |
| Work nobody is waiting for | Strict low latency |
| Small teams without time to run servers | Long-lived connections, special hardware |

You also give up some control: debugging spans many services, local testing differs from the platform, and moving provider means rewriting the glue. Keep business logic in plain functions so that only the wrapper changes.

## 8. Where it appears

Thumbnail and video processing, webhook receivers, scheduled reports, chat bots, form handlers and small APIs. Most major cloud providers offer functions, and there are self-hosted systems too.

## 9. Common mistakes

- Assuming an event is delivered exactly once.
- Keeping user data in module-level variables, which survive on a warm instance.
- A function that writes to its own trigger and loops.
- No concurrency limit in front of a fragile database.
- No alert on the dead-letter queue.
- Splitting one simple program into dozens of functions that call each other.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What is serverless? | The provider runs and scales the servers; you supply functions and settings |
| What is a cold start? | Extra delay while a new instance is created and initialised |
| When are cold starts common? | Rare traffic and sudden bursts |
| How much concurrency do I need? | Arrival rate times duration |
| What happens at the limit? | Events are throttled, retried or left queued |
| Can an event arrive twice? | Yes, assume at-least-once delivery |
| How is a handler made idempotent? | Unique event id stored in the same transaction as the effect |
| What is a dead-letter queue? | A place for messages that keep failing, to inspect and replay |
| Where does state live? | In a database or object store, never only in the instance |
| When to avoid it? | Steady heavy load, strict latency, long jobs, long-lived connections |

## Sources

- [AWS Lambda: execution environment lifecycle](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtime-environment.html): cold and warm starts
- [AWS Lambda: concurrency](https://docs.aws.amazon.com/lambda/latest/dg/lambda-concurrency.html): the concurrency estimate and limits
- [AWS Lambda: provisioned concurrency](https://docs.aws.amazon.com/lambda/latest/dg/provisioned-concurrency.html): paid pre-warming
- [AWS Lambda: quotas](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html): limits
- [AWS Lambda pricing](https://aws.amazon.com/lambda/pricing/): billing by requests and GB-seconds
- [Cloud Run: concurrency](https://docs.cloud.google.com/run/docs/about-concurrency): instances serving several requests
- [Little's law](https://en.wikipedia.org/wiki/Little%27s_law): items in flight
- [Amazon SQS: visibility timeout](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html): hidden messages and at-least-once delivery
- [Amazon SQS: dead-letter queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html): maximum receive count
- [AWS Lambda with SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html): duplicate processing
- [AWS Lambda: SQS error handling](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-errorhandling.html): partial batch responses
- [AWS Lambda: recursive loop detection](https://docs.aws.amazon.com/lambda/latest/dg/invocation-recursion.html): functions that trigger themselves
- [Stripe: idempotent requests](https://docs.stripe.com/api/idempotent_requests): idempotency keys

Back to the [part overview](../README.md).
