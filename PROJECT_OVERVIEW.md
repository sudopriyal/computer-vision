| Technology | Use |
|---|---|
| NumPy | Numerical operations and coordinate calculations |
| Matplotlib | Visualising images, eye landmarks and gaze data |
| Kaggle | Finding eye-tracking datasets |
| Pandas | Managing calibration and training data |
| Scikit-image | Image processing and feature extraction |
| Scikit-learn | Gaze prediction and machine learning |
| MediaPipe | Detecting face, eyes and iris landmarks |
| OpenCV | Webcam access and real-time frame processing |
| PyAutoGUI | Moving the actual cursor and performing clicks |

7 Week Roadmap

Week 1: Matplotlib and NumPy for Computer Vision

Goal: Analysing and visualising image data.

> Day 1: Matplotlib Fundamentals
- Import Matplotlib and pyplot.
- Display images using plt.imshow().
- Create figures using plt.figure().
- Control figure dimensions using figsize.
- Save images using plt.savefig().

> Day 2: Image Visualisation
- Display RGB and grayscale images.
- Use colour maps.
- Control image interpolation.
- Hide and display axes.
- Compare original and processed images.

> Day 3: Subplots and Multiple Images
- Use plt.subplot().
- Use plt.subplots().
- Display multiple images in a grid.
- Compare image-processing outputs.
- Create organised visualisation layouts.

> Day 4: Image Histograms
- Calculate intensity histograms using NumPy.
- Plot grayscale histograms.
- Plot RGB histograms.
- Visualise pixel intensity distributions.
- Compare histograms before and after processing.

> Day 5: Advanced Data Visualisation with Pandas + Matplotlib
- Visualise coordinate positions.
- Plot multiple data series.
- Import large CSV datasets using Pandas
- Visualise real-world datasets using Pandas and Matplotlib
- Perform data analysis and visual storytelling

> Day 6: NumPy for Coordinate Processing
- Array indexing and slicing.
- Array reshaping.
- Normalisation.
- Mathematical operations on arrays.
- Calculate distances between coordinates.
- Work with coordinate pairs and matrices.

> Day 7: Mini Project — Image Analysis Dashboard

Build a program that:
- Loads an image.
- Displays the original and grayscale versions.
- Calculates its histogram.
- Applies basic image transformations.
- Displays multiple results together.
- Plots selected points and their coordinates.

Week 2: Kaggle, Pandas and Image Datasets

Goal: Learn to acquire, explore and prepare datasets for computer vision and machine learning.

> Day 8: Kaggle Fundamentals
- Create and configure a Kaggle account.
- Explore Kaggle datasets.
- Understand dataset descriptions and licences.
- Search for eye-tracking and gaze-estimation datasets.
- Identify suitable datasets.

> Day 9: Kaggle API
- Install the Kaggle Python package.
- Configure API authentication.
- Search and download datasets.
- Extract ZIP files using Python.
- Organise downloaded datasets.

> Day 10: Pandas Fundamentals
- Create and load DataFrames.
- Read CSV files.
- Inspect dataset information.
- Filter rows and columns.
- Handle missing values.
- Export processed data.

> Day 11: Image Dataset Exploration
- Load images using Pillow and Scikit-image.
- Inspect image dimensions.
- Count dataset samples.
- Display random image samples.
- Identify corrupted images.
- Explore image labels.

> Day 12: Working with Dataset Annotations
- Read image coordinates from CSV files.
- Understand image-to-label relationships.
- Work with bounding box coordinates.
- Work with gaze coordinates.
- Match images with their corresponding labels.

> Day 13: Preparing Machine Learning Datasets
- Convert image features into NumPy arrays.
- Normalise numerical features.
- Encode categorical labels.
- Separate features and targets.
- Split datasets into training and testing sets.

> Day 14: Mini Project — Eye Dataset Explorer

Build a program that:
- Downloads an eye-related dataset.
- Loads the images.
- Reads its annotations.
- Displays random eye images.
- Visualises available gaze coordinates.
- Generates dataset statistics.

Week 3: Scikit-image: Image Processing and Feature Extraction

Goal: Learn image-processing techniques and extract meaningful features from eye images.

