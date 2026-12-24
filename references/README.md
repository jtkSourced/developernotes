# References

Sources worth returning to. Prefer primary ones. Add a line on why each earns its place.

Books to work through: [reading list](reading-list.md).

## Concurrency
- Goetz et al., *Java Concurrency in Practice* (book). Foundations; predates newer Java features.
- [JSR-133 FAQ](https://www.cs.umd.edu/~pugh/java/memoryModel/jsr-133-faq.html): the Java Memory Model in plain terms.
- [JLS chapter 17](https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html): the formal rules.
- [jcstress](https://github.com/openjdk/jcstress): test what concurrent code is allowed to do.

## Performance
- Gregg, *Systems Performance* (book). How to measure a whole system.
- [JMH](https://github.com/openjdk/jmh): Java microbenchmarks.
- [HdrHistogram](https://github.com/HdrHistogram/HdrHistogram): latency percentiles.
- [Mechanical Sympathy](https://mechanical-sympathy.blogspot.com/): Martin Thompson on hardware-aware design.
- [LMAX Disruptor](https://lmax-exchange.github.io/disruptor/): the ring buffer behind lab 01.
- [The LMAX Architecture](https://martinfowler.com/articles/lmax.html): single-writer design in an exchange.

## Data
- Kleppmann, *Designing Data-Intensive Applications* (book).
- [PostgreSQL: transaction isolation](https://www.postgresql.org/docs/current/transaction-iso.html)

## Distributed systems
- [Jepsen consistency models](https://jepsen.io/consistency)
- [Transactional outbox](https://microservices.io/patterns/data/transactional-outbox.html)
- [Testcontainers](https://testcontainers.com/) and [Toxiproxy](https://github.com/Shopify/toxiproxy): fault testing for lab 02.

## Finance
- [ISO 20022](https://www.iso20022.org/): payment message standard.
- [BIAN](https://bian.org/): banking architecture model.
- [PCI Security Standards](https://www.pcisecuritystandards.org/): card data rules.
