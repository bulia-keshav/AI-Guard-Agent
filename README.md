# AI Room Guard - Assignment 2

An intelligent security system that combines speech recognition, face recognition, and AI-powered escalating dialogue to monitor and respond to intruders in real-time.

## 🎯 Features

### 1. Voice Activation System
- **Speech Recognition**: Uses Google Speech Recognition API to detect activation commands
- **Activation Commands**: "Guard my room", "Activate guard", "Turn on guard"
- **Deactivation Commands**: "Stop guarding", "Deactivate guard", "Turn off guard"
- **Keyboard Control**: Press 'A' to toggle guard mode during video monitoring

### 2. Face Recognition & Trusted User Management
- **Deep Learning Face Recognition**: Powered by DeepFace with FaceNet model
- **Trusted User Database**: Enroll and manage authorized users
- **Real-time Detection**: Haar Cascade for fast face detection (every frame)
- **Smart Recognition**: DeepFace verification every 30 frames (prevents freezing)
- **Enrollment Options**:
  - Enroll from webcam (live capture)
  - Enroll from image file
  - Remove users from database

### 3. Intelligent Escalation System
- **3-Level Escalation**: Each level has 2 unique warnings
- **AI-Generated Warnings**: Uses Groq API (Llama-3.1-8b-instant) for dynamic responses
- **Fallback System**: Pre-defined canned responses if LLM unavailable
- **Escalation Persistence**: Maintains level even if intruder temporarily leaves
- **Total Flow**: L1W1 → L1W2 → L2W1 → L2W2 → L3W1 → L3W2 → Terminate

#### Escalation Levels:
- **Level 1 (Polite)**: "Who are you? What is your purpose here?"
- **Level 2 (Firm)**: "You are not authorized. Leave immediately!"
- **Level 3 (Final Warning)**: "Police notified. Authorities on their way!"

### 4. Text-to-Speech Alerts
- **Primary TTS**: Google Text-to-Speech (gTTS) - high quality, online
- **Fallback TTS**: pyttsx3 - offline alternative
- **Real-time Audio**: Plays warnings through speakers via pygame

## 📋 System Requirements

### Hardware
- Webcam (for face detection)
- Microphone (for voice commands)
- Speakers (for audio warnings)

### Software
- Python 3.8+
- Windows/Linux/macOS
- Internet connection (for Google services)

## 🔧 Installation

### 1. Clone or Download
```bash
cd "c:\Users\Om\IIT Bombay\EE 782\assignment-2"
```

### 2. Install Dependencies

Run the following cells in the Jupyter notebook, or install manually:

```bash
# Speech Recognition
pip install SpeechRecognition pyaudio

# Face Recognition
pip install opencv-python pillow numpy deepface tf-keras

# TTS and LLM
pip install gtts pyttsx3 groq pygame python-dotenv
```

### 3. Configure API Keys

Create a `.env` file in the project directory:

```env
GROQ_API_KEY=your_groq_api_key_here
```

Get a free Groq API key from: https://console.groq.com/keys

## 🚀 Usage

### Quick Start

1. **Open the Notebook**: `script.ipynb`
2. **Run Setup Cells**: Execute cells 1-19 to initialize all components
3. **Enroll Trusted Users**: Run cell 27 (Interactive Enrollment)
4. **Start the System**: Run cell 46 to launch the integrated guard system

### Enrollment Process

```python
# Option 1: Enroll from webcam
enroll_from_webcam('John')

# Option 2: Enroll from image file
enroll_from_file('Jane', 'path/to/photo.jpg')

# List enrolled users
user_db.list_users()

# Remove a user
user_db.remove_user('John')
```

### Running the Guard System

```python
# Run for 120 seconds with 5-second warning intervals
run_integrated_guard_system(duration=120, escalation_interval=5)
```

**Controls:**
- Press **'A'** to activate/deactivate guard mode
- Press **ESC** to stop the system

## 📊 System Architecture

