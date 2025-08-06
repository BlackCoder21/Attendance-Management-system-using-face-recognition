# 🖼️ Face-Based Attendance System using Python & OpenCV

A **face recognition–based attendance system** built with **Python, OpenCV, and Machine Learning** to automate the process of marking attendance. The system captures faces, trains them, and records attendance in CSV files.

---

## 📌 Features

* 📷 **Face Registration** – Register new students with ID and name
* 🖥 **Model Training** – Train the system on captured images
* ✅ **Automatic Attendance** – Mark attendance using real-time face recognition
* 📂 **Attendance Records** – Stores subject-wise attendance in CSV format
* 🗂 **Simple UI** – Easy-to-use interface for students and administrators

---

## 🚀 How to Run

1. **Download or Clone Repository**

   ```bash
   git clone https://github.com/YourUserName/Face-Attendance-System.git
   cd Face-Attendance-System
   ```

2. **Install Dependencies**

   ```bash
   pip install -r requirements.txt
   ```

3. **Setup Project Structure**

   * Create a folder named `TrainingImage` in the project root.

4. **Update File Paths**

   * Open `attendance.py` and `automaticAttendance.py`
   * Change file paths according to your system

5. **Run the Application**

   ```bash
   python attendance.py
   ```

---

## 📖 Project Flow

1. **Register Face**

   * Click **"Register New Student"**
   * Enter **ID** and **Name** → Click **"Take Image"**
   * System captures up to 50 images (you can change the number)
   * Images are saved in `TrainingImage/`

2. **Train the Model**

   * Click **"Train Image"**
   * Converts all images to numeric data for recognition
   * Training time depends on your system performance

3. **Mark Attendance**

   * Click **"Automatic Attendance"**
   * Enter **subject name**
   * System recognizes faces and marks attendance in CSV file

4. **View Attendance**

   * Click **"View Attendance"** to see tabular attendance records

---

## 📂 Project Structure

```
.
├── TrainingImage/         # Stores registered student images
├── attendance.py          # Main application
├── automaticAttendance.py # Automatic face recognition attendance
├── requirements.txt       # Dependencies
├── Project Snap/          # UI screenshots
└── README.md
```

---

## ⭐ Support the Project

If you like this project, **follow me** and give a ⭐ to support further development.