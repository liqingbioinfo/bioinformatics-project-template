# Analytical workflows

Add a Nextflow, Snakemake or other workflow appropriate to the project. No analysis pipeline is implemented in this template.

For each stage, document:

| Stage | Inputs | Method/tool and version | Parameters | Outputs | QC acceptance criteria |
| --- | --- | --- | --- | --- | --- |
| TBD | TBD | TBD | TBD | TBD | TBD |

Keep parameters in configuration files and reusable code under `src/`. Resolve input paths explicitly rather than relying on an undocumented working directory. Record commands, tool versions, reference checksums and random seeds with each run.

Provide the exact commands for a small synthetic smoke test and a full run, expected runtimes, CPU/memory/storage requirements, restart behavior and failure handling. Add those verified commands to the root README once implemented.
