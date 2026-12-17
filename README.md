 <div align="center">

# 🎓 SnapClass — Smart AI-Powered Classroom Attendance System

### Making classroom attendance simpler with AI-powered face and voice recognition.

**Capture classroom photos, identify registered students, and manage attendance through a single web application.**

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-Web%20App-FF4B4B?logo=streamlit&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3ECF8E?logo=supabase&logoColor=white)
![Dlib](https://img.shields.io/badge/Face%20Recognition-Dlib-orange)
![Scikit-learn](https://img.shields.io/badge/ML-Scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![Status](https://img.shields.io/badge/Project-Academic%20Project-blue)

[Overview](#-overview) • [Features](#-key-features) • [How It Works](#-how-it-works) • [Tech Stack](#-technology-stack) • [Installation](#-getting-started) • [Usage](#-how-to-use) • [Project Structure](#-project-structure)

</div>

---

## 📖 Overview

Taking attendance manually in a classroom can be time-consuming, especially when a large number of students are present. It also leaves room for errors and proxy attendance.

**SnapClass** is a web-based attendance management system that uses artificial intelligence to simplify this process. Teachers can capture or upload classroom photographs, and the system uses facial recognition to identify registered students. Attendance results can then be reviewed and saved to a cloud database.

The application also includes a voice-based attendance feature that uses registered voice profiles to identify students from classroom audio.

SnapClass provides separate portals for teachers and students, making it easier to manage subjects, student enrolments, and attendance records in one place.

## 🚀 Key Features

| Feature | Description |
|---|---|
| 📸 Classroom Photo Attendance | Capture a classroom photo or upload multiple images for face recognition. |
| 🧠 AI-Based Face Recognition | Detect faces and generate 128-dimensional facial embeddings using Dlib. |
| 🎯 SVM-Based Identification | Use a linear Support Vector Machine to classify detected faces into registered student identities. |
| 📏 Face Verification | Apply Euclidean distance verification with a threshold of 0.6 before accepting a predicted identity. |
| 🎙️ Voice Attendance | Includes a voice-recognition pipeline using Resemblyzer and Librosa. |
| 👨‍🏫 Teacher Portal | Create subjects, share enrolment links, process attendance, and view attendance records. |
| 🎓 Student Portal | Register a facial profile, enrol in subjects, and view attendance statistics. |
| 🔗 QR-Based Enrolment | Share subject enrolment links and QR codes with students. |
| ☁️ Cloud Database | Store student profiles, subject details, and attendance records using Supabase. |
| 🔐 Separate User Portals | Provide different interfaces for teachers and students. |

## 🔬 How It Works

SnapClass combines facial feature extraction, machine learning-based identification, and distance-based verification to process classroom photographs.

### 1. Face Recognition Workflow

```mermaid
flowchart TD
    A["📸 Classroom Photo"] --> B["Dlib Face Detection"]
    B --> C["Facial Landmark Detection"]
    C --> D["128-D Facial Embedding"]
    D --> E["Linear SVM Classification"]
    E --> F["Predicted Student Identity"]
    F --> G["Euclidean Distance Verification"]
    G --> H{"Distance ≤ 0.6?"}
    H -->|Yes| I["Recognized Student"]
    H -->|No| J["Rejected / Unknown Face"]
    I --> K["Check Selected Subject Enrolment"]
    K --> L["Prepare Attendance Records"]
    L --> M["Teacher Reviews Results"]
    M --> N["Save to Supabase"]
```

### 2. Understanding the Face Recognition Process

**Step 1 — Face Detection**

When a teacher captures or uploads a classroom photograph, the system uses Dlib's frontal face detector to locate faces in the image.

**Step 2 — Facial Landmark Detection**

Dlib's shape predictor identifies facial landmarks. These landmarks are used by the face recognition model to generate a consistent facial representation.

**Step 3 — Facial Embedding Extraction**

The Dlib face recognition model converts each detected face into a numerical vector containing 128 facial features.

**Step 4 — SVM-Based Student Identification**

The system retrieves registered student embeddings from Supabase and trains a Support Vector Machine (SVM) using a linear kernel.

The trained classifier predicts the most likely student identity for each detected face.

**Step 5 — Euclidean Distance Verification**

After classification, the system calculates the Euclidean distance between the detected face embedding and the stored embedding selected for the predicted student.

The current acceptance threshold is **0.6**:

- Distance ≤ 0.6: The predicted identity is accepted.
- Distance > 0.6: The prediction is rejected.

This verification step helps prevent every SVM prediction from being automatically accepted.

**Step 6 — Subject-Based Attendance Processing**

After face identification, the system checks the recognized student IDs against the enrolment list of the subject selected by the teacher.

Only students belonging to that subject are considered when preparing its attendance records.

**Step 7 — Attendance Review and Storage**

The teacher can review the generated attendance results before confirming and saving the records to Supabase.

> **Technical note:** The current face classifier is trained using registered student embeddings across the database, not only students enrolled in the selected subject. Subject enrolment is checked later during attendance processing. The distance verification currently uses the first stored training embedding for the predicted student.

### 3. Voice-Based Attendance Workflow

SnapClass also includes a voice-based attendance module.

```mermaid
flowchart TD
    A["🎙️ Record Classroom Audio"] --> B["Audio Preprocessing"]
    B --> C["Voice Activity Segmentation"]
    C --> D["Voice Embedding Extraction"]
    D --> E["Compare with Enrolled Voice Profiles"]
    E --> F["Cosine Similarity"]
    F --> G{"Similarity ≥ 0.65?"}
    G -->|Yes| H["Recognized Student"]
    G -->|No| I["Unrecognized Speaker"]
    H --> J["Prepare Attendance Results"]
    J --> K["Teacher Reviews and Confirms"]
    K --> L["Supabase Database"]
```

The voice module uses:

- **Resemblyzer** for voice embedding generation.
- **Librosa** for audio loading and processing.
- **NumPy** for similarity calculations.

Students can optionally register a voice profile while creating their account. Teachers can select a subject and record classroom audio for voice-based identification.

**Note:** The voice attendance pipeline is currently experimental and requires further testing and code corrections before it should be used for actual attendance records.

---

## 🛠️ Technology Stack

| Component | Technology | Purpose |
|---|---|---|
| Programming Language | Python | Application development |
| Web Framework | Streamlit | Interactive web application |
| Face Detection | Dlib | Detect faces in classroom images |
| Facial Embeddings | Dlib Face Recognition Model | Extract 128-dimensional facial features |
| Machine Learning | Scikit-learn | Train the SVM classifier |
| Numerical Processing | NumPy | Embedding and distance calculations |
| Image Processing | Pillow | Read and process images |
| Voice Processing | Librosa | Audio loading and preprocessing |
| Voice Recognition | Resemblyzer | Generate voice embeddings |
| Database | Supabase | Store application data |
| Database Engine | PostgreSQL | Relational data storage |
| Authentication Security | Bcrypt | Hash teacher passwords |
| QR Code Generation | Segno | Generate subject enrolment QR codes |

---

## ⚙️ Getting Started

Follow these steps to run SnapClass on your local machine.

### Prerequisites

Before installing the project, make sure you have:

- Python installed.
- Git installed.
- A Supabase account and project.
- An internet connection for database access and dependency installation.

### 1. Clone the Repository

```bash
git clone https://github.com/mahboob-alam2027/Smart-AI-Class-Attendance.git

cd Smart-AI-Class-Attendance
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows**

```bash
venv\Scripts\activate
```

**Linux / macOS**

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

The project uses Dlib and its pretrained face recognition models. If installation fails, check the troubleshooting section below.

### 4. Configure Supabase

SnapClass uses Supabase as its cloud database.

1. Create a project at [Supabase](https://supabase.com/).
2. Open your project's API settings.
3. Copy the project URL and API key.
4. Create a `.streamlit` folder in the project root.
5. Inside that folder, create a file named `secrets.toml`.

Your directory should look like this:

```text
Smart-AI-Class-Attendance/
│
├── .streamlit/
│   └── secrets.toml
│
├── app.py
├── requirements.txt
└── src/
```

Add your Supabase credentials to `secrets.toml`:

```toml
SUPABSE_URL = "your_supabase_project_url"
SUPABSE_KEY = "your_supabase_api_key"
```

**Important:** The application currently reads the secret names `SUPABSE_URL` and `SUPABSE_KEY` from Streamlit secrets. Keep these names exactly as shown unless you also update the application code.

Never upload your actual database credentials to GitHub. Add `.streamlit/secrets.toml` to your `.gitignore` file.

### 5. Run the Application

From the project root, execute:

```bash
streamlit run app.py
```

The application will be available at:

```text
http://localhost:8501
```

---

## 📘 How to Use SnapClass

### 👨‍🏫 Teacher Portal

The teacher portal provides the tools required to manage subjects and attendance.

**Step 1 — Register or Log In**

Open the Teacher Portal and create an account or log in using your existing credentials.

**Step 2 — Create a Subject**

Create a subject by entering:

- Subject code
- Subject name
- Section

**Step 3 — Share the Subject**

Use the subject-sharing option to generate a QR code and enrolment link. Share these with students so they can join the subject.

**Step 4 — Take Attendance**

Select the subject for which attendance is required. Capture classroom photographs using the camera or upload image files.

**Step 5 — Process Attendance**

Run the face recognition workflow to detect and identify registered students.

**Step 6 — Review and Save**

Review the generated attendance results and confirm them to save the records to Supabase.

**Step 7 — View Attendance Records**

Use the Attendance Records section to access previously stored attendance information.

### 🎓 Student Portal

Students can use the student portal to register and manage their subject enrolments.

**Step 1 — Open the Student Portal**

Select the Student Portal from the home page.

**Step 2 — Register Your Profile**

Capture or upload a clear selfie. If the face is not recognized, the application provides an option to create a new student profile.

Enter your name and register your facial profile. Voice registration is optional.

**Step 3 — Enrol in a Subject**

Enter the subject code shared by your teacher or use the subject enrolment link.

**Step 4 — View Your Attendance**

The dashboard displays your enrolled subjects and attendance statistics.

---

## 📁 Project Structure

The project follows a modular structure to separate the user interface, database operations, and AI processing pipelines.

```text
Smart-AI-Class-Attendance/
│
├── app.py
├── requirements.txt
├── README.md
│
└── src/
    │
    ├── components/
    │   ├── dialog_add_photo.py
    │   ├── dialog_attendance_results.py
    │   ├── dialog_auto_enroll.py
    │   ├── dialog_create_subject.py
    │   ├── dialog_enroll.py
    │   ├── dialog_share_subject.py
    │   ├── dialog_voice_attendance.py
    │   ├── footer.py
    │   ├── header.py
    │   └── subject_card.py
    │
    ├── database/
    │   ├── config.py
    │   └── db.py
    │
    ├── pipelines/
    │   ├── face_pipeline.py
    │   └── voice_pipeline.py
    │
    ├── screens/
    │   ├── home_screen.py
    │   ├── student_screen.py
    │   └── teacher_screen.py
    │
    └── ui/
        └── base_layout.py
```

### Main Modules

| File / Folder | Responsibility |
|---|---|
| `app.py` | Main application entry point and portal navigation |
| `src/components/` | Reusable UI components, dialogs, and interaction elements |
| `src/database/config.py` | Supabase client configuration |
| `src/database/db.py` | Database queries and data management |
| `src/pipelines/face_pipeline.py` | Face detection, embedding extraction, SVM classification, and verification |
| `src/pipelines/voice_pipeline.py` | Voice embedding extraction and speaker identification |
| `src/screens/home_screen.py` | Main landing page |
| `src/screens/teacher_screen.py` | Teacher dashboard and attendance management |
| `src/screens/student_screen.py` | Student registration, login, and dashboard |
| `src/ui/base_layout.py` | Shared application layout and styling |

---

## 🔐 Privacy and Security

SnapClass processes facial and voice information, which should be handled responsibly.

- Obtain informed consent before collecting or processing biometric information.
- Protect Supabase credentials and never expose private API keys in public repositories.
- Restrict database access to authorized users.
- Follow applicable institutional policies and data-protection regulations.
- Review attendance results before saving them.
- Provide a way to correct attendance errors.

The system should be treated as an attendance assistance tool, not as a replacement for teacher supervision.

---

## ⚠️ Current Limitations

The project is actively being developed. Some areas require additional testing and improvement:

- Face recognition performance can vary with lighting, camera quality, face angle, and distance.
- The current SVM classifier uses registered students across the database rather than a subject-specific candidate set.
- The Euclidean distance threshold is fixed at `0.6` and has not been established through a documented calibration study.
- The current verification step uses the first stored embedding for the predicted student.
- Voice attendance requires further debugging and validation.
- The system does not currently implement dedicated liveness detection.

These limitations provide opportunities for future development and research.

---

## 🗺️ Future Improvements

- [ ] Improve face matching using multiple reference embeddings per student.
- [ ] Evaluate and optimize the face verification threshold.
- [ ] Explore subject-specific face recognition.
- [ ] Improve voice attendance reliability and accuracy.
- [ ] Add liveness detection to reduce photo-based spoofing.
- [ ] Add attendance report downloads in CSV and Excel formats.
- [ ] Develop attendance analytics and visual dashboards.
- [ ] Improve duplicate and incorrect attendance handling.
- [ ] Add automated testing and performance evaluation.
- [ ] Improve deployment and database security.

---

## 🤝 Contributing

Contributions, suggestions, and feedback are welcome.

If you would like to contribute:

1. Fork this repository.
2. Create a new branch.
3. Make your changes.
4. Commit your changes.
5. Push the branch to your fork.
6. Submit a Pull Request.

---

## 👨‍💻 Author

**Mahboob Alam**

[![GitHub](https://img.shields.io/badge/GitHub-mahboob--alam2027-181717?logo=github)](https://github.com/mahboob-alam2027)

---

<div align="center">

### ⭐ If you find this project interesting, consider giving the repository a star!

**Built to make classroom attendance smarter, simpler, and more manageable.**

</div>
