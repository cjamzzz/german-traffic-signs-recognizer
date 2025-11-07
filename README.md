# GTSRB Traffic Sign Recognition

This project implements a Convolutional Neural Network (CNN) capable of recognizing German traffic signs using the [GTSRB dataset (German Traffic Sign Recognition Benchmark)](https://benchmark.ini.rub.de/gtsrb_news.html).  
It includes two main components:
- A **Jupyter notebook** (`model_creation.ipynb`) that trains the CNN model.
- A **real-time detection script** (`camera.py`) that uses your computer’s webcam to identify traffic signs with the trained model.

---

## Model Training

The notebook `model_creation.ipynb`:
- Loads and preprocesses the GTSRB dataset.
- Converts the traffic sign images to grayscale and resizes them to 30×30.
- Defines, trains, and evaluates a CNN using TensorFlow/Keras.
- Saves the trained model (e.g., `my_model3`) for later use in real-time detection.

You can retrain or fine-tune the model by opening the notebook in Jupyter and running all cells.

---

## Real-Time Detection

The `camera.py` script:
- Loads the trained CNN model (`my_model3`).
- Opens your webcam using OpenCV.
- Detects potential traffic signs in the video stream using contour analysis.
- Classifies the detected regions with the CNN.
- Displays the predicted traffic sign name and confidence level directly on the video feed.

To run it:
```bash
python camera.py
```

## Requirements

This project requires Python 3.8.
It’s recommended to use a virtual environment to keep dependencies isolated.

Install the dependencies with 
```bash
pip install -r requirements.txt
```

## Examples

Here are some example detections made by the model:

![Example 1](example_01.png)
![Example 2](example_02.png)


## More Information

For a detailed breakdown of the CNN architecture, layer design, and their impact on classification accuracy, refer to the report **[`defensa_final.pdf`](defensa_final.pdf)** *(Spanish only)*.

