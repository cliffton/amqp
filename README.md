# amqp

A small, multithreaded C++17 model of an **AMQP 0-9-1 message broker**: producers publish to an
exchange, the exchange routes each message to bound queues, and consumers block on their queue
until a message (or an end-of-stream signal) arrives. Built for a graduate course at RIT (2018)
to learn how brokers like RabbitMQ route and buffer messages.

It runs in a single process. Producers and consumers are threads, and the broker is shared state
they call into, not a separate network peer, so it models AMQP's routing and queueing semantics
rather than its wire protocol.

## How it works

```
producer threads ──publish──▶ exchange ──────route─────▶ queue ──get_message()──▶ consumer threads
                              (fanout / direct / topic)   (mutex + condition_variable)
```

- **Exchange** ([`exchange.cpp`](code/src/exchange.cpp)) keeps a map from binding key to the queues
  bound with it, and routes each message by exchange type:
  - **fanout**: every bound queue gets a copy.
  - **direct**: queues whose binding key equals the message's routing key.
  - **topic**: queues whose binding key *contains* the routing key (a simplified substring match,
    not AMQP's `*`/`#` wildcards).
- **Queue** ([`queue.cpp`](code/src/queue.cpp)) is a thread-safe FIFO. `get_message()` waits on a
  `condition_variable` until a message arrives or the queue is closed, then hands the consumer
  either the message or a control message meaning "no more data", so consumers shut down cleanly.
- **Producers and consumers** ([`producer.cpp`](code/src/producer.cpp),
  [`client.cpp`](code/src/client.cpp)) are threads built on a small RAII thread wrapper
  ([`my_thread.cpp`](code/src/my_thread.cpp)). Each producer publishes for a fixed CPU-time budget,
  then closes its binding. A shared logger ([`logger.cpp`](code/src/logger.cpp)) serializes output.
  The thread wrapper and the logger were provided by the course (written by Sean Strout, RIT CS).

## Build and run

Needs a C++17 compiler and pthreads.

```bash
cmake -B build && cmake --build build && ./build/AMQP
# or, without CMake:
c++ -std=c++17 -pthread -o amqp code/src/*.cpp code/main.cpp && ./amqp
```

The program asks for the exchange type, binding keys, consumers and producers.
[`outputs/`](outputs) has example sessions; [`sample1.txt`](outputs/sample1.txt) is a direct
exchange with two TV-show topics, and [`sample3.txt`](outputs/sample3.txt) is a fanout.

Checked in 2026 with Apple clang on macOS: a direct exchange delivered each producer's messages
only to the matching consumer, and a fanout delivered every message to both consumers.

**Known limitation (topic exchange):** when a producer finishes, it closes only the queues bound
with *exactly* its routing key. With a topic binding such as `tv.scifi.star_trek` and a producer
topic of `star_trek`, messages route correctly, but that consumer is never told the stream ended
and keeps waiting, so the program doesn't exit on its own.

## Files

- [`code/`](code): the broker, exchange, queue, producer, consumer, thread and logger classes, and `main.cpp`.
- [`outputs/`](outputs): sample runs.
- [`writeup/`](writeup): diagrams of the [direct](writeup/direct.png), [fanout](writeup/fanout.png) and
  [topic](writeup/topic.png) exchanges.
- [`docs/protocol-notes.pdf`](docs/protocol-notes.pdf): notes on the AMQP 0-9-1 model, classes and
  framing, condensed largely from the [specification](https://www.rabbitmq.com/resources/specs/amqp0-9-1.pdf).

## Contributors

- Cliffton Fernandes ([@cliffton](https://github.com/cliffton))
- Manpreet Kaur ([@manpkaur](https://github.com/manpkaur))
