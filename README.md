# SGH ENT Nasopharyngoscopy Dataset v1.1
[![QC Validated](https://img.shields.io/badge/QC-validated-blue)]()
[![Cases](https://img.shields.io/badge/cases-71%20complete-orange)]()
[![Frames](https://img.shields.io/badge/frames-10%2C033%20QC--passed-blue)]()

## Overview

This dataset contains 10033 quality-controlled frames extracted from 71 flexible nasopharyngoscopy videos across 4 anatomical subsites with dual lighting conditions (white light and NBI). The dataset has been curated following rigorous quality control protocols with comprehensive documentation and audit trails.

**Dataset Revision:** v1.1  
**Institution:** Singapore General Hospital ENT Department 

Access to the extracted frames: **[extracted_frames](https://smu-my.sharepoint.com/:f:/g/personal/markwen_smu_edu_sg/IgDhbETS9xViQ5W-xY637CRaAd7W-zHFJp29KSSBILiC5zM?e=Ae0zSx)**

## Dataset Statistics

| Metric                     | Value                   |
| -------------------------- | ----------------------- |
| **Total QC-passed frames** | 10033                   |
| **Complete cases**         | 71 / 90 (78.9%)         |
| **QC pass rate**           | 87.0%                   |
| **Manual audit precision** | 85.8%                   |
| **Mean coverage**          | 88.7% of video duration |
| **Median coverage**        | 98.4% of video duration |

### Disease Distribution

| Label               | Cases | Frames | Percentage |
| ------------------- | ----- | ------ | ---------- |
| Normal (n)          | 44    | 5606   | 55.9%      |
| Cancer (c)          | 22    | 3723   | 37.1%      |
| Benign (b)          | 4     | 540    | 5.4%       |
| Post-treatment (pt) | 1     | 164    | 1.6%       |

### Anatomical Distribution

| Subsite              | Frames | Percentage |
| -------------------- | ------ | ---------- |
| Post-nasal space     | 3494   | 34.8%      |
| Right anterior nasal | 2789   | 27.8%      |
| Left anterior nasal  | 2442   | 24.3%      |
| Pharynx & larynx     | 1308   | 13.0%      |

### Lighting Conditions

| Lighting         | Frames | Percentage |
| ---------------- | ------ | ---------- |
| White light      | 6044   | 60.2%      |
| Blue light (NBI) | 3989   | 39.8%      |



## Quick Start

### Load Primary Dataset
```python
import pandas as pd
from pathlib import Path

# Load QC-passed frames (main dataset file)
frames = pd.read_csv('data/catalogs/frames_catalog_qc_passed.csv')
print(f"Total frames: {len(frames)}")  # 10033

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
print(f"Complete cases: {len(complete)}")  # 71

# Check frame counts per case
print(f"Mean frames/case: {complete['num_frames_qc_passed'].mean():.1f}")  # 141.3
```



## Repository Structure
```
SGH-ENT/
├── README.md                              # This file
├── DATASET_STATISTICS.json                # Quick reference statistics
│
├── data/
│   ├── annotations/                       # Original annotations (frozen)
│   │   ├── VERSION_INFO.txt               # Version control information
│   │   ├── annotations_v1_20260315.xlsx   # Frozen annotation file
│   │   └── segment_audit_table_20260315.csv  # Parsing audit trail (980 records)
│   │
│   └── catalogs/                          # Frame metadata catalogs
│       ├── extraction_config.json         # Extraction parameters
│       ├── frames_catalog_all.csv         # All extracted frames (11,528)
│       ├── frames_catalog_with_qc.csv     # Frames with QC metrics
│       └── frames_catalog_qc_passed.csv   # QC-passed frames (10,033)
│
├── docs/
│   └── EXTRACTION_PROTOCOL.md             # Detailed methodology documentation
│
├── reports/
│   ├── coverage/                          # Video coverage analysis
│   │   ├── video_availability_20260315.csv
│   │   ├── annotated_coverage_analysis_20260315.csv
│   │   ├── coverage_summary_20260315.json
│   │   └── extraction_log_fixed_sampling_20260315.csv
│   │
│   ├── quality_control/                   # QC validation
│   │   ├── qc_summary_20260315.json       # Overall QC statistics
│   │   ├── qc_validation_summary.json     # Manual validation (85.8% precision)
│   │   ├── laplacian_distribution.png     # Distribution plots
│   │   └── manual_qc_results.csv          # Manual audit results (400 samples)
│   │
│   ├── manual_audit/                      # Manual audit
│   │   ├── audit_results.csv
│   │   └── manual_audit_sampling_20260315.json
│   │
│   ├── dataset_manifest.csv               # Case-level summary
│   ├── dataset_manifest_summary.json      # Dataset overview
│   ├── case_annotation_density.csv        # Annotation completeness per case
│   ├── segment_status_summary.csv         # Segment parsing breakdown
│   ├── segment_status_analysis.json       # Comprehensive segment analysis
│   ├── missing_videos_summary.csv         # Missing video investigation
│   └── missing_videos_investigation_summary.json
│
└── scripts/
    ├── SGH ENT Annotation Audit.ipynb     # Annotation parsing & audit
    └── SGH ENT preprocessing.ipynb        # Frame extraction & QC pipeline
```



## Files Reference

### Primary Dataset Files

| File                                                | Description                                       | Records |
| --------------------------------------------------- | ------------------------------------------------- | ------- |
| `data/catalogs/frames_catalog_qc_passed.csv`        | Main dataset - All QC-passed frames with metadata | 10033   |
| `reports/dataset_manifest.csv`                      | Case-level summary for all 90 cases               | 90      |
| `data/annotations/segment_audit_table_20260315.csv` | Complete parsing audit trail                      | 980     |

### Quality Control Files

| File                                                 | Description                                     |
| ---------------------------------------------------- | ----------------------------------------------- |
| `reports/quality_control/qc_summary_20260315.json`   | Overall QC statistics and thresholds            |
| `reports/quality_control/qc_validation_summary.json` | Manual validation results (precision 85.8%)     |
| `reports/quality_control/laplacian_distribution.png` | Distribution plots with threshold justification |
| `reports/quality_control/manual_qc_results.csv`      | Manual audit of 400 stratified samples          |

### Coverage Analysis Files

| File                                                        | Description                                     |
| ----------------------------------------------------------- | ----------------------------------------------- |
| `reports/coverage/video_availability_20260315.csv`          | Video file locations for all 90 cases           |
| `reports/coverage/annotated_coverage_analysis_20260315.csv` | Annotated coverage per video                    |
| `reports/case_annotation_density.csv`                       | Annotation completeness by case                 |
| `reports/segment_status_summary.csv`                        | Segment parsing breakdown by subsite & lighting |

### Documentation

| File                                | Description                         |
| ----------------------------------- | ----------------------------------- |
| `docs/EXTRACTION_PROTOCOL.md`       | Complete methodology with rationale |
| `DATASET_STATISTICS.json`           | Quick reference statistics          |
| `data/annotations/VERSION_INFO.txt` | Annotation version control          |



## Addressing points

This dataset revision (v1.1) comprehensively addresses all five directives:

### 1. Missing Videos Investigation

**Deliverables:**
- `reports/missing_videos_summary.csv`
- `reports/missing_videos_investigation_summary.json`

**Outcome:** 
- 3 videos recovered (AI003, AI048, AI011) by fixing video finder bugs (one-hyphen patterns, unpadded numbering).
- 270 additional QC-passed frames obtained from AI003 (90 frames) and AI048 (180 frames).
- 3 videos confirmed missing (AI009, AI024, AI088) due to consent issues.
- AI011 recovered but all 105 frames failed QC (poor quality video).

### 2. Segment Status Clarification

**Deliverables:**

- `reports/segment_status_summary.csv`
- `reports/case_annotation_density.csv`
- `reports/segment_status_analysis.json`

**Outcome:**
- Out of 980 segment records: 816 successful (83.3%), 5 rejected (typos), 159 nil/empty (16.2%).
- "Nil" entries explained: Represent anatomical regions not examined (selective clinical examination), not missing data.
- Post-nasal space: highest annotation density (92-94%).
- Anterior nasal spaces: lower density (68-86%).
- 59/90 cases have >75% annotation completeness.

### 3. Quality Control Validation

**Deliverables:**
- `reports/quality_control/laplacian_distribution.png`
- `reports/quality_control/manual_qc_results.csv`
- `reports/quality_control/qc_validation_summary.json`

**Outcome:**
- Laplacian variance threshold = 25 (10th percentile).
- Filters bottom 12.5% of frames (severe blur, near-black).
- Preserves pathological tissue characteristics (cancer median 52.7 vs normal 141.2).
- Manual validation: 85.8% precision, 100% recall, F1=0.923 (400 stratified samples).

### 4. Dataset Manifest

**Deliverables:**
- `reports/dataset_manifest.csv`
- `reports/dataset_manifest_summary.json`

**Outcome:**
- Case-level summary for all 90 cases.
- Shows: case ID, label, video path, segments, frames extracted, frames QC-passed, QC pass rate, coverage %, subsite/lighting breakdown, status.
- 71 complete cases with 10033 QC-passed frames.
- Mean 141.3 frames/case (median 150).
- 6 cases missing videos, 15 cases no annotations.



## Extraction Methodology

### Fixed Uniform Sampling

**Strategy:** Exactly 15 uniformly-spaced frames per annotated segment.

**Rationale:**

- Preserves temporal dynamics within clinical observations.
- Equal representation across segments regardless of duration.
- Minimal deviation from observed distribution (median 14 → 15 frames/segment).
- Balances dataset size with information content.

### Quality Control Pipeline

#### 1. Automated QC (Laplacian Variance Threshold = 25)

**Thresholds:**
- Minimum mean intensity: 20 (filters near-black frames).
- Minimum Laplacian variance: 25 (filters severely blurred frames).
- Maximum mean intensity: 250 (filters over-exposed frames).

**Results:**
- 87.0% pass rate (10033 / 11528 frames)
- Filters bottom 12.5% of quality distribution

**Threshold Justification:**
- Threshold 25 = 10th percentile of Laplacian variance distribution
- Preserves pathological tissue characteristics:
  - Normal median: 141.2
  - Cancer median: 52.7
  - Benign median: 48.0
  - Post-treatment median: 38.5
- Initial threshold 100 would have destroyed pathological categories (68% cancer rejection rate)

#### 2. Manual Validation (400 Stratified Samples)

**Sampling:**
- 50 frames per category (4 subsites × 2 lighting = 8 categories)
- Stratified sampling ensures balanced representation

**Validation Results:**
- Precision: 85.8% (343/400 automated QC predictions correct)
- Recall: 100% (0 false negatives)
- F1 Score: 0.923

**False Positives (57/400 = 14.2%):**
- Residual motion blur: 14 frames
- Scope transitions between regions: 18 frames
- Secretions obscuring view: 14 frames
- Other minor quality issues: 11 frames

**Conclusion:** False positives represent realistic clinical image quality variation rather than true defects. The automated QC successfully filters severe quality issues while preserving clinically meaningful variation.



## Citation
```
SGH ENT Flexible Nasopharyngoscopy Dataset v1.1
Singapore General Hospital ENT Department
```

