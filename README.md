# 🐍 Python Assignment 1 – Data Structures: Strings & Tuples

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter&logoColor=white)
![Project](https://img.shields.io/badge/Project-Beginner%20Level-green)
![Status](https://img.shields.io/badge/Status-Completed-success)

## 📌 Project Overview

This project is based on Python Assignment 1, focusing on fundamental data structures, particularly **Strings and Tuples**.

The main purpose of this assignment is to understand how Python handles text data and collections using different built-in operations and methods.

The assignment includes practical Python programs covering string concatenation, indexing, slicing, string methods, tuple creation, concatenation, repetition, and accessing tuple elements.

All exercises are implemented using Python in a Jupyter Notebook.

## 🎯 Project Objectives

The main objectives of this assignment are:

- Understand basic Python string operations.
- Perform string concatenation using user input.
- Apply string indexing and slicing techniques.
- Work with built-in string methods.
- Understand how to create and combine tuples.
- Perform tuple repetition and element access.
- Develop basic Python programming and problem-solving skills.

## 💼 Problem Statement

The assignment focuses on understanding Python's fundamental data structures through practical programming exercises.

It requires writing Python programs to manipulate strings and tuples using different operators, indexing techniques, slicing operations, and built-in methods.

The objective is to gain practical knowledge of how these data structures work and how they can be used in Python programming.

## 📂 Dataset / Input Description

This assignment does not involve an external dataset.

It uses predefined strings, user-provided input, and numerical values to demonstrate Python data structure operations.

### 1. String Inputs

| Variable | Description |
|---|---|
| `name` | Name entered by the user |
| `string1` | Initial string: "Hello " |
| `string2` | User-provided name |
| `string3` | Welcome message |
| `strM` | Assignment example: "Python beginner tutorial" |

### 2. Tuple Inputs

| Variable | Values | Description |
|---|---|---|
| `t1` | (10, 20, 30) | First tuple |
| `t2` | (40, 50, 60) | Second tuple |
| `t_combine` | Combined tuple | Stores the concatenated tuples |

## 🛠️ Tools & Technologies Used

| Tool / Technology | Purpose |
|---|---|
| Python | Programming language |
| Jupyter Notebook (`.ipynb`) | Writing and executing Python programs |
| Google Colab | Notebook-compatible execution option |

## ⚙️ Project Tasks & Implementation

### 1. String Concatenation

- Collected the user's name using the `input()` function.
- Created the initial string `"Hello "`.
- Combined the greeting and user input using the `+` operator.
- Added the welcome message to the existing string.
- Displayed the final concatenated output.

**Example Output:**

```text
Enter your Name: Sasi
Hello Sasi
Hello Sasi, welcome to Python programming
```

### 2. String Slicing and Indexing

Applied indexing and slicing techniques to extract different parts of a string.

Tasks performed:

- Accessed the first character using positive indexing.
- Accessed the last character using negative indexing.
- Extracted the first five characters.
- Extracted the last eleven characters.
- Reversed the complete string.
- Used slicing to extract the word "Python".

**Python concepts used:**

- Positive indexing
- Negative indexing
- String slicing
- Reverse slicing

### 3. String Methods

Practised Python's built-in string methods to manipulate text.

| Method | Purpose |
|---|---|
| `upper()` | Converts text into uppercase |
| `lower()` | Converts text into lowercase |
| `capitalize()` | Capitalizes the first character |
| `count()` | Counts occurrences of a character |
| `replace()` | Replaces specified text with another text |

**Example:**

```python
String = "Hello sasi, Welcome to Python programming"

print("Uppercase:", String.upper())
print("Lowercase:", String.lower())
print("Capitalize:", String.capitalize())
print("Count of t:", String.count('t'))
print("Replace:", String.replace("Python", "Machine Learning"))
```

### 4. Tuples – Creation, Concatenation and Access

Created two tuples containing numerical values.

```python
t1 = (10, 20, 30)
t2 = (40, 50, 60)

t_combine = t1 + t2
```

The following operations were performed:

- Combined two tuples using the `+` operator.
- Repeated the combined tuple three times using the `*` operator.
- Accessed the third element using indexing.
- Extracted the first three elements using slicing.
- Extracted the last three elements using negative slicing.

**Output:**

```text
Combined tuple: (10, 20, 30, 40, 50, 60)

Third element: 30

First three elements: (10, 20, 30)

Last three elements: (40, 50, 60)
```

## 🧹 Code Review & Improvement Areas

During the review of the submitted notebook, the following points were identified for improvement:

- Use `String[0:5]` to correctly extract the first five characters.
- Verify the starting and ending index when extracting the word "Python".
- Use the assignment's specified string, `"Python beginner tutorial"`, consistently for the string-method exercises.
- Maintain consistent capitalization and punctuation across string examples.

These improvements help ensure that the notebook outputs match the assignment requirements.

## 📊 Analysis & Key Learnings

This is a Python programming assignment rather than a dataset-based data analytics project. Therefore, statistical analysis and business insights are not applicable.

The key learning outcomes are:

- Understood how to combine strings using concatenation.
- Learned how to extract characters and words using indexing and slicing.
- Practised different built-in string methods.
- Understood tuple concatenation and repetition.
- Learned how to access specific tuple elements.
- Improved understanding of Python data structures and operators.

## 📈 Visualizations / Dashboard

No charts, visualizations, or dashboards were required for this assignment.

The project focuses on Python code execution and displaying programming outputs.

## 💡 Skills Demonstrated

- Python Fundamentals
- String Manipulation
- String Indexing and Slicing
- Built-in String Methods
- Tuple Operations
- Data Structure Handling
- Basic Programming Logic
- Problem Solving
- Jupyter Notebook

## 📁 Project Files

| File Name | Description |
|---|---|
| `Python_Ass_01.ipynb` | Python notebook containing the assignment solutions and execution outputs |
| `PYTHON ASSIGNMENT - DATA STRUCTURES - STRINGS & TUPLES.pdf` | Assignment submission document |
| `Python Funda Assignment 1_ Data Structures - Strings & Tuples.pdf` | Assignment instructions and problem statements |

## 🏁 Conclusion

This assignment provided practical experience with Python's fundamental data structures, especially Strings and Tuples.

Through these exercises, I gained an understanding of string concatenation, indexing, slicing, built-in string methods, tuple concatenation, repetition, and element access.

This project helped me strengthen my Python programming fundamentals, which are important for learning advanced Python concepts and progressing towards data analysis.

## 👨‍💻 Author

**Sasi Kumar S**

Aspiring Data Analyst | Python | SQL | Excel | Power BI

I am an aspiring Data Analyst interested in working with data, developing analytical skills, and building practical projects.

I am continuously learning Python, SQL, Excel, and Power BI to strengthen my technical knowledge and build a professional data analytics portfolio.

---

⭐ If you find this project useful, feel free to explore the repository and share your feedback.

**Thank you for visiting my project!**