> Day 15: Scikit-image Fundamentals
- Install and import Scikit-image.
- Load and save images using skimage.io.
- Convert RGB images into grayscale.
- Resize images using skimage.transform.
- Understand image data types and ranges.
> Day 16: Image Enhancement
- Apply histogram equalisation.
- Apply adaptive histogram equalisation.
- Use Gaussian filtering.
- Apply median filtering.
- Compare enhanced and original images.

> Day 17: Thresholding and Segmentation
- Global thresholding.
- Otsu thresholding.
- Adaptive/local thresholding.
- Binary image generation.
- Segment dark regions in eye images.

> Day 18: Morphological Processing
- Erosion.
- Dilation.
- Opening.
- Closing.
- Skeletonisation.
- Apply morphology to binary eye images.

> Day 19: Edge Detection
- Sobel filtering.
- Prewitt filtering.
- Canny edge detection.
- Laplacian filtering.
- Visualise eye boundaries and edges.

> Day 20: Feature Extraction
- Extract HOG features.
- Calculate Local Binary Patterns (LBP).
- Calculate GLCM texture features.
- Convert extracted features into numerical arrays.
- Visualise feature representations.

> Day 21: Mini Project — Eye Image Processing Pipeline

Build a program that:
1. Loads eye images.
2. Enhances image quality.
3. Converts images into grayscale.
4. Segments dark pupil regions.
5. Applies morphological operations.
6. Detects edges.
7. Extracts HOG and LBP features.
8. Visualises the processing results.

Week 4: MediaPipe and Real-Time Eye Detection

Goal: Detect your eyes and iris landmarks using a live webcam.

>Day 22: MediaPipe Fundamentals
- Install MediaPipe.
- Understand its Python API.
- Load the face landmark detection solution.
- Understand landmark coordinates.
- Detect facial landmarks from images.

> Day 23: Real-Time Face and Eye Detection
- Capture webcam frames.
- Detect faces in real time.
- Identify eye landmark regions.
- Extract left and right eye coordinates.
- Visualise detected landmarks.

> Day 24: Iris Landmark Detection
- Identify iris landmarks.
- Extract iris centre coordinates.
- Calculate iris position relative to the eye.
- Compare iris position in different gaze directions.
- Display iris tracking results.

> Day 25: Eye Region Extraction
- Extract left and right eye regions.
- Crop eye images.
- Resize eye regions.
- Display eye regions separately.
- Compare eye-region changes during movement.

> Day 26: Blink Detection
- Understand eye aspect ratio (EAR).
- Calculate distances between eye landmarks.
- Detect closed eyes.
- Detect blinking.
- Distinguish between open and closed eyes.

> Day 27: Real-Time Eye Movement Analysis
- Track iris coordinates continuously.
- Detect horizontal eye movement.
- Detect vertical eye movement.
- Track changes between consecutive frames.
- Display movement coordinates.

> Day 28: Mini Project — Real-Time Eye Tracker

Build a webcam application that:
- Detects your face.
- Locates both eyes.
- Tracks iris positions.
- Detects blinking.
- Displays real-time coordinates.
- Displays the current eye status.

Week 5: Scikit-learn and Gaze Estimation

Goal: Convert eye movement information into predicted screen positions.

> Day 29: Scikit-learn Fundamentals
- Install Scikit-learn.
- Understand estimators and transformers through code.
- Prepare feature arrays.
- Prepare target arrays.
- Train your first regression model.

> Day 30: Data Preprocessing
- Use StandardScaler().
- Use MinMaxScaler().
- Handle missing values.
- Prepare numerical features.
- Build preprocessing pipelines.

> Day 31: Regression Algorithms
- Linear Regression.
- Decision Tree Regressor.
- Random Forest Regressor.
- Support Vector Regression (SVR).
- Compare their predictions.

> Day 32: Model Evaluation
- Mean Absolute Error (MAE).
- Mean Squared Error (MSE).
- Root Mean Squared Error (RMSE).
- R² score.
- Visualise actual versus predicted coordinates.

> Day 33: Eye Tracking Calibration
- Create a calibration screen.
- Display target points on the screen.
- Collect iris coordinates while looking at each target.
- Record corresponding screen coordinates.
- Store calibration samples in CSV format.

> Day 34: Training a Gaze Estimation Model
- Prepare collected calibration data.
- Extract iris and eye-relative features.
- Train a regression model.
- Predict horizontal screen coordinates.
- Predict vertical screen coordinates.
- Save the trained model using joblib.