```
┌─────────────────────────────────────────────────────────┐
│                   AI ROOM GUARD SYSTEM                  │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────┐ │
│  │   Webcam     │───▶│ Face Detect  │───▶│ DeepFace │ │
│  │  (OpenCV)    │    │ (Haar Cascade)│    │(FaceNet) │ │
│  └──────────────┘    └──────────────┘    └──────────┘ │
│         │                    │                  │      │
│         ▼                    ▼                  ▼      │
│  ┌──────────────────────────────────────────────────┐ │
│  │          Real-time Video Display                 │ │
│  │  • Status: ACTIVE/INACTIVE                       │ │
│  │  • Face boxes: Green (trusted) / Red (unknown)   │ │
│  │  • Alert: Level & Warning counter                │ │
│  └──────────────────────────────────────────────────┘ │
│                           │                            │
│                           ▼                            │
│            ┌──────────────────────────┐               │
│            │  Unknown Person Detected? │               │
│            └──────────┬───────────────┘               │
│                       │ YES                            │
│                       ▼                                │
│         ┌─────────────────────────────┐               │
│         │   Escalation Manager        │               │
│         │  • Level: 0 → 1 → 2 → 3     │               │
│         │  • Warnings: 2 per level    │               │
│         │  • Timer: 5s intervals      │               │
│         └─────────┬───────────────────┘               │
│                   ▼                                    │
│         ┌─────────────────────┐                       │
│         │  LLM Response Gen   │                       │
│         │  (Groq/Llama-3.1)   │                       │
│         └─────────┬───────────┘                       │
│                   ▼                                    │
│         ┌─────────────────────┐                       │
│         │   Text-to-Speech    │                       │
│         │   (gTTS/pyttsx3)    │                       │
│         └─────────────────────┘                       │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

## 🔐 Security Features

### Persistent Escalation
- **Memory**: System remembers escalation level even if intruder leaves temporarily
- **No Reset**: Prevents gaming the system by leaving and returning
- **Timeout**: Can be customized per use case

### Smart Warning System
- **Unique Warnings**: Each warning is contextually different
- **No Repetition**: AI generates varied responses at each level
- **Natural Language**: Warnings sound human-like, not robotic

### Performance Optimization
- **Cached Recognition**: Recognition results cached for 2 seconds
- **Throttled Processing**: DeepFace only runs every 30 frames
- **Smooth Video**: No freezing during face recognition

## 📁 Project Structure

```
assignment-2/
├── script.ipynb              # Main Jupyter notebook with all code
├── README.md                 # This file
├── .env                      # API keys (create this)
├── trusted_faces/            # Trusted user database (auto-created)
│   ├── User1.jpg
│   ├── User2.jpg
│   └── trusted_users_db.pkl
└── diagrams/                 # System architecture diagrams (optional)
```

## 🎓 Technical Details

### Libraries & APIs
- **Speech Recognition**: Google Speech Recognition API
- **Face Detection**: OpenCV Haar Cascade Classifier
- **Face Recognition**: DeepFace (FaceNet model, 0.4 threshold)
- **LLM**: Groq API (Llama-3.1-8b-instant, temp=0.7, max_tokens=50)
- **TTS**: gTTS (primary), pyttsx3 (fallback)
- **Audio Playback**: pygame.mixer

### Performance Metrics
- **Face Detection**: ~30 FPS (real-time, every frame)
- **Face Recognition**: 1 FPS (every 30 frames, prevents freezing)
- **Warning Interval**: 5 seconds (configurable)
- **Total Escalation Time**: 30 seconds (6 warnings × 5 seconds)

### Configuration Parameters
```python
run_integrated_guard_system(
    duration=120,           # Total runtime in seconds
    escalation_interval=5   # Time between warnings in seconds
)
```

## 🐛 Troubleshooting

### Camera Freezes
- **Cause**: DeepFace recognition is CPU-intensive
- **Solution**: Already implemented - recognition only runs every 30 frames
- **Verify**: Check that frame counter logic is working

### No Audio Output
- **Cause**: Internet connection required for gTTS
- **Solution**: Falls back to pyttsx3 automatically
- **Manual Fix**: Set `use_gtts=False` in `speak_text()` calls

### Face Recognition Inaccurate
- **Cause**: Poor lighting, angle, or low-quality enrollment photo
- **Solution**: 
  - Ensure good lighting during enrollment
  - Capture face straight-on
  - Adjust threshold in `recognize_face()` (default 0.4)

### Microphone Not Working
- **Cause**: Permissions or device not detected
- **Solution**: 
  - Check Windows/OS microphone permissions
  - Run cell 3 to test microphone access
  - Select correct device from list

### LLM Responses Repetitive
- **Cause**: Groq API error or network issue
- **Solution**: 
  - Check internet connection
  - Verify GROQ_API_KEY in .env
  - Falls back to canned responses automatically

## 📝 Workflow Example

### Typical Session
1. **Start System**: `run_integrated_guard_system(duration=120, escalation_interval=5)`
2. **Video Window Opens**: Shows "INACTIVE (Press 'A' to activate)"
3. **Activate Guard**: Press 'A' key
4. **System Speaks**: "Guard mode activated. Monitoring for intruders."
5. **Trusted User Enters**: Green box, "Welcome John!"
6. **Unknown Person Enters**: Red box, Level 1 Warning 1
7. **5 Seconds Pass**: Level 1 Warning 2
8. **5 Seconds Pass**: Escalates to Level 2 Warning 1
9. **Continues...**: L2W2 → L3W1 → L3W2 → System Terminates

## 🤝 Contributing

This is an academic project for IIT Bombay EE 782. 

## 📄 License

Educational use only - IIT Bombay Assignment 2

## 👨‍💻 Author

**Om**  
IIT Bombay - EE 782  
October 2025

## 🙏 Acknowledgments

- **DeepFace**: Face recognition framework
- **Groq**: Fast LLM inference API
- **Google**: Speech Recognition & TTS APIs
- **OpenCV**: Computer vision library

---

## 📞 Support

For issues or questions about this assignment:
1. Review the Troubleshooting section above
2. Check that all cells 1-19 have been executed
3. Verify all dependencies are installed
4. Ensure API keys are configured correctly

**Note**: This system is for educational purposes and demonstration only. For production security systems, additional hardening and testing would be required.
