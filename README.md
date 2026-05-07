# 🎓 Student Buddy — AI DSA Mentor

<div align="center">
  <img src="./icon.png" alt="Student Buddy Logo" width="110" />

  <h2>Learn DSA by Thinking, Not by Copy-Pasting</h2>

  <p>
    A Chrome Extension that guides you like a mentor — giving hints instead of direct answers.
  </p>
</div>

---

## 🚀 About

**Student Buddy** is a Chrome extension built for students practicing Data Structures & Algorithms.

Instead of directly giving solutions, this extension focuses on guiding you through the thinking process using structured hints.

> The goal is simple: help you improve problem-solving skills instead of relying on answers.

---

## 🌐 Supported Platforms

* LeetCode
* GeeksforGeeks
* HackerRank
* Codeforces
* Naukri Coding Section

---

## ✨ Features

### 💡 Guided Hint System

* Step-by-step hints
* No direct answers
* Encourages logical thinking

### 🧠 Automatic Problem Detection

* Detects problem title and description
* Works directly on coding platforms
* No manual input needed

### 📈 Progressive Hint Levels

* **Nudge** → Small direction
* **Clue** → More specific hint
* **Strategy** → Approach without code

### 🛠️ Practice Tools

* Debug your code without revealing solution
* Get Time & Space Complexity (Big-O)
* Find similar problems

### 🎨 Clean UI

* Minimal interface
* Dark theme for better focus

---

## 🏗️ How It Works

```mermaid
graph TD
    A[User solving problem] --> B[Extension Panel]
    B --> C[Extract Problem Data]
    C --> D[Send Context + Query]
    D --> E[AI Model]
    E --> F[Return Hint]
    F --> B
```

---

## 🛠️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/student-buddy.git
cd student-buddy
```

---

### 2. Setup API Key

1. Locate `secrets.example.js`
2. Copy and rename it to `secrets.js`
3. Add your API key:

```javascript
const SECRETS = {
  OPENAI_API_KEY: "your-api-key-here"
};
```

⚠️ Do not upload `secrets.js` to GitHub

---

### 3. Load Extension in Chrome

1. Open Chrome
2. Go to `chrome://extensions/`
3. Enable **Developer Mode**
4. Click **Load Unpacked**
5. Select the project folder

---

## 📌 Usage

1. Open any coding problem (LeetCode, GFG, etc.)
2. Click the extension icon
3. Use features like:

   * Hint generation
   * Complexity analysis
   * Debug help

---

## ⚠️ Troubleshooting

| Issue                 | Solution                    |
| --------------------- | --------------------------- |
| API not working       | Check `secrets.js`          |
| Problem not detected  | Refresh the page            |
| Extension not loading | Reload from extensions page |

---

## 🧑‍💻 Tech Stack

* HTML, CSS, JavaScript
* Chrome Extension (Manifest V3)
* OpenAI API

---

## 🎯 Motivation

Most tools give direct answers.

This tool is built to help you think and learn while solving problems.

---

## 🤝 Contributing

* Fork the repository
* Create a new branch
* Submit a pull request

---

## 📜 License

MIT License

---

## ❤️ Final Note

This project is built to improve your DSA thinking — not shortcut your learning.
