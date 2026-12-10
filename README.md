# 🚨 RESQAI – AI Emergency Message Triage System

**An AI-powered emergency message triage system designed to analyze emergency reports, classify urgency, and assist rescue teams through intelligent alerts and voice notifications.**

## 🌍 Project Overview

RESQAI is a Generative AI-based emergency message triage application that helps identify and prioritize emergency situations using AI.

The system accepts emergency reports through text or voice input, analyzes the message, identifies the emergency category, assigns a priority level, and generates alerts for emergency responders.

It is designed with both internet-based communication and an SMS fallback mechanism to support emergency alert delivery when internet connectivity is unavailable.

The application also generates voice warnings for responders and maintains an emergency alert history.

## 🎯 Project Objectives

- Identify emergency situations using AI.
- Classify emergencies based on urgency.
- Support both text and voice-based emergency reporting.
- Generate alerts containing emergency details and location.
- Provide an SMS fallback mechanism when internet access is unavailable.
- Generate voice notifications for rescue teams.
- Maintain emergency records and incident history.
- Help responders identify and prioritize urgent situations.

## ✨ Key Features

### 1. AI-Based Emergency Classification
Uses a Large Language Model through the Groq API to analyze emergency messages and classify them into four priority levels:

- 🔴 CRITICAL – Immediate threat to life.
- 🟠 HIGH – Serious emergency requiring prompt response.
- 🟡 MEDIUM – Important situation requiring attention.
- 🟢 LOW – Non-urgent or informational request.

### 2. Emergency Type Detection

Identifies emergency categories such as:

- FIRE
- MEDICAL
- ACCIDENT
- VIOLENCE
- NATURAL_DISASTER
- OTHER
- NONE

### 3. Voice-Based Emergency Input

Uses OpenAI Whisper for speech-to-text conversion, allowing users to submit emergency reports through voice recordings.

### 4. Internet and SMS Communication

- Checks internet connectivity.
- Uses an internet-based alert path when online.
- Provides an SMS fallback using Twilio when offline.
- Maintains a pending alert queue for retrying alerts after connectivity returns.

**Note:** Actual SMS delivery requires valid Twilio credentials and a configured sender and recipient phone number. Without them, the notebook simulates the SMS fallback.

### 5. AI-Generated Voice Alerts

Uses Google Text-to-Speech (gTTS) to generate spoken emergency warnings containing:

- Alert ID
- Emergency priority
- Emergency category
- Reason for the classification
- Recommended action
- Emergency location

### 6. Location-Based Incident Detection

Uses latitude and longitude with the Haversine distance formula and TF-IDF text similarity to identify potentially related emergency reports.

### 7. Emergency Alert History

Maintains records containing:

- Alert ID
- Incident ID
- Timestamp
- Priority
- Emergency type
- Emergency message
- Latitude and longitude
- Communication channel
- Alert status

### 8. Gradio User Interface

Provides a web-based interface for submitting emergency messages, recording voice reports, viewing AI triage results, listening to responder voice alerts, and tracking emergency history.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming |
| Groq API | AI-based emergency classification |
| GPT-OSS-120B | Language model used for triage |
| OpenAI Whisper | Voice-to-text conversion |
| Gradio | Web application interface |
| Twilio | SMS communication |
| gTTS | Voice alert generation |
| Pandas | Emergency history management |
| Scikit-learn | TF-IDF and similarity detection |
| Google Colab | Development environment |

## 🏗️ System Workflow

1. User submits an emergency message through text or voice.
2. Whisper converts voice input into text when required.
3. The AI model analyzes the emergency report.
4. The system classifies the emergency priority and type.
5. The system generates an alert ID and checks for a potentially related incident.
6. Internet connectivity is checked.
7. An internet alert or SMS fallback is selected.
8. A voice warning is generated for the responder.
9. Emergency details are stored in the alert history.
10. Responders can review and acknowledge alerts.

## 🔄 Project Architecture

```text
          USER
            |
     Text / Voice Input
            |
      Speech Recognition
         (Whisper)
            |
       AI Emergency
          Triage
        (Groq LLM)
            |
     Priority Classification
            |
    Incident Identification
            |
    Connectivity Detection
         /       \
      ONLINE    OFFLINE
        |          |
   Internet      SMS
    Alert       Fallback
        \          /
         \        /
      Responder Alert
            |
      Voice Warning
            |
      Alert History
            |
      Gradio Dashboard
```

## ⚙️ Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/RESQAI-Emergency-Message-Triage.git

cd RESQAI-Emergency-Message-Triage
```

### Step 2: Install Dependencies

```bash
pip install gradio openai openai-whisper pandas gTTS scikit-learn twilio
```

Install FFmpeg:

```bash
brew install ffmpeg
```

### Step 3: Configure API Keys

The project uses Google Colab Secrets for credentials.

Configure the following secrets:

```text
GENAIkey
TWILIO_SID
TWILIO_AUTH_TOKEN
TWILIO_FROM_NUMBER
RESPONDER_PHONE_NUMBER
```

Never upload actual API keys, authentication tokens, or private phone numbers to GitHub.

### Step 4: Run the Project

Open the notebook in Google Colab:

1. Upload `RESQAI.ipynb`.
2. Configure the required secrets.
3. Install the dependencies.
4. Run the notebook cells.
5. Launch the Gradio application.

## 🧪 Sample Emergency Test Cases

| Emergency Message | Expected Priority |
|---|---|
| There is a fire in the building and two people are trapped. | CRITICAL |
| My father is not breathing. | CRITICAL |
| Water is rising and people are stranded on the roof. | HIGH |
| Need blankets and drinking water at the shelter. | MEDIUM |
| Is the relief camp open tomorrow? | LOW |

## 📊 Model Evaluation

The notebook includes sample emergency messages with expected priority labels and an evaluation function that reports critical-emergency recall and a confusion matrix.

This provides an initial way to assess the emergency classification system.

## 🔮 Future Enhancements

- Real-time GPS location integration.
- Dedicated rescue-team dashboard.
- Database integration for persistent emergency records.
- Multilingual emergency voice recognition.
- Improved offline message storage and synchronization.
- Live responder location tracking.
- Mobile application integration.
- Secure communication between users and emergency responders.
- Real-world emergency service integration.

## ⚠️ Important Disclaimer

RESQAI is an academic prototype developed for learning and demonstration purposes.

AI-generated classifications may be incorrect or incomplete. The system does not replace professional emergency dispatchers, medical professionals, or official emergency services.

The internet alert path in the current prototype prints alert details locally; it does not yet connect to a real emergency dispatch platform. The SMS path requires configured Twilio credentials for actual delivery.

Always contact official emergency services directly in a real emergency.

## 👩‍💻 Project Type

Generative AI | Artificial Intelligence | Emergency Response | NLP | Speech Recognition | Python

---

**RESQAI – Intelligent Emergency Detection. Faster Alerts. Smarter Response.** 🚨
