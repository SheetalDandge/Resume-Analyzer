# Resume Analyzer – CareerMate

An AI-powered Resume Analyzer built using **Python and Django** to help users analyze their resumes, understand their skills, prepare for interviews, and explore suitable job opportunities.

## 🚀 Features

- **Resume Analysis:** Upload and analyze resumes with AI-powered assistance.
- **ATS Analysis:** Evaluate resumes with ATS-related analysis.
- **User Authentication:** Secure signup, login, and logout functionality.
- **Dashboard:** Access resume-related tools and activities from one place.
- **Interview Preparation:** Generate interview questions to support preparation.
- **Job Matcher:** Explore job-matching functionality.
- **Profile Management:** View and update user profile details.
- **Job Application Tracking:** Manage and track job applications.

## 🛠️ Technologies Used

- **Backend:** Python, Django
- **Frontend:** HTML, CSS, JavaScript, Bootstrap
- **Database:** SQLite
- **AI Integration:** Google Gemini API
- **Tools:** Git, GitHub, VS Code

## 📂 Project Structure

```text
Resume-Analyzer/
│
├── analyzer/
│   ├── migrations/
│   ├── templates/
│   ├── utils/
│   ├── ats_utils.py
│   ├── forms.py
│   ├── models.py
│   ├── urls.py
│   └── views.py
│
├── resume_project/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── manage.py
├── requirements.txt
└── .gitignore
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/SheetalDandge/Resume-Analyzer.git
```

### 2. Navigate to the project directory

```bash
cd Resume-Analyzer
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the virtual environment

**Windows:**

```bash
venv\Scripts\activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Configure environment variables

Configure the required API credentials and environment variables according to the project settings. Keep secret keys and API credentials in a local `.env` file. Do not upload this file to GitHub.

### 7. Apply database migrations

```bash
python manage.py migrate
```

### 8. Run the development server

```bash
python manage.py runserver
```

Open your browser and visit:

```text
http://127.0.0.1:8000/
```

## 🎯 Project Objective

The objective of CareerMate is to simplify the resume evaluation and job preparation process by bringing resume analysis, interview preparation, and job-related tools together in one Django-based application.

## 👩‍💻 Developer

**Sheetal Dandge**

- GitHub: [SheetalDandge](https://github.com/SheetalDandge)
- Project Repository: [Resume Analyzer](https://github.com/SheetalDandge/Resume-Analyzer)

---

⭐ If you find this project useful, consider giving the repository a star!
