# Cell Segmentation with YOLOv8

An end-to-end deep learning project for cell segmentation using YOLOv8 instance segmentation. This project implements a complete MLOps pipeline with modular components for data ingestion, validation, model training, and deployment.

## Author
**Mehul Mittal**  
AI/ML Engineer | Data Engineer  
📧 mehulmittal1299@gmail.com

## Overview

This project demonstrates a production-ready implementation of cell segmentation using YOLOv8, featuring:
- Modular architecture following MLOps best practices
- Automated data ingestion and validation
- Model training pipeline with YOLOv8
- Web-based inference interface
- Docker containerization for easy deployment
- Comprehensive logging and exception handling

## Features

- **Instance Segmentation**: Precise cell boundary detection using YOLOv8
- **Modular Pipeline**: Clean separation of concerns with dedicated components
- **Web Interface**: User-friendly Flask application for image upload and segmentation
- **Production Ready**: Docker support, logging, and error handling
- **Extensible**: Easy to adapt for other segmentation tasks

## Project Structure

1. constants
2. entity
3. components
4. pipelines
5. app.py


# How to run?
### STEPS:

Clone the repository

```bash
https://github.com/mehulmittal/Cell-Segmentation-YOLOv8
```
### STEP 01- Create a conda environment after opening the repository

```bash
conda create -n cell python=3.8 -y
```

```bash
conda activate cell
```


### STEP 02- install the requirements
```bash
pip install -r requirements.txt
```


```bash
# Finally run the following command
python app.py
```

Now,
```bash
open up you local host and port
```

## Technologies Used

- **Deep Learning**: YOLOv8, PyTorch
- **Web Framework**: Flask
- **Computer Vision**: OpenCV, PIL
- **Data Processing**: NumPy, Pandas
- **MLOps**: DVC (Data Version Control), custom pipeline components
- **Deployment**: Docker
- **Cloud**: Azure (configurable for AWS/GCP)

## Pipeline Components

### 1. Data Ingestion
- Downloads and extracts cell segmentation dataset
- Organizes data into training structure
- Handles data versioning

### 2. Data Validation
- Validates dataset structure and integrity
- Checks for required files and formats
- Generates validation status reports

### 3. Model Training
- Implements YOLOv8 instance segmentation training
- Configurable hyperparameters
- Saves trained model weights

### 4. Inference Pipeline
- Loads trained model
- Processes input images
- Returns segmented cell masks


# Docker Deployment

## Build and Run Locally:

```bash
docker build -t cell-segmentation:latest .
docker run -p 8080:8080 cell-segmentation:latest
```

## Deployment Steps:

1. Build the Docker image of the Source Code
2. Push the Docker image to Container Registry
3. Launch the Web App Server in Azure/AWS/GCP
4. Pull the Docker image from the container registry to Web App server and run 
