# Security Policy

## Supported Versions

Security fixes are maintained on the `main` branch of `Ethan-da-Tech-Wizard/DSCE`.

| Version / Branch | Supported |
| ---------------- | --------- |
| `main`           | Yes       |
| Older commits    | No        |

## Trust Model

DSCE is a local-first Rust and Python symbolic reasoning engine and desktop tooling suite:

- **Local execution:** Core engine logic, SQLite vial storage, and GUI demos run locally under the invoking user's privileges.
- **Untrusted inputs:** User-typed calculator expressions, stored SQLite rule expressions (`compute_body`), and downloaded external archives (such as GeoNames datasets) are treated as untrusted data and must never be executed as arbitrary code or extracted without strict path controls.

## Security Policies

### Safe Expression Evaluation (No Raw `eval`)

- Raw Python `eval()` and `exec()` on untrusted or stored text are prohibited across the codebase (including `dsce/`, `scripts/`, and `scratch/`).
- Arithmetic and rule expressions must be parsed with `ast.parse(..., mode="eval")` and evaluated via a strict AST node allow-list (numeric literals, unary/binary arithmetic operators with exponent bounds, and explicitly allow-listed math functions—never `__import__`, attribute access, arbitrary subscripts, or arbitrary callables).

### Safe Archive Extraction (Zip Slip Prevention)

- `zipfile.ZipFile.extractall()` on untrusted or remotely downloaded archives is prohibited.
- Archive ingestion scripts (such as `scripts/seed_geonames.py`) must stream only explicitly named expected members via `zip_ref.open("<expected_file>")` directly to a fixed local `Path(...)` destination, preventing directory traversal (`../`) and symlink/path-escape attacks.

## Reporting a Vulnerability

Please report security vulnerabilities privately via GitHub Private Vulnerability Reporting:

- **Private Advisory:** <https://github.com/Ethan-da-Tech-Wizard/DSCE/security/advisories/new>

Please do not open public GitHub issues for undisclosed security vulnerabilities. Include a clear description of the issue, affected files, and minimal reproduction steps.
