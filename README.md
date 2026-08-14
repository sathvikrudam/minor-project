# 📝 Automated Handwritten Answer Sheet Grader

### OCR-Based Handwritten Answer Evaluation System

An automated answer-sheet grading system that extracts text from handwritten answers using **OCR** and evaluates the response against a teacher-provided model answer.

The system analyzes the extracted answer using **keyword matching, semantic comparison, coverage, and answer length** to generate marks and detailed feedback.

---

## 🚀 Features

### 👨‍🎓 Student Answer Evaluation

* Upload handwritten student answers as images
* Supports:

  * JPG
  * PNG
  * WEBP
* Extract handwritten text using OCR
* Compare the extracted answer with a model answer
* Automatically calculate marks
* Display percentage and evaluation metrics
* Provide strengths and improvement suggestions

### 👨‍🏫 Model Answer

Teachers can provide the model answer in two ways:

* ✍️ **Type Answer**
* 🖼️ **Upload Image**

Additional options include:

* Maximum marks
* Question text
* Custom keywords

---

## 🔍 OCR Processing

The system uses Optical Character Recognition (OCR) to convert handwritten answer images into text.

### OCR Preview

A separate OCR Preview section allows users to test an image before grading.

It displays:

* Cleaned text
* Raw OCR text
* Automatically detected keywords
* Word count

This helps users verify whether the uploaded handwriting has been recognized correctly.

---

## 📊 Answer Evaluation

After OCR extraction, the system evaluates the student's response using multiple criteria.

| Metric          | Purpose                                               |
| --------------- | ----------------------------------------------------- |
| **Semantic**    | Measures similarity between student and model answers |
| **Coverage**    | Checks how many important concepts are covered        |
| **Keywords**    | Checks important terms present in the answer          |
| **Length**      | Considers the amount of explanation provided          |
| **OCR Quality** | Indicates the quality of extracted text               |

The metrics are combined to produce the final score.

---

## 📝 Grading Result

The grading result provides a detailed breakdown.

Example:

```text
Score       : 4.58 / 5
Percentage  : 91.6%
OCR Quality : 70%

Semantic    : 100%
Coverage    : 66%
Keywords    : 100%
Length      : 100%
```

The system also provides:

### Strengths

* Answer similarity with the expected response
* Keyword usage
* Answer elaboration

### Improvements

* Missing important concepts
* Areas where the answer can be improved

### Keyword Analysis

Detected keywords are displayed as tags so the evaluator can easily see which important terms were recognized.

---

## 🖥️ Application Modes

The application provides three main modes.

### 1. Single Question

Used to evaluate one student answer against one model answer.

```text
Student Answer Image
        ↓
       OCR
        ↓
Extracted Text
        ↓
Answer Comparison
        ↓
Evaluation
        ↓
Marks + Feedback
```

### 2. Multi Question

Designed to support evaluation of multiple questions and answers.

This can be used as the foundation for complete answer-sheet evaluation.

### 3. OCR Preview

Allows users to extract and inspect text from a handwritten image without performing grading.

---

## 🏗️ System Architecture

```text
                ┌─────────────────────┐
                │    Web Interface    │
                │      index.html     │
                └──────────┬──────────┘
                           │
                           ▼
                ┌─────────────────────┐
                │    Python Backend   │
                │      main.py        │
                └──────────┬──────────┘
                           │
              ┌────────────┼────────────┐
              ▼            ▼            ▼
        ┌──────────┐ ┌───────────┐ ┌──────────┐
        │   OCR    │ │  Grading  │ │  Utils   │
        │ Module   │ │  Module   │ │          │
        └────┬─────┘ └─────┬─────┘ └──────────┘
             │              │
             ▼              ▼
       Extracted Text   Answer Analysis
             │              │
             └───────┬──────┘
                     ▼
              ┌───────────────┐
              │ Grading Result│
              │ Marks + Report│
              └───────────────┘
```

---

## 📁 Project Structure

```text
answer-grader/
│
├── index.html
│   └── Frontend interface
│
├── main.py
│   └── Main application/backend
│
├── grader.py
│   └── Answer evaluation logic
│
├── utils.py
│   └── Utility functions
│
├── requirements.txt
│   └── Python dependencies
│
├── __pycache__/
│   └── Python generated files
│
└── README.md
    └── Project documentation
```

---

## 🛠️ Technologies Used

### Frontend

* HTML5
* CSS3
* JavaScript

### Backend

* Python

### Text Processing

* Optical Character Recognition (OCR)
* Text preprocessing
* Keyword extraction
* Keyword matching
* Semantic text comparison
* Text-length analysis

---

## ⚙️ How It Works

### Step 1 — Upload Student Answer

