# SGH ENT Dataset Package

**Dataset:** Singapore General Hospital ENT Flexible Nasopharyngoscopy Videos  
**Version:** MASTER_CURATION_v2

**Extracted Frames:** [extracted_frames]([extracted_frames v3](https://smu-my.sharepoint.com/:f:/g/personal/markwen_smu_edu_sg/IgAaWLqxFqxnRq2czaGdsJz7AaDzd93hc7DLydgI-O1UPXA))

## Executive Summary

This package contains the SGH ENT dataset after re-curation and manual review of all previously excluded cases.

**Key Achievements:**

- **82 complete cases (94.3%)** with QC-passed frames and clinical annotations
- **10193 QC-passed frames** extracted and validated
- **Zero exclusions** - all cases either complete or awaiting annotation
- **100% manual review** - all 13 previously problematic cases thoroughly reviewed
- **Single validated pipeline** - reproducible curation from source data



## Dataset Statistics

### Overall Composition
| Status | Cases | Percentage |
|--------|-------|------------|
| Complete (ready for training) | 82 | 94.3% |
| Awaiting annotation (has footage) | 5 | 5.7% |
| Excluded (unusable) | 0 | 0.0% |
| **Total** | **87** | **100%** |

### Complete Cases by Diagnostic Label
| Label | Cases | QC-Passed Frames |
|-------|-------|------------------|
| Normal (n) | 51 | 5678 |
| Cancer (c) | 26 | 3797 |
| Benign (b) | 4 | 555 |
| Post-radiotherapy (pt) | 1 | 163 |
| **Total** | **82** | **10193** |

### Quality Distribution

| Quality Flag | Cases | Percentage |
|--------------|-------|------------|
| Standard quality | 74 | 90.2% |
| Low quality (usable with flag) | 8 | 9.8% |



## Manual Review Outcomes

All previously excluded cases underwent comprehensive manual visual inspection:

### 1. Partial QC Fail Cases (8 cases reviewed)

**Original issue:** All extracted frames failed automated Laplacian variance blur detection (threshold ≥25).

**Manual review finding:** Despite low blur metrics, anatomical structures and vascular patterns were identifiable in the majority of frames.

**Decision:** All 8 cases included with low_quality flag

**Cases reviewed:**

- c-AI016, c-AI020, c-AI021 (Cancer cases - 3)
- n-AI004, n-AI005, n-AI006, n-AI007, n-AI018 (Normal cases - 5)

**Impact:** +8 complete cases

### 2. No Annotations Cases (5 cases reviewed)
**Original issue:** Zero annotated segments in clinical annotation files.

**Manual review finding:** All 5 cases have usable nasopharyngoscopy footage with visible anatomical structures.

**Decision:** All 5 cases flagged as **REQUEST_ANNOTATION** (awaiting clinical annotation).

**Cases reviewed:**

- b-AI079, b-AI083, b-AI084, b-AI085 (Benign cases - 4)
- pt-AI019 (Post-radiotherapy case - 1)

**Impact:** 5 cases with footage ready for clinical annotation.



## Curation Pipeline

The dataset was curated using validated notebook (`SGH ENT Dataset Curation.ipynb`,`SGH ENT Manual Review.ipynb`) with the following stages:

### Stage 0: Configuration

- 5-state status schema (complete/partial_qc_fail/no_annotations/missing_video/extraction_error)
- Laplacian variance blur threshold: 25 (10th percentile)
- Uniform frame sampling: 15 frames per annotated segment

### Stage 1: Video Availability Validation
- Exhaustive search with multiple naming patterns
- Result: 87/87 videos found (100% availability)

### Stage 2: Annotation Parsing
- Source: Clinical annotation Excel files
- 960 segment records parsed
- 806 successful (84.0%), 154 nil/empty/rejected
- Temporal validation: all timestamps within video duration

### Stage 3: Frame Extraction
- 12088 frames extracted from 806 segments
- 100% extraction success rate
- Uniform sampling strategy (15 frames/segment)
- Both white light and NBI frames captured

### Stage 4: Quality Control
- Laplacian variance blur detection
- Threshold: 25 (10th percentile, conservative)
- Pass rate: 84.3% (10193/12088 frames)
- Frames below threshold flagged for manual review

### Stage 5: Dataset Manifest Generation

- Cross-file consistency validation
- Complete patient coverage verification
- Status assignment based on QC outcomes

### Stage 6: Manual Review

- Visual inspection of all QC-failed cases
- Video review of all no-annotation cases



## Package Contents

This delivery package contains the following components:

### 1. Extracted Frames (Primary Dataset)
**Location:** `data/extracted_frames/`  
**Format:** PNG images organized by case_id  
**Total:** 10193 QC-passed frames from 82 complete cases  
**Naming convention:** `{case_id}_{segment_id}_frame_{frame_idx:04d}.png`

### 2. Dataset Catalogs
**Location:** `data/catalogs/`

- **frames_catalog_qc_passed.csv** - Primary frame-level manifest (10193 rows)
  - Columns: case_id, segment_id, frame_idx, frame_path, video_timestamp, label, laplacian_var
  - Use this for model training data loading

### 3. Dataset Manifests
**Location:** `reports/`

- **dataset_manifest_final.csv** - Complete manifest of all 87 cases
  - Includes status, label, video path, frame counts, QC metrics, manual review decisions
  
- **dataset_manifest_complete_only.csv** - Training-ready cases only (82 cases)
  - Filtered to status='complete'
  - Use this for train/val/test split generation

### 4. Manual Review Documentation
**Location:** `reports/validation/`

- **manual_review_partial_qc_fail.csv** - Review decisions for 8 QC-failed cases
  - Columns: case_id, decision, notes, review_date
  
- **manual_review_no_annotations.csv** - Review decisions for 5 no-annotation cases
  - Columns: case_id, decision, notes, review_date
  
- **cases_awaiting_annotation.csv** - List of 5 cases ready for clinical annotation
  - Includes video paths and review notes

### 5. Validation Reports
**Location:** `reports/validation/`

- **01_video_availability.csv** - Video file existence validation
- **02_case_annotation_summary.csv** - Per-case annotation statistics
- **03_extraction_log.csv** - Frame extraction success tracking
- **partial_qc_fail_analysis.csv** - QC metrics for manually reviewed cases
- **no_annotations_analysis.json** - Details on no-annotation cases

### 6. Quality Control Reports
**Location:** `reports/quality_control/`

- **qc_summary.json** - Overall QC statistics
- **qc_distribution_plots.png** - Laplacian variance distributions

### 7. Summary Reports
**Location:** `reports/`

- **FINAL_DATASET_SUMMARY.txt** - Human-readable summary report
- **final_exclusion_summary.json** - Structured exclusion statistics



## Data Schema

### Frame Catalog Schema
```
case_id: str          # Patient case identifier (e.g., 'n-AI001')
segment_id: str       # Annotated segment identifier
frame_idx: int        # Frame index within segment (0-14)
frame_path: str       # Relative path to PNG file
video_timestamp: float # Timestamp in original video (seconds)
label: str            # Diagnostic label ('n'/'c'/'b'/'pt')
laplacian_var: float  # Blur detection metric (higher = sharper)
```

### Dataset Manifest Schema
```
case_id: str                    # Patient case identifier
label: str                      # Diagnostic label
status: str                     # Dataset status (see below)
video_path: str                 # Path to source video file
num_segments: int               # Count of annotated segments
num_frames_extracted: int       # Total frames extracted
num_frames_qc_passed: int       # Frames passing QC
laplacian_var_avg: float        # Average blur metric
laplacian_var_max: float        # Maximum blur metric
manual_review_decision: str     # Manual review outcome (if applicable)
manual_review_notes: str        # Review justification
manual_review_date: str         # Review completion date
quality_flag: str               # 'low_quality' or null for standard
```

### Status Definitions
- **complete**: Has annotated segments, extracted frames, and passed QC → Ready for training
- **awaiting_annotation**: Has video footage but no clinical annotations → Ready for annotation
- **partial_qc_fail**: Had QC issues, manually reviewed and included with quality flag
- **no_annotations**: Had no annotations, manually reviewed (footage confirmed)



## Quality Assurance

### Validation Checkpoints Passed
**Checkpoint 1:** Video availability - All 87 video files found on filesystem  
**Checkpoint 2:** Annotation parsing - 806 segments with valid timestamps  
**Checkpoint 3:** Frame extraction - 12088 frames extracted, zero failures  
**Checkpoint 4:** Quality control - All frames have computed QC metrics  
**Checkpoint 5:** Cross-file consistency - 100% consistency across catalogs and manifests  
**Checkpoint 6:** Manual review - All 13 excluded cases reviewed and documented



## Usage Guidelines

### For Model Training

1. **Load the training manifest:**
   ```python
   import pandas as pd
   manifest = pd.read_csv('reports/dataset_manifest_complete_only.csv')
   ```

2. **Filter by quality if needed:**
   ```python
   # Standard quality only
   standard_only = manifest[manifest['quality_flag'].isna()]
   
   # Include all quality levels
   all_cases = manifest  # Already filtered to complete cases
   ```

3. **Create train/val/test splits:**
   ```python
   from sklearn.model_selection import train_test_split
   
   # Stratified split by label
   train, temp = train_test_split(
       manifest, test_size=0.3, stratify=manifest['label'], random_state=42
   )
   val, test = train_test_split(
       temp, test_size=0.5, stratify=temp['label'], random_state=42
   )
   ```

4. **Load frames using catalog:**
   ```python
   frames = pd.read_csv('data/catalogs/frames_catalog_qc_passed.csv')
   
   # Filter to training cases
   train_case_ids = set(train['case_id'])
   train_frames = frames[frames['case_id'].isin(train_case_ids)]
   ```



---

## Version

**v2.0**

- Complete re-curation from scratch using single validated pipeline.
- Manual review of all 13 previously excluded cases.
- Updated status schema and quality flags.
- Final deliverable: 82 complete cases, 10193 QC-passed frames.

---

**End of README**
