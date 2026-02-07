# Technical Architecture

This document provides a detailed overview of the internal architecture of FileMind.

## System Diagram

The system consists of a File Ingestion Pipeline that feeds a dual-layer Index, which is then queried by the Search & Decision Engine.

```
+----------------+
| User Directory |
+----------------+
       |
       v
+--------------------------------+
|    File Ingestion Pipeline     |
|  (Triggered by 'scan' cmd)   |
+--------------------------------+
| 1. Filter supported files      |
| 2. Generate Content Hash       |-----> [Exact Duplicate Check]
| 3. Extract & Chunk Text        |
| 4. Generate Embedding per Chunk|
+--------------------------------+
       |                     |
       v                     v
+----------------+       +-----------------+
|  Metadata Index  |       |  Vector Index   |
|    (SQLite)    |       |     (FAISS)     |
+----------------+       +-----------------+
       ^                     ^
       |                     |
+--------------------------------+
|   Search & Decision Engine     |
| (Triggered by 'search' cmd)  |
+--------------------------------+
| 1. Keyword Search (FTS5)       |
| 2. Semantic Search (FAISS)     |
| 3. Map Chunks to Files & Rank  |
+--------------------------------+
       |
       v
+--------------+
| CLI Output   |
+--------------+
```

## Core Components

The application is built from several key modules located in the `src/filemind/` directory.

- **`cli.py`**: The main entrypoint for the command-line interface, built using Typer. It orchestrates the other modules to execute commands like `init`, `scan`, and `search`.

- **`config.py`**: Defines and manages the application's configuration, such as the data directory path (`~/.filemind/` or equivalent), database path, and model paths.

- **`hasher.py`**: Responsible for generating a SHA-256 hash of a file's content. This is used for exact duplicate detection. It reads files in chunks to handle large files efficiently.

- **`extractor.py`**: Contains the logic for extracting raw text from different file types (`.pdf`, `.docx`, `.txt`). It also includes the `chunk_text` function, which splits the extracted text into smaller, overlapping chunks suitable for the embedding model.

- **`embedder.py`**: A singleton module that manages the AI model (`BAAI/bge-small-en-v1.5`). It loads the model into ONNX Runtime and provides a function to convert text chunks into vector embeddings. It also handles the required L2-normalization of the vectors.

- **`database.py`**: Manages the SQLite database connection and handles the initial creation of the database schema (the `files`, `chunks`, and `chunks_fts` tables).

- **`repository.py`**: Acts as the data access layer. It contains all the SQL logic for interacting with the database, such as adding and querying files and chunks. This isolates the SQL queries from the main application logic.

- **`vector_store.py`**: A singleton module that manages the FAISS vector index. It handles creating, loading, saving, and searching the index file (`filemind.index`). It uses an `IndexFlatIP` index, which provides exact nearest-neighbor search.

## Data Schema

The metadata is stored in a SQLite database with the following schema:

#### `files` table:
*   `id` (INTEGER, PRIMARY KEY)
*   `file_path` (TEXT, UNIQUE)
*   `file_hash` (TEXT)
*   `file_size` (INTEGER)
*   `last_modified_time` (INTEGER)
*   `indexed_at` (INTEGER)

#### `chunks` table:
*   `id` (INTEGER, PRIMARY KEY)
*   `file_id` (INTEGER, FOREIGN KEY to `files.id`)
*   `chunk_index` (INTEGER)
*   `content` (TEXT)

#### `chunks_fts` table (Virtual FTS5 Table):
*   `rowid` (links to `chunks.id`)
*   `content` (TEXT)

The vector embeddings themselves are stored in the binary `filemind.index` FAISS file. The position (ID) of a vector in the FAISS index corresponds to the `id` of a row in the `chunks` table, creating the link between a vector and its content.
