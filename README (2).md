# 📝 Exam Portal – Python Tkinter Online Examination System

A desktop examination app built with **Python and Tkinter**, inspired by the look and feel of the DigiCampus student portal. It lets a student take a timed multiple-choice test, navigate between questions, bookmark the tricky ones, and see an instant score summary at the end.

Built using only Python's standard library, so there is nothing extra to install.

<!-- Add screenshots here once you have them, for example:
![Dashboard](screenshots/dashboard.png)
![Exam screen](screenshots/exam.png)
![Result screen](screenshots/result.png)
-->

## ✨ Features

- **Student dashboard** with exam stats (available exams, completed exams, total questions) and exam instructions
- **Timed exam**: 10-minute countdown that auto-submits when time runs out
- **Multiple-choice questions** with a single correct answer, 2 marks each
- **Question palette** on the side to jump to any question, colour-coded for current, answered, and bookmarked questions
- **Bookmark** questions to come back to them later
- **Clear response** to undo a selected answer
- **Previous / Next** navigation, with answers kept while moving between questions
- **Submit confirmation** that warns you about unanswered questions
- **Instant result screen** showing score, percentage, pass/fail status, and a correct / incorrect / unanswered breakdown
- Modern dark theme with a red accent

## 🛠️ Tech Stack

- Python 3
- Tkinter (GUI)

## 🚀 Getting Started

### Prerequisites

- Python 3.8 or newer
- Tkinter (bundled with Python on Windows and macOS)
  - On Linux, install it with: `sudo apt install python3-tk`

### Run the app

```bash
git clone https://github.com/Drupt-hue/exam_portal.git
cd exam_portal
python exam_portal.py
```

On some systems you may need to use `python3` instead of `python`.

## 🎮 How It Works

1. Open the app and read the instructions on the dashboard.
2. Click **START EXAM** and confirm.
3. Pick an answer for each question, bookmark any you want to revisit, and use the palette to jump around.
4. Click **Submit exam** when you are done, or let the timer submit automatically.
5. View your score, percentage, and performance summary, then return to the dashboard.

**Scoring:** 2 marks per correct answer, no negative marking. A score of 40% or above is a pass.

## ✏️ Customising the Questions

Questions live in the `QUESTIONS` list at the top of `exam_portal.py`. Each one is a dictionary with the question text, four options, and the index (starting from 0) of the correct option:

```python
{
    "question": "Which keyword is used to define a function in Python?",
    "options": ["function", "define", "def", "fun"],
    "answer": 2,
}
```

Add, remove, or edit entries to build your own test. The question count, total marks, and palette all update automatically. The 10-minute duration is set by `self.duration` in the `ExamPortal` class.

## 📁 Project Structure

```
.
├── exam_portal.py   # Complete application
├── README.md
└── .gitignore
```

## 🔮 Future Improvements

- Load questions from a JSON or CSV file
- Student login and multiple exams
- Randomised question and option order
- Save results to a database and show attempt history
- Review screen showing correct answers after submission

## 👤 Author

**Drupt Mahajan**
B.Tech CSE (AI), Shoolini University

- GitHub: [@Drupt-hue](https://github.com/Drupt-hue)
- LinkedIn: [your-profile](https://www.linkedin.com/in/your-profile)

---

⭐ If you found this project useful, consider giving it a star!
