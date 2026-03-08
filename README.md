# Bangladesh Laryngoscopy Dataset

Multi-institutional laryngoscopy dataset from Bangladesh with structured labels, clinical reports, and comprehensive documentation for AI-powered laryngeal cancer screening research.

## Dataset Overview

- **Total Patients:** 816
  - NICRH (National Institute of Cancer Research & Hospital): 505 patients
  - Labaid Cancer Hospital: 311 patients
- **Temporal Coverage:** February 2023 - January 2026
- **Video Files:** 269 videos across 252 patients
- **Anatomical Regions:** 9 standardized regions assessed
- **Data Format:** CSV, JSON, Word documents

## Repository Contents

### Core Data Files

| File | Description | Size |
|------|-------------|------|
| `bangladesh_master_labels.csv` | Master label file with all 816 patient records, demographics, and clinical findings for 9 anatomical regions | 154 KB |
| `bangladesh_structured_reports.json` | Complete structured reports with original extracted data | 2.1 MB |
| `bangladesh_structured_reports_compact.json` | Compact version (recommended for most use cases) | 1.2 MB |
| `bangladesh_video_patient_mapping.csv` | Patient-to-video mapping with paths and metadata | 52 KB |
| `bangladesh_videos_list.csv` | Filtered list of 269 available videos | 28 KB |
| `Bangladesh Data Dictionary.docx` | Complete field definitions and usage guidelines | 24 KB |

### Exploratory Data Analysis

- **NICRH EDA.ipynb / .pdf** - Analysis of NICRH dataset (505 patients)
- **LABAID EDA.ipynb / .pdf** - Analysis of Labaid dataset (311 patients)
- **NICRH and LABAID combined EDA.ipynb / .pdf** - Comparative institutional analysis

## Key Features

### Data Structure
All files use **Global_Patient_ID** (format: `BGD_XXXX`) as the primary key for linking across files.

### Anatomical Regions Assessed
1. Nasopharynx
2. Base of Tongue
3. Vallecula
4. Epiglottis
5. AEF (Aryepiglottic Fold)
6. Vocal Cord
7. Pyriform Fossa
8. Subglottis
9. Air Way

Each region has:
- **Binary field** (0 = Normal/Adequate, 1 = Abnormal)
- **Text field** (detailed clinical description)

### Institutional Differences

| Characteristic | NICRH | Labaid |
|----------------|-------|--------|
| Type | Tertiary cancer referral center | Cancer hospital with general ENT |
| Documentation | Detailed pathological characterization | Binary functional assessment |
| Patients with Videos | 59/505 (11.7%) | 193/311 (62.1%) |
| Primary Focus | Tumor morphology and extent | Airway adequacy |


## Complete Dataset Structure

The full organized dataset (videos, reports, images) is available separately:
```
Bangladesh_Dataset_Organized/
├── NICRH/
│   ├── videos/          (59 patient folders with videos)
│   ├── reports/         (PDF reports only)
│   └── metadata/        (Image files)
├── Labaid/
│   ├── videos/          (193 patient folders with videos)
│   ├── reports/         (PDF reports only)
│   └── metadata/        (Image files)
└── handover_package/    (All files in this repository)
```

**OneDrive Link:** [*https://smu-my.sharepoint.com/:f:/g/personal/markwen_smu_edu_sg/IgB4ajhagtwkTJLaT1GP3OhqAQOnTh4qbEi25svQcOzswYs?e=iJ6g6P*]

## Data Quality

- **Age:** 85.7% complete (692/816 patients)
- **Gender:** 89.8% complete (725/816 patients)
- **Dates:** 100% complete
- **Anatomical Findings:** 100% complete for all 9 regions


## License

This dataset is provided for research purposes. Please contact the Principal Investigator for usage permissions.

---

**Last Updated:** March 9, 2026
