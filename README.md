# Driver Drowsiness Detection 🚗😴

A deep learning–based Driver Drowsiness Detection system that identifies whether a driver is **Alert** or **Drowsy** using facial images.  
This project helps improve road safety by detecting signs of sleep during driving.

---

## 📌 Overview

This model is trained on a labeled dataset of driver face images.  
It learns visual patterns such as:
- Eye closure
- Yawning
- Facial relaxation
- Head posture

After training, the system can analyze a new image and predict the driver's state.

**If an image is provided, the model will automatically detect whether the driver is:**
- Alert
- Drowsy

---

## 🧠 How the Model Works

1. Collect and label driver images (Alert / Drowsy)
2. Preprocess images:
   - Resize
   - Normalize
   - Convert to array
3. Train a CNN model on the dataset
4. Save the trained model
5. Use the model to predict new images

---

## 📥 Input & Output

**Input:** Driver face image  
**Output:**  
- `Alert` – Driver is awake  
- `Drowsy` – Driver is sleepy  

---

## 🛠 Tech Stack

- Python
- TensorFlow / Keras (or PyTorch)
- OpenCV
- NumPy
- Pandas
- Matplotlib

---

## 📂 Project Structure

```
driver-drowsiness-detection/
│
├── dataset/
│   ├── alert/
│   └── drowsy/
│
├── model/
│   └── drowsiness_model.h5
│
├── train.py
├── predict.py
├── requirements.txt
└── README.md
```

---

## ▶️ Installation

### 1. Clone the repository
```bash
git clone https://github.com/your-username/driver-drowsiness-detection.git
cd driver-drowsiness-detection
```

### 2. Create virtual environment (optional)
```bash
python -m venv venv
source venv/bin/activate     # Mac/Linux
venv\Scripts\activate        # Windows
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

---

## 🏋️ Train the Model

```bash
python train.py
```

This will train the model and save it inside the **model/** folder.

---

## 🔍 Predict on New Image

```bash
python predict.py --image path_to_image.jpg
```

The model will output:
```
Prediction: Alert
```
or
```
Prediction: Drowsy
```

---

## 🚀 Future Improvements

- Real-time webcam detection
- Alarm system for drowsy driver
- Mobile or embedded deployment
- Integration with smart vehicle systems

---

## 📸 Use Cases

- Driver monitoring systems
- Fleet safety management
- Accident prevention
- AI-based automotive safety

---

## ⭐ Contribute

Feel free to fork this repository and improve the project.

---

## 📧 Contact

If you like this project, give it a ⭐ and connect with me!

GitHub: https://github.com/faizandev1
