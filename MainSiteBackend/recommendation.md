# Mentor Recommendation System Documentation

## Overview
The mentor recommendation system suggests alumni mentors to students based on profile compatibility. It aims to connect students with mentors who have relevant experience, skills, and academic background.

## Matching Logic

The system uses a weighted scoring algorithm with **Fuzzy Matching** to calculate a compatibility score for each alumnus against the requesting student's profile.

### Scoring Criteria

| Criteria | Weight | Description |
| :--- | :--- | :--- |
| **Department Match** | **+3 Points** | Matches if the student's and alumnus's departments are similar (Threshold: 0.8). |
| **Domain/Field Match** | **+2 Points** | Matches if the alumnus's domain overlaps with user's skills or vice-versa (Threshold: 0.7). |
| **Skill Match** | **+1 Point** | Points awarded for each technical skill match (Fuzzy Match Threshold: 0.85). |

### Fuzzy Matching
To account for variations in spelling or naming conventions (e.g., "ReactJS" vs "React"), we use Python's `difflib.SequenceMatcher`.
- **Thresholds**: We use high thresholds (0.7 - 0.85) to ensure matches are relevant but permissive enough to catch obvious variations.

## Technical Implementation

### Backend
- **Endpoint**: `GET /api/mentors/recommended`
- **File**: `app.py`
- **Process**:
    1. Fetches requesting student's profile (Department, Skills).
    2. Fetches all alumni profiles.
    3. Iterates through alumni, calculating scores based on the criteria above.
    4. Sorts alumni by score in descending order.
    5. Returns the top 5 distinct alumni.

### Frontend
- **Component**: `RecommendedMentors.tsx`
- **Location**: `FindMentorsPage.tsx`
- **Features**:
    - Displays "Match Details" badges (e.g., "Department Match", "2 Skill Matches").
    - Shows only when recommended mentors are available.
    - Clean, card-based layout to distinguish from the standard directory.
