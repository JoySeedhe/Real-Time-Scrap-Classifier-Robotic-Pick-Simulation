# Real-Time Scrap Classifier Conveyor Simulation

## Project Overview

This project builds a mini simulation of an AI vision pipeline for an industrial scrap sorting system. It detects, classifies, and generates robotic pick-points for various types of waste using a YOLO-based object detection model and real-time conveyor simulation.

## Features

-   Multi-class scrap detection: trash, cardboard, paper, plastic, glass, metal
    
-   Robust YOLO model with data augmentation
    
-   Real-time conveyor simulation (image sequence at ~5 FPS)
    
-   Bounding box and confidence overlays on detected objects
    
-   Pick point generation: prints and overlays center coordinates per object
    
-   Fast demo compatible with Colab
    
-   Simple metrics and object counts printed per frame
    

## Workflow

1.  **Dataset Preparation**
    
    -   Used public garbage classification dataset (Kaggle)
        
    -   Preprocessed images and created YOLO-format labels
        
    -   Split into train/validation sets
        
2.  **Model Training**
    
    -   Trained YOLOv11 nano on cleaned images
        
    -   Applied heavy augmentation for robustness
        
3.  **Validation**
    
    -   Evaluated model on validation set
        
    -   Achieved mAP50 ≈ 0.59, per-class breakdown available
        
4.  **Real-Time Simulation**
    
    -   Simulates conveyor stream using image folder
        
    -   Runs model inference at ~5 FPS (adjustable), overlays bounding boxes/confidences
        
    -   Draws pick points (crosshair) at the center of each detected bounding box
        

## Key Results

- Metric
- Score
- mAP50
- 0.595
- mAP50-95
- 0.574

### Precision
- 0.455

### Recall
- 0.798
-   Model runs at ~5 FPS on NVIDIA T4 GPU in Colab  
-   High-confidence results for trash, plastic; lower for metal due to dataset imbalance
    

## How to Run

1.  Clone repo and follow the notebook step-by-step
2.  Upload your Kaggle API key and dataset on first run
    
3.  Train the model (can use provided best weights for demo)
    
4.  Run the simulation notebook cell for conveyor/test image stream
    
5.  For each frame, bounding boxes and pick points will appear; logs report latency
    

## Libraries Used

-   PyTorch
    
-   Ultralytics YOLO
    
-   OpenCV
    
-   NumPy
    
-   Matplotlib
    

## Challenges

-   Imbalanced dataset led to lower metrics in 'metal' and 'paper' classes
    
-   Colab disables  `cv2.imshow`; resolved using  `cv2_imshow`
    
-   Tuning augmentations for robustness vs. speed
    

## Optimizations & Next Steps

-   Add more data for under-represented classes
    
-   Try video/webcam stream (OpenCV) for truly live demo
    
-   Deploy on edge devices (Jetson Nano, etc.)
