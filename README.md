# Plant Disease Detection System for Sustainable Agriculture

## Project Description

This project implements a Plant Disease Detection System using deep learning to identify diseases in plant leaves. The system is built with TensorFlow/Keras and presented as a web application using Streamlit. The goal is to assist farmers and agricultural enthusiasts in quickly diagnosing plant diseases, promoting sustainable agriculture practices.

## Features

- **Image-based Disease Detection**: Upload an image of a plant leaf and get a prediction of the disease (or if it's healthy).
- **Support for Multiple Plant Species**: The model is trained to recognize diseases across various plant types.
- **User-friendly Web Interface**: An interactive web application built with Streamlit for easy interaction.
- **Deep Learning Model**: Utilizes a Convolutional Neural Network (CNN) for accurate image classification.

## Installation

To set up and run this project locally, follow these steps:

### 1. Clone the repository

```bash
git clone https://github.com/satwik9024/Plant-Disease-Detection-System.git
cd Plant-Disease-Detection-System-main/Plant-Disease-Detection-System-main/Plant Disease Detection System for Sustainable Agriculture
```

Replace `https://github.com/satwik9024/Plant-Disease-Detection-System.git` with the actual repository URL if this project is hosted on GitHub.

### 2. Create and activate a virtual environment (Recommended)

```bash
python -m venv venv310
```

**On Windows (PowerShell):**
```bash
.\venv310\Scripts\Activate.ps1
```

**On Windows (Command Prompt):**
```bash
venv310\Scripts\activate.bat
```

**On Linux/macOS:**
```bash
source venv310/bin/activate
```

### 3. Install dependencies

Once the virtual environment is activated, install the required packages:

```bash
pip install -r requirements.txt
```

### 4. Create the pre-trained model

The system requires a pre-trained Keras model (`trained_plant_disease_model.keras`). Run the following script to generate a test model:

```bash
python create_test_model.py
```

This will create a basic CNN model and save it as `trained_plant_disease_model.keras` in the same directory. Note: For a production-ready system, you would typically train a more robust model using `train_model.py` with a proper dataset.

## Usage

To run the Streamlit web application, ensure your virtual environment is activated and execute the following command from the `Plant Disease Detection System for Sustainable Agriculture` directory:

```bash
streamlit run main.py
```

After running the command, your browser should automatically open the Streamlit application at `http://localhost:8501` (or a similar local URL).

## Project Structure

```
Plant-Disease-Detection-System-main/
├── Plant-Disease-Detection-System-main/
│   ├── Plant Disease Detection System for Sustainable Agriculture/
│   │   ├── create_test_model.py          # Script to create a test model
│   │   ├── Diseases.png                  # Image displaying various diseases
│   │   ├── main.py                       # Main Streamlit application script
│   │   ├── requirements.txt              # Python dependencies
│   │   ├── settings.json                 # Project settings (if any)
│   │   ├── test/                         # Directory containing test images
│   │   │   ├── ... (image files)         
│   │   ├── Test_plant_disease-checkpoint.ipynb # Jupyter notebook checkpoint
│   │   ├── Test_plant_disease.ipynb      # Jupyter notebook for testing
│   │   ├── train_model.py                # Script for training the model
│   │   ├── training_hist.json            # Training history (JSON)
│   │   └── venv310/                      # Python Virtual Environment
│   ├── requirements.txt                  # (Duplicated) Another requirements file
│   └── Screenshots/                      # Directory for application screenshots
│       ├── ... (screenshot files)
└── README.md
```

## Credits

This project was developed as part of a learning initiative in Plant Disease Detection using Deep Learning.
