# AI-Powered Virtual Interviewer 🎙️🤖

An AI-driven mock interview platform that simulates a real interview experience — complete with a 3D avatar interviewer, voice-based Q&A, live proctoring, and AI-generated feedback reports.

Built with **FastAPI**, **DeepFace**, **Google Gemini**, and **MongoDB**.

---

## ✨ Features

- 🎭 **3D Avatar Interviewer** — an interactive 3D model (rendered via `model-viewer`) asks each question aloud using text-to-speech
- 🎙️ **Voice-Based Answers** — record spoken responses; audio is automatically transcribed to text
- 🧠 **AI-Powered Evaluation** — answers are scored and critiqued in real time using Google's Gemini API
- 🔒 **Face Verification Login** — DeepFace-based facial recognition confirms the candidate's identity before the interview begins
- 👁️ **Live Proctoring** — continuous webcam monitoring flags multiple faces or an absent candidate during the session
- 📊 **Real-Time Confidence Analysis** — periodic webcam frame analysis estimates the candidate's confidence/emotion throughout the interview
- 🚫 **Anti-Cheating Safeguards** — tab-switch detection and configurable warning thresholds, with automatic termination on repeated violations
- 📄 **Downloadable PDF Reports** — a personalized performance report is generated after each interview (via ReportLab)
- 🗄️ **Persistent History** — user accounts, question banks, and interview results are stored in MongoDB

---

## 🛠️ Tech Stack

| Layer                | Technology |
|-----------------------|------------|
| Backend               | FastAPI, Starlette, Jinja2 |
| Database              | MongoDB (via PyMongo) |
| AI Evaluation         | Google Generative AI (Gemini) |
| Face Recognition      | DeepFace, OpenCV |
| Speech-to-Text        | SpeechRecognition |
| Text-to-Speech        | gTTS, pyttsx3 |
| Audio Processing      | pydub, sounddevice, soundfile, PyAudio |
| PDF Reports           | ReportLab |
| 3D Avatar             | `<model-viewer>` (glTF/GLB) |
| Frontend              | HTML, CSS, vanilla JS |

---

## 📁 Project Structure

```
interviewer/
├── main.py                  # FastAPI app: routes, face verification, AI evaluation, PDF generation
├── requirements.txt
├── .env
├── .gitignore
├── readme.md
├── resume_interview.py
├── static/
│   ├── model.glb             # 3D interviewer avatar
│   └── face_images/           # Stored face verification images
└── templates/
    ├── login.html
    ├── hr_interview_page.html
    ├── resume_interview.html
    ├── register.html
    ├── verify_face.html
    ├── index.html
    ├── start_interview.html
    ├── interview.html          # Live interview UI (avatar, webcam, recorder)
    ├── check_interview_face.html
    └── report.html
```

---

## ⚙️ Setup & Installation

### 1. Clone the repository
```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
```

### 2. Create a virtual environment
```bash
python -m venv venv
source venv/bin/activate      # On Windows: venv\Scripts\activate
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

> **Note:** This project also requires `ffmpeg` (used by `pydub` for audio conversion). Install it via your system package manager, e.g. `sudo apt install ffmpeg` (Linux) or `brew install ffmpeg` (macOS).

### 4. Add your own credentials
This project needs a **Gemini API key**, a **MongoDB connection string**, and a **session secret key**. Open `main.py` and replace the three placeholders with your own values:

```python
GEMINI_API_KEY = "PUT_YOUR_GEMINI_API_KEY_HERE"
...
app.add_middleware(SessionMiddleware, secret_key="PUT_YOUR_OWN_RANDOM_SECRET_KEY_HERE")
...
client = MongoClient("PUT_YOUR_MONGODB_CONNECTION_STRING_HERE")
```

**How to get a Gemini API key:**
1. Go to [Google AI Studio](https://aistudio.google.com/app/apikey)
2. Sign in with a Google account and click **Create API key**
3. Copy the key and paste it in place of `PUT_YOUR_GEMINI_API_KEY_HERE`

**How to get a MongoDB connection string:**
1. Create a free cluster at [MongoDB Atlas](https://www.mongodb.com/cloud/atlas/register)
2. Under **Database Access**, create a database user with a username and password
3. Under **Network Access**, allow your IP (or `0.0.0.0/0` for testing)
4. Click **Connect → Drivers**, copy the connection string, and replace `<username>` and `<password>` with your actual credentials
5. Paste the full string in place of `PUT_YOUR_MONGODB_CONNECTION_STRING_HERE`

**How to set a session secret key:**
Any long random string works. You can generate one with:
```bash
python -c "import secrets; print(secrets.token_hex(32))"
```
Paste the result in place of `PUT_YOUR_OWN_RANDOM_SECRET_KEY_HERE`.

> ⚠️ **Important:** Once you fill in real values, do not commit them. If you ever accidentally push real keys to GitHub, rotate them immediately (generate a new Gemini key / change the MongoDB password) since public repos are scraped for exposed credentials within minutes.

### 5. Run the app
```bash
python -m uvicorn main:app --reload
```
The app will be available at `http://127.0.0.1:8000`.

---

## 🚀 Usage

1. **Register / Log in** — new users register with a face capture used for future verification.
2. **Verify Face** — before starting, the system confirms your identity against the stored image.
3. **Choose a Domain** — select the interview topic (e.g., Python, general, etc.).
4. **Take the Interview** — the 3D avatar asks each question aloud; answer by voice or text.
5. **Get Instant Feedback** — each answer is evaluated by Gemini immediately after submission.
6. **View Your Report** — after the final question, a report is generated with your accuracy, confidence, and downloadable PDF summary.

---

## 🔐 Security Notes

- Face verification and continuous webcam monitoring are used to reduce impersonation and cheating during interviews.
- Tab-switch detection and a configurable warning limit can terminate a session after repeated violations.
- **Do not commit real API keys or database credentials.** This repo ships with placeholder values in `main.py` (see Setup step 4) — fill them in locally after cloning, and never push your filled-in version back to a public repo. If you want an extra layer of safety, consider moving these into a `.env` file loaded via `python-dotenv` instead of editing `main.py` directly.

---


## 🙋 Contributing

Issues and pull requests are welcome. If you'd like to propose a major change, please open an issue first to discuss what you'd like to change.
