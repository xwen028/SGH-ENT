# SGH ENT Nasopharyngoscopy Dataset v2.0
[![QC Validated](https://img.shields.io/badge/QC-validated-blue)]()
[![Cases](https://img.shields.io/badge/cases-74%20complete-orange)]()
[![Frames](https://img.shields.io/badge/frames-10%2C193%20QC--passed-blue)]()

## Overview

This dataset contains 10193 quality-controlled frames extracted from 74 flexible nasopharyngoscopy videos across 4 anatomical subsites with dual lighting conditions (white light and NBI). The dataset has been curated following a rigorous, validated pipeline with comprehensive quality control and complete audit trails at every stage.

**Dataset Revision:** v2.0
**Institution:** Singapore General Hospital ENT Department 
**Pipeline:** Single validated notebook execution

**Access to extracted frames:** [SharePoint Link]([extracted_frames v3](https://smu-my.sharepoint.com/:f:/g/personal/markwen_smu_edu_sg/IgAaWLqxFqxnRq2czaGdsJz7AaDzd93hc7DLydgI-O1UPXA?e=VUWViS))



## Dataset Statistics

| Metric                     | Value           |
| -------------------------- | --------------- |
| **Total QC-passed frames** | 10193           |
| **Complete cases**         | 74 / 87 (85.1%) |
| **QC pass rate**           | 84.3%           |
| **Mean frames per case**   | 137.7           |
| **Median frames per case** | 150             |

### Disease Distribution (Complete Cases)

| Label                  | Cases | Frames | Percentage |
| ---------------------- | ----- | ------ | ---------- |
| Normal (n)             | 46    | 5678   | 55.7%      |
| Cancer (c)             | 23    | 3797   | 37.3%      |
| Benign (b)             | 4     | 555    | 5.4%       |
| Post-radiotherapy (pt) | 1     | 163    | 1.6%       |

### Anatomical Distribution

| Subsite              | Frames | Percentage |
| -------------------- | ------ | ---------- |
| Post-nasal space     | 3266   | 32.0%      |
| Right anterior nasal | 2646   | 26.0%      |
| Left anterior nasal  | 2350   | 23.1%      |
| Pharynx & larynx     | 1931   | 18.9%      |

### Lighting Conditions

| Lighting         | Frames | Percentage |
| ---------------- | ------ | ---------- |
| White light      | 5722   | 56.1%      |
| Blue light (NBI) | 4471   | 43.9%      |

### Excluded Cases

| Status             | Cases          | Reason                                                       |
| ------------------ | -------------- | ------------------------------------------------------------ |
| Partial QC fail    | 8              | All frames failed QC (severe blur, Laplacian variance < 25)  |
| No annotations     | 5              | Zero annotated segments (deliberately not annotated by clinical team) |
| **Total excluded** | **13 (14.9%)** | -                                                            |



## Quick Start

### Load Primary Dataset

```python
import pandas as pd
from pathlib import Path

# Load QC-passed frames (main dataset file)
frames = pd.read_csv('data/catalogs/frames_catalog_qc_passed.csv')
print(f"Total frames: {len(frames)}")  # 10,193

# Filter by disease label
cancer_frames = frames[frames['label'] == 'c']
normal_frames = frames[frames['label'] == 'n']

# Filter by anatomical subsite
pharynx_frames = frames[frames['subsite'] == 'pharynx_larynx']

# Filter by lighting condition
nbi_frames = frames[frames['lighting'] == 'blue']
```

### Load Case-Level Summary

```python
# Load dataset manifest
manifest = pd.read_csv('reports/dataset_manifest.csv')

# Complete cases only
complete = manifest[manifest['status'] == 'complete']
print(f"Complete cases: {len(complete)}")  # 74

# Check frame counts per case
print(f"Mean frames/case: {complete['num_frames_qc_passed'].mean():.1f}")
```



## Repository Structure

```
MASTER_CURATION_v2/
├── README.md
├── SGH_ENT_MASTER_Dataset_Curation.ipynb  # Complete pipeline (single notebook)
│
├── data/
│   ├── extracted_frames/                  # Frame images organized by case
│   │   ├── [case_id]/                     # One folder per case (in OneDrive)
│   │   │   └── *.png                      # Frame images
│   │
│   ├── annotations/                       # Original annotations (frozen)
│   │   └── segment_audit_table.csv        # Parsing audit trail (960 records)
│   │
│   └── catalogs/                          # Frame metadata catalogs
│       ├── frames_catalog_all.csv         # All extracted frames (12088)
│       ├── frames_catalog_with_qc.csv     # Frames with QC metrics
│       └── frames_catalog_qc_passed.csv   # QC-passed frames (10193)
│
├── reports/
│   ├── validation/                        # Validation checkpoint results
│   │   ├── 01_video_availability.csv      # Video file locations (87 cases)
│   │   ├── 02_case_annotation_summary.csv # Annotation completeness per case
│   │   ├── 03_extraction_log.csv          # Frame extraction audit (806 segments)
│   │   ├── partial_qc_fail_analysis.csv   # Analysis of 8 excluded cases
│   │   └── no_annotations_analysis.json   # Analysis of 5 unannotated cases
│   │
│   ├── quality_control/                   # QC validation
│   │   ├── qc_distribution_plots.png      # Distribution plots
│   │   └── qc_summary.json                # QC performance statistics
│   │
│   ├── dataset_manifest.csv               # Master case-level summary (87 cases)
│   └── dataset_manifest_summary.json      # Dataset overview
│
├── manual_validation/                     # Excluded cases analysis
│   ├── [case_id]_partial_qc_fail/         # Sample frames for visual inspection
│   ├── NO_ANNOTATIONS_REVIEW_CHECKLIST.txt
│   └── MANUAL_VALIDATION_SUMMARY.txt
```



## Key Files Reference

### Primary Dataset Files

| File                                         | Description                                           | Records |
| -------------------------------------------- | ----------------------------------------------------- | ------- |
| `data/catalogs/frames_catalog_qc_passed.csv` | **Main dataset** - All QC-passed frames with metadata | 10193   |
| `reports/dataset_manifest.csv`               | Master case-level summary                             | 87      |
| `data/annotations/segment_audit_table.csv`   | Complete parsing audit trail                          | 960     |

### Validation Files

| File                                                | Description                                |
| --------------------------------------------------- | ------------------------------------------ |
| `reports/validation/01_video_availability.csv`      | Video file locations for all 87 cases      |
| `reports/validation/02_case_annotation_summary.csv` | Annotation completeness by case            |
| `reports/validation/03_extraction_log.csv`          | Frame extraction audit (100% success rate) |
| `reports/validation/partial_qc_fail_analysis.csv`   | Detailed metrics for 8 excluded cases      |
| `reports/validation/no_annotations_analysis.json`   | Analysis of 5 unannotated cases            |

### Quality Control Files

| File                                                | Description                                              |
| --------------------------------------------------- | -------------------------------------------------------- |
| `reports/quality_control/qc_summary.json`           | QC statistics: thresholds, pass rates, failure breakdown |
| `reports/quality_control/qc_distribution_plots.png` | 4-panel visualization with threshold justification       |



## Dataset Status Schema

This dataset uses a clear 5-state status schema:

| Status               | Description                                                  | Count |
| -------------------- | ------------------------------------------------------------ | ----- |
| **complete**         | Video found + annotations exist + frames extracted and QC-passed | 74    |
| **partial_qc_fail**  | Video + annotations exist but all frames failed QC           | 8     |
| **no_annotations**   | Video found but zero annotated segments                      | 5     |
| **missing_video**    | No video file found                                          | 0     |
| **extraction_error** | Technical failure                                            | 0     |



## Validation

This dataset has undergone rigorous validation at 5 checkpoints:

### Checkpoint 1: Video Availability

- All 87 cases have video availability status
- All video paths verified to exist on filesystem
- 100% video recovery rate (no missing videos)

### Checkpoint 2: Annotation Parsing

- 806/960 segment records successfully parsed (84.0%)
- All successful segments have valid timestamps
- Multiple time ranges per cell correctly handled

### Checkpoint 3: Frame Extraction

- 806 segments processed with 100% success rate
- 12088 frames extracted (15 frames per segment)
- Zero extraction failures

### Checkpoint 4: Quality Control

- All 12088 frames have QC metrics
- All QC-passed frames meet quality thresholds
- QC-passed catalog contains exactly 10193 frames

### Checkpoint 5: Dataset Manifest

- All 87 cases present in manifest
- Status labels consistent with schema
- Frame counts match across all files (100% consistency)
- Labels consistent across all files
- Video paths verified for all cases



## Extraction Methodology

### Fixed Uniform Sampling

**Strategy:** Exactly 15 uniformly-spaced frames per annotated segment

**Rationale:**

- Preserves temporal dynamics within clinical observations
- Equal representation across segments regardless of duration
- Minimal deviation from observed distribution (median 14 → 15 frames/segment)
- Balances dataset size with information content

### Quality Control Pipeline

#### 1. Automated QC (Laplacian Variance Threshold = 25)

**Thresholds:**

- Minimum mean intensity: 20 (filters near-black frames)
- Minimum Laplacian variance: 25 (filters severely blurred frames)
- Maximum mean intensity: 250 (filters over-exposed frames)

**Results:**

- 84.3% pass rate (10193/12088 frames)
- Filters bottom 15.7% of quality distribution

**Threshold Justification:**

- Threshold 25 = 10th percentile of Laplacian variance distribution
- Preserves pathological tissue characteristics:
  - Normal median: varies by case
  - Cancer median: naturally lower sharpness (preserved)
  - Benign: 100% pass rate
  - Post-radiotherapy: 98.8% pass rate

#### 2. Excluded Cases Analysis

**Partial QC Fail (8 cases):**

- All cases have average Laplacian variance 9.83-16.50 (well below threshold 25)
- Even maximum values per case (16.59-22.14) fail to reach threshold
- Cases: c-AI016, c-AI020, c-AI021, n-AI004, n-AI005, n-AI006, n-AI007, n-AI018
- **Conclusion:** Videos are objectively too blurry for analysis

**No Annotations (5 cases):**

- All annotation cells explicitly marked "nil" or left empty (NaN)
- Cases: b-AI079, b-AI083, b-AI084, b-AI085, pt-AI019
- **Conclusion:** Clinical team deliberately chose not to annotate these cases

Both exclusion categories are documented with evidence in `manual_validation/` directory.



## Usage Recommendations

### For Model Training

**Use QC-passed frames:** `data/catalogs/frames_catalog_qc_passed.csv` (10193 frames)

**Complete pipeline:** `SGH_ENT_MASTER_Dataset_Curation.ipynb`

All files generated in single notebook execution with:

- Section 0: Configuration and status schema.
- Section 1: Video availability (exhaustive search, 100% found).
- Section 2: Annotation parsing (960 segments, 84% success).
- Section 3: Frame extraction (12088 frames, 100% success).
- Section 4: Quality control (10193 passed, 84.3% rate).
- Section 5: Dataset manifest (87 cases, fully validated).

Each section includes validation checkpoints with automated assertions.



## Changelog

### v2.0

- Complete re-curation from scratch using validated pipeline.
- All inconsistencies resolved with comprehensive validation.
- Clear 5-state status schema implemented.
- Excluded cases documented with evidence.
- Final dataset: 74 complete cases, 10193 QC-passed frames.
- Pipeline: Single reproducible notebook with 5 validation checkpoints.



## Citation

```
SGH ENT Flexible Nasopharyngoscopy Dataset v2.0
Singapore General Hospital ENT Department
```

---

**Repository:** MASTER_CURATION_v2/

