# Lab 01: Exchange core

Order book and matching engine with price-time priority. Prices are `long` ticks.

- [ ] Single-threaded order book; priority tests pass
- [ ] Locked concurrent version
- [ ] Single writer on a ring buffer
- [ ] Matching cost measured with JMH
- [ ] End-to-end p99 and p99.9 at a fixed send rate (HdrHistogram)
- [ ] Note explaining the difference between the two versions
