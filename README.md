# Repolex Knowledge Graph of Tina-1300/crate

RDF knowledge graph data for [Tina-1300/crate](https://github.com/Tina-1300/crate), parsed by [repolex](https://repolex.ai).

> **Note**: This data is experimental and subject to change without notice.

## How to use this data

The easiest way to get started is to install the [lexq](https://github.com/repolex-ai/lexq) query tool using [uv](https://docs.astral.sh/uv/getting-started/installation/).

If you have uv installed, just copy/paste this into your terminal:

```bash
uv tool install git+https://github.com/repolex-ai/lexq
```

This installs lexq onto your system, in your user context. Verify the install:

```bash
lexq --help
```

**lexq is designed to be used primarily by LLMs in a terminal.** Start up your favorite LLM and ask it to use the lexq tool. It's that easy!

To load this repo's data:

```bash
lexq download Tina-1300/crate
```

This will automatically download essential data files from the last parsed commit. Consult `lexq --moreinfo` for other options, including downloading multiple commits, blobs, etc.

## Data structure

All data is stored as gzip-compressed [N-Quads](https://www.w3.org/TR/n-quads/) (`.nq.gz`), a standard RDF format that can be loaded into any triplestore or graph database.

```
.
├── aggregate
│   ├── ast
│   │   └── 103dcb917d8c1814e8a1dbf1d08ad2ea92b08aee
│   │       └── chunk-001.nq.gz
│   ├── lsp
│   │   └── 103dcb917d8c1814e8a1dbf1d08ad2ea92b08aee.nq.gz
│   └── repolex
│       └── 103dcb917d8c1814e8a1dbf1d08ad2ea92b08aee
│           └── chunk-001.nq.gz
├── blob
│   ├── 115021c0d76fc10a1d9193795cf1ff93d5c1e994.nq.gz
│   ├── 15ff852b8ed4a942c1f449bf98b59f5be744be36.nq.gz
│   ├── 16a9bc7df1150f8bdba38aaf2556b3d3c1e018e7.nq.gz
│   ├── 1b5f093105ab6485b3542c5b19a2d95efc6e09b0.nq.gz
│   ├── 21190da42c2dc353751010a47e51b2d9965f410e.nq.gz
│   ├── 2f5ba8719d3ffcc639a3654abf5caf3c5f391e19.nq.gz
│   ├── 68122895b82218e90c761b89a214658405fe8b2d.nq.gz
│   ├── 6cdff36ed5956b7bad1697d5592b380673090f37.nq.gz
│   ├── b38e70cb209f293c9f9988fcc2c699699eb1d7a2.nq.gz
│   ├── c6ad7872b4ec4884c7ee2dde5458824fb6c21832.nq.gz
│   └── ea8c4bf7f35f6f77f75d92ad8ce8349f6e81ddba.nq.gz
├── branch
│   └── branch.nq.gz
├── commit
│   └── commit.nq.gz
├── dep
│   └── 103dcb917d8c1814e8a1dbf1d08ad2ea92b08aee.nq.gz
├── filetree
│   └── 103dcb917d8c1814e8a1dbf1d08ad2ea92b08aee.nq.gz
└── tag
    └── tag.nq.gz

13 directories, 19 files
```

| Directory | What it contains |
|-----------|-----------------|
| `blob/` | Per-file AST graphs, content-addressed by git blob SHA. Each file in the source repo gets its own graph. |
| `aggregate/ast/` | Combined AST graph per parsed commit. Merges all blob graphs for a snapshot of the entire codebase at that point. |
| `aggregate/lsp/` | Language Server Protocol enrichment: resolved symbols, definitions, references, and type information. |
| `aggregate/dataflow/` | Interprocedural data flow edges between functions and modules. |
| `aggregate/repolex/` | Combined graph (AST + LSP + dataflow) per commit. |
| `commit/` | Git commit metadata (author, date, message, parent links). |
| `branch/` | Branch metadata. |
| `tag/` | Tag metadata. |
| `filetree/` | File tree snapshots per commit (which files existed and their blob SHAs). |

## Source repository

[Tina-1300/crate](https://github.com/Tina-1300/crate)

---
*Parsed on 2026-04-13 by [repolex](https://repolex.ai)*
