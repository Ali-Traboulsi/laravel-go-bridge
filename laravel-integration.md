# Laravel Backend API Requirements

This document describes the exact HTTP endpoints the Laravel backend must provide so the Go AI service can fetch real student and curriculum data instead of mock data.

## Connection Setup

The Go service connects to Laravel via two environment variables:

| Variable | Description | Example |
|----------|-------------|---------|
| `LARAVEL_API_URL` | Base URL of the Laravel API | `https://api.istilam.app` |
| `LARAVEL_API_KEY` | Bearer token for authentication | `sk-laravel-abc123` |

Every request from the Go service includes:

```
Authorization: Bearer <LARAVEL_API_KEY>
Accept: application/json
```

All responses must be JSON with `Content-Type: application/json` and HTTP 200 on success.

---

## Endpoints Summary

### Part A — Data Read Endpoints (Laravel → Go)

The Go AI service calls these to fetch student and curriculum data before generating AI responses.

| # | Endpoint | Method | Used By |
|---|----------|--------|---------|
| 1 | `/api/v1/curriculum/search` | GET | Curriculum Chatbot |
| 2 | `/api/v1/topics/{id}/content` | GET | Exam Generator |
| 3 | `/api/v1/chapters/{id}/content` | GET | Exam Generator |
| 4 | `/api/v1/subjects/{id}/content` | GET | Exam Generator |
| 5 | `/api/v1/students/{id}/progress` | GET | Guidance Engine, Weekly Report |
| 6 | `/api/v1/students/{id}/activity` | GET | Guidance Engine |
| 7 | `/api/v1/students/{id}/quiz-scores` | GET | Guidance Engine, Weekly Report |
| 8 | `/api/v1/students/{id}/weekly-stats` | GET | Weekly Report |

### Part B — Result Write-Back Endpoints (Go → Laravel)

The Go AI service calls these to store AI-generated results back in the Laravel database, so they feed into future reports, analytics, and the student dashboard.

| # | Endpoint | Method | Used By |
|---|----------|--------|---------|
| 9 | `/api/v1/exams/results` | POST | Exam Generator (after grading) |
| 10 | `/api/v1/photos/results` | POST | Photo Scorer (after scoring) |
| 11 | `/api/v1/reports/weekly` | POST | Weekly Report (store generated report) |
| 12 | `/api/v1/questions/{id}` | GET | Photo Scorer (fetch question details) |

### Part C — Callback from Laravel to Go (Laravel → Go)

These are the Go AI service's own endpoints that Laravel calls to trigger AI features. Included here for completeness so the backend team knows the full integration surface.

| # | Endpoint | Method | Description |
|---|----------|--------|-------------|
| — | `/api/v1/chat` | POST | Send a curriculum question to the chatbot |
| — | `/api/v1/chat/stream` | POST | Same, but with SSE streaming response |
| — | `/api/v1/exams/generate` | POST | Generate exam questions |
| — | `/api/v1/exams/submit` | POST | Submit answers for grading |
| — | `/api/v1/photos/score` | POST | Score a photo submission (multipart) |
| — | `/api/v1/guidance/recommend` | POST | Get personalized recommendations |
| — | `/api/v1/reports/weekly` | POST | Generate a weekly report |

---

## Endpoint 1: Search Curriculum

Used by the **Curriculum Chatbot** to find relevant lessons matching a student's question.

```
GET /api/v1/curriculum/search?q={query}&subject_id={subject_id}&grade_id={grade_id}
```

### Query Parameters

