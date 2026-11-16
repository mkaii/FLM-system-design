# Redis vs RabbitMQ vs Kafka

## The core difference in one picture

| | Kafka | RabbitMQ |
|---|---|---|
| Think of it as | **One shared notice board** (topic). Messages stay pinned; each reader keeps a bookmark (offset) | **One mailbox per service** (queue). A router (exchange) drops a copy in each mailbox; a letter is removed once read |
| "football" goal msg, live-score + statistics read it | 1 topic `football`, 1 copy, 2 groups with their own offsets | 1 exchange `football` → 2 queues (`live-score-q`, `statistics-q`) → 2 copies |
| After reading | Msg stays; bookmark moves | Copy deleted from that mailbox |

## Comparison

| | Redis Pub/Sub | Redis Streams | RabbitMQ | Kafka |
|---|---|---|---|---|
| Analogy | Live radio | Small notice board | Mailbox per service | Big notice board split into sections |
| Inside the server | Channels only, nothing stored | One stream = one key = one Redis node | Exchanges (routers) + queues (mailboxes holding msgs) | Topics → partitions (log files) spread over brokers |
| After a msg is read | Never stored; lost if no one listening | Kept | **Deleted** after ack | **Kept** till retention (default 7 days); only offset moves |
| Who tracks "what's read" | Nobody | Stream (per group) | Server: each queue's Q-manager keeps an unacked list per msg | Each consumer group's offset |
| Replay | No | Yes | No | Yes (reset offset) |
| 2 services need same msg | Both get it live only | 2 groups | 1 queue per service, copy in each | 1 copy, 2 groups |
| New service added later | Misses old msgs | Can read history | Misses old msgs | Can read from offset 0 |
| Scaling | Fast, small volume | Limited by one node's RAM | 1 queue = 1 thread = 1 core → ~10–50k msg/s per queue | Partitions on many brokers → 100k to millions msg/s |
| Per-msg retry / delay / priority / dead-letter | No | Basic | **Yes** (strong) | Weak (offset is per partition; a bad msg blocks the ones behind it) |
| Consumers sharing the work | All subscribers get every msg | Many per group | Any number share one queue | Max 1 per partition per group (extra sit idle) |

## Why Kafka is faster

| RabbitMQ Q-manager (per message) | Kafka broker |
|---|---|
| Store → pick consumer → push → track unacked → wait ack → delete | Append batch to file end; consumer asks "from offset N", broker sends a chunk |
| One thread per queue, one core | Many partitions on many brokers in parallel; batching + compression + zero-copy |
| Kafka **controller** is not in the message path; it only handles metadata (leaders, ISR, topic creation) | |

## How to choose (decide by **consumers**, not by message content)

| Question | Yes → |
|---|---|
| Many independent services need the same data, incl. ones added later? | Kafka |
| Need replay / rebuild after a bug? | Kafka |
| Huge volume (>50–100k msg/s) or ordering per key? | Kafka |
| Just one service does work once; need retry, delay, priority, many workers sharing load? | RabbitMQ |
| Live only, OK to lose if no one is listening? | Redis Pub/Sub |
| Already using Redis, small volume, want a light queue with groups? | Redis Streams |

## Examples

| Scenario | Use | Why |
|---|---|---|
| Swiggy "order placed" → billing, delivery, notification, fraud (added later) | Kafka | Many readers; new service reads history |
| Uber driver location pings (millions/min) | Kafka | Huge volume, ordered per driver key |
| Send OTP SMS / resize photo / generate PDF | RabbitMQ | One worker, once; retries; scale workers |
| Chat "typing…" indicator | Redis Pub/Sub | Live only, loss is fine |
| Small app background jobs, Redis already present | Redis Streams | No new infra |

> Both RabbitMQ and Kafka can deliver a message twice → consumers must be idempotent (e.g. skip order ID already charged).
> Big companies often use both: Kafka for events, RabbitMQ for task queues.
