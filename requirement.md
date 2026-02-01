# Requirements Document
## AI-Driven Explainable Clinical Reasoning System

### 1. Purpose
The purpose of this system is to provide an AI-based, explainable clinical reasoning platform that assists patients and doctors in understanding symptoms, recommending appropriate blood tests, and supporting diagnosis through transparent reasoning, without replacing clinicians.

---

### 2. Scope
The system will:
- Accept symptoms via text or voice input
- Suggest possible medical conditions (not final diagnosis)
- Recommend relevant blood tests
- Re-evaluate conditions based on reports or daily symptom updates
- Generate a structured clinical summary for doctor review
- Assist with medicine accessibility after doctor approval

The system will NOT:
- Auto-diagnose diseases
- Prescribe medicines without doctor approval
- Replace medical professionals

---

### 3. Functional Requirements

#### FR-1: Symptom Input
- The system shall allow users to enter symptoms via text.
- The system may support voice input (optional).

#### FR-2: Condition Reasoning
- The system shall analyze symptoms and list possible conditions with explanations.
- The system shall update reasoning when new data is added.

#### FR-3: Blood Test Recommendation
- The system shall recommend relevant blood tests based on symptoms.
- The system shall explain why each test is suggested.

#### FR-4: Report Upload & Analysis
- The system shall allow users to upload blood reports (PDF/CSV).
- The system shall extract key values from reports.

#### FR-5: Continuous Re-evaluation
- The system shall re-evaluate conditions when reports or symptom updates are received.

#### FR-6: Doctor Review
- The system shall generate a clinical summary for doctor review.
- A doctor must approve before any prescription is shown.

#### FR-7: Medicine Assistance
- The system shall suggest generic medicine options and pharmacy availability after approval.

---

### 4. Non-Functional Requirements
- The system shall be cloud-based and scalable.
- The system shall ensure data security and privacy.
- The system shall be usable on mobile and laptop devices.
- The system shall run using free-tier or low-cost infrastructure.

---

### 5. Constraints
- No automatic diagnosis or prescription by AI
- Limited scope suitable for hackathon MVP
- Uses AWS cloud services
