# Adaptive Taxonomy Mapper

## Overview

This project implements a **rule-based, explainable taxonomy mapping system** that classifies short story descriptions into a predefined hierarchical fiction taxonomy. The system prioritizes **narrative context over noisy user tags**, explicitly handles out-of-scope content, and produces **transparent, human-readable reasoning** for every classification.

The solution is designed to be **deterministic, safe, and interpretable**, aligning with real-world content classification requirements where correctness and trust are more important than black-box prediction.

---

## Key Design Principles

### 1. Context Wins

User-provided tags are treated as weak signals.
The system always prioritizes **story content** when determining genre and sub-genre.

### 2. Honesty Rule

If a story does not fit within the provided fiction taxonomy (e.g., instructional or non-narrative text), the system explicitly returns:

```
[UNMAPPED]
```

instead of forcing an incorrect classification.

### 3. Hierarchical Mapping

Classification follows a **top-down taxonomy traversal**:

```
Fiction → Primary Genre → Sub-Genre
```

This ensures all outputs strictly conform to the provided taxonomy structure.

---

## Project Structure

```
.
├── mapper.py          # Core classification logic
├── taxonomy.json      # Fiction taxonomy (source of truth)
├── test_cases.json    # Input test cases
├── results.json       # Final classification output
└── README.md          # Project documentation
```

---

## How the System Works

1. **Fiction Check**
   A lightweight rule-based filter identifies and rejects non-fiction or instructional content early in the pipeline.

2. **Primary Genre Detection**
   The system detects the most likely parent genre using strong narrative cues from the story text. User tags are used only as fallback signals.

3. **Sub-Genre Selection**
   Once a genre is selected, the system chooses a valid sub-genre within that genre based on contextual signals.

4. **Explainability Layer**
   Each decision includes a short explanation describing why the story was mapped to a specific category.

---

## Example Output

```json
{
  "id": 5,
  "mapped_category": "Thriller > Legal Thriller",
  "reasoning": "Although tagged as Action, the story primarily focuses on themes that align with the Legal Thriller sub-genre within Thriller."
}
```

---

## Running the Project

### Requirements

* Python 3.9+

### Steps

```bash
python mapper.py
```

This will:

* Load the taxonomy
* Process the test cases
* Print the results to the console
* Save the output in `results.json`

---

## Design Rationale

* **Rule-based approach** was chosen to maximize transparency and prevent hallucinated outputs.
* **Hierarchical classification** ensures taxonomy consistency and scalability.
* **Explicit UNMAPPED handling** improves system safety and trust.
* The design is intentionally lightweight and extensible for larger taxonomies.

---

## Future Extensions

* Hybrid hierarchical scaling for large taxonomies (rules + semantic similarity).
* Caching and selective escalation for cost-efficient large-scale processing.
* Optional human-in-the-loop validation for low-confidence classifications.

---

## Notes

This project focuses on **system design and reasoning clarity**, not on using pre-trained language models. The implementation reflects a **personal problem-solving approach**, emphasizing explainability, correctness, and safety.

---

## Author

**Sayandip Ghosh**
M.Sc. Data Science
Christ University


Just tell me.
