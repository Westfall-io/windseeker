# Windseeker — Code Overview (for Git)

This document describes the purpose and high-level flow of the Windseeker
source code. It is intended as a short guide for maintainers browsing the
repository in Git.

High-level pipeline

- scan -> graph -> validate -> outputs -> execute -> extract

1. scan

- `windseeker.scan.scan_folder(folder)` recursively finds `.sysml` files under
  `folder`, strips line comments, and extracts only *top-level* package
  declarations. Returns a mapping: `package_name -> full package text`.

2. graph

- `windseeker.graph.build_import_graph_from_package_text(package_text)` builds a
  directed graph (package -> imported_package) where edges represent imports.
- Helpers include cycle detection (`assert_acyclic_or_raise`), a topological
  sort (`topological_packages`), and unresolved-import reporting.

3. validate

- `windseeker.pipeline` uses the graph helpers to enforce no cycles and
  optionally enforce strict missing-import behavior. Missing imports are
  recorded but not treated as fatal by default (SysML standard libs may be
  absent).

4. outputs

- The pipeline writes a concatenated SysML file with packages ordered by
  dependency (deps-first). It also writes a Jupyter notebook where each
  top-level package is a `code` cell and each `view` is emitted as a
  `%view`-prefixed code cell (with a preceding markdown title).
- Notebook creation: `windseeker.notebook.build.write_notebook_in_dependency_order`
- Graph visualization: `windseeker.visualize.visualize_graph_to_file`

5. execute

- Notebook execution is attempted (prefers `nbclient`, falls back to
  `jupyter nbconvert`). Execution issues are collected and classified as
  fatal (package/model failures) vs view-related render failures.
- Execution helpers: `windseeker.notebook.execute.execute_and_fail_on_notebook_errors`

6. extract

- After execution, view outputs are extracted from notebook cell outputs. The
  extractor attempts to find `image/svg+xml`, `image/png` (base64), or
  `text/plain` containing SVG. Extracted SVGs are saved and optionally
  rendered to PNG/JPG.
- Extraction helpers: `windseeker.views.extract.extract_view_images_from_executed_notebook`
- Rendering helpers: `windseeker.views.render.svg_to_png`, `png_to_jpg`.

CLI

- `windseeker.cli` provides a `typer`-based CLI with two commands:
  - `run`: execute the full pipeline (many options control outputs/strictness)
  - `order`: print the topological package order

Notes for contributors

- The code attempts to be defensive: nested package declarations are kept
  inside the top-level package text, imports are normalized to top-level
  names, and view extraction tolerates several output formats.
- When adding tests, prefer small end-to-end fixtures under `tests/` that
  mirror the simple `.sysml` examples already present.

If you want, I can also generate a richer developer README with example
commands and a short contributor checklist.
