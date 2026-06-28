# Food Palace ROS — Restaurant Operating System

## Quick Start
```bash
bun install
cp .env.example .env  # Edit AUTH_SECRET
bunx prisma db push
bunx tsx prisma/seed.ts
bun run dev
# Open http://localhost:3000
```

## Login: owner / owner123

## High Concurrency (5+ waiters, 15,000+ daily orders)
- SQLite WAL mode enabled (concurrent reads + writes)
- Write queue serializes all mutations (no SQLITE_BUSY errors)
- 30s transaction timeout (handles busy periods)
- 64MB page cache + 256MB mmap for fast queries
- Stress tested: 5 simultaneous orders complete in <200ms
