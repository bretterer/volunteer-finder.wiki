# AI Matching Engine

The Volunteer Match system utilizes OpenAI's **gpt-4o-mini** model to provide intelligent, two-way matching between volunteers and opportunities.

## How It Works

### 1. Resume Parsing & Scoring
When a volunteer uploads a resume (PDF/DOCX/TXT), the system extracts the text and automatically scores it against **all active opportunities**.
* **Scoring Dimensions:**
    * Overall Score (0-100)
    * Skills Match
    * Experience Match
    * Education Match
* **Output:** The volunteer sees their "Top 5 Matches" immediately.

### 2. Opportunity Posting
When an organization posts a new opportunity, the system automatically runs a scoring job against **all existing resumes** in the database.
* **Output:** The organization sees a "Top 10 Candidates" list for that specific role, complete with a rationale/key strength for each candidate.

### 3. Grading Scale
The AI assigns a letter grade based on the numerical score:
| Score | Grade |
|-------|-------|
| 98-100 | A+ |
| 94-97 | A |
| 90-93 | A- |
| 85-89 | B+ |
| ... | ... |

### 4. Integration
The scoring logic is handled in `resumes/services.py` and triggered via Django signals in `resumes/signals.py` to ensure real-time updates.