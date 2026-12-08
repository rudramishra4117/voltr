# Voltr

**Fast. Simple. In Memory.**

Voltr is an open-source, Redis-inspired in-memory database being built from scratch in Go.

The project aims to explore the engineering principles behind modern in-memory data stores, including network protocols, data structures, concurrency, persistence, and distributed systems.

> **Project status: Early development**
>
> Voltr is currently in its initial development stage. It is not yet a production-ready database or a complete Redis replacement.

## Goals

- Build a lightweight, high-performance in-memory data store.
- Implement Redis-compatible communication through the RESP protocol.
- Support commonly used data structures and operations.
- Explore persistence, replication, and fault tolerance.
- Maintain a modular, maintainable Go codebase.
- Build an open-source project with community contributions.

## Technology

- **Language:** Go
- **Protocol:** Redis Serialization Protocol (RESP)
- **Architecture:** Client-server
- **Storage:** In-memory

## Getting Started

### Prerequisites

- Go 1.27 or later

### Clone the repository

```bash
git clone https://github.com/rudramishra4117/voltr.git
cd voltr
```

### Build

```bash
go build ./...
```

### Run

The initial implementation listens on TCP port `6379`.

```bash
go run ./app
```

## Development Roadmap

- [x] Initial TCP server setup
- [ ] RESP protocol implementation
- [ ] Command parsing and dispatching
- [ ] Basic string operations (`SET`, `GET`, `DEL`)
- [ ] Key expiration and TTL
- [ ] Concurrent client handling
- [ ] Additional data structures
- [ ] Persistence and recovery
- [ ] Replication and distributed capabilities
- [ ] Performance benchmarking and optimization
- [ ] Security, monitoring, and production readiness

This roadmap represents long-term goals, not currently implemented features.

## Contributing

Voltr is an open-source project under active development. Contributions, suggestions, bug reports, and discussions are welcome.

Please open an issue before making major architectural changes.

## License

Voltr is licensed under the Apache License 2.0. See [LICENSE](LICENSE) for details.

---

**Voltr - Fast. Simple. In Memory.**
