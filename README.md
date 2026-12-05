# Kafka primer

An illustrated beginner's guide to how Kafka stores data and tracks who has read what.

Read it here: https://snigdhasambitak.github.io/kafka-primer/

## What it covers

The guide builds one mental model, a warehouse goods-in ledger, and maps every Kafka term onto it.

- Why Kafka is not a queue and not a database
- Messages: key, value, timestamp and headers
- Topics and partitions, and why ordering holds only within a partition
- Offsets: earliest and latest
- Retention and compaction
- Consumer groups, rebalances and group state
- The committed offset and `auto.offset.reset`
- Lag, and what it does and does not tell you
- Resetting offsets with `kafka-consumer-groups.sh`
- Five common pitfalls, key takeaways and a glossary

## Diagrams

The `images` folder holds the eight diagrams used in the page.

| File | Shows |
| --- | --- |
| `1-ledger.png` | The ledger with three departments, each holding a bookmark at a different line |
| `2-record.png` | The four parts of a record |
| `3-partitions.png` | Records with two keys hashed into two partitions, each key staying in order |
| `4-offsets.png` | A partition with its earliest retained offset and latest offset |
| `5-retention.png` | The same log under the delete and compact cleanup policies |
| `6-group.png` | Two partitions assigned to two of three consumers, the third left idle |
| `7-lag.png` | A partition with the committed offset and the lag ahead of it |
| `8-reset.png` | Where the bookmark lands for earliest, a specific offset and latest |

## How it is built

The site is a single static `index.html` with inline CSS and no build step. GitHub Pages serves it from the root of `main`.

To view it locally, clone the repo and open `index.html` in a browser.

## Full article

The same text is also published on Medium: [Understanding Kafka: Topics, Partitions, Offsets and Consumer Groups](https://snigdhasambit.medium.com/understanding-kafka-topics-partitions-offsets-and-consumer-groups-f6e15cfaab14).
