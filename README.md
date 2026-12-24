# GradeAI
### AI-Assisted Evaluation of Descriptive Answers

GradeAI is a local web application developed as a minor project. It helps teachers manage descriptive-answer assessments and prepare structured feedback using a locally running large language model.

Teachers create questions with reference answers and maximum marks. Students submit answers through a separate portal. When a teacher starts an evaluation, GradeAI sends the assessment context to Ollama running **Qwen2.5:3B**. The AI score is provisional: a teacher reviews and approves the final result before it is shown to the student.

## ✨ Features

### Student portal
- Register and sign in as a student
- Browse published questions and filter by subject
- Submit one descriptive answer per question
- Track submission status
- View marks after teacher approval

### Teacher portal
- Register and sign in as a teacher using a private invite code
- Manage engineering subjects and add new subjects
- Upload PDF or TXT study materials
- Create questions, reference answers and maximum marks
- Add optional question-specific notes about expected concepts
- Select study material for an evaluation
- Start AI evaluation when ready
- Review marks, criterion-wise scores, feedback, correct points, missing concepts and mistakes
- Adjust marks and approve or release the final result

## 📝 Shared IA Evaluation Scheme

Every question uses the same mark-scaled criteria:

| Criterion | Weight |
|---|---:|
| Technical accuracy and understanding | 40% |
| Coverage and completeness | 30% |
| Reasoning, method or application | 20% |
| Clarity and organization | 10% |

Teachers can add question-specific expected-concept notes to guide an evaluation.

## 🔄 Workflow

```mermaid
flowchart LR
    A[Teacher creates question,<br/>reference answer and marks] --> B[Student submits answer]
    B --> C[Teacher starts AI evaluation]
    C --> D[Flask sends assessment context<br/>to local Ollama model]
    D --> E[Qwen returns score<br/>and structured feedback]
    E --> F[Teacher reviews or adjusts result]
    F --> G[Approved result is<br/>released to student]