The user uploads an image containing the handwritten answer.

```text
Handwritten Answer
        ↓
     Image Upload
```

### Step 2 — OCR

The uploaded image is processed using OCR.

```text
Image
 ↓
OCR
 ↓
Extracted Text
```

### Step 3 — Text Processing

The extracted text is cleaned and prepared for evaluation.

This includes processing OCR output and identifying relevant words and keywords.

### Step 4 — Provide Model Answer

The teacher can either type the expected answer or upload an image of the model answer.

### Step 5 — Keyword Analysis

Important keywords can be entered manually or detected automatically.

Example:

```text
stub
driver
module
testing
software
```

### Step 6 — Compare Answers

The system compares the student's extracted answer with the model answer.

```text
Student Answer
      +
Model Answer
      ↓
Semantic Comparison
      +
Keyword Matching
      +
Coverage
      +
Length Analysis
      ↓
Final Score
```

### Step 7 — Generate Result

The system displays:

* Marks obtained
* Percentage
* Evaluation metrics
* Detected keywords
* Extracted text
* Strengths
* Improvements

---

## 📷 Recommended Image Quality

OCR accuracy depends on the quality of the uploaded image.

### Recommended

* Clear handwriting
* Blue or black ink
* Plain white paper
* Good lighting
* High-resolution image
* Minimal shadows
* Straight image

### Avoid

* Blurry images
* Very dark images
* Heavy shadows
* Very faint handwriting
* Extremely low-resolution images
* Dark printed ruled lines

Printed lines or poor image quality can interfere with OCR and result in incorrect text extraction.

---

## 💻 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/sathvikrudam/answer-grader.git
cd answer-grader
```

### 2. Create Virtual Environment

```bash
python -m venv venv
```

Activate on macOS/Linux:

```bash
source venv/bin/activate
```

Windows:

```bash
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Running the Project

Run:

```bash
python main.py
```

The application will start the local server.

Open the URL shown in the terminal in your browser.

For example:

```text
http://localhost:5000
```

The exact port depends on the configuration in `main.py`.

---

## 🧪 Example Evaluation

### Model Answer

```text
A stub is a temporary module used in software testing
to simulate a called module.
```

### Student Answer

```text
Stub and driver are mostly used while testing software.
A stub is used to simulate another module during testing.
```

### Result

```text
Maximum Marks : 5

Score         : 4.58 / 5
Percentage    : 91.6%

Semantic      : 100%
Coverage      : 66%
Keywords      : 100%
Length        : 100%

OCR Quality   : 70%
```

The system can then display feedback such as:

```text
Strengths:
✓ Answer closely matches the expected response
✓ Good keyword usage
✓ Answer is well elaborated

Improvement:
• Some important points from the model answer are missing
```

---

## 🎯 Applications

The system can be used for:

* College examination evaluation
* School answer evaluation
* Assignment evaluation
* Practice-test evaluation
* Teacher-assisted grading
* Handwritten answer assessment
* OCR-based educational applications

---

## 🌟 Advantages

* Reduces manual evaluation effort
* Provides consistent evaluation criteria
* Supports handwritten answers
* Provides detailed feedback
* Allows OCR testing before grading
* Displays extracted text
* Shows detected keywords
* Supports typed and image-based model answers
* Provides multiple evaluation metrics

---

## ⚠️ Limitations

The accuracy of the system depends on:

* Handwriting quality
* Image quality
* OCR accuracy
* Text complexity
* Mathematical expressions
* Diagrams
* Unusual handwriting styles

Therefore, the system is intended as an **automated evaluation assistant** and can be combined with human review for high-stakes examinations.

---

## 🔮 Future Enhancements

* [ ] Complete multi-question answer-sheet processing
* [ ] Multi-page answer-sheet support
* [ ] Automatic question detection
* [ ] Automatic question-answer mapping
* [ ] PDF support
* [ ] Improved handwriting OCR
* [ ] Mathematical equation recognition
* [ ] Diagram recognition
* [ ] Teacher login
* [ ] Student dashboard
* [ ] Database integration
* [ ] Evaluation history
* [ ] PDF result generation
* [ ] Batch evaluation
* [ ] Class-wise performance reports

---

## 📌 Project Status

🟢 **Working Prototype**

The current system supports:

* Handwritten image upload
* OCR text extraction
* Model answer input
* Keyword detection
* Answer comparison
* Automated scoring
* Detailed evaluation feedback
* OCR preview

---

## 👨‍💻 Author

**Sathvik Rudam**

Computer Science & Engineering Student

GitHub: **[@sathvikrudam](https://github.com/sathvikrudam)**

---

## 📄 License

This project is developed for educational and academic purposes.
