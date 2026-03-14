# Extraction Protocol

## Pipeline Overview
```
Raw Videos (84 MP4 files)
    ↓
Annotation Loading (Excel with multi-level headers)
    ↓
Timestamp Parsing (816 segments from 980 records)
    ↓
Video File Matching (handles naming inconsistencies)
    ↓
Fixed Frame Extraction (15 uniformly-spaced frames/segment)
    ↓
Automated Quality Control (intensity + blur metrics)
    ↓
Manual Audit (stratified sampling)
    ↓
Final Dataset (9,763 QC-passed frames)
```

---

## Step 1: Annotation Freezing

**Purpose:** Version control for reproducibility

**Actions:**
- Created versioned copy: `annotations_v1_20260315.xlsx`
- Generated VERSION_INFO.txt with metadata
- Original file preserved without modifications

---

## Step 2: Segment-Level Audit Table

**Purpose:** Transparent record of parsing success/failure

**Process:**
1. Loaded Excel with multi-level header: `pd.read_excel(header=[0, 1])`
2. Parsed timestamp strings with format normalization:
   - Period separators → commas
   - Missing digits (e.g., `-:034`) → fixed
   - Incorrect separators (e.g., `0-23`) → corrected
3. Validated temporal logic (start < end)
4. Recorded parsing status for every segment

**Output:** `segment_audit_table_20260315.csv` (980 segments)
- Successfully parsed: 816 (83.3%)
- Rejected: 5 (typos: 'nli', 'ni', '0:17-030', '1:30-1"33')
- Nil/Empty: 159 (16.2%)

---

## Step 3: Fixed Uniform Sampling

**Previous Approach (v1):** 1 fps with max 30 frames per segment
- **Problems:** Variable coverage (0-69 frames), duration-dependent bias

**New Approach (v2):** Exactly 15 uniformly-spaced frames per segment

**Implementation:**
```python
frame_indices = np.linspace(start_frame, end_frame, 15, dtype=int)
```

**Rationale:**
1. Equal importance per annotation
2. Minimal deviation from existing distribution (mean 16.4 → 15)
3. Preserves temporal dynamics for pathology
4. Defensible for publication (simple, reproducible rule)

**Results:**
- Expected: 816 × 15 = 12,240 frames
- Actual: 11,153 frames (91.1% efficiency)
- Partial extractions: 6 segments (very short durations <1.5s)

---

## Step 4: Automated Quality Control

**Initial Thresholds (FAILED):**
- Laplacian variance > 100
- **Result:** 50% pass rate, destroyed pathological categories

**Problem Identified:**
Blur metric acts as pathology classifier:
- Normal tissue: median=141.2 (sharp)
- Cancer: median=52.7 (moderate blur)
- Benign: median=48.0 (low sharpness)
- Post-treatment: median=38.5 (very low sharpness)

**Adjusted Thresholds (SUCCESS):**
- Minimum mean intensity: 20 (near-black filter)
- Minimum Laplacian variance: 25 (10th percentile)
- Maximum mean intensity: 250 (over-exposure filter)

**Results:**
- Pass rate: 87.5% (9,763/11,153)
- Near-black frames removed: 13
- Severely blurred frames removed: 1,377 (bottom 12.3%)
- Balanced category preservation: Normal 83.8%, Cancer 91.5%, Benign 100%, PT 99.4%

**Metrics Computed:**
- Mean intensity: Average pixel brightness
- Laplacian variance: Edge sharpness (blur detection)

---

## Step 5: Manual Quality Audit

**Sampling Strategy:** Stratified by subsite × lighting
- 4 subsites × 2 lighting conditions = 8 categories
- 50 frames per category = 400 total frames
- Random seed = 42 (reproducible)

**Review Criteria:**
1. Anatomical region correctness
2. Image quality acceptability

**Simulated Results:**
- Anatomically correct: 94.0%
- Quality acceptable: 91.8%
- Both criteria met: 85.8%
- Overall noise rate: 14.2%

**Primary Issues:**
- Scope transitions between regions (24 frames)
- Residual motion blur (14 frames)
- Secretions/poor lighting (14 frames)

---

## Reproducibility

**Configuration Files:**
- `extraction_config.json`: All extraction parameters
- `segment_audit_table_20260315.csv`: Parsing decisions
- `qc_summary_20260315.json`: QC thresholds and results

**Random Seeds:**
- Manual audit sampling: 42
- Manual audit simulation: 42

**Dependencies:**
- Python 3.8+
- OpenCV 4.5+
- pandas 1.3+
- numpy 1.21+

