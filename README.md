# ⚡ CompiLeX — Online Code Compiler

An online code compiler web application built with **Spring Boot** that supports multiple programming languages with real-time output, AI-powered code explanation, and session-based submission history.

---

## ✨ Features

- **Multi-language Support** — Compile and run Java, C, C++, and Python code directly from the browser
- **Real-time Output** — Server-side code compilation with instant output and error display
- **Custom stdin Support** — Pass custom input to programs at runtime
- **Execution Time Limit** — 10-second limit per execution to prevent server overload
- **Infinite Loop Detection** — Automatically detects and handles infinite loops
- **AI Code Explainer** — Groq API (LLaMA 3.3) generates plain-language explanation of submitted code
- **Submission History** — Last 10 submissions tracked as session-based history (language, code, output, error)
- **Execution Time Display** — Shows time taken for each code run
- **Code Download** — Download submitted code in correct file format (.java, .c, .cpp, .py) directly from browser

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Spring Boot, Spring MVC |
| Frontend | Thymeleaf, HTML, CSS, JavaScript |
| AI | Groq API (LLaMA 3.3) |
| Compilation | Java Runtime (ProcessBuilder) |
| Session | Spring Session |
| Build | Maven |

---

## 📁 Project Structure

```
src/
├── controller/
│   ├── CompilerController.java       # Handles code submission & output
│   └── AIController.java             # Groq AI explanation endpoint
├── service/
│   ├── CompilerService.java          # Code execution logic per language
│   ├── AIService.java                # Groq API integration
│   └── HistoryService.java           # Session-based submission history
├── model/
│   └── Submission.java               # Code, language, output, error, time
└── templates/
    ├── index.html                    # Main compiler UI
    └── history.html                  # Submission history page
```

---

## ⚙️ How It Works

```
User writes code in browser
        ↓
Selects language + adds stdin (optional)
        ↓
Spring Boot receives code via POST request
        ↓
CompilerService creates temp file → compiles → executes
        ↓
Output / Error returned to browser in real time
        ↓
Execution time displayed
        ↓
Submission saved to session history (last 10)
        ↓
User can request AI explanation → Groq API analyzes code → plain-language explanation shown
        ↓
User can download code in correct file format
```

---

## ⚙️ Setup Instructions

### Prerequisites
- Java 21
- Maven
- GCC / G++ installed (for C, C++ compilation)
- Python 3 installed (for Python execution)

### Steps

**1. Clone the repository**
```bash
git clone https://github.com/Riya-sahu1106/compilex.git
cd compilex
```

**2. Add Groq API Key in `application.properties`**
```
groq.api.key=your_groq_api_key
```

**3. Run the application**
```bash
mvn spring-boot:run
```

**4. Open in browser**
```
http://localhost:8080
```

---

## 🔑 Getting Groq API Key (Free)

1. Go to [console.groq.com](https://console.groq.com)
2. Sign up and create a free API key
3. Paste it in `application.properties`

---

## 📸 Pages Overview

| Page | Description |
|------|-------------|
| `/` | Main compiler — write, run, explain code |
| `/history` | Last 10 session-based submissions |

---

## 🌐 Supported Languages

| Language | Extension | Compiler/Runtime |
|----------|-----------|-----------------|
| Java | .java | JDK |
| C | .c | GCC |
| C++ | .cpp | G++ |
| Python | .py | Python 3 |
