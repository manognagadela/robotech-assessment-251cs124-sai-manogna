# robotech-assessment-251cs124-sai-manogna
## Working Subset: Quiz Attempt Experience (Frontend)

This submission focuses only on improving the **Quiz Attempt Experience**
using **frontend (HTML, CSS, and simple JavaScript)**.

The goal is to solve some of the problems mentioned in the problem context
by designing a clear and user-friendly quiz interface.

### Problems Solved

#### 1. Accidental Early Submissions
**What was the problem?**  
Students were submitting the quiz by mistake before finishing.

**What I did:**  
The Final Submit button is disabled by default and becomes active
only near the end of the quiz (simulated).

**Status:** Implemented (Frontend only)

#### 2. Poor Mark-for-Review Experience
**What was the problem?**  
Students could not easily track which questions were answered or
marked for review.

**What I did:**  
Added a question palette with color indicators:
- Gray – Unanswered  
- Green – Answered  
- orange – Marked for Review  

This makes navigation easier during the quiz.

**Status:** Implemented

#### 3. Negative Marking Without Clear Answer Option
**What was the problem?**  
There was no way to remove a selected answer.

**What I did:**  
Added a **Clear Answer** button so users can remove their choice
before final submission.

**Status:** Implemented

#### 4. Weak Frontend Usability
**What was the problem?**  
The quiz interface was not visually clear or user-friendly.

**What I did:**  
Improved layout, spacing, fonts, and colors to make the quiz
easy to read and use.

**Status:** Implemented

### Problems Not Implemented (Design Only)

The following problems need backend or system-level support.
They are **not implemented**, but the solution idea is given below:

- Duplicate attempts using the same roll number  
  → Restrict one active session per roll number using backend validation

- Transaction failure during auto-submission  
  → Use retry mechanisms and confirmation responses in backend APIs

- Search or filtering for responses  
  → Provide an admin dashboard with search and filter options

- CI/CD observability and alerts  
  → Use monitoring and alert tools for deployment and system health

### Note
This submission implements a **small but working frontend subset**
