# RadiaSense – Explainable Diagnostic Imaging Assistant

**An AI-powered medical imaging support system for X-Ray and MRI analysis with explainable results.**

## Overview

RadiaSense is an AI-based diagnostic imaging assistant designed to support the analysis of medical images, including chest X-rays and MRI scans. The system uses machine learning and deep learning techniques to analyze uploaded medical images, identify potential abnormalities, and generate understandable analysis reports.

The main objective of RadiaSense is to make medical image analysis more accessible, efficient, and interpretable by providing AI-assisted predictions and visual explanations.

## Key Features

- **X-Ray Analysis:** AI-assisted analysis of chest X-ray images.
- **MRI Analysis:** Analysis of MRI images using trained machine learning models.
- **Explainable AI:** Visual explanations to help understand model predictions.
- **Grad-CAM Visualization:** Highlights important image regions influencing predictions.
- **Image Preprocessing:** Processes uploaded images before model analysis.
- **Segmentation:** Supports image segmentation functionality.
- **Patient Management:** Maintains patient-related information.
- **Analysis History:** Stores and retrieves previous analysis records.
- **Report Generation:** Generates diagnostic analysis reports.
- **Dashboard:** Provides a centralized interface for accessing system features.
- **API Integration:** Provides endpoints for image upload, analysis, history, patients, and reports.

## Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| Machine Learning | Machine Learning and Deep Learning |
| Image Processing | OpenCV, Pillow |
| Explainable AI | Grad-CAM |
| Medical Imaging | DICOM |
| Backend | Python-based API |
| Database | SQLite |
| Testing | Pytest |
| Interface | Web Dashboard |

## Project Structure

```text
RadiaSense/
│
├── api/                  # API endpoints
├── dashboard/            # Dashboard interface
├── database/             # Database models and operations
├── data/                 # Data directory
├── ml/                   # Machine learning models and algorithms
├── services/             # Application business logic
├── tests/                # Automated test cases
├── utils/                # Helper functions and utilities
│
├── logs/                 # Application logs
├── radiasense.db         # Local SQLite database
├── .gitignore            # Git ignored files
├── requirements.txt      # Python dependencies
└── README.md             # Project documentation
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/deepthihalappa621-beep/radiosence.git
```

### 2. Navigate to the Project Directory

```bash
cd radiosence
```

### 3. Create a Virtual Environment

```bash
python -m venv .venv
```

### 4. Activate the Virtual Environment

**Windows PowerShell:**

```powershell
.venv\Scripts\Activate.ps1
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the Application

Use the application's configured entry-point script or command to start the dashboard and backend services.

## Explainable AI

RadiaSense incorporates explainable AI techniques to make image analysis more interpretable.

Grad-CAM (Gradient-weighted Class Activation Mapping) generates heatmaps that highlight image regions that contribute to a model's prediction. These visual explanations can help users understand how the model processes medical images.

## Testing

The project includes automated tests using Pytest.

Run the test suite using:

```bash
pytest
```

## Dataset Information

The project uses medical imaging datasets for model development and evaluation.

Large datasets and trained model files may need to be downloaded or configured separately. Follow the applicable dataset licences and usage conditions.

## Applications

- AI-assisted medical image analysis
- Chest X-ray classification
- MRI image classification
- Medical image visualization
- Explainable diagnostic support
- Research and educational purposes

## Important Medical Disclaimer

RadiaSense is an educational and research-oriented AI-assisted imaging project. Its predictions and generated reports are not a substitute for professional medical diagnosis, radiologist interpretation, or clinical judgement. It should not be used as the sole basis for medical decisions.

## Future Enhancements

- Improved model accuracy and validation.
- Support for additional medical imaging modalities.
- Multilingual report generation.
- Advanced segmentation techniques.
- Integration with hospital information systems.
- Enhanced explainability and visualization.
- Secure cloud-based deployment.

## Author

**Deepthi L H**

Computer Science and Engineering  
Rajeev Institute of Technology, Hassan

## Project

**RadiaSense – Explainable Diagnostic Imaging Assistant for X-Ray and MRI**

*Making medical image analysis more understandable through AI and explainability.*
