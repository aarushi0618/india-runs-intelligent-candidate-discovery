# Intelligent Candidate Discovery & Ranking

**India Runs 2026 – Data & AI Challenge**

**Team:** SoloBoost  
**Participant:** Aarushi Ghosh

---

## Overview

This project builds a ranking pipeline for identifying the top 100 candidates for an AI Retrieval Engineer role from a dataset of 100,000 candidate profiles.

The primary objective was to move beyond keyword matching and design a transparent ranking system that combines technical relevance, practical experience, behavioral signals, and profile credibility. The pipeline also incorporates consistency checks to reduce the influence of keyword-stuffed or suspicious profiles, which are an important aspect of this challenge.

---

## Approach

The solution is implemented as a single Jupyter Notebook (`EDA.ipynb`) and follows a staged feature engineering pipeline.

The workflow is:

```text
Raw Candidate Dataset
        │
        ▼
Data Cleaning & JSON Expansion
        │
        ▼
Feature Engineering
(Profile, Career, Skills,
Education, Certifications,
Behavioral Signals)
        │
        ▼
Theme-based Technical Scoring
        │
        ▼
Credibility & Consistency Checks
        │
        ▼
Weighted Final Ranking
        │
        ▼
Top 100 Candidates
```

Each stage produces structured features that are merged into a single candidate table before computing the final ranking.


## Feature Engineering

Instead of relying on a single source of information, the ranking combines evidence from multiple parts of every candidate profile.

### Profile

Profile text is used to estimate technical relevance across domains such as:

- Information Retrieval
- Ranking
- Embeddings
- Vector Databases
- Python
- Large Language Models
- Production Engineering

Additional profile features capture experience fit, startup exposure, product background, and industry relevance.

### Career History

Career records are flattened into individual job entries before generating experience-based features.

The pipeline estimates:

- Relevant years of experience
- Current role relevance
- Seniority
- Industry relevance
- Product engineering exposure

It also performs several consistency checks, including:

- employment overlaps
- invalid timelines
- duration mismatches
- short-tenure patterns

These contribute to a career credibility score.

### Skills

Skills are evaluated using:

- proficiency
- duration
- endorsements
- technical relevance

Rather than counting keywords, the pipeline rewards candidates whose skills are supported by their career history and profile.

### Education & Certifications

Education and certifications provide supporting evidence for technical expertise.

Relevant fields of study and industry-recognized certifications contribute positively to the overall score.

### Behavioral Signals

The Redrob behavioral signals are transformed into normalized features describing candidate availability, recruiter engagement, profile quality, GitHub activity, interview readiness, and notice period.


## Theme-based Scoring

One design decision in this project was to score technical domains instead of isolated keywords.

Evidence from profiles, career history, skills, and assessment scores is aggregated into theme scores such as Retrieval, Ranking, Embeddings, Vector Databases, Python, LLMs, Evaluation, and Production Engineering.

Candidates demonstrating consistent evidence across multiple sections receive higher scores than candidates mentioning the same concept in only one place.


## Credibility Checks

The competition includes intentionally misleading profiles, so ranking based only on technical keywords is insufficient. 

To improve robustness, the pipeline introduces penalties for suspicious patterns, including:

- keyword stuffing
- profile-career mismatch
- skill-career mismatch
- assessment mismatch
- employment inconsistencies
- missing production evidence

These checks reduce the likelihood of highly ranked but unreliable profiles.

---

## Ranking Strategy

The final score combines:

- technical theme scores
- relevant experience
- behavioral signals
- assessment performance
- production readiness
- credibility adjustments

Candidates are sorted by final score, with candidate ID used as a deterministic tie-breaker.

---

## Repository Structure

```text
EDA.ipynb                     Complete ranking pipeline

README.md                     Project documentation

validate_submission.py        Submission validator

submission_metadata_template.yaml

candidate_schema.json

submission_spec.docx

job_description.docx

redrob_signals_doc.docx

SoloBoost.xlsx                 Final submission
```

The original `candidates.jsonl` dataset is intentionally excluded from this repository because it is provided by the competition organizers and is approximately 465 MB.


## Running the Project

1. Place `candidates.jsonl` inside the project directory.
2. Open `EDA.ipynb`.
3. Execute all notebook cells sequentially.
4. Generate the final ranking file.
5. Validate the output using:

```bash
python validate_submission.py SoloBoost.xlsx
```

## Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- Jupyter Notebook

---

## Notes

This project focuses on an interpretable feature-engineering approach rather than a black-box model. Every major component of the ranking can be inspected, making it easier to understand why candidates receive their final scores and easier to debug or extend the pipeline in future iterations.