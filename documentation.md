## Description of the equivalency algorithm
I wrote everything by hand, meaning the equivalent courses were entered manually. I chose specific courses based on my experience and searched on google to make sure that the courses are similar and equivalent on some point. 
I also checked courses of different majors to check for similarities, ensuring that my answers and equivalent courses would make sense. 
the logic i applied was wimply searching each major's courses and comparing them with other majors and find similarities. the rules in my head was just for them to make sense and for them to be similar. 
I tried to make an algorithm so that the 'model' could figure out the equivalent courses on its own but i'm not an expert programmer and AI was not much of help.
## Improvement Plan

### Chapter 5: Future Improvements — Automatic Syllabus-Based Equivalency

The current system relies on a manually maintained look-up table, which has two major limitations:

- It cannot scale to large curricula or many programs.
- It requires human expertise to update whenever syllabi change (could also be good because sometimes some courses will not be offered anymore and since the code is not aware of that, it might show the course in the existing lists and cause misunderstandings).

The sections below describe an algorithm that would **automatically** compare academic syllabi and generate the equivalency table — with AI at the core of the process.

---

### 5.1 Data Ingestion

Each academic program would expose (or have scraped) a machine-readable syllabus per course. The ideal format is structured JSON:

```json
{
  "course_id": "CS301",
  "course_name": "Operating Systems",
  "program": "Computer Science",
  "topics": [
    "Process management and scheduling",
    "Memory management and virtual memory",
    "File systems",
    "Concurrency and deadlock",
    "I/O subsystems"
  ],
  "learning_outcomes": [
    "Explain the role of an OS kernel",
    "Implement a basic thread scheduler",
    "Analyse deadlock prevention strategies"
  ],
  "credits": 4
}
```

If official structured data is unavailable, PDF or HTML syllabi would be parsed using a document extraction pipeline (e.g. `pdfplumber` + regex normalisation, or a layout-aware OCR model).
i dont really recommend this because it might cause a lot of misunderstandings and it might result in errors. 

---

### 5.2 AI-Assisted Verification

Raw embedding similarity can produce false positives (courses that share vocabulary but differ in depth or focus). A second-pass **LLM judge** resolves ambiguous pairs:

**Prompt template:**

```
You are an academic credit-transfer advisor.

Course A (Computer Science):
  Name: Operating Systems
  Topics: process scheduling, memory management, file systems, concurrency
  Outcomes: implement a scheduler, analyse deadlock strategies

Course B (Electrical Engineering):
  Name: Real-Time Operating Systems
  Topics: RTOS kernels, task scheduling, interrupt handling, WCET analysis
  Outcomes: program embedded RTOS tasks, measure timing constraints

Question: Are these courses substantially equivalent for credit-transfer purposes?
Answer with one of: EQUIVALENT / PARTIAL / NOT_EQUIVALENT
Then provide a one-sentence justification.
```

The LLM output is parsed and stored alongside the similarity score to produce a **confidence-ranked equivalency table**.
but im not really sure if it could work at all times. might cause confusion. 

---

*End of documentation.*
