# GTEx CRA XWAS on ACCRE

Use this guide from the CRA checkout for model training, database construction and S-PrediXcan. These are commands for a new run. No job IDs or completion records were available.

| Analysis | Input | Model prefix |
|---|---|---|
| TWAS | Expression residuals | CRC_GTEx_Expr |
| APAWAS | APA event residuals | CRC_GTEx_APA |
| ASWAS | Splicing residuals | CRC_GTEx_Splice |
| PWAS | N107 observed protein matrix and combined covariate/PEER design | CRC_GTEx_Protein |

The CRC prefixes identify the models. The YAML selects CRA EUR and cross-ancestry (ALL) GWAS inputs.

## 1. Prepare the session

Repeat this block in each new shell, including the compute session for stages 3 and 4.

```bash
cd /data/l2_bioinfo1/liq17/CRA_proteins_2026/src/M2_BulkTranscriptomics/03_moleculars_associaitons_stidues || exit 1
module load r/4.5.0
CFG=../../config/config_cra_gtex.yaml
analyses=(TWAS APAWAS ASWAS PWAS)
```

On first use of a fresh project copy, restore the R environment on a compute node. Skip setup when the project library is already installed. The local `.Rprofile` activates renv on subsequent Rscript calls.

```bash
Rscript setup_renv.R
```

The runner needs Python with PyYAML. It searches the stage 02 virtual environment, python3 and python. Set `PYTHON_BIN` if needed.

## 2. Check genotypes and stage 2 inputs

Use existing chromosome 1â€“22 `.traw` files. The current YAML supplies genotype templates without a PLINK source prefix. If exports are missing, prepare them upstream. Stage 1 of the runner supports PWAS only and requires a configured PLINK prefix.

**Check PWAS before submission.** The current `PWAS.genotype.traw_template` points to GTEx v8 RNA genotypes. The separate `Protein_QTLs` block points to v9 N107 and does not override PWAS training. Confirm the intended panel and donor overlap with the N107 phenotype and design. The configured minimum is 100 matched donors.

On a compute node, check the model input paths for every configured chromosome. Dry runs do not fit models or verify donor overlap.

```bash
(
    set -e
    for analysis in "${analyses[@]}"; do
        bash run_xwas.sh "$CFG" --analysis "$analysis" --from 2 --to 2 --dry-run
    done
)
```

## 3. Submit chromosome arrays

On the login node, preview the SLURM commands. The runner uses account `l2_bioinfo1`. Each submission creates one array with a task per configured chromosome.

```bash
for analysis in "${analyses[@]}"; do
    bash run_xwas.sh "$CFG" --analysis "$analysis" --submit --dry-run || break
done
```

Submit the RNA analyses after their input checks pass.

```bash
bash run_xwas.sh "$CFG" --analysis TWAS --submit &&
bash run_xwas.sh "$CFG" --analysis APAWAS --submit &&
bash run_xwas.sh "$CFG" --analysis ASWAS --submit
```

Submit PWAS separately after confirming the protein inputs. The runner selects `2_xwas_models_covar.R` for PWAS and `2_xwas_models.R` for the three RNA analyses.

```bash
bash run_xwas.sh "$CFG" --analysis PWAS --submit
```

Save the array IDs printed by sbatch. To retry one failed task, add `--chrom 22` to the corresponding submission command, replacing 22 with the failed chromosome.

## 4. Verify completion

```bash
squeue -u "$USER"
read -rp "Enter one array job ID: " job_id
sacct -j "$job_id" --format=JobID,State,ExitCode,Elapsed,MaxRSS
```

Check each array. Inspect `logs/<analysis>_config_cra_gtex_<arrayID>_<chrom>.out` and the corresponding `.err`. Confirm all chromosomes completed and produced model summaries, weights and covariances before building each database.

## 5. Check readiness and submit stages 3 and 4

On the login node, activate the MetaXcan environment and repeat section 1 if needed. The checker uses Python 3.7+ with PyYAML. S-PrediXcan uses the YAML's `python` interpreter, which needs the MetaXcan dependencies. Put `--postprocess` immediately after the YAML path. Without it, `--submit` starts model training.

### Preview all four analyses

```bash
command -v python
bash run_xwas.sh "$CFG" --postprocess
```

The preview submits nothing. For each configured chromosome it checks the latest array log by job ID, the trainer's completion marker, nonempty summaries, weights and covariances, and the summary row count against the log. Covariate-adjusted PWAS also requires the correct trainer and chromosome, a positive fitted count and zero failures. Review RNA feature failures in the logs separately. Use `--logs DIR` for a different stage 2 log directory.

An existing association CSV for any configured GWAS puts that analysis on HOLD. Review existing results before rebuilding. Confirm the models came from the intended inputs, since the checks cannot establish that from filenames alone.

### Submit ready analyses

```bash
bash run_xwas.sh "$CFG" --postprocess --submit
```

Each READY analysis gets one SLURM job under account `l2_bioinfo1` to build the database and then run S-PrediXcan. Logs go to `logs/%x_%j.out` and `logs/%x_%j.err`. A HOLD skips that analysis and returns a nonzero status even if other jobs were submitted. Check job IDs before retrying to avoid duplicate submissions.

To target specific analyses instead, use the following example. Change the names to the analyses you want to run.

```bash
bash run_xwas.sh "$CFG" --postprocess --analysis TWAS APAWAS
bash run_xwas.sh "$CFG" --postprocess --analysis TWAS APAWAS --submit
```

For a stage 4 retry with an existing database, run on a compute node. This direct command bypasses the submission checks. The YAML enables `skip_existing`.

```bash
bash run_xwas.sh "$CFG" --analysis TWAS --from 4 --to 4
```

Stage 3 uses `3_xwas_db.R` to build the model database. Stage 4 uses `4_spredixcan_xwas.sh` for association testing. Both stage 2 trainers and stage 3 load `xwas_funcs.R` from this directory.

## 6. Locate outputs

Paths below are relative to the CRA project root. Replace `<analysis>` and `<prefix>` using the table above.

- Models and database files are under `data/TWAS_PWAS/BULK_models/<analysis>/GTEx/`. Check `<prefix>.db` and `<prefix>_cov.txt`.
- Association files are under `TWAS_PWAS/BULK_models/<analysis>/asso_res/`. Check `<prefix>.EUR.<analysis>.csv` and `<prefix>.ALL.<analysis>.csv` plus the logs in that directory.

The two output roots differ in the current YAML. The optional `5_xwas_cross_cohort_meta.R` runs separately and currently reads PWAS results only.
