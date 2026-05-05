# Academic Transfer Planner — Documentation

## Table of Contents

1. [Overview](#overview)
2. [Application Structure](#application-structure)
3. [Course List](#course-list)
4. [Equivalency Algorithm](#equivalency-algorithm)
5. [Improvement Plan — Automated Syllabus Comparison with AI](#improvement-plan)

---

## Overview

**Academic Transfer Planner** is a single-file web application (`index.html`) that helps a Computer Science student evaluate which of their completed courses can be credited when transferring to another engineering program.

- Current program: **Computer Science**
- Target programs available: Computer Engineering, Civil Engineering, Electrical and Electronics Engineering
- Language: HTML / CSS / JavaScript (no external dependencies)

---

## Application Structure

The file contains three sections embedded in one `.html` file:

| Section | Purpose |
|---|---|
| `<style>` | All visual styling (layout, colours, badges, cards) |
| `<body>` | Semantic HTML — header, cards, tables, controls |
| `<script>` | Data arrays, equivalency maps, and event handlers |

### Key UI components

- **Current Program chip** — displays "Computer Science" as a styled label
- **My Courses table** — auto-populated on page load from the `myCourses` array
- **Target Program dropdown** — lists the three other programs
- **Transfer button** — triggers equivalency calculation and renders the result table
- **Equivalency table** — shows passed courses mapped to their target-program equivalents, plus a summary bar (total passed / matched / N/A)

---

## Course List

All courses are stored in the `myCourses` JavaScript array. Course names are copied verbatim from the Argus academic system. The `passed` flag is `true` when Argus shows a score above 0 with earned credits, and `false` for courses with 0 score and 0 earned credits (not yet passed or currently in progress).

```js
const myCourses = [
  // Passed (score > 0 in Argus)
  { name: "Academic Techniques (ENG)",                                 passed: true  },
  { name: "Basics of Physics I (including Lab) (ENG)",                 passed: true  },
  { name: "Calculus I (ENG)",                                          passed: true  },
  // ... 22 more passed courses ...
  // In progress / not yet passed (score 0, earned 0 in Argus)
  { name: "Databases and Information Systems (ENG)",                   passed: false },
  { name: "Design Patterns (ENG)",                                     passed: false },
  { name: "Distributed and Parallel Computing (ENG)",                  passed: false },
  { name: "Introduction to Artificial Intelligence (ENG)",             passed: false },
  { name: "Introduction to machine learning (ENG)",                    passed: false },
  // 5 additional CS program courses — always considered passed
  { name: "Software Engineering (ENG)",                                passed: true  },
  { name: "Human-Computer Interaction (ENG)",                          passed: true  },
  { name: "Web Development (ENG)",                                     passed: true  },
  { name: "Computer Graphics (ENG)",                                   passed: true  },
  { name: "Mobile Application Development (ENG)",                      passed: true  },
];
```

The table rendered on page load has two columns:

| Course | Passed |
|---|---|
| Academic Techniques (ENG) | Yes |
| Calculus I (ENG) | Yes |
| Introduction to Artificial Intelligence (ENG) | No |
| Software Engineering (ENG) | Yes |
| ... | ... |

---

## Equivalency Algorithm

### Approach

The equivalency is determined by **domain-keyword overlap and subject-area matching**. For each passed CS course, the algorithm looks up a pre-defined mapping table (`equivalencyMap`) indexed by target program. Each entry maps a CS course name to either:

- The **name of the closest equivalent course** in the target program, or
- **`"N/A"`** — if no reasonable domain overlap exists.

### Mapping rules applied

The decisions follow two principles derived directly from the Argus program availability codes:

1. **Cross-listed courses transfer as-is** — Argus records which programs each course belongs to (e.g., a course listed under both `ENGCSCGEN` and `ENGCENGEN` is literally the same course taught to both programs). When a CS course is also listed under the target program, it maps to itself with the same name and full credit transfer.

2. **CS-exclusive courses get N/A** — If a course appears only under `ENGCSCGEN` (e.g., Cyberlaw and Ethics, Elements of Computational Complexity, Design Patterns), it has no counterpart in the target program's curriculum and receives `"N/A"`.

### Example mappings

#### CS → Computer Engineering

| CS Course (Argus name) | CE Equivalent |
|---|---|
| Calculus I (ENG) | Calculus I (ENG) |
| Algorithms and Data Structures (ENG) | Algorithms and Data Structures (ENG) |
| Computer Organization (ENG) | Computer Organization (ENG) |
| Introduction to Cyber Security (ENG) | Introduction to Cyber Security (ENG) |
| Object Oriented Programming (ENG) | Object Oriented Programming (ENG) |
| Cyberlaw and Ethics (ENG) | N/A |
| Elements of Computational Complexity (ENG) | N/A |

#### CS → Civil Engineering

| CS Course (Argus name) | Civil Engineering Equivalent |
|---|---|
| Academic Techniques (ENG) | Academic Techniques (ENG) |
| Calculus I (ENG) | Calculus I (ENG) |
| Basics of Physics II (ENG) | Basics of Physics II (ENG) |
| Introduction to Programming (ENG) | Introduction to Programming (ENG) |
| Calculus III (ENG) | N/A |
| Algorithms and Data Structures (ENG) | N/A |
| Introduction to Operating Systems (ENG) | N/A |

#### CS → Electrical and Electronics Engineering

| CS Course (Argus name) | EEE Equivalent |
|---|---|
| Calculus III (ENG) | Calculus III (ENG) |
| Computer Organization (ENG) | Computer Organization (ENG) |
| Mathematical Foundation of Computing (ENG) | Mathematical Foundation of Computing (ENG) |
| Drones (ENG) | Drones (ENG) |
| Introduction to Energy Systems and Technologies (ENG) | Introduction to Energy Systems and Technologies (ENG) |
| Algorithms and Data Structures (ENG) | N/A |
| Introduction to Operating Systems (ENG) | N/A |

### Implementation

```js
function showEquivalency() {
  const target  = document.getElementById("program-select").value;
  const mapping = equivalencyMap[target];          // look up the right table
  const passed  = myCourses.filter(c => c.passed); // only passed courses

  passed.forEach(({ name }) => {
    const equiv = mapping[name] ?? "N/A";
    // render row ...
  });
}
```

The lookup is O(1) per course (plain object property access). The overall render is O(n) where n is the number of passed courses.

---

## Improvement Plan — Automated Syllabus Comparison with AI {#improvement-plan}

This chapter describes a fully automated future version of the transfer planner that replaces the hand-crafted mapping table with an AI-powered syllabus comparison pipeline.

### Motivation

The current approach requires a human to manually inspect both curricula and decide which courses are equivalent. This is:

- **Slow** — must be repeated for every new program or course update
- **Inconsistent** — different reviewers may reach different conclusions
- **Not scalable** — universities worldwide have thousands of programs

An AI-based system can automate this by reading the actual syllabi and comparing them semantically.

---

### System Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                      Transfer Planner UI                     │
└───────────────────┬──────────────────────────────────────────┘
                    │ REST API call
                    ▼
┌──────────────────────────────────────────────────────────────┐
│                    Backend Service (Node / Python)           │
│                                                              │
│  1. Syllabus Fetcher   ──►  2. Text Extractor               │
│  3. Embedding Generator ──►  4. Similarity Engine           │
│  5. LLM Judge          ──►  6. Equivalency Table Builder    │
└──────────────────────────────────────────────────────────────┘
                    │
                    ▼
            JSON equivalency table
```

---

### Step-by-Step Algorithm

#### Step 1 — Syllabus Collection

Each university publishes syllabi in different formats (PDF, HTML, DOCX). The system fetches them automatically:

```python
def fetch_syllabus(program_url: str) -> list[dict]:
    """
    Returns a list of { course_name, syllabus_text } dicts
    for every course in the program.
    """
    html = requests.get(program_url).text
    links = extract_syllabus_links(html)   # regex / BeautifulSoup
    return [{ "name": link.text, "text": extract_text(link.href) }
            for link in links]
```

Supported input formats: PDF (via `pdfplumber`), HTML (via BeautifulSoup), DOCX (via `python-docx`).

#### Step 2 — Structured Extraction with an LLM

Raw syllabus text is noisy. A language model (e.g., Claude) extracts the structured content:

```python
EXTRACTION_PROMPT = """
Extract from the syllabus below:
- Course name
- Credit hours
- Prerequisites
- List of topics covered (bullet points)
- Learning outcomes

Syllabus:
{syllabus_text}

Respond as JSON.
"""
```

The LLM returns a clean JSON object per course, e.g.:

```json
{
  "name": "Operating Systems",
  "credits": 6,
  "topics": ["process scheduling", "memory management", "file systems", "IPC"],
  "outcomes": ["design concurrent programs", "explain virtual memory"]
}
```

#### Step 3 — Semantic Embedding

Each course's topics and outcomes are embedded into a high-dimensional vector using a sentence-transformer model (e.g., `text-embedding-3-large` or `all-MiniLM-L6-v2`):

```python
from sentence_transformers import SentenceTransformer

model = SentenceTransformer("all-MiniLM-L6-v2")

def embed_course(course: dict) -> list[float]:
    text = " ".join(course["topics"] + course["outcomes"])
    return model.encode(text).tolist()
```

#### Step 4 — Cosine Similarity Matrix

All source-program courses are compared against all target-program courses:

```python
import numpy as np

def cosine_similarity(a, b):
    return np.dot(a, b) / (np.linalg.norm(a) * np.linalg.norm(b))

def build_similarity_matrix(source_courses, target_courses):
    return [
        [cosine_similarity(s["embedding"], t["embedding"])
         for t in target_courses]
        for s in source_courses
    ]
```

A similarity score above **0.75** is a strong candidate for equivalency; scores between **0.55–0.75** are flagged for review.

#### Step 5 — LLM Final Judgement

High-similarity pairs are sent to an LLM for a structured yes/no decision with reasoning. This prevents false positives from courses that share terminology but differ in depth:

```python
JUDGE_PROMPT = """
Course A: {source_name}
Topics A: {source_topics}
Outcomes A: {source_outcomes}

Course B: {target_name}
Topics B: {target_topics}
Outcomes B: {target_outcomes}

Are these courses equivalent for credit transfer purposes?
Answer strictly as JSON: { "equivalent": true/false, "confidence": 0-1, "reason": "..." }
"""
```

Example LLM response:

```json
{
  "equivalent": true,
  "confidence": 0.91,
  "reason": "Both courses cover process scheduling, memory management, and IPC with equivalent depth and credit hours."
}
```

#### Step 6 — Equivalency Table Generation

Results are aggregated into a final table and returned to the frontend:

```python
def build_equivalency_table(source, target, matrix, llm_decisions):
    rows = []
    for i, s_course in enumerate(source):
        best_j   = max(range(len(target)), key=lambda j: matrix[i][j])
        score    = matrix[i][best_j]
        decision = llm_decisions.get((i, best_j))

        if score > 0.55 and decision and decision["equivalent"]:
            equivalent = target[best_j]["name"]
        else:
            equivalent = "N/A"

        rows.append({ "source": s_course["name"], "equivalent": equivalent })
    return rows
```

---

### Why AI Makes This Better

| Capability | Manual approach | AI-powered approach |
|---|---|---|
| Speed | Hours per program pair | Seconds |
| Consistency | Depends on reviewer | Deterministic + auditable |
| Handles new programs | Requires full re-review | Automatic re-run |
| Language | Reviewer's language only | Multilingual embeddings |
| Depth analysis | Surface-level name match | Topic- and outcome-level |
| Confidence score | Binary yes/no | Probabilistic with reason |

---

### Data Privacy Considerations

- Syllabi are publicly available documents — no privacy concern with fetching them.
- Student course records are handled only client-side (in the browser); they are never sent to the server.
- Only the program syllabi (public data) travel to the LLM API.

---

### Summary

The automated pipeline replaces the static lookup table with a four-stage process:

1. **Fetch** syllabi from university portals
2. **Extract** structured topics and outcomes using an LLM
3. **Embed** and **compare** courses with cosine similarity
4. **Judge** borderline pairs with a second LLM call

This approach is accurate, scalable, multilingual, and explainable — every equivalency decision comes with a confidence score and a written reason, making it auditable by academic committees.
