# 🧾 Answer Sheet Checking – Automated MCQ Evaluation System

An AI-powered system that automatically evaluates MCQ answer sheets using **Computer Vision (OpenCV)** and a **CNN model (TensorFlow/Keras)**.

---

## 🚀 Features

* 📷 Detects marked answers from scanned sheets
* 🧠 Uses CNN model to classify:

  * Confirmed
  * Crossed out
  * Empty
* 📊 Automatically calculates score
* 📁 Supports batch processing of student sheets
* 💾 Export results to CSV / Excel
* 🖥️ Simple GUI using Tkinter

---

## 🛠️ Tech Stack

* Python
* OpenCV
* TensorFlow / Keras
* NumPy / Pandas
* Tkinter (GUI)

---

## 📦 Installation

### 1. Clone the repository

```bash
git clone <your-repo-link>
cd Answer_Sheet_Checking-main
```

### 2. Create virtual environment (recommended)

```bash
python -m venv venv
venv\Scripts\activate   # Windows
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

Or manually install:

```bash
pip install opencv-python tensorflow pandas numpy pillow
```

---

## 📂 Project Structure

```
├── main.py                 # GUI + grading system
├── train_cnn.py           # CNN training script
├── cnn_model.h5           # Trained model
├── metadata/              # Generated metadata
├── prepared_dataset/      # Dataset for training
│   ├── train/
│   └── test/
```

---

## 🧠 Train the Model (Optional)

If you want to retrain the CNN model:

```bash
python train_cnn.py
```

Make sure dataset is structured like:

```
prepared_dataset/
  ├── train/
  │   ├── confirmed/
  │   ├── crossedout/
  │   └── empty/
  └── test/
```

This script () trains and saves `cnn_model.h5`.

---

## ▶️ Run the Application

```bash
python main.py
```

This launches a GUI () where you can:

1. Upload model answer sheet
2. Generate metadata
3. Upload student answer sheets folder
4. Select output format (CSV/XLSX)
5. Run grading



## ⚙️ How It Works

1. Model answer sheet is processed
2. CNN detects correct answers
3. Metadata is generated (JSON)
4. Student sheets are compared with metadata
5. Scores are calculated automatically


## 📊 Output Example

| Student | Score | Out of | Percentage |
| ------- | ----- | ------ | ---------- |
| A.jpg   | 3     | 4      | 75%        |


## ⚠️ Important Notes

* Ensure `cnn_model.h5` is in the root directory
* Image format must be `.jpg`, `.png`, or `.jpeg`
* Coordinates are fixed — sheet format must match template
* Good image quality improves accuracy

## 📌 Future Improvements

* Dynamic answer detection (no fixed coordinates)
* Web-based interface
* Support for more question types
* Improved accuracy with larger dataset



## 👨‍💻 Author

Vishal Kamboj

