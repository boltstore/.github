# Boltstore

SQLite-powered databases, served over HTTP — just one binary.

## What is Boltstore?

Boltstore is a lightweight, multi-tenant SQLite database server. It wraps each database into a REST API with built-in authentication, row-level security, and an admin dashboard — powered entirely by Bun's built-in runtime.

- **Zero dependencies** — no third-party packages. Just Bun and the filesystem.
- **Multi-database** — each project gets its own SQLite file. Data stays isolated.
- **REST-first** — create, read, update, delete, and query any database over HTTP.
- **Admin dashboard** — Vue 3 UI for managing databases, tables, records, and schema.
- **Analytics** — built-in query logging, storage snapshots, and performance charts.

## Repositories

| Repo | Description |
|------|-------------|
| [boltstore](https://github.com/boltstore/boltstore) | Core server — REST API, admin dashboard, and CLI |
| [client](https://github.com/boltstore/client) | TypeScript SDK for browsers and Node.js |
| [docs](https://github.com/boltstore/docs) | Documentation site (Vitepress) |

## Getting Started

```bash
# Download the binary
curl -fsSL https://boltstore.dev/install.sh | sh

# Serve databases from a directory
boltstore serve

# Open the admin dashboard
open http://localhost:8080/dashboard
```

## Why SQLite + HTTP?

SQLite is the most deployed database engine in the world. Boltstore makes it accessible over the network without sacrificing its simplicity. Each database is a single file — backup, replicate, and migrate with standard file operations.
