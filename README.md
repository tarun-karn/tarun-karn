# Hi, I'm Tarun Karn

I'm a **Java backend developer**. I build REST APIs with Spring Boot and test how they handle concurrent requests, retries, and failures.

[![Connect on LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat)](https://www.linkedin.com/in/tarunkarn/)

## Featured projects

### [FlashBook](https://github.com/tarun-karn/FlashBook) · Ticket booking API

[![FlashBook build and delivery](https://github.com/tarun-karn/FlashBook/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/tarun-karn/FlashBook/actions/workflows/ci.yml) &nbsp; **Java 21 · Spring Boot · PostgreSQL · Docker**

What happens when two groups try to book **A1 + A2** and **A2 + A3** at the same time? I used PostgreSQL transactions to make each reservation all-or-nothing. One group gets both seats, and the third seat stays available.

Two local benchmark runs with 100 concurrent clients recorded **zero duplicate active seat claims across 9,600 requests**.

[Explore the architecture](https://github.com/tarun-karn/FlashBook#architecture) · [Compare locking strategies](https://github.com/tarun-karn/FlashBook/blob/main/benchmarks/README.md)

### [RateGuard](https://github.com/tarun-karn/RateGuard) · Rate limiting API

[![RateGuard tests](https://github.com/tarun-karn/RateGuard/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/tarun-karn/RateGuard/actions/workflows/test.yml) &nbsp; **Java 21 · Spring Boot · Redis · Lua**

I built RateGuard so a client's request limit stays the same even when traffic reaches multiple servers. A Lua script checks and updates the shared counter in Redis in one atomic operation.

A local test split **100 requests across two servers** sharing a quota of five requests per 10 seconds. RateGuard allowed **5** and returned `429 Too Many Requests` for the other **95**.

[Run the two-server demo](https://github.com/tarun-karn/RateGuard#prove-that-two-servers-share-a-quota) · [Read the test code](https://github.com/tarun-karn/RateGuard/blob/main/scripts/BurstDemo.java)
