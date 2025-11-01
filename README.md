# 🧠 Face Concern Detector

### 🎯 Project Objective
A simple AI prototype that detects face concerns such as **acne, redness, dark circles, and wrinkles** using computer vision and deep learning (MTCNN + CNN model).

---

## ⚙️ Setup Instructions

### 1️⃣ Create Virtual Environment
```bash
python -m venv venv
2️⃣ Activate Virtual Environment
venv\Scripts\activate
3️⃣ Install Required Packages
How to Run the Project
jupyter lab
notebooks/face_concern_demo.ipynb
Testing the Model
sample_images/
Run the final cell in the notebook
for fname in os.listdir(SAMPLES_DIR):
    if fname.lower().endswith(('.jpg','.png','.jpeg')):
        path = os.path.join(SAMPLES_DIR, fname)
        print('Running:', fname)
        s = run_on_image(path)
        print('Scores:', s)
Output will look like this:
Running: acne_face.jpg
Scores: {'acne': 61, 'redness': 14, 'dark_circles': 33, 'wrinkles': 9}
Dependencies
Main libraries used:
opencv-python
torch
torchvision
tensorflow
mtcnn
matplotlib
numpy
pillow
To install them manually:
pip install opencv-python torch torchvision tensorflow mtcnn matplotlib numpy pillow
