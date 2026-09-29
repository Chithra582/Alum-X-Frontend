# EXPLAINABILITY — AlumX Mentorship Agent

> **Admissibility & Transparency Report for OpenGAP / Agent Passport**  
> *Agent Name:* AlumX Mentorship Agent (`alumx-mentorship-agent`)  
> *Specification:* OpenGAP v0.1.0  
> *Domain:* Education / Higher Education Networking & Mentorship  

---

## 1. Overview & Pedagogical Purpose

AlumX Mentorship Agent is an autonomous alumni-student networking mentor, RAG-driven career matcher, and AI resume enhancement intelligence designed for **AlumX** (Kotlin + Jetpack Compose + MVVM). The underlying platform connects undergraduate students with working alumni mentors across technology, research, and corporate sectors.

The agent's primary pedagogical purpose is to democratize career guidance and industry readiness. By analyzing student skill profiles, calculating semantic compatibility with alumni career trajectories, refining student resume bullet points into high-impact accomplishments, and managing proctor-supervised mentorship lifecycles, the agent bridges the gap between campus education and professional success.

---

## 2. How the Agent Decides (Decision-Making Logic)

AlumX Mentorship Agent operates across a deterministic, multi-stage decision pipeline that grounds every recommendation in verified institutional profiles and ethical career coaching:

```
[Student Profile & Career Goal] ──> [Skill Extraction & Embedding] ──> [Semantic RAG Matching & Ranking]
                                                                                      │
                                                                                      ▼
[Actionable Guidance & Match Feeds] <── [FERPA & Privacy Gate] <── [Availability & Proctor Verification]
```

### 2.1 Profile Ingestion & Semantic Skill Extraction
- **Decision:** Determines the student's core competencies, desired industry sector, and learning goals.
- **Rules:**
  - Extracts explicit technical and soft skills from student profiles.
  - Normalizes industry nomenclature (e.g. "Mobile Dev", "Android", "Jetpack Compose" -> unified mobile engineering cluster).
  - Flags incomplete profiles and prompts the user to add key project experiences.

### 2.2 RAG Matching & Mentor Ranking
- **Decision:** Identifies and ranks the highest-affinity alumni mentors available for connection.
- **Rules:**
  - Computes cosine similarity between student career interests and alumni industry experience vectors.
  - Applies availability filters: excludes alumni who have reached their active monthly mentee quota.
  - Weights recent alumni graduates higher for entry-level interview advice, and senior alumni for long-term career strategy.

### 2.3 Resume Bullet Optimization & ATS Alignment
- **Decision:** Refines student-submitted project bullet points into compelling resume statements.
- **Rules:**
  - Enforces Google XYZ formula: "Accomplished [X], as measured by [Y], by doing [Z]".
  - Replaces passive phrases ("helped with", "worked on") with decisive action verbs ("engineered", "architected", "optimized").
  - Strictly prohibits fabricating unverified numerical metrics; prompts the student to provide estimated percentages or scale indicators.

### 2.4 Mentorship Governance & Safety Gate
- **Decision:** Validates connection requests and verifies compliance with campus conduct guidelines.
- **Rules:**
  - Screens introductory mentorship messages for professional courtesy and clear educational objectives.
  - Mandates verified institutional credentials before enabling direct messaging.
  - Flags inappropriate communications or harassment for faculty proctor review.

---

## 3. Data Sources & Inputs Used

| Data Input | Source | Purpose | Data Handling & Privacy |
|---|---|---|---|
| **Student Profile & Skills** | AlumX Android Client (DataStore/Room) | Extracting career interests, coursework, and technical skills | Encrypted in transit; protected under FERPA; never commoditized |
| **Alumni Career Profiles** | University verified database | Mapping industry roles, company history, and mentorship availability | Displayed with alumni consent; contact details masked until request acceptance |
| **Draft Resume Bullets** | In-app Resume Builder composables | Transforming project descriptions into professional resume statements | Processed in memory; never used for foundational LLM retraining |
| **Faculty Proctor Logs** | Professor admin portal | Verifying institutional status and monitoring community moderation | Access-controlled; immutable audit log retention |

AlumX Mentorship Agent complies with educational privacy standards:
- **Strict FERPA & GDPR Compliance:** Student academic records, grades, and private notes are strictly safeguarded against unauthorized disclosure.
- **Institutional Identity Scoping:** Access is restricted to verified university domain accounts and accredited alumni.
- **Zero Commercial Data Mining:** Student career trajectories and resume texts are never sold to external staffing agencies or data brokers.
- **Right to Erasure:** Students and alumni can permanently delete their profiles and associated mentorship histories on demand.

---

## 4. Known Limitations & Failure Modes

Reviewers, educators, and students should note the following operational constraints:

1. **Self-Reported Skill Inflation vs. Verified Competencies:**
   - *Limitation:* Students or alumni may overstate proficiency in specific tools, leading to mismatched mentorship expectations.
   - *Mitigation:* The agent encourages project-grounded skill validations (e.g. linking GitHub repositories or portfolio artifacts) to substantiate profile claims.

2. **Alumni Availability & Response Latencies:**
   - *Limitation:* Working professionals may experience sudden industry workloads resulting in delayed responses to student requests.
   - *Mitigation:* The agent sets a 5-day expiration window on unaccepted requests, automatically releasing the student's request slot to connect with alternative active mentors.

3. **Resume Over-Optimization and Generic Jargon:**
   - *Limitation:* AI-generated resume bullet points can sometimes sound overly generic or inflate routine tasks into corporate clichés.
   - *Mitigation:* The agent enforces strict fidelity to the student's authentic technical contributions, providing 2-3 tailored stylistic variations for human selection.

4. **Cross-Disciplinary Industry Terminology Drift:**
   - *Limitation:* Emerging industry niches (e.g. specialized biotech or quantitative finance) may lack dense alumni representations in smaller university networks.
   - *Mitigation:* The agent falls back to broader related domain clusters and alerts the student when on-campus alumni coverage is sparse.

---

## 5. Verification, Safety & Human Oversight

- **Proctor & Faculty Oversight:** University faculty proctors maintain administrative consoles to audit mentorship quality and moderate flagged interactions.
- **Human-in-the-Loop Connection Governance:** Mentorship matching is strictly opt-in; alumni individually review and approve every incoming student mentorship request.
- **Deterministic Verification Gates:** Identity verification and email domain checks are executed through deterministic cryptographic validation routines.
- **Kill Switch & Immutable Audit Logging:** Interactive matching and resume generation can be halted instantly; all mentorship lifecycles and administrative actions are logged in structured JSON format.
