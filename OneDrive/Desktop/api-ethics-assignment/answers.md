## Task 1 — Classification and Handling of PII Fields

| Field | Type of PII | Action | Justification |
|------|------------|--------|--------------|
| full_name | Direct PII | Drop | It directly identifies a person. |
| email | Direct PII | Drop | Unique identifier of a person. |
| date_of_birth | Indirect PII | Mask | Can identify when combined with other data. |
| zip_code | Indirect PII | Mask | Reveals location, needs partial hiding. |
| job_title | Indirect PII | Generalize | Not directly identifying but can be generalized. |
| diagnosis_notes | Sensitive Data | Pseudonymize | Important for research but must remove identity. |

---

## Task 2 — Ethical Issues in API Script

### Violation 1: Hardcoded API Key

Problem:  
The API key is written directly in the code, which is insecure and can be misused.

Solution:  
Use environment variables instead of hardcoding.

```python
import os
API_KEY = os.getenv("API_KEY")
```

---

### Violation 2: Excessive Data Collection

Problem:  
The script collects 100 pages of data without limits, which may violate API terms and data minimization principles.

Solution:  
Limit the number of pages and add delay to respect API usage.

```python
import time
import requests

for page in range(1, 11):
    response = requests.get(API_URL, params={"page": page, "key": API_KEY})
    time.sleep(1)
```