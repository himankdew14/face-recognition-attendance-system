# Face Recognition Attendance System

A Python + OpenCV + Keras/TensorFlow based attendance system. Faces are
captured via a phone camera app, a CNN model is trained on the collected
images, and the trained model is used to mark attendance in real time.

## How the Project Works (Full Pipeline)

### 1. Create the folder structure
Before running anything, set up these two folders in your project root:
```
mkdir data
mkdir images
```
- `data/` — holds the Haar Cascade file used for face **detection**
  (`haarcascade_frontalface_default.xml`). This file locates a face in a
  photo/frame but does not identify *who* it is.
- `images/` — holds the raw face photos used to **train** the recognition
  model. Each person typically gets their own subfolder, e.g.
  `images/person_name/img1.jpg`, `images/person_name/img2.jpg`, etc.

### 2. Capture face images
Images were captured using a phone camera app and transferred to the
`images/` folder (about 100 photos per person, from different angles and
lighting for better accuracy). Alternatively, `collect_data.py` can capture
images directly from a webcam:
```bash
python collect_data.py
```
This script uses the Haar Cascade in `data/` to detect a face in each frame,
crops it, and saves it into `images/<person_name>/`.

**Tips for good capture:**
- Vary angle (front, slight left, slight right)
- Vary lighting (natural light, indoor light)
- Keep only one face per photo
- Aim for 80–150 images per person

### 3. Preprocess and consolidate the data
`consolidated_data.py` reads all images from `images/`, resizes/normalizes
them, and prepares them (with labels) for training.
```bash
python consolidated_data.py
```

### 4. Train the model
The CNN is trained on the consolidated data using Keras/TensorFlow. This
step produces the final trained file: `model.h5`.
```bash
python train_model.py
```
(If you don't have a separate `train_model.py`, this step may be included
inside `consolidated_data.py` — adjust the instructions to match your
actual script names.)

### 5. Run the attendance system
Once `model.h5` exists, run the live recognition + attendance logger:
```bash
python "attendance system.py"
```
This opens your webcam, detects faces using the Haar Cascade, identifies
them using `model.h5`, and logs attendance (e.g. to a CSV/Excel file with
name + timestamp).

### 6. (Optional) Standalone recognition test
`recognize.py` can be used to test recognition on a single image or webcam
feed without going through the full attendance workflow.
```bash
python recognize.py
```

## Project Structure
```
├── collect_data.py          # Captures face images into images/
├── consolidated_data.py     # Preprocesses images and (optionally) trains model
├── recognize.py             # Standalone recognition test script
├── attendance system.py     # Full attendance-marking application
├── data/
│   └── haarcascade_frontalface_default.xml
├── images/                  # Captured face images (NOT included in repo)
├── model.h5                 # Trained model (NOT included in repo)
├── requirements.txt
├── .gitignore
└── README.md
```

## ⚠️ Not Included in This Repo
For privacy and file-size reasons, the following are excluded via `.gitignore`:
- `images/` — real face photos of individuals
- `model.h5` — trained specifically on those faces, effectively encodes
  that person's identity

If you fork this project, follow steps 1–4 above to collect your own images
and train your own model before running the attendance system.

## Setup
```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
pip install -r requirements.txt
```

## Tech Stack
- Python
- OpenCV (face detection via Haar Cascade)
- Keras / TensorFlow (CNN model for recognition)
- NumPy / Pandas (data handling, attendance logging)

## License
MIT (or your preferred license)
