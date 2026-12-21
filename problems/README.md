# nerjik Problem Bank (`content/problems/`)

Store portable mathematical problems as `.json` files anywhere inside this directory (organized by area/topic however you prefer, e.g. `linear-algebra/inner-product-spaces.json`).

Files starting with `_` or `.` are ignored. You can move this entire folder to a separate Git repository at any time and point the backend at it with `PROBLEMS_DIR=/path/to/repo`.

## Portable JSON Format

Each `.json` file may contain a JSON array of problem objects (or `{ "problems": [...] }`):

```json
[
  {
    "key": "la-ips-cauchy-schwarz",
    "area": "linear-algebra",
    "topic": "inner-product-spaces",
    "subtopic": "inner-products",
    "title": "Cauchy–Schwarz Equality Case",
    "difficulty": "Easy",
    "problem_type": "Proof",
    "source": "Axler, Linear Algebra Done Right, Ch. 6",
    "statement": "Let $V$ be an inner product space over $\\mathbb{R}$ or $\\mathbb{C}$...",
    "hints": "Expand $\\|u - \\lambda v\\|^2 \\ge 0$ for an appropriate scalar $\\lambda$.",
    "solution": "Equality holds if and only if $u$ and $v$ are linearly dependent...",
    "quiz_prompt": "When does equality hold in $|\\langle u, v \\rangle| \\le \\|u\\|\\|v\\|$?",
    "quiz_options": [
      "$u$ and $v$ are linearly dependent",
      "$u$ and $v$ are orthogonal",
      "$\\|u\\| = \\|v\\|$",
      "$\\langle u, v \\rangle \\in \\mathbb{R}$"
    ],
    "quiz_correct_index": 0,
    "prerequisites": [],
    "archived": false
  }
]
```

### Fields
- `key` *(required, unique)*: Stable ID used to match and update problems across syncs without touching user submissions or streaks.
- `area` *(required)*: Graph node slug (e.g. `linear-algebra`, `real-analysis`, `group-theory`).
- `topic` *(optional)*: Topic slug or title inside that area (e.g. `inner-product-spaces`; auto-created if new).
- `subtopic` *(optional, requires `topic`)*: Fine-grained subtopic slug or title under `topic` (e.g. `gram-schmidt-algorithm`, `projections`; auto-created if new).
- `difficulty`: `Easy` | `Intermediate` | `Advanced` | `Epic`.
- `problem_type` *(optional, default `Proof`)*: `Proof` (theorem, lemma, corollary, or proof-based) | `Calculation` (explicit computation, evaluation, or concrete problem-solving).
- `prerequisites` *(optional, default `[]`)*: Ordered list of problem `key` strings that should be solved before this problem (shown in the **Prerequisites** section on the problem page and validated during sync).
- `archived` *(optional, default `false`)*: Set to `true` to hide a problem from public lists and daily rotation while preserving past user solve history.

## Commands

```bash
make validate-problems   # dry-run validate all JSON files
make sync-problems       # upsert into DB (never deletes missing files)
cd backend && uv run --no-sync python -m app.sync_problems --prune  # explicit prune
```

## License

All problems in `nerjik-problems` (`https://github.com/nkorgik/nerjik-problems`) are licensed under **[CC BY-NC-SA 4.0](../LICENSE)** (Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International).
