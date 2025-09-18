# DIQA-5000 Dataset - For VQualA 2025 Document Image Quality Assessment Challenge

## Competition Overview
This repository hosts the complete dataset for the VQualA 2025 Document Image Quality Assessment Challenge.
 - Original Competition Link: [VQualA 2025 Document Image Quality Assessment Challenge](https://codalab.lisn.upsaclay.fr/competitions/23020)

## Discription
DIQA-5000 Dataset comprises 5,000 enhanced document images with human-annotated Mean Opinion Scores (MOS). 

1. Source Document Images
  - 500 original document images captured by mobile phone spanning diverse categories:
  - Content types: Text-heavy pages, tables, diagrams, handwritten notes, mixed layouts, etc.
  - Languages: Includes English, Chinese, and mathematical symbols.
  - Degradation Types: Each image is artificially degraded with one of the following distortions: defocus blur, moire patterns, creases or warping, shadows, etc.
2. Document Image Enhancement
  - Each original image is processed using randomly sampled combinations of document enhancement algorithms to generate 10 different enhanced images.
3. Subjective Quality Annotation
  - Participants: 15 annotators with expertise in document processing.
  - Evaluation Protocol:
    * Pairwise Comparison: Annotators viewed original and enhanced images side-by-side.
    * Rating Dimensions: Scores (0-5) for overall quality, sharpness, and color fidelity.
  - Quality Control: Outlier scores were discarded according to ITU-R BT-500.
  - MOS Calculation: Final MOS of each rating dimension per image = average of scores across valid annotators.
4. Dataset Splits
  - Train Set: 350 original document images and 3500 enhanced document images (70% of total), with MOS scores of 3 rating dimensions.
  - Validation Set: 50 original document images and 500 enhanced document images (10% of total), with MOS scores of 3 rating dimensions.
  - Test Set: 100 original document images and 1000 enhanced document images (20% of total), with MOS scores of 3 rating dimensions.

## Download link
[DIQA-5000 Dataset](https://drive.google.com/uc?export=download&id=1o45VTIs8s71xYsehI7WMp2J-17EuBJrb)

## Reference