> Day 35: Mini Project — Gaze Prediction System

Build a program that:
1. Collects calibration data.
2. Extracts eye features.
3. Trains a regression model.
4. Predicts screen positions.
5. Compares predicted and actual positions.
6. Displays prediction errors.

Week 6: Cursor Control and Computer Interaction

Goal: Connect your gaze estimation system to actual computer operations.

> Day 36: PyAutoGUI Fundamentals
- Install PyAutoGUI.
- Get screen dimensions.
- Move the mouse cursor programmatically.
- Read current cursor coordinates.
- Perform left clicks.
- Perform right clicks.
- Understand the failsafe mechanism.

> Day 37: Connecting Gaze Coordinates to Cursor Coordinates
- Read predicted gaze coordinates.
- Map gaze coordinates to screen coordinates.
- Handle different screen resolutions.
- Move the cursor based on eye position.
- Test cursor movement in real time.

> Day 38: Cursor Smoothing
- Understand why cursor movement can be unstable.
- Implement moving average filtering.
- Apply exponential smoothing.
- Reduce sudden cursor jumps.
- Experiment with sensitivity.

> Day 39: Blink-Based Clicking
- Integrate blink detection with cursor control.
- Detect intentional blinks.
- Implement left-click functionality.
- Add a cooldown between clicks.
- Prevent accidental repeated clicking.

> Day 40: Dwell Clicking
- Detect when the gaze remains at a position.
- Implement a dwell timer.
- Trigger clicks after a defined duration.
- Reset the timer when gaze moves.
- Prevent accidental clicks.

> Day 41: Scrolling and Additional Controls
- Detect intentional vertical eye gestures.
- Implement scrolling.
- Add right-click functionality using a distinct gesture.
- Add a pause/resume control.
- Prevent conflicting gestures.

> Day 42: Mini Project — Basic Eye-Controlled Mouse

Build a system that:
- Tracks your eyes using the webcam.
- Estimates gaze coordinates.
- Moves your cursor.
- Detects intentional blinks.
- Performs clicks.
- Supports dwell clicking.
- Allows you to enable and disable eye control.

Week 7: Final Project: Complete Eye-Controlled Computer Interface

Goal: Turn your working prototype into a usable application

> Day 43: Improving Eye Tracking Accuracy
- Improve calibration.
- Collect more calibration samples.
- Test different gaze positions.
- Handle head movement.
- Test different lighting conditions.

> Day 44: Improving Cursor Stability
- Fine-tune smoothing algorithms.
- Implement cursor movement thresholds.
- Reduce jitter.
- Prevent sudden coordinate jumps.
- Test continuous cursor movement.

> Day 45: Improving Gesture Recognition
- Improve blink detection.
- Distinguish normal blinking from intentional gestures.
- Implement gesture cooldowns.
- Prevent accidental clicks.
- Test multiple gestures.

> Day 46: Application Interface
- Create a simple control interface using Tkinter.
- Add start and stop buttons.
- Add calibration controls.
- Add cursor sensitivity settings.
- Display tracking status.
- Provide an emergency exit.

> Day 47: System Integration
- Combine MediaPipe and gaze estimation.
- Integrate PyAutoGUI.
- Integrate blink detection.
- Integrate dwell clicking.
- Integrate scrolling.
- Organise the application into separate Python modules.

> Day 48: Testing and Performance Evaluation
- Test different screen locations.
- Measure prediction error.
- Test cursor stability.
- Test click accuracy.
- Test performance under different lighting conditions.
- Identify and fix failures.

> Day 49: Final Project Completion
- Clean up the code.
- Organise project files.
- Add error handling.
- Write project documentation.
- Create a demonstration.
- Record a video of the complete application working.


eye-controlled-computer-interface/
│
├── datasets/
│   ├── calibration/
│   └── kaggle/
│
├── models/
│   └── gaze_model.pkl
│
├── src/
│   ├── camera.py
│   ├── face_detection.py
│   ├── eye_tracking.py
│   ├── blink_detection.py
│   ├── calibration.py
│   ├── gaze_estimation.py
│   ├── cursor_control.py
│   ├── gesture_control.py
│   └── interface.py
│
├── main.py
├── requirements.txt
└── README.md