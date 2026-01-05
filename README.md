##### \# Gesture-Pass-asl-auth

##### 

##### Real-time ASL gesture password authentication using MediaPipe Hands + Deep Learning.

##### 

##### 

##### 📌 Overview

##### GesturePass is a biometric-style authentication system where users create and enter passwords using American Sign Language (ASL) hand signs instead of typing.

##### 

##### The system:

##### \- Detects hands in real time using MediaPipe Hands

##### \- Predicts ASL letters using a trained TensorFlow/Keras model (`asl\_model.h5`)

##### \- Builds a password from a sequence of recognized letters

##### \- Stores passwords securely using SHA-256 hashing

##### \- Authenticates users by comparing the hash of the entered ASL sequence to the stored hash

##### 

##### 📂 Dataset Used

##### Model training is based on the following Kaggle dataset/code:

##### 

##### https://www.kaggle.com/code/alfathterry/american-sign-language-real-time-detection

##### 

##### 

##### 📁 Repository Structure (Minimal \& Professional)

##### Gesture-Pass-asl-auth/

##### ├── asl\_password.py Main application (create + login)

##### ├── asl\_model.h5 Trained ASL recognition model

##### ├── requirements.txt  Dependencies

##### ├── .gitignore  Excludes dataset/password DB, etc.

##### └── assets/

##### &nbsp;     └── gesturepass\_pipeline.png  Pipeline diagram

##### 

##### > Note: The local password database file (`asl\_passwords.json`) is generated at runtime and should NOT be committed to GitHub.

##### 

##### 

##### ✅ Requirements

##### \- Python 3.9+ recommended

##### \- Webcam (built-in or external)

##### 

##### 

##### 🔧 Installation

##### 

##### 1\) Clone the repo

##### ```bash

##### git clone https://github.com/YashwinReddy29/Gesture-Pass-asl-auth.git

##### cd Gesture-Pass-asl-auth

##### 2\) Install dependencies

##### bash

##### pip install -r requirements.txt

##### 3\) Ensure model file exists

##### Make sure asl\_model.h5 is in the project root directory.

##### 

##### ▶️ Run the Application

##### bash

##### python asl\_password.py

##### You will see a menu:

##### 

##### pgsql

##### Copy code

##### 1\) Create new ASL password

##### 2\) Login with ASL

##### 3\) Login with keyboard (debug)

##### 🧑‍🏫 Create a Password (ASL)

##### Choose Option 1

##### 

##### Enter a username

##### 

##### Enter desired password length

##### 

##### Webcam opens and predicts letters

##### 

##### Keyboard Controls (during camera window)

##### c = confirm current predicted letter (adds to password)

##### 

##### u = undo last confirmed letter

##### 

##### q = quit without saving

##### 

##### After reaching the chosen length, the password is hashed and saved.

##### 

##### 🔐 Login / Authenticate (ASL)

##### Choose Option 2

##### 

##### Enter username

##### 

##### Sign the same letter sequence again

##### 

##### Confirm each letter using c

##### 

##### Authentication succeeds if:

##### 

##### SHA-256(entered\_password) == stored\_hash

##### 

##### 🔒 Security Notes

##### Passwords are never stored in plaintext

##### 

##### Passwords are stored as SHA-256 hashes

##### 

##### The password database file (local) is:

##### 

##### asl\_passwords.json (auto-created at runtime)

##### 

##### should be ignored by .gitignore and not uploaded to GitHub

##### 

##### 🧠 Technologies Used

##### Python

##### 

##### OpenCV

##### 

##### MediaPipe Hands

##### 

##### TensorFlow / Keras

##### 

##### NumPy

##### 

##### 🚀 Future Improvements

##### Improve robustness under low light and complex backgrounds

##### 

##### Support dynamic gestures (motion-based ASL signs)

##### 

##### Add GUI (Tkinter / Web UI)

##### 

##### Liveness detection against spoofing

##### 

##### 📄 License

##### For educational and academic use.

##### 

##### Also fix `requirements.txt` (make sure it contains)

##### ```txt

##### opencv-python

##### mediapipe

##### tensorflow

##### numpy

