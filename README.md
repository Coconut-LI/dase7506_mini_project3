# DASE7506 SQL repair submission v3

Official local result: 192/240. The report is in report/report.pdf.



Place the unmodified official package at /path/to/MP3_SQL_student_package. With Python 3.11 or 3.12 and sqlglot==27.29.0 installed, run these commands from the source ZIP root.

```bash
python scripts/run_experiments.py --package /path/to/MP3_SQL_student_package --split test --name reproduction
python scripts/run_experiments.py --package /path/to/MP3_SQL_student_package --name validation-repro
```

Repeat the validation command with --variant and one of the configuration names in the table, using a fresh --name for each run. Compare the predictions array in outputs/reproduction.json to outputs/test.json and the reproduced correct count with outputs/test-score.json. New timings change file-level hashes. Packaged outputs/test.json and outputs/test-score.json are the complete original official artifacts.
