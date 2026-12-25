# DSA Practice in Python

Regular practice of Data Structures & Algorithms problems in Python.
Each problem is a Jupyter notebook (`.ipynb`) with the problem statement at the top,
followed by the solution, complexity analysis and test cases.

## Purpose

- Build strong problem-solving skills through consistent daily practice
- Organize problems **topic-wise** for easy revision
- Track progress and record key takeaways from every problem

## Folder Structure

```
DSA-PRACTICE/
├── 01_arrays/
│   └── 001_sum_of_array.ipynb
├── 02_strings/
├── ...
├── requirements.txt
└── README.md
```

- Folders are named `NN_topic` (in learning order)
- Problems are named `NNN_problem_name.ipynb`

## Setup (Run on Your PC)

### Prerequisites
- [Python 3.10+](https://www.python.org/downloads/)
- [Git](https://git-scm.com/downloads)
- [VS Code](https://code.visualstudio.com/) with the **Python** and **Jupyter** extensions

### 1. Clone the repository
```bash
git clone https://github.com/pratik-shinde-ai/DSA-PRACTICE.git
cd DSA-PRACTICE
```

### 2. Create a virtual environment
```bash
python -m venv venv
```

### 3. Activate the virtual environment
**Windows (PowerShell):**
```powershell
venv\Scripts\Activate.ps1
```
**macOS / Linux:**
```bash
source venv/bin/activate
```

### 4. Install dependencies
```bash
pip install -r requirements.txt
```

### 5. Open in VS Code
```bash
code .
```
Open any `.ipynb` file, click **Select Kernel** (top-right) → **Python Environments** → choose `venv`.

## Notebook Format

Each notebook follows the same structure:
1. Problem title, link and difficulty
2. Problem statement with examples
3. Approach (brute force → optimal)
4. Code
5. Time & space complexity
6. Test cases
7. Key takeaways

