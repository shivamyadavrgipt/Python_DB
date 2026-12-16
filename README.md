# # Python_DB – A Relational B-Tree Database Engine

![Python](https://img.shields.io/badge/Python-3.9%2B-blue?logo=python)
![Dependencies](https://img.shields.io/badge/Dependencies-None-success)
![Concepts](https://img.shields.io/badge/Concepts-B--Tree%20%7C%20WAL%20%7C%20Paging-orange)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

**PyDB** is a simple database engine built from scratch using pure Python. It helps explain how databases like SQLite and PostgreSQL store data, search records, and recover information after a crash.

The project uses no external dependencies and implements important database concepts such as B-Trees, disk storage, indexing, and Write-Ahead Logging (WAL).

## Why I Built This Project

Most developers use databases without knowing how they work internally. I wanted to understand what happens behind a database query.

While building PyDB, I explored questions such as:

- How is data stored on a disk?
- How can a database find records quickly?
- How do B-Trees help with searching?
- How does a database protect data when a program crashes?
- How can we recover committed data after a crash?

PyDB is my attempt to understand and implement these concepts through actual code.

## Architecture

PyDB is made up of a few main components:

1. **Database:** Handles inserting records, searching, and recovery.
2. **B-Tree:** Organizes data to make searching faster.
3. **Pager:** Divides database files into 8 KB pages and manages them in memory.
4. **Write-Ahead Log (WAL):** Keeps a record of transactions so committed data can be recovered.
5. **Recovery System:** Restores committed transactions when the database restarts.

### How a Write Operation Works

When a new record is inserted:

1. PyDB writes a START record to the WAL.
2. It saves the WAL to disk using `fsync()`.
3. The database updates its B-Tree pages in memory.
4. It writes a COMMIT record to the WAL.
5. It saves the commit record to disk.

This ensures that a transaction acknowledged as committed can be recovered after a crash.

### Checkpointing

A checkpoint saves the current database data to disk.

PyDB creates a new database file, writes all pages into it, and then replaces the old file. This helps prevent incomplete database files if the program crashes during a write.

After a successful checkpoint, the WAL is cleared.

### Crash Recovery

If the program crashes unexpectedly, PyDB reads the WAL when it starts again.

- Transactions with a COMMIT record are restored.
- Transactions without a COMMIT record are ignored.
- Replaying an already completed transaction does not create duplicate records.

This helps protect committed data even after an unexpected shutdown.

## Main Features

| Component | Description |
|---|---|
| Pager | Manages 8192-byte pages and disk operations. |
| B-Tree | Stores and searches records using integer keys. |
| Primary Index | Maps record IDs to complete records. |
| Secondary Index | Uses email hashes to find records faster. |
| WAL | Stores transaction information for recovery. |
| Recovery | Restores committed transactions after a crash. |
| Checkpoint | Saves database pages safely to disk. |

### Indexing

PyDB uses two B-Tree indexes:

- **Primary Index:** Stores the record ID and complete user information.
- **Secondary Index:** Stores a CRC32 hash of the email address and the corresponding record ID.

The secondary index helps find users by email without checking every record.

## Testing

PyDB includes 20 tests covering its main features.

Run the tests using:

```bash
pip install pytest
pytest
```

Some important tests include:

- Inserting hundreds of records and checking B-Tree operations.
- Testing duplicate keys and record replacement.
- Simulating unexpected crashes using `SIGKILL`.
- Checking whether committed records are recovered after restarting.
- Testing incomplete WAL records.
- Testing crashes during checkpoint operations.

These tests help verify that the database works correctly even when unexpected failures occur.

## Benchmarks

The following results were measured on an Apple M-series MacBook.

| Metric | Result |
|---|---:|
| Write Throughput | ~2,650 operations/sec |
| Indexed Read Latency | ~0.20 ms/query |
| Recovery Time | ~2.6 seconds for 10,000 transactions |
| Disk Usage | 5.72 MB |

Run the benchmark:

```bash
python3 benchmark.py
```

## Quick Start

PyDB requires Python 3.9 or newer. No additional libraries are needed to run the database.

### 1. Clone the Repository

```bash
git clone https://github.com/AnirudhChandan/PyDB.git
cd PyDB
```

### 2. Start the Database

```bash
python3 main.py
```

### 3. Insert and Search Records

```text
db > insert 1 anirudh anirudh@example.com
Executed.

db > where email=anirudh@example.com
Result: (1, 'anirudh', 'anirudh@example.com')

db > .exit
```

### Test Crash Recovery

Insert a few records and terminate the program unexpectedly instead of using `.exit`.

Start the database again. PyDB will read the WAL and restore committed records.

## Project Structure

```text
PyDB/
│
├── pydb/
│   ├── pager.py       # Disk pages and page cache
│   ├── btree.py       # B-Tree implementation
│   ├── wal.py         # Write-Ahead Log
│   ├── db.py          # Database operations and recovery
│   └── cli.py         # Command-line interface
│
├── tests/             # Automated tests
├── main.py            # Database entry point
└── benchmark.py       # Performance benchmarks
```

## Design Decisions

Some important decisions made while building PyDB:

- **Data Safety:** Uses `fsync()` to save transaction records before confirming a commit.
- **B-Tree Indexing:** Uses B-Trees to search records without scanning the entire database.
- **Separate Indexes:** Uses primary and secondary indexes for different types of searches.
- **Safe Checkpoints:** Creates a new file instead of modifying the existing database file directly.
- **Simple Implementation:** Uses Python's built-in modules without external database libraries.

## Limitations and Future Improvements

PyDB is a learning project, so it still has some limitations.

- The entire database is rewritten during checkpointing.
- The page cache does not currently remove old pages from memory.
- The WAL can grow until a checkpoint happens.
- CRC32 hash collisions can cause problems with email lookups.
- Internal B-Tree node splitting is not implemented.
- The database supports only single-process and single-threaded operations.
- It supports inserting and searching records but not updating or deleting them.
- It does not support full SQL queries.

Future improvements could include better memory management, collision handling, support for more B-Tree levels, and SQL query support.

## What I Learned

Building PyDB helped me understand:

- How databases store data on disk.
- How B-Trees make searching faster.
- How database indexes work.
- How Write-Ahead Logging protects committed transactions.
- How crash recovery works.
- How to test database reliability using simulated crashes.

Most importantly, I learned how the internal parts of a database work together to store and retrieve data safely.

## License

This project is licensed under the MIT License.
