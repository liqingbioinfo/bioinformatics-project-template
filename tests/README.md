# Tests

No analysis tests are implemented yet. Add tests when project code and scientific requirements are defined.

Cover input validation, important transformations, expected outputs on small synthetic examples, meaningful edge cases and a workflow smoke run. Document the exact test commands and expected outcomes after implementation.

Put only small, entirely artificial fixtures in `tests/fixtures/synthetic/`. This path is explicitly allowed by `.gitignore`, including formats such as BED and VCF that are ignored elsewhere. Never copy real participant data into fixtures.

Do not claim tests or scientific validation passed until the relevant checks have actually run. Record analytical validation in `docs/quality_control.md`.
