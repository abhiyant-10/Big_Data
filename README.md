# Graded Assignment 1 � Global Telemetry Platform

## Setup

```bash
pip install -r requirements.txt
```

Java 17+ is required for PySpark. Set `JAVA_HOME` to your JDK install path if Spark cannot find Java.

## Run

```bash
# 1. Generate sample telemetry data
python scripts/generate_sample_data.py

# 2. Run the PySpark pipeline
python src/telemetry_pipeline.py

# 3. Generate the Word report
python scripts/generate_report.py
```

On Windows, the pipeline uses `localCheckpoint()` instead of `checkpoint()` so it runs without a Hadoop/HDFS setup. On a cluster, swap to `checkpoint()` with an HDFS or S3 path.

## Deliverables

- `ASSIGNMENT_REPORT.docx` � written answers (Parts 1, 2, 3 explanations, Part 4)
- `src/telemetry_pipeline.py` � PySpark implementation (Part 3)
- `data/telemetry_batch.csv` � generated input dataset
