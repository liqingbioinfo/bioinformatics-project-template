# Project overview and template setup

## Create the template on GitHub

1. Review and commit this scaffold, then push it to the intended GitHub repository.
2. In repository Settings > General, enable **Template repository**.
3. For each new project, select **Use this template > Create a new repository** and then clone the new repository.

Creating a project from the template starts an independent repository. Future edits to the template do not automatically update derived projects.

If GitHub CLI is installed and authenticated, the equivalent creation command is:

```powershell
gh repo create liqingbioinfo/NEW_PROJECT --template liqingbioinfo/bioinformatics-project-template --private --clone
```

Replace `NEW_PROJECT` with the intended name. The template must already exist on GitHub and have its template setting enabled.

## Project intake

Complete these fields before implementation. Use `TBD` for unresolved items; never invent scientific or administrative details.

- Project title and ID: TBD
- Scientific background and knowledge gap: TBD
- Research questions and hypotheses: TBD
- Lead, analyst, collaborators, institution and contact: TBD
- Analysis type (e.g., pQTL, single-cell, spatial omics): TBD
- Input datasets, formats, sample counts and access locations: TBD
- Organism, reference genome and annotation versions: TBD
- Study design, covariates, contrasts and confounders: TBD
- Required methods, QC criteria and statistical plan: TBD
- Expected deliverables and acceptance criteria: TBD
- Timeline, milestones and responsibilities: TBD
- Computing environment and resource limits: TBD
- Data access, ethics, sharing and retention requirements: TBD

## Initialize the project

- Populate all 14 sections of the root README.
- Complete the other documents in `docs/` and the example configuration.
- Tailor environment dependencies to the actual methods and record tested versions.
- Add analytical code, a workflow and meaningful synthetic tests.
- Update `CITATION.cff`, environment name and changelog for the new project.
- Review whether the inherited MIT license is appropriate for the project's code. The code license does not grant rights to research datasets or third-party materials.

## Working with Codex

After filling in the intake above, use a prompt such as:

> Read README.md, docs/ and config/config.example.yaml. Identify unresolved details that affect the scientific analysis. Implement the agreed workflow with modular code, configuration, reproducible dependencies and small synthetic tests. Update methods and usage documentation to match the implemented behavior. Report what was tested and what requires real data or human review. Do not invent results, approvals, dataset details or validation claims.

## Completion and handover

- [ ] Scientific objectives and acceptance criteria are defined.
- [ ] Inputs, references, methods and QC thresholds are documented.
- [ ] Installation and usage commands work in the documented environment.
- [ ] Tests and an end-to-end smoke run pass on synthetic or permitted data.
- [ ] Actual analysis outputs and limitations have been reviewed.
- [ ] Methods and analysis log match the final implementation.
- [ ] Citation, license, contacts and release information are correct.
- [ ] Staged files have been reviewed for research data, credentials and unintended outputs.

A scaffold alone is not a completed or scientifically validated analysis repository.