| Param | Required | Description |
|-------|----------|-------------|
| `q` | Yes | Search query text (the student's question or keywords) |
| `subject_id` | No | Filter results to a specific subject |
| `grade_id` | No | Filter results to a specific grade level |

### Expected Response

```json
{
  "results": [
    {
      "subject": "Mathematics",
      "grade": "10",
      "chapter": "Algebra",
      "topic": "Quadratic Equations",
      "content": "A quadratic equation has the form ax² + bx + c = 0, where a ≠ 0. Methods to solve: 1. Factoring..."
    },
    {
      "subject": "Mathematics",
      "grade": "10",
      "chapter": "Algebra",
      "topic": "Linear Equations",
      "content": "A linear equation is an equation of the first degree..."
    }
  ],
  "count": 2
}
```

### Field Descriptions

| Field | Type | Description |
|-------|------|-------------|
| `results[].subject` | string | Subject name (e.g., "Mathematics", "Physics", "Arabic") |
| `results[].grade` | string | Grade level (e.g., "10", "11") |
| `results[].chapter` | string | Chapter name within the subject |
| `results[].topic` | string | Topic name within the chapter |
| `results[].content` | string | Full lesson text content. The AI reads this to answer the student's question. **The more detailed and complete, the better the AI answers.** |
| `count` | int | Total number of results returned |

### Notes

- Full-text search (or vector/semantic search) is ideal for the `q` parameter.
- Return the **full lesson content** in each result — the AI needs the actual text to formulate answers, not just titles.
- Aim for 3-10 results. Too many dilutes quality; too few may miss relevant content.
- Content can be in Arabic or English — the AI handles both.

---

## Endpoint 2: Get Topic Content

Used by the **Exam Generator** to fetch curriculum material for generating questions.

```
GET /api/v1/topics/{topic_id}/content
```

### Path Parameters

| Param | Description |
|-------|-------------|
| `topic_id` | The topic's unique identifier |

### Expected Response

```json
{
  "subject": "Physics",
  "grade": "10",
  "chapter": "Mechanics",
  "topic": "Newton's Laws of Motion",
  "content": "Newton's Three Laws of Motion:\n\nFirst Law (Law of Inertia): An object at rest stays at rest..."
}
```

### Field Descriptions

| Field | Type | Description |
|-------|------|-------------|
| `subject` | string | Subject name |
| `grade` | string | Grade level |
| `chapter` | string | Chapter name |
| `topic` | string | Topic name |
| `content` | string | **Full lesson content text.** The AI generates exam questions directly from this text, so it must be complete — not a summary. |

---

## Endpoint 3: Get Chapter Content

Used by the **Exam Generator** when scope is `chapter` (generate questions from an entire chapter).

```
GET /api/v1/chapters/{chapter_id}/content
```

### Path Parameters

| Param | Description |
|-------|-------------|
| `chapter_id` | The chapter's unique identifier |

### Expected Response

```json
{
  "topics": [
    {
      "subject": "Mathematics",
      "grade": "10",
      "chapter": "Algebra",
      "topic": "Linear Equations",
      "content": "A linear equation is an equation of the first degree..."
    },
    {
      "subject": "Mathematics",
      "grade": "10",
      "chapter": "Algebra",
      "topic": "Quadratic Equations",
      "content": "A quadratic equation has the form ax² + bx + c = 0..."
    }
  ],
  "count": 2
}
```

Returns an array of all topics within the chapter, each with full content.

---

## Endpoint 4: Get Subject Content

Used by the **Exam Generator** when scope is `general` (generate questions from an entire subject).

```
GET /api/v1/subjects/{subject_id}/content
```

### Path Parameters

| Param | Description |
|-------|-------------|
| `subject_id` | The subject's unique identifier |

### Expected Response

Same structure as Chapter Content — returns all topics within the subject:

```json
{
  "topics": [
    {
      "subject": "Physics",
      "grade": "10",
      "chapter": "Mechanics",
      "topic": "Newton's Laws of Motion",
      "content": "..."
    },
    {
      "subject": "Physics",
      "grade": "10",
      "chapter": "Mechanics",
      "topic": "Kinematics",
      "content": "..."
    }
  ],
  "count": 2
}
```

### Note on Content Size

For large subjects with many topics, consider paginating or limiting to the most relevant chapters. The AI performs better with focused content (5-15 topics) rather than an overwhelming amount.

---

## Endpoint 5: Get Student Progress

Used by the **Guidance Engine** (to identify weak areas) and **Weekly Report** (for overall performance summary).

```
GET /api/v1/students/{user_id}/progress?period={period}
```

### Path Parameters

| Param | Description |
|-------|-------------|
| `user_id` | The student's unique identifier |

### Query Parameters

| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `period` | No | `week` | Time period: `week`, `month`, or `all` |

### Expected Response

```json
{
  "user_id": "student-001",
  "period": "week",
  "subjects": [
    {
      "subject": "Mathematics",
      "completion": 72,
      "quiz_avg": 85,
      "time_hours": 12
    },
    {
      "subject": "Physics",
      "completion": 58,
      "quiz_avg": 78,
      "time_hours": 8
    },
    {
      "subject": "Biology",
      "completion": 65,
      "quiz_avg": 90,
      "time_hours": 10
    }
  ],
  "overall_completion": 64,
  "total_time_hours": 41
}
```

### Field Descriptions

| Field | Type | Description |
|-------|------|-------------|
| `user_id` | string | The student ID |
| `period` | string | The requested period |
| `subjects` | array | Per-subject progress breakdown |
| `subjects[].subject` | string | Subject name |
| `subjects[].completion` | int | Completion percentage (0-100) — how much of the subject's curriculum the student has covered |
| `subjects[].quiz_avg` | int | Average quiz/exam score for this subject (0-100) |
| `subjects[].time_hours` | number | Total hours spent studying this subject in the period |
| `overall_completion` | int | Overall completion percentage across all subjects |
| `total_time_hours` | number | Total study hours across all subjects |

---

## Endpoint 6: Get Student Activity

Used by the **Guidance Engine** to determine study habits, streak status, and recent activity.

```
GET /api/v1/students/{user_id}/activity
```

### Path Parameters

| Param | Description |
|-------|-------------|
| `user_id` | The student's unique identifier |

### Expected Response

```json
{
  "user_id": "student-001",
  "last_active_day": "2026-03-09",
  "current_streak": 5,
  "longest_streak": 12,
  "streak_status": "active",
  "recent_topics": [
    {
      "topic": "Quadratic Equations",
      "subject": "Mathematics",
      "last_visited": "2026-03-09",
      "completion": 80
    },
    {
      "topic": "Newton's Laws of Motion",
      "subject": "Physics",
      "last_visited": "2026-03-09",
      "completion": 65
    },
    {
      "topic": "Cell Structure",
      "subject": "Biology",
      "last_visited": "2026-03-07",
      "completion": 90
    }
  ],
  "weekly_summary": {
    "topics_studied": 5,
    "quizzes_taken": 3,
    "exams_completed": 1,
    "time_spent_hours": 8.5
  }
}
```

### Field Descriptions

| Field | Type | Description |
|-------|------|-------------|
| `last_active_day` | string | Date of last activity (YYYY-MM-DD format) |
| `current_streak` | int | Current consecutive days of activity |
| `longest_streak` | int | All-time longest streak |
| `streak_status` | string | `active` (studied today), `at_risk` (not studied today but streak alive), or `broken` |
| `recent_topics` | array | Last 5-10 topics the student visited |
| `recent_topics[].topic` | string | Topic name |
| `recent_topics[].subject` | string | Subject name |
| `recent_topics[].last_visited` | string | Date last visited (YYYY-MM-DD) |
| `recent_topics[].completion` | int | How much of this topic is completed (0-100) |
| `weekly_summary.topics_studied` | int | Number of distinct topics studied this week |
| `weekly_summary.quizzes_taken` | int | Number of quizzes taken this week |
| `weekly_summary.exams_completed` | int | Number of exams completed this week |
| `weekly_summary.time_spent_hours` | number | Total study hours this week |

### How the AI Uses This

The guidance engine uses this data to:
- **Encourage streak continuation** ("You're on a 5-day streak! Keep it up!")
- **Identify abandoned topics** (topics with low completion not visited recently)
- **Detect inactivity** (if `streak_status` is `broken`, suggest returning to study)
- **Recommend next topics** based on what was recently studied vs. what's incomplete

---

## Endpoint 7: Get Quiz Scores

Used by the **Guidance Engine** (to find weak subjects) and **Weekly Report** (for score trends).

```
GET /api/v1/students/{user_id}/quiz-scores?limit={limit}
```

### Path Parameters

| Param | Description |
|-------|-------------|
| `user_id` | The student's unique identifier |

### Query Parameters

| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `limit` | No | `10` | Maximum number of recent scores to return |

### Expected Response

```json
{
  "user_id": "student-001",
  "scores": [
    {
      "type": "quiz",
      "subject": "Mathematics",
      "topic": "Linear Equations",
      "score": 90,
      "max_score": 100,
      "date": "2026-03-08"
    },
    {
      "type": "exam",
      "subject": "Physics",
      "topic": "Newton's Laws",
      "score": 72,
      "max_score": 100,
      "date": "2026-03-07"
    },
    {
      "type": "quiz",
      "subject": "Chemistry",
      "topic": "The Atom",
      "score": 55,
      "max_score": 100,
      "date": "2026-03-05"
    }
  ],
  "subject_averages": {
    "Mathematics": 77.5,
    "Physics": 75.0,
    "Biology": 95.0,
    "Chemistry": 57.5,
    "Arabic": 88.0
  }
}
```

### Field Descriptions

| Field | Type | Description |
|-------|------|-------------|
| `scores` | array | Recent quiz/exam results, ordered by date (newest first) |
| `scores[].type` | string | `quiz` or `exam` |
| `scores[].subject` | string | Subject name |
| `scores[].topic` | string | Topic the quiz/exam covered |
| `scores[].score` | number | Score achieved |
| `scores[].max_score` | number | Maximum possible score (usually 100) |
| `scores[].date` | string | Date taken (YYYY-MM-DD) |
| `subject_averages` | object | Average score per subject (key = subject name, value = average) |

### How the AI Uses This

- **Guidance Engine**: Identifies subjects with low averages (e.g., Chemistry at 57.5) to recommend focused study
- **Weekly Report**: Shows score trends, highlights improvements, calls out subjects needing attention

---

## Endpoint 8: Get Weekly Stats

Used by the **Weekly Report** to generate performance summaries. Called twice per report — once for current week and once for previous week (for trend comparison).

```
GET /api/v1/students/{user_id}/weekly-stats?week={week}
```

### Path Parameters

| Param | Description |
|-------|-------------|
| `user_id` | The student's unique identifier |

### Query Parameters

| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `week` | No | current week | `current` (default) or `previous` — which week's stats to return |

### Expected Response (Current Week)

```json
{
  "user_id": "student-001",
  "week": "2026-W10",
  "topics_completed": 5,
  "quizzes_taken": 3,
  "average_score": 82,
  "time_spent_hours": 8,
  "previous_week_score": 78,
  "improvement": "+4%",
  "strongest_subject": "Biology",
  "weakest_subject": "Chemistry"
}
```

### Expected Response (Previous Week)

```json
{
  "user_id": "student-001",
  "week": "2026-W09",
  "topics_completed": 4,
  "quizzes_taken": 2,
  "exams_completed": 1,
  "average_score": 78,
  "time_spent_hours": 6.5,
  "days_active": 5,
  "total_questions": 35,
  "subject_scores": {
    "Mathematics": 80,
    "Physics": 72,
    "Biology": 88,
    "Chemistry": 60,
    "Arabic": 85
  }
}
```

### Field Descriptions

| Field | Type | Description |
|-------|------|-------------|
| `week` | string | ISO week identifier (e.g., `2026-W10`) |
| `topics_completed` | int | Number of topics completed this week |
| `quizzes_taken` | int | Number of quizzes taken |
| `exams_completed` | int | Number of exams completed |
| `average_score` | number | Average score across all quizzes/exams this week |
| `time_spent_hours` | number | Total study hours |
| `previous_week_score` | number | Average score from the previous week (for comparison) |
| `improvement` | string | Percentage change from previous week (e.g., "+4%", "-2%") |
| `strongest_subject` | string | Subject with highest average score this week |
| `weakest_subject` | string | Subject with lowest average score this week |
| `days_active` | int | Number of days the student was active |
| `total_questions` | int | Total quiz/exam questions answered |
| `subject_scores` | object | Per-subject average scores (key = subject name, value = average) |

### How the AI Uses This

The weekly report agent calls this endpoint twice:
1. `GET /api/v1/students/{id}/weekly-stats` — current week data
2. `GET /api/v1/students/{id}/weekly-stats?week=previous` — previous week for trend comparison

It then generates a report with:
- Overall performance summary
- Per-subject analysis with scores and trends (improving/declining/stable)
- Strengths and areas for improvement
- Achievements (high scores, streaks, improvements)
- Actionable recommendations for next week

---

## Endpoint 9: Store Exam Results (Write-Back)

After the Go service grades a submitted exam, it posts the results back to Laravel so they appear in the student's quiz scores, weekly stats, and progress data.

**Why this is needed**: Without this, AI-generated exams are graded in-memory only. The guidance engine and weekly report would never see these scores because they query Laravel's database.

```
POST /api/v1/exams/results
```

### Request Body

```json
{
  "user_id": "student-001",
  "exam_id": "exam-3f8a1b2c4d5e6f70",
  "session_id": "session-abc",
  "subject_id": "math-101",
  "subject": "Mathematics",
  "topic": "Quadratic Equations",
  "scope": "topic",
  "total_score": 80.0,
  "points_earned": 4,
  "total_points": 5,
  "results": [
    {
      "question_id": "q1",
      "correct": true,
      "student_answer": "A",
      "correct_answer": "A",
      "question_type": "mcq",
      "difficulty": "easy"
    },
    {
      "question_id": "q2",
      "correct": false,
      "student_answer": "true",
      "correct_answer": "false",
      "question_type": "true_false",
      "difficulty": "medium"
    }
  ],
  "generated_at": "2026-03-09T14:30:00Z",
  "graded_at": "2026-03-09T14:35:00Z"
}
```

### Field Descriptions

| Field | Type | Description |
|-------|------|-------------|
| `user_id` | string | Student who took the exam |
| `exam_id` | string | Unique exam ID generated by the Go service |
| `session_id` | string | Session identifier for continuity |
| `subject_id` | string | Subject identifier (from the generate request) |
| `subject` | string | Subject name (for display/search) |
| `topic` | string | Topic name (if scope was topic) |
| `scope` | string | `topic`, `chapter`, or `general` |
| `total_score` | float | Percentage score (0-100) |
| `points_earned` | int | Number of correct answers |
| `total_points` | int | Total questions |
| `results` | array | Per-question breakdown |
| `results[].question_type` | string | `mcq`, `true_false`, `typed_answer`, `photo_upload` |
| `results[].difficulty` | string | `easy`, `medium`, `hard` |
| `generated_at` | string | ISO 8601 timestamp when exam was generated |
| `graded_at` | string | ISO 8601 timestamp when answers were submitted |

### Expected Response

```json
{
  "status": "stored",
  "id": 12345
}
```

### What Laravel Should Do

1. Store the exam result in a `exam_results` table (or similar)
2. Store individual question results for analytics
3. Update the student's quiz scores so they appear in `GET /students/{id}/quiz-scores`
4. Recalculate weekly stats if needed

---

## Endpoint 10: Store Photo Score Results (Write-Back)

After the Go service scores a photo submission, it posts the result back to Laravel.

```
POST /api/v1/photos/results
```

### Request Body

```json
{
  "user_id": "student-001",
  "question_id": "q3",
  "session_id": "exam-abc",
  "score": 8,
  "max_score": 10,
  "percentage": 80.0,
  "feedback": "Good work on the equation solving. Minor error in the final step.",
  "strengths": ["Correct approach", "Clear handwriting"],
  "improvements": ["Check final calculation"],
  "confidence": 0.85,
  "readability_note": "",
  "transcribed_text": "x = (-b ± √(b²-4ac)) / 2a\nx = (-6 ± √(36-16)) / 4\nx = (-6 ± √20) / 4",
  "criteria_scores": [
    {
      "name": "Mathematical Accuracy",
      "score": 7,
      "max_score": 8,
      "comment": "Formula applied correctly, minor arithmetic error"
    },
    {
      "name": "Presentation",
      "score": 1,
      "max_score": 2,
      "comment": "Clear and organized"
    }
  ],
  "scored_at": "2026-03-09T14:40:00Z"
}
```

### Field Descriptions

| Field | Type | Description |
|-------|------|-------------|
| `user_id` | string | Student who submitted the photo |
| `question_id` | string | Question this photo answers |
| `score` | int | Score awarded (0 to max_score) |
| `max_score` | int | Maximum possible score |
| `percentage` | float | Score as percentage |
| `confidence` | float | AI confidence in the scoring (0.0-1.0) |
| `transcribed_text` | string | What the AI read from the handwriting |
| `criteria_scores` | array | Breakdown by rubric criteria (if provided) |
| `scored_at` | string | ISO 8601 timestamp |

### Expected Response

```json
{
  "status": "stored",
  "id": 6789
}
```

### What Laravel Should Do

1. Store the photo score in a `photo_scores` table
2. If `confidence < 0.5`, flag for manual review by a teacher
3. Include this score in the student's quiz-scores data

---

## Endpoint 11: Store Weekly Report (Write-Back)

After the Go service generates a weekly report, it posts the full report to Laravel for storage and future retrieval.

```
POST /api/v1/reports/weekly
```

### Request Body

```json
{
  "user_id": "student-001",
  "week_id": "2026-W10",
  "language": "ar",
  "summary": "أداء جيد هذا الأسبوع مع تحسن ملحوظ في الرياضيات...",
  "stats": {
    "topics_completed": 5,
    "quizzes_taken": 3,
    "exams_completed": 1,
    "average_score": 82.0,
    "time_spent_hours": 8.0,
    "days_active": 5,
    "total_questions_answered": 45
  },
  "strengths": [
    {
      "subject": "Biology",
      "topic": "Cell Structure",
      "note": "أداء ممتاز في علم الأحياء",
      "score": 95.0
    }
  ],
  "weaknesses": [
    {
      "subject": "Chemistry",
      "topic": "The Atom",
      "note": "يحتاج مراجعة إضافية",
      "score": 57.5
    }
  ],
  "trends": {
    "score_change": "+4%",
    "direction": "improving",
    "previous_average": 78.0,
    "current_average": 82.0,
    "insight": "تحسن ملحوظ مقارنة بالأسبوع الماضي"
  },
  "achievements": [
    {
      "title": "🔥 سلسلة 5 أيام",
      "description": "دراسة متواصلة لمدة 5 أيام",
      "icon": "🔥"
    }
  ],
  "action_items": [
    {
      "action": "مراجعة تركيب الذرة في الكيمياء",
      "subject": "Chemistry",
      "priority": "high",
      "reason": "أدنى معدل هذا الأسبوع"
    }
  ],
  "generated_at": "2026-03-09T15:00:00Z"
}
```

### Expected Response

```json
{
  "status": "stored",
  "id": 234,
  "report_url": "/students/student-001/reports/2026-W10"
}
```

### What Laravel Should Do

1. Store the full report in a `weekly_reports` table (JSON column or normalized)
2. Make it available via a student-facing endpoint (e.g., "View Past Reports")
3. Optionally: send a push notification to the student that their report is ready
4. Avoid storing duplicate reports for the same user + week_id (upsert)

---

## Endpoint 12: Get Question Details (Read)

Used by the **Photo Scorer** to fetch the authoritative question details directly from Laravel, instead of relying on the client to send `question_text` and `expected_answer` (which could be tampered with).

**Why this is important**: In the current implementation, the client (mobile app / web) sends `question_text`, `expected_answer`, and `rubric` in the multipart form. In production, the Go service should fetch these from Laravel by `question_id` to ensure integrity — the client should only send the `question_id` and the photo.

```
GET /api/v1/questions/{question_id}
```

### Path Parameters

| Param | Description |
|-------|-------------|
| `question_id` | The question's unique identifier |

### Expected Response

```json
{
  "question_id": "q3",
  "question_text": "Solve the quadratic equation: 2x² + 6x + 4 = 0",
  "expected_answer": "x = -1 or x = -2",
  "rubric": "Show all steps: identify coefficients, apply quadratic formula, simplify",
  "max_score": 10,
  "subject": "Mathematics",
  "topic": "Quadratic Equations",
  "type": "photo_upload",
  "criteria": [
    {
      "name": "Mathematical Accuracy",
      "description": "Correct application of formula and arithmetic",
      "weight": 80
    },
    {
      "name": "Presentation",
      "description": "Clear, organized work with visible steps",
      "weight": 20
    }
  ]
}
```

### Field Descriptions

| Field | Type | Description |
|-------|------|-------------|
| `question_id` | string | Unique identifier |
| `question_text` | string | The question prompt shown to the student |
| `expected_answer` | string | What a correct answer looks like (used by the AI for comparison) |
| `rubric` | string | Detailed grading instructions (optional but improves scoring accuracy) |
| `max_score` | int | Maximum points for this question |
| `subject` | string | Subject name |
| `topic` | string | Topic name |
| `type` | string | Question type (will be `photo_upload`) |
| `criteria` | array | Rubric criteria with weights (optional) |

### Notes

- This endpoint is **optional for the MVP** — the current implementation works by accepting question details from the client
- For production, this is **strongly recommended** to prevent score manipulation (student sends a different expected_answer to get a higher score)
- When this endpoint is available, the Go service will call it by `question_id` and ignore client-sent `question_text`/`expected_answer`

---

## Error Handling

When an endpoint returns an error or a non-200 status, the Go service **automatically falls back to mock data**. This means:

- The AI service works without the Laravel backend (using mock data for demos/testing)
- A single endpoint failing won't break the entire feature
- You can implement endpoints incrementally — each one you add replaces mock data with real data

### Recommended Error Response Format

```json
{
  "error": "Student not found",
  "code": "STUDENT_NOT_FOUND"
}
```

With appropriate HTTP status codes:

| Status | When |
|--------|------|
| 200 | Success |
| 400 | Invalid parameters |
| 401 | Invalid or missing API key |
| 404 | Student/topic/subject not found |
| 500 | Internal server error |

---

## Implementation Priority

Recommended order based on feature impact:

### Phase 1 — Core Data (enables real AI responses)

| Priority | Endpoint | Method | Reason |
|----------|----------|--------|--------|
| 1 | `/api/v1/curriculum/search` | GET | Chatbot gives generic answers without real curriculum data |
| 2 | `/api/v1/topics/{id}/content` | GET | Exam questions are based on mock content, not real lessons |
| 3 | `/api/v1/chapters/{id}/content` | GET | Needed for chapter-scope exams |
| 4 | `/api/v1/students/{id}/progress` | GET | Used by both guidance and weekly reports |
| 5 | `/api/v1/students/{id}/quiz-scores` | GET | Used by both guidance and weekly reports |
| 6 | `/api/v1/students/{id}/activity` | GET | Guidance engine needs real streak/activity data |
| 7 | `/api/v1/students/{id}/weekly-stats` | GET | Weekly report needs real aggregated stats |
| 8 | `/api/v1/subjects/{id}/content` | GET | Only needed for general-scope exams |

### Phase 2 — Write-Back (closes the data loop)

| Priority | Endpoint | Method | Reason |
|----------|----------|--------|--------|
| 9 | `/api/v1/exams/results` | POST | Exam scores feed into quiz-scores and weekly-stats — without this, AI exams are invisible to reports |
| 10 | `/api/v1/photos/results` | POST | Photo scores need to be stored for analytics and teacher review |
| 11 | `/api/v1/reports/weekly` | POST | Students need to view past reports in the app |
| 12 | `/api/v1/questions/{id}` | GET | Prevents score manipulation in photo scoring (production hardening) |

### Why Phase 2 Matters

Without the write-back endpoints:
- A student takes an AI-generated exam → scores 90% → but the guidance engine next day still says "mock data scores" because the result was never stored in Laravel
- A weekly report shows mock trends because no real exam results exist in the database
- Photo scores are returned to the client but lost — teachers can't review or override them

The write-back endpoints **close the feedback loop**: AI reads data → generates results → writes results back → next AI call reads the updated data.

---

## Authentication

The Go service sends a shared API key as a Bearer token:

```
Authorization: Bearer <LARAVEL_API_KEY>
```

This is a **service-to-service** key, not a user token. The `user_id` for student data comes from the request body (already validated by the calling application).

### Laravel Middleware Suggestion

```php
// In a middleware or route group:
if ($request->bearerToken() !== config('services.ai_service.key')) {
    abort(401, 'Invalid API key');
}
```

Or use Laravel Sanctum with an API token for the AI service account.

---

## Testing the Integration

Once an endpoint is ready, test the connection by setting the environment variables and running the AI service locally:

```bash
# In .env file of the Go AI service
LARAVEL_API_URL=https://your-laravel-app.test
LARAVEL_API_KEY=your-api-key

# Start the Go service
make run

# Test via the web UI at http://localhost:8080/chat
```

The Go service logs will show whether it used the Laravel API or fell back to mock data:

- `"source": "local"` in responses means mock data was used
- Real data responses won't include this field

---

## Data Flow Diagram

```
                         PHASE 1: READ (data into AI)
┌─────────────┐     GET + Bearer Token        ┌──────────────────┐
│             │  ──────────────────────────►  │                  │
│   Go AI     │       Endpoints 1-8           │  Laravel Backend │
│   Service   │  ◄──────────────────────────  │                  │
│             │       JSON Response           │  - MySQL/Postgres│
└──────┬──────┘                               │  - Eloquent      │
       │                                      │  - API Resources │
       │ If Laravel unavailable               └──────────────────┘
       │ or returns error
       ▼
┌─────────────┐
│  Mock Data  │
│  (built-in) │
└─────────────┘

                       PHASE 2: WRITE-BACK (results back to Laravel)
┌─────────────┐     POST + Bearer Token       ┌──────────────────┐
│             │  ──────────────────────────►  │                  │
│   Go AI     │       Endpoints 9-11          │  Laravel Backend │
│   Service   │  (exam results, photo scores, │                  │
│             │   weekly reports)              │  Stores results  │
│             │  ◄──────────────────────────  │  in DB for app   │
│             │       { success: true }       │  to display      │
└─────────────┘                               └──────────────────┘

                       COMPLETE LOOP: Example Flow
┌──────────┐   1. Request exam   ┌──────────┐   2. GET topic     ┌─────────┐
│  Student  │ ─────────────────► │  Go AI   │ ────────────────► │ Laravel │
│  (App)    │                    │  Service  │ ◄──────────────── │ Backend │
│           │ ◄───────────────── │          │   3. Topic data    │         │
│           │   4. Exam HTML     │          │                    │         │
│           │                    │          │   5. POST results  │         │
│           │   6. Submit exam   │          │ ────────────────► │         │
│           │ ─────────────────► │          │   { student_id,   │         │
│           │                    │          │     score, ... }   │         │
│           │ ◄───────────────── │          │ ◄──────────────── │         │
│           │   7. Graded result │          │   6. { success }  │         │
└──────────┘                    └──────────┘                    └─────────┘
                                                                    │
     Next day: Guidance engine reads updated quiz-scores ───────────┘
```
