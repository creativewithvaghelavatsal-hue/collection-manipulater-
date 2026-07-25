<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=200&section=header&text=Student%20Data%20Organizer&fontSize=42&fontColor=fff&animation=fadeIn&fontAlignY=38&desc=A%20Python%20Collection%20Manipulator%20Project&descAlignY=58&descSize=18" width="100%"/>

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&pause=1000&color=36BCF7&center=true&vCenter=true&width=600&lines=Manage+Student+Records+with+Python;Lists+%7C+Tuples+%7C+Sets+%7C+Dictionaries;Mutability+%2B+Immutability+in+Action;Built+for+Learning%2C+Built+to+Last!" alt="Typing SVG" />
</a>

<br/>

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)

<br/>

<img src="https://media.giphy.com/media/HDRRZH2gsPFAI/giphy.gif" width="350">

<sub>Me, staring at the terminal after finishing this project</sub>

</div>

---

## Table of Contents

- [Project Overview](#project-overview)
- [Objective](#objective)
- [Features](#features)
- [Concepts Demonstrated](#concepts-demonstrated)
- [Program Flow](#program-flow)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Usage](#usage)
- [Example Interaction](#example-interaction)
- [Assumptions Made](#assumptions-made)
- [Future Improvements](#future-improvements)
- [Author](#author)

---

## Project Overview

**Student Data Organizer** is a menu-driven Python console application that manages a collection of student records. It was built as part of an intermediate-level Python exam project titled **"Collection Manipulator"**, and focuses on applying core Python data-handling concepts in a single, cohesive, real-world-style program.

The program lets you add, view, update, delete, and summarize student information entirely from the command line, while cleanly demonstrating how Python's built-in collection types behave differently — some flexible, some fixed.

<div align="center">
<img src="https://media.giphy.com/media/l0HlNaQ6gWfllcjDO/giphy.gif" width="350">
<br/>
<sub>Writing my first working version of this program</sub>
</div>

---

## Objective

> Create a Python program called **Student Data Organizer** that manages a collection of student records, applying intermediate-level concepts such as **string formatting and manipulation**, **collection data types** (List, Tuple, Set, Dictionary), **mutability and immutability**, **type casting**, and the **`del`** keyword.

---

## Features

| Feature | Description |
|---|---|
| **Add Student** | Collects and stores a new student's full details |
| **Display All Students** | Neatly formatted list of every student on record |
| **Update Student Info** | Modify mutable fields like age, grade, or subjects |
| **Delete Student** | Remove a student record permanently using their ID |
| **Display Subjects Offered** | Shows all unique subjects across every student |
| **Formatted Output** | Clean, human-readable console formatting via f-strings |

---

## Concepts Demonstrated

<div align="center">
<img src="https://media.giphy.com/media/xTiTnxpQ3ghPiB2Hp6/giphy.gif" width="350">
<br/>
<sub>Trying to explain the difference between a list and a tuple to my group members</sub>
</div>

| Concept | How It's Used |
|---|---|
| **String Formatting** | f-strings used to format and display student details in a readable layout |
| **List** | Stores the full collection of student record dictionaries — supports adding/removing |
| **Tuple** | Represents each student's fixed, unchangeable data (Student ID + Date of Birth) |
| **Set** | Tracks all unique subjects offered across students, automatically avoiding duplicates |
| **Dictionary** | Each student's data (name, age, grade, subjects) is stored as key–value pairs |
| **Mutability** | Lists and dictionaries are updated in place — e.g., changing a student's grade |
| **Immutability** | Tuples (ID, DOB) are treated as constants — never modified after creation |
| **Type Casting** | User input (like age) is cast between `str` and `int`/`float` where needed |
| **`del` Keyword** | Used to permanently delete a student record from the collection |

---

## Program Flow

```mermaid
flowchart TD
    A([Start Program]) --> B[Display Welcome Message]
    B --> C{Show Menu}
    C -->|1| D[Add Student]
    C -->|2| E[Display All Students]
    C -->|3| F[Update Student Info]
    C -->|4| G[Delete Student]
    C -->|5| H[Display Subjects Offered]
    C -->|6| I([Exit Program])
    D --> C
    E --> C
    F --> C
    G --> C
    H --> C
```

---

## Project Structure

```
student-data-organizer/
│
├── student_data_organizer.py   # Main program file
├── README.md                   # Project documentation (this file)
└── LICENSE                     # License file (optional)
```

---

## Installation

1. **Clone the repository**

```bash
git clone https://github.com/<your-username>/student-data-organizer.git
cd student-data-organizer
```

2. **Ensure Python 3.9+ is installed**

```bash
python --version
```

3. **Run the program**

```bash
python student_data_organizer.py
```

No external libraries are required — this project uses only Python's standard library.

<div align="center">

<br/>
<sub>It compiled on the first try</sub>
</div>

---

## Usage

Once running, you'll be greeted with a menu. Simply type the number corresponding to the action you'd like to perform:

```
1. Add Student
2. Display All Students
3. Update Student Information
4. Delete Student
5. Display Subjects Offered
6. Exit
```

Follow the on-screen prompts to enter or modify student information.

---

## Example Interaction

```text
Welcome to the Student Data Organizer!

Select an option:
1. Add Student
2. Display All Students
3. Update Student Information
4. Delete Student
5. Display Subjects Offered
6. Exit
Enter your choice: 1

===Enter student details===:
Student ID: 101
Name: Alice
Age: 20
Grade: B+
Date of Birth (YYYY-MM-DD): 2002-05-14
Subjects (comma-separated): Math, Science, English

==Student added successfully!==

Select an option:
2

======= Display All Students =======
Student ID: 101 | Name: Alice | Age: 20 | Grade: B+ | Subjects: Math, Science, English
```

<div align="center">
<img src="https://media.giphy.com/media/l46Cy1rHbQ92uuLXa/giphy.gif" width="300">
<br/>
<sub>Alice has entered the database. There is no escape now.</sub>
</div>

---

## Assumptions Made

- Student ID is treated as a unique identifier (string) for lookup, update, and deletion.
- Date of Birth and Student ID together represent the "tuple" (immutable) portion of each record, conceptually — they are not altered once a student is added.
- Age is accepted as input and can be cast to `int` for any calculations if needed.
- Subjects are entered as a comma-separated string and converted into a list (and later combined into a set for uniqueness).
- Basic input validation is minimal, as the focus of the project is on demonstrating collection-type concepts rather than full production-grade error handling.

---

## Future Improvements

- Add input validation (e.g., numeric checks for age, date format checks for DOB)
- Persist data to a file or database (JSON/SQLite) so records aren't lost on exit
- Add search/filter functionality (by grade, subject, or age range)
- Export student data to CSV
- Unit tests for each function

<div align="center">
<img src="https://media.giphy.com/media/3o7btPCcdNniyf0ArS/giphy.gif" width="300">
<br/>
<sub>Me, adding "Future Improvements" I will probably never build</sub>
</div>

---

## Author

<div align="center">

**[Your Name]**

[creativewithvaghela.vatsal@gmail.com](mailto:creativewithvaghela.vatsal@gmail.com)

<a href="mailto:creativewithvaghela.vatsal@gmail.com">
  <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white"/>
</a>
<a href="https://github.com/<your-username>">
  <img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white"/>
</a>
<a href="https://www.linkedin.com/mynetwork/network-manager/people-follow/followers/">
  <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
</a>

<br/><br/>

*This project was completed as part of an academic exam assignment. All code is original and written independently.*

<img src="https://media.giphy.com/media/3ohhwLh5dysYFjab3G/giphy.gif" width="250">
<br/>
<sub>Submitting this five minutes before the deadline</sub>

<br/><br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=120&section=footer" width="100%"/>

</div>

video explaine 
google drive :- https://drive.google.com/file/d/1jLhpK2X0TeaV_J5biiBOOg845brC4IJ7/view?usp=sharing
