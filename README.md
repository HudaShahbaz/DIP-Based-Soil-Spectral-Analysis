# DIP-Based Image Processing of NIR Soil Spectral Data for Nutrient Prediction

## Project Overview
This project applies Digital Image Processing (DIP) techniques to Near-Infrared (NIR) soil spectral data for soil nutrient and property prediction.

The project converts 1D NIR spectral signals into 2D image representations using Gramian Angular Field (GAF) and Recurrence Plot (RP). Different image processing techniques are then applied to enhance and analyze these representations.

## Objectives
- Process and analyze NIR soil spectral data.
- Convert spectral signals into GAF and Recurrence Plot images.
- Apply image enhancement and filtering techniques.
- Perform edge detection, thresholding, and morphological operations.
- Extract image features.
- Compare 1D spectral and GAF-based prediction models.

## Dataset
The project uses publicly available Open Soil Spectral Library (OSSL) datasets.

**Dataset sources:**
- VIS-NIR Spectral Data: https://storage.googleapis.com/soilspec4gg-public/ossl_visnir_L0_v1.2.csv.gz
- Soil Laboratory Data: https://storage.googleapis.com/soilspec4gg-public/ossl_soillab_L1_v1.2.csv.gz

The spectral and laboratory datasets are merged using their common sample identifier.

The project predicts five soil properties:
- Nitrogen
- Phosphorus
- Potassium
- pH
- Organic Carbon

A small sample CSV is provided in the `sample_inputs` folder.

## Techniques Used

### Spectral Processing
- Savitzky-Golay Smoothing
- Gramian Angular Field (GAF)
- Recurrence Plot (RP)

### Image Processing
- Gaussian Filtering
- Median Filtering
- CLAHE Enhancement
- Canny Edge Detection
- Otsu Thresholding
- Morphological Operations (Erosion, Dilation, Opening, Closing)

### Machine Learning
- Random Forest Regression
- 1D Spectral Baseline
- GAF Image Feature-Based Prediction

### Evaluation Metrics
- R² Score
- RMSE
- MAE
- PSNR
- SSIM

## Repository Structure

```text
DIP-Based-Soil-Spectral-Analysis/
│
├── DIP_Project.ipynb
├── sample_inputs/
│   └── sample_soil_spectra.csv
├── sample_outputs/
│   └── Generated output images
├── requirements.txt
└── README.md
```

## Requirements
Python 3.x and the libraries listed in `requirements.txt`.

## How to Run
1. Download or clone this repository.
2. Open `DIP_Project.ipynb` in Google Colab.
3. Install the required Python libraries.
4. Download the OSSL datasets using the links provided above.
5. Upload the datasets to the notebook environment.
6. Run the notebook cells sequentially to execute the complete processing and prediction pipeline.

## Team Members
- Huda Shahbaz
- Umal Benin

## Course Information
- University: Bahria University Islamabad, H-11 Campus
- Department: Computer Science
- Course: CEN-444 Digital Image Processing Lab
- Semester: Fall 2026
- Class: BSCS 7A
- Instructor: Mr. Ihtisham Ullah
