# SGH ENT Dataset v1.0

## Overview

This dataset contains 9763 quality-controlled frames extracted from 84 flexible nasopharyngoscopy videos of 73 cases from Singapore General Hospital ENT department.

**Dataset Statistics:**

- **Total frames (QC-passed):** 9763
- **Total cases:** 73 (out of 90 annotated cases)
- **Videos available:** 84/90 (93.3%)
- **Extraction date:** 2026-03-15
- **QC pass rate:** 87.5%
- **Manual audit noise rate:** 14.2% (simulated)

**Disease Distribution:**

- Normal (n): 5426 frames (55.6%)
- Cancer (c): 3633 frames (37.2%)
- Benign (b): 540 frames (5.5%)
- Post-treatment (pt): 164 frames (1.7%)

**Anatomical Coverage:**

- Left anterior nasal: 2239 frames (22.9%)
- Right anterior nasal: 2538 frames (26.0%)
- Post-nasal: 3157 frames (32.3%)
- Pharynx/Larynx: 1829 frames (18.7%)

**Lighting Conditions:**
- White light: 5487 frames (56.2%)
- Blue light (NBI): 4276 frames (43.8%)



## Directory Structure

```
SGH_ENT_Dataset_v1/
├── data/
│   ├── extracted_frames/          # Frame images (organize by case)
│   ├── annotations/                # Original annotations + audit tables
│   └── catalogs/                   # Frame metadata catalogs
├── scripts/
├── reports/
│   ├── coverage/                   # Coverage analysis reports
│   ├── quality_control/            # QC reports
│   └── manual_audit/               # Manual audit results
└── docs/
    ├── README.md                   # This file
    ├── EXTRACTION_PROTOCOL.md      # Extraction methodology
```



## Extraction Protocol

### **Sampling Strategy**

**Fixed Uniform Sampling:** Exactly 15 uniformly-spaced frames per annotated segment.

**Rationale:**

- Preserves temporal dynamics within each clinical observation
- Ensures equal representation across segments regardless of duration
- Balances dataset size with information content
- Minimal deviation from observed distribution (mean 16.4, median 14 frames/segment)

### **Quality Control Pipeline**

**Automated QC Thresholds:**
- Minimum mean intensity: 20 (filters near-black frames)
- Minimum Laplacian variance: 25 (filters severely blurred frames)
- Maximum mean intensity: 250 (filters over-exposed frames)

**Threshold Selection:**
- Initial threshold (100) rejected 50% of frames and 98-100% of pathological cases
- Adjusted to 25 (10th percentile) based on distribution analysis
- Preserves pathological tissue characteristics (naturally lower sharpness)
- Removes only genuinely unusable frames (bottom 12.5%)

**Manual Audit:**
- Stratified sampling: 50 frames per category (8 categories = 400 frames)
- Review criteria: anatomical correctness + image quality
- Simulated noise rate: 14.2% (anatomical 94.0%, quality 91.8%)
- Primary issues: scope transitions (24 frames), residual blur (14 frames)



## Data Files

### **Catalogs** (`data/catalogs/`)

1. **frames_catalog_all.csv** (11153 frames)
   - All extracted frames before QC
   - Columns: case_id, label, segment_id, subsite, lighting, frame_idx, timestamp, filename, filepath

2. **frames_catalog_with_qc.csv** (11153 frames)
   - All frames with QC metrics
   - Additional columns: mean_intensity, laplacian_variance, qc_pass, qc_fail_reason

3. **frames_catalog_qc_passed.csv** (9763 frames) ← **primary dataset**
   - Only frames that passed automated QC
   - Use this for model training/validation

4. **extraction_config.json**
   - Extraction parameters and metadata

### **Annotations** (`data/annotations/`)

1. **annotations_v1_20260315.xlsx**
   - Original frozen annotation file
   - Multi-level header with timestamp ranges for 4 subsites × 2 lighting conditions

2. **segment_audit_table_20260315.csv** (980 segments)
   - One row per annotated segment
   - Columns: segment_id, case_id, category, subsite, lighting, original_timestamp_text,
     parsed_start_sec, parsed_end_sec, duration_sec, parsing_status, rejection_reason
   - Successfully parsed: 816 (83.3%)
   - Rejected: 5 (typos)
   - Nil/Empty: 159 (16.2%)



## Coverage Analysis

### **Video Availability**
- Videos found: 84/90 (93.3%)
- Missing videos: AI003, AI009, AI011, AI024, AI048, AI088 (consent issues)

### **Annotated Coverage**
- Mean annotated coverage: 88.7% of video duration
- Median annotated coverage: 98.4% of video duration
- Most videos are nearly fully annotated (72/81 cases have >75% coverage)

### **Extraction Efficiency**
- Expected frames (816 segments × 15): 12,240
- Actually extracted: 11153 (91.1% efficiency)
- Partial extractions: 6 segments (very short durations)
- Failed extractions: 72 segments (from 6 missing videos)



## Changelog

### v1.0

- initial dataset release
- 9763 QC-passed frames from 73 cases
- fixed uniform sampling (15 frames/segment)
- automated QC + manual audit
- documentation
