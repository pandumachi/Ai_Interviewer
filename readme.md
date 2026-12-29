# 🤖 AI Interviewer – AI-Powered Mock Interview Platform

An AI-powered interview preparation platform that helps students and job seekers practice interviews, experience AI-driven video interviews, and receive personalized feedback on their performance.

The application analyzes a candidate's resume, generates interview questions using AI, supports video and text interview modes, and provides an AI-generated interview scorecard with improvement suggestions.

## 🚀 Features

- **User Authentication:** Create an account and securely log in.
- **Guest Demo:** Explore the interview application without creating an account.
- **Resume Analysis:** Upload your resume in PDF format for AI-powered analysis.
- **AI Question Generation:** Generate personalized interview questions based on your target role and resume.
- **AI Video Interview:** Practice speaking with an AI-powered video interviewer using Beyond Presence.
- **Text Interview Mode:** Answer interview questions through a text-based interface.
- **AI Interview Evaluation:** Receive automated feedback and performance scores.
- **Resume Fit Analysis:** Understand how well your resume matches your target role.
- **Missing Skills Identification:** Discover skills you should improve or add to your resume.
- **Project Recommendations:** Get a practical project suggestion to strengthen your resume.
- **Interactive Dashboard:** Use a clean, responsive interface to navigate the application.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Streamlit | Web application interface |
| Groq API | AI question generation and interview evaluation |
| GPT-OSS-120B | AI language model |
| Beyond Presence API | AI video interviewer |
| SQLite | User account storage |
| PyPDF | Resume PDF text extraction |
| Requests | API communication |
| HTML & CSS | Custom UI styling |

## ⚙️ How It Works

1. **Sign Up / Login:** Create an account or use the guest demo.
2. **Enter Details:** Provide your name and the role you want to apply for.
3. **Upload Resume:** Upload your resume in PDF format.
4. **Generate Questions:** The AI analyzes your resume and generates three interview questions.
5. **Choose Interview Mode:**
   - Video Interview – Practice with an AI video interviewer.
   - Text Interview – Type your answers to the generated questions.
6. **AI Evaluation:** The application evaluates your answers and resume.
7. **View Scorecard:** Receive your interview score, resume fit percentage, missing skills, answer summaries, and project recommendations.

## 📂 Project Structure

```text
AI-Interviewer/
│
├── .streamlit/
│   └── config.toml
│
├── app.py
├── ai_helpers.py
├── auth.py
├── avatar.py
├── landing.py
├── utils.py
│
├── requirements.txt
├── .env.example
├── .gitignore
│
└── README.md
```

### File Description

- `app.py` – Main Streamlit application and interview workflow.
- `ai_helpers.py` – AI question generation and interview scoring using Groq.
- `auth.py` – User registration, login, and authentication using SQLite.
- `avatar.py` – Beyond Presence API integration for AI video interviews and transcript retrieval.
- `landing.py` – Application landing page.
- `utils.py` – Resume PDF extraction and common utility functions.
- `.streamlit/config.toml` – Streamlit application configuration.

## 🔧 Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/pandumachi/Ai_Interviewer.git
```

### 2. Navigate to the Project Directory

```bash
cd AI-Interviewer
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure Environment Variables

Create a `.env` file in the root directory.

You can use `.env.example` as a reference.

Add your API keys:

```env
GROQ_API_KEY=your_groq_api_key
BEY_API_KEY=your_beyond_presence_api_key
```

**API Keys:**

- Groq API: https://console.groq.com/
- Beyond Presence API: https://bey.dev/

Make sure you never upload your `.env` file or expose your API keys publicly.

### 6. Run the Application

```bash
streamlit run app.py
```

The application will start locally. Open the URL displayed in your terminal, usually:

```text
http://localhost:8501
```

## 📊 Interview Scorecard

After completing an interview, users receive:

- **Interview Score:** Overall performance score out of 100.
- **Resume Fit:** Percentage indicating how well the resume matches the selected role.
- **Question-wise Evaluation:** Individual scores and answer summaries.
- **Missing Points:** Important concepts or details missing from answers.
- **Missing Skills:** Skills that could improve the candidate's profile.
- **Project Recommendation:** A practical project idea to strengthen the resume.

## 🔐 Security

- Passwords are not stored in plain text.
- Password hashing uses PBKDF2-HMAC-SHA256 with individual salts.
- API keys are managed through environment variables or Streamlit secrets.
- Resume content is processed for AI question generation and evaluation.

## 🎯 Project Objective

The main objective of this project is to make interview preparation more accessible through Artificial Intelligence.

It helps students and job seekers improve their interview skills, identify knowledge gaps, evaluate their resumes, and prepare more confidently for real-world job interviews.

---

**Built with ❤️ using Python, Streamlit, Groq AI, and Beyond Presence.**
