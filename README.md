# Professional Trust & Reputation Platform

> **Full Implementation: Phase 1, Phase 2, Phase 3, Phase 4, Phase 5, Phase 6, Phase 7, Phase 8, Phase 9, Phase 10, & Phase 12 Complete**  
> **Headline:** "Build Trust. Verify Talent. Strengthen Professional Relationships."  
> A trusted, enterprise-grade authentication, reputation, and verification platform connecting employees, HR professionals, company owners, and platform administrators through verified professional reviews, authenticated employment records, transparent organizational governance, anti-AI review verification, multi-channel verification workflows, an anti-censorship company review system, a cryptographically secure 7-step employment verification workflow, recruitment offer letter verification with QR credentials, privacy-first candidate compensation verification with AES-256 field encryption, and an independent Python FastAPI AI-Powered Professional Trust System with 6 specialized forensic and advisory intelligence modules.

---

## 1. System Overview

The **Professional Trust & Reputation Platform** is built from the ground up to establish immutable credibility in the hiring ecosystem. Unlike conventional portals where profiles can be self-proclaimed, this platform enforces cryptographic verification, zero-trust privacy controls, and strict role-based access control (RBAC).

### Key Highlights
- **4 Dedicated Role-Based Dashboards:**
  1. **Employee Dashboard:**
     - *Sidebar (10 items):* Overview, My Profile, My Experience, My Skills, Employer Reviews, Company Reviews, Offer Letters, Compensation, Notifications, Settings.
     - *Dashboard Cards (5):* Profile Completion, Verified Experience, Total Employer Reviews, Average Rating, Pending Requests.
     - *Features:* Interactive reputation index line chart, Add Experience modal, Add Skill modal, Write Company Review modal, Accept/Decline offer actions, and real-time alerts.
  2. **HR Dashboard:**
     - *Sidebar (10 items):* Overview, My Company, Employees, Add Employee, Write Review, Review History, Employment Verification, Offer Management, Notifications, Settings.
     - *Dashboard Cards (4):* Total Employees Managed, Verified Employees, Reviews Submitted, Pending Verifications.
     - *Features:* Monthly review velocity chart, verification breakdown chart, Add Employee directory tool, Write Verified Review tool, Background verification screening queue, and Issue Offer Letter tool.
  3. **Company Dashboard:**
     - *Sidebar (10 items):* Overview, Company Profile, HR Management, Employee Management, Employee Reviews, Company Reputation, Offer Management, Verification Requests, Analytics, Settings.
     - *Dashboard Cards (4):* Total Employees, Active HR Accounts, Verified Employment Records, Reviews Submitted.
     - *Features:* Corporate trust trajectory line chart, Delegate HR Account modal, weighted reputation index breakdown (Tenure, Compensation, Feedback, Compliance), and live workforce analytics.
  4. **Admin Dashboard:**
     - *Sidebar (11 items):* Overview, Users, Employees, HR Professionals, Companies, Company Verification, Review Moderation, Fraud Reports, Blacklist, Audit Logs, Settings.
     - *Dashboard Cards (5):* Total Users, Registered Companies, Verified Companies, Total Reviews, Pending Complaints.
     - *Features:* Platform user growth chart, category ratio chart, User suspension controls, Corporate certification queue, Review moderation tools, Fraud investigation resolver, Blacklist manager, and immutable audit logs.
- **Phase 3: Digital Professional Profile for Employees:**
  - **Verified Profile Information:** Profile photo, full name, professional headline, email & mobile, current employment status, current designation, and location.
  - **Academic Education:** Institution name, degree, course/major, start year, completion year, and GPA/honors with full CRUD.
  - **Skills Architecture:** Categorized into Technical Skills and Soft Skills / Leadership, with endorsement counters.
  - **Employment History & Verification:** Timeline of positions, responsibilities, and verified statuses with one-click **Request Verification** workflow dispatching alerts to target employers.
  - **Professional Reputation & Evaluations:** Immutable reviews and 5-star ratings from authenticated employers.
  - **Verified Certifications & Achievements:** Official credentials, license IDs, verification URLs, and peer-endorsed milestones.
  - **Verified Documents Vault:** Upload and storage for resumes, degrees, and references with physical server persistence in `data/documents/`.
  - **Authorized Company Sharing:** Selectively grant full dossier inspection clearance to specific enterprise partners.
  - **Privacy Shield & Sensitive Data Protection:** Sensitive personal contact info (direct mobile numbers, personal emails) is masked by default on Limited visibility (`+*-***-***-0004`, `e***@trustplatform.com`). Profiles can be toggled to Private or AuthorizedOnly.
  - **PDF Export:** Clean, high-fidelity resume generation and print formatting via `@media print` rules.
  - **Public / Recruiter Portal:** Standalone public profile view at `/profile.html?id=usr-employee-001`.
- **Phase 4: Company Profile & Verification:**
  - **Corporate Legal Entity Profile:** Full organization credentials including logo, registered name, official website, industry, executive description, registered headquarters address, workforce size tier (`1-10`, `11-50`, `51-200`, `201-500`, `501-1000`, `1000+`), establishment year, and tax registration details.
  - **Multi-Channel Company Verification:**
    - *Official Email Verification:* 6-digit cryptographic OTP challenge dispatched to the corporate domain inbox.
    - *Website Domain Verification:* Cryptographic DNS TXT verification token generation (`trust-platform-verify=...`) and automated DNS validation.
    - *Business Registration Document Vault:* Upload and management of Certificate of Incorporation, Tax Registration / EIN Proof, Articles of Association, and Proof of Registered Address in `data/documents/`.
    - *Admin Verification Workflow:* Platform compliance officers inspect business filings and transition organization status across `Pending`, `Verified`, `Rejected`, and `Suspended`.
  - **Executive Company Dashboard:**
    - Executive identity banner with real-time status badges (Overall Status, Email Verified, Domain Verified, Trust Score).
    - 4 Core Metric Cards (Total Employees, Active HR Accounts, Verified Employment Records, Reviews Submitted).
    - Employment Verification Statistics (Total Screenings, Verified Clean, Pending Audit).
    - Employee Feedback Summary Card with 5-star rating breakdown bars.
  - **HR Permissions & Delegation:**
    - Company owners can provision new HR accounts with either `HR Manager` or `HR Executive` clearance.
    - Company owners can review, approve, or reject pending HR association requests from professionals who registered under the enterprise.
    - Company owners can dynamically promote/demote subroles and revoke HR privileges (`member_status: 'Revoked'`).
  - **Strict Immutability Safeguards:**
    - Enforced architectural constraint: *"A company must not be able to change employee reviews or employment records without an authorized workflow."* Direct PUT/DELETE mutations on reviews and tenure records return `403 Forbidden`.
- **Phase 5: HR Management System & Candidate Compensation Consent:**
  - **HR Identity & Association:** HR profiles complete with unique HR ID, official corporate email, designation, verified corporate affiliation, and verification status.
  - **4-Tier Permission Architecture:** Strict backend middleware enforcement across `Employee Viewer`, `Review Manager`, `Recruitment Manager`, and `HR Administrator`.
  - **Employee Directory & Filtering:** Real-time search by name, email, and designation filter.
  - **Employee Onboarding Invitations:** Outbound email invitations with cryptographic tokens (`employee_invitations`), resend capability, and revocation controls.
  - **Employment Tenure Management:** Update employee designation, department, start/end dates, and employment status.
  - **Candidate Compensation Privacy Shield:** Mandatory consent gating (`compensation_access_requests`). Candidate compensation data is strictly inaccessible (`403 Forbidden` with `requiresConsent: true`) until explicitly authorized by the candidate.
- **Phase 6: Employee Review and Rating System:**
  - **8 Review Categories (1-5 numerical score):** Technical Skills, Communication, Teamwork, Leadership, Work Quality, Punctuality, Problem Solving, Professionalism.
  - **Automatic Composite Scoring:** System calculates overall rating average across all 8 categories.
  - **Anti-AI Authenticity Verification:** Enforces a minimum of 15 authentic human characters across 6 structured written feedback fields (Job Responsibilities, Strengths, Achievements, Contributions, Areas of Improvement, Overall Feedback); rejects shallow synthetic filler with `400 Bad Request`.
  - **Duplicate Review Prevention:** Prevents duplicate reviews for the same employee, organization, and review period (`409 Conflict`).
  - **Immutable Review Editing Audit Logs:** Every update writes to `review_edits` with previous content, updated content, editor ID, timestamp, and mandatory edit reason.
  - **Private Internal Performance Evaluations:** Internal performance reviews (`is_internal_evaluation: true`) are completely isolated from public profiles and strictly hidden from employee view (`403 Forbidden`).
  - **Employee Review Responses:** Direct employee response thread on published reviews (`POST /api/reviews/:id/response`).
  - **Factual Correction Requests:** Structured correction workflow for job titles and dates (`POST /api/reviews/:id/correction`).
  - **Factual Disputes & Evidence Vault:** Employees can dispute inaccurate reviews with supporting evidence URL/upload (`POST /api/reviews/:id/dispute`), automatically transitioning review status to `Disputed`.
  - **Administrative Moderation Queue:** Platform compliance officers inspect disputes, review evidence, and issue binding determinations (`Upheld`, `Dismissed`, `Action Required`). Upheld disputes immediately hide reviews from public display.
- **Phase 7: Company Review System:**
  - **8 Review Categories (1.0 to 5.0 score):** Work Environment, Management Behaviour, Salary Transparency, Work-Life Balance, Career Growth, Job Security, Company Culture, and Employee Treatment.
  - **Overall Company Rating:** Automatically computed arithmetic average across all 8 categories (rounded to 1 decimal place).
  - **Structured Pros and Cons:** Mandatory positive aspects and improvement areas with anti-junk validation.
  - **Verified Employment Labeling:** Cross-checks employee verified tenure; automatically applies `"Verified Current Employee"`, `"Verified Former Employee"`, or `"Unverified Employee"`.
  - **Employee Privacy Controls:** Support for `"Anonymous"`, `"Designation Only"`, and `"Display Name"`. Public display masks identity while preserving the authentic verified employment badge.
  - **Official Company Responses:** Company owners and HR leadership can post official responses directly beneath reviews (`company_review_responses`).
  - **Immutability Guarantee (Anti-Censorship):** Strict platform constraint: *"Companies must not be allowed to remove genuine negative reviews simply because they are unfavorable."* Direct DELETE by companies returns `403 Forbidden`.
  - **Dispute Management & Platform Moderation:** Formal dispute filing with supporting evidence links. Administrative dismissal keeps authentic negative reviews published; upholding hides fraudulent reviews.
  - **Company Reputation Dashboard:** Displays Average Rating, Total Verified Reviews, 8-Category Rating Breakdown, Positive/Negative Trends (sentiment percentages, top pros, top cons), and complete Review History with response threads.
- **Phase 8: Employment Verification Workflow:**
  - **7-Step Cryptographic Verification Workflow:**
    1. Company or authorized HR creates an employment verification invitation (`POST /api/verification/invitations`).
    2. Employee receives real-time platform notification (`GET /api/notifications`).
    3. Employee accepts the employment association (`POST /api/verification/invitations/:id/accept`).
    4. Company confirms designation, department, and tenure dates (`POST /api/verification/records/:id/confirm`).
    5. System generates an immutable unique Employment ID (format: `EMP-VERIF-YYYY-XXXXX`).
    6. Official verification record is created with `verification_status = 'Verified'`, recording verification timestamp and authorized verifier.
    7. Employee inspects the verified record on their digital profile and dashboard (`GET /api/verification/my-records`).
  - **Comprehensive Employment Information Schema:** Enforces `Employment ID`, `Employee ID`, `Company ID`, `Designation`, `Department`, `Start Date`, `End Date`, `Employment Status`, `Verification Date`, and `Authorized Verifier`.
  - **4-State Verification Status Tracking:** Real-time lifecycle management across `Pending`, `Verified`, `Rejected`, and `Disputed` (`GET /api/verification/tracking`).
  - **Employment & Experience Certificate Verification:** Upload service certificates, experience letters, or relieving letters (`POST /api/verification/records/:id/certificate`) with authorized HR sign-off (`POST /api/verification/records/:id/certificate/verify`).
  - **Strict Access Guard:** *"Only authorized company representatives can confirm employment records."* Unauthorized attempts (including by candidates themselves) return `403 Forbidden`.
  - **Dispute Resolution Engine:** Employees can dispute inaccurate statements or tenure dates (`POST /api/verification/records/:id/dispute`), route disputes to company leadership or compliance, and record binding resolution determinations (`POST /api/verification/records/:id/dispute/resolve`).
  - **Immutable Verification Audit Trail:** Cryptographic audit ledger (`employment_verification_audits`) tracking `INVITATION_CREATED`, `ASSOCIATION_ACCEPTED`, `EMPLOYMENT_CONFIRMED`, `CERTIFICATE_UPLOADED`, `CERTIFICATE_VERIFIED`, `EMPLOYMENT_DISPUTED`, `DISPUTE_RESOLVED`, and `RECORD_REJECTED` with actor metadata and timestamps (`GET /api/verification/records/:id/audits`).
- **Phase 9: Recruitment Offer Verification & QR Credentials:**
  - **Multi-Format Document Upload:** Supports PDF, PNG, JPG, and JPEG documents (`POST /api/offer-verification/upload`) with validation and instant rejection of unauthorized file types (`.exe`, `.docx`).
  - **Automated 7-Field Information Extraction:** High-precision regex pattern and metadata extractor extracting Candidate Name, Company Name, Designation, Salary/Compensation, Joining Date, Offer ID, and Issuing Authority.
  - **SHA-256 Cryptographic Document Integrity Hashing:** Computes 64-character SHA-256 fingerprint for tamper detection and document uniqueness.
  - **Duplicate Detection & Similarity Scoring:** Instant collision detection against previously submitted offers, computing document similarity scores (0% to 100%) and auto-routing duplicate submissions to `"Requires Manual Review"`.
  - **Automated Corporate & Offer Checks:** Performs corporate identity verification against registered business filings and standard Offer ID format validations (`POST /api/offer-verification/:id/verify-checks`).
  - **Corporate Issuer Confirmation Workflow:** Authorized Company Owners and HR Administrators can certify that an offer was authentically issued by their enterprise (`POST /api/offer-verification/:id/confirm-issuer`), updating status to `"Verified"` and generating QR credentials.
  - **Manual Verification Determination Workflow:** Compliance officers and admins can set determinations across `"Verified"`, `"Requires Manual Review"`, `"Under Review"`, and `"Rejected"` (`POST /api/offer-verification/:id/manual-review`).
  - **Unique Pure-Vector SVG QR Code Generation:** Real-time generation of lightweight, zero-dependency SVG vector QR codes linked to public verification URLs (`GET /api/offer-verification/:id/qr`).
  - **Public QR Verification & Privacy Shield Standard:** Standalone public verification portal (`public/verify-offer.html` & `GET /api/offer-verification/public/:offerId`) viewable by anyone scanning the QR code:
    - *Non-sensitive data displayed:* Offer ID, Company Identity (Name & Verified Badge), Designation, Verification Status, Verification Date, and SHA-256 Fingerprint.
    - *Strict Privacy Guard:* **Salary, compensation details, and internal document file paths are strictly omitted from public endpoints.**
  - **Candidate & Company Offer Queues:** Dedicated queues for candidates (`/api/offer-verification/my-offers`) and corporate HR teams (`/api/offer-verification/company/:companyId`).
  - **Complete Immutable Audit Trail:** Full ledger tracking `OFFER_UPLOADED`, `CHECKS_PERFORMED`, `ISSUER_CONFIRMED`, and `MANUAL_REVIEW` events (`GET /api/offer-verification/:id/audits`).
- **Phase 10: Compensation Verification and Sharing:**
  - **Employee Compensation Profile:** Stores Annual CTC, Fixed compensation, Variable compensation, and Bonus (optional) with effective dates and corporate employer affiliation.
  - **AES-256-GCM Field-Level Encryption:** Sensitive financial metrics are encrypted at rest with AES-256-GCM (`enc:v1:<iv>:<authTag>:<ciphertext>`); plaintext salaries are never stored in the database.
  - **Certified Verification Guard:** Strict enforcement of the platform requirement: *"Only verified information should be labelled as verified."* Records self-reported by employees are explicitly marked `Pending` / `Unverified` until certified by authorized corporate employers, verified HR professionals, or platform administrators.
  - **HR Access Request Workflow:** Authorized HR professionals can request candidate compensation access for legitimate hiring calibration and benchmarking, protected by anti-spam duplicate guards.
  - **Granular Candidate Consent & Field-Level Access Control:** Employees can approve or reject access requests with fine-grained field-level checkboxes (e.g. share Annual CTC & Fixed Base, while keeping Variable and Bonus strictly confidential and redacted to `null`).
  - **Expiring Access Tokens (TTL Enforcement):** Candidate approvals generate cryptographic access tokens with custom expiration timestamps (TTL); expired tokens return `410 Gone` / `403 Forbidden`.
  - **Immediate Candidate Revocation:** Employees can immediately revoke active consent grants at any moment, instantly blocking future HR access attempts.
  - **Zero Public Salary Exposure:** All compensation endpoints enforce strict authentication and authorization; salary data is strictly shielded from unauthenticated access.
  - **Immutable Consent Audit Ledger:** Tamper-evident audit ledger (`compensation_audit_logs`) tracking every profile creation, update, verification determination, HR access request, candidate approval, data viewing event, and revocation.
- **Phase 12: AI-Powered Professional Trust System:**
  - **Independent Python FastAPI Microservice:** Runs as a dedicated high-performance microservice on port 8000 (`ai_service/`), seamlessly connected to Node.js (port 5000) via authenticated REST APIs (`/api/ai/*`) with graceful local fallback.
  - **Multi-Provider Architecture:** Dynamic routing supporting Google Gemini API (`gemini-1.5-flash`), local Ollama models (`llama3`), and a built-in deterministic Heuristic NLP engine for 100% offline reliability.
  - **Module 1: Employee Review Assistant:** Empowers HR to enter raw performance observations; AI refines grammar, active voice phrasing, and structures feedback across Strengths, Key Achievements, Major Contributions, and Areas of Improvement. Strictly enforces that AI cannot invent facts or metrics and requires explicit human HR approval before submission.
  - **Module 2: Review Content Moderation:** Comprehensive toxicity engine evaluating review content across 5 forensic dimensions: abusive language, personal attacks, discriminatory remarks, defamatory criminal allegations, and irrelevant PII (SSN, credit card, phone). Queues questionable content for human moderation without automatic deletion.
  - **Module 3: Offer Letter Analysis (PaddleOCR & OpenCV):** Combines OpenCV computer vision forensics (Laplacian blur variance, line skew anomaly detection, digital noise inconsistency) and PaddleOCR to extract 6 core fields (Company Name, Candidate Name, Offer ID, Designation, Compensation, Joining Date) and route suspicious manipulation to manual compliance review.
  - **Module 4: 4-Layer Duplicate Detection Engine:** Multi-layer deduplication combining cryptographic SHA-256 (exact binary match), perceptual image hashing dHash (visual render collisions), token-level Jaccard similarity, and character 3-gram semantic vector cosine similarity.
  - **Module 5: Recruitment Fraud Intelligence:** Evaluates systemic hiring patterns across suspicious offer compensation outliers, repeated company impersonation (free webmail for claimed corporations), multi-candidate document reuse, and abnormal velocity bursts, outputting explainable risk indicators.
  - **Module 6: Career Development Insights:** Analyzes authorized employee records (designation, skills, tenure, ratings) to generate personalized skill gap improvements, curated industry certifications (CKAD, PMP, SHRM-SCP), promotion roadmaps, and growth trajectory insights without ever calculating employee worth.
  - **Ethical AI Safety Constraints:** Strict platform guardrails: AI never exposes backend API keys to frontends, never auto-blacklists users, never auto-deletes reviews, and never determines numerical employee worth.
- **Cross-Cutting Architectural Features:**
  - Responsive collapsible sidebar with mobile overlay backdrop.
  - Native high-DPI HTML5 canvas charting engine (`charts.js`) with zero third-party library dependencies.
  - Live search filters on every data table (filtering by text, role, status).
  - Notification drawer with unread count badge.
  - Real database queries with dual-mode PostgreSQL / local persistent adapter (28 relational tables).
  - Zero static buttons: all operations connect end-to-end to backend endpoints.

---

## 2. Technology Stack

- **Frontend:** HTML5, CSS3 (Custom Design Tokens, Navy/White Palette, Glassmorphism), Vanilla JavaScript (ES6+ Modules, Fetch API, HTML5 Canvas Charting Engine).
- **Backend:** Node.js, Express.js.
- **Database:** PostgreSQL (`pg` connection pool with automatic schema migration from `database/schema.sql`) and a built-in SQL-compatible persistent fallback adapter (`data/local_db.json`) for zero-dependency local execution.
- **Authentication:** JSON Web Tokens (JWT) signed with HMAC-SHA256, HTTP-Only Cookie + Bearer Token support.
- **Security:** bcrypt password hashing (10 salt rounds), input sanitization, rate-limited OTP verification, anti-fraud company verification gating.

---

## 3. Pre-Seeded Demo Credentials

The platform is pre-seeded with authenticated demo accounts across all 4 classifications:

| Role | Name | Email Address | Password | Permissions / Notes | Portal URL |
|---|---|---|---|---|---|
| **Employee** | Eleanor Vance | `employee@trustplatform.com` | `EmployeePassword2026!` | Verified Employee Profile | `/employee-dashboard.html` |
| **HR (Administrator)** | Sarah Jenkins | `hr@trustplatform.com` | `HRManagerPassword2026!` | Full HR Admin Permissions | `/hr-dashboard.html` |
| **HR (Review Manager)** | Marcus Thorne | `hr.reviewer@trustplatform.com` | `HRReviewerPassword2026!` | Can Write Reviews & Verifications | `/hr-dashboard.html` |
| **HR (Recruitment Manager)** | Chloe Adams | `hr.recruiter@trustplatform.com` | `HRRecruiterPassword2026!` | Can Invite & Request Compensation | `/hr-dashboard.html` |
| **HR (Employee Viewer)** | Julian Hayes | `hr.viewer@trustplatform.com` | `HRViewerPassword2026!` | Read-Only Employee Viewer | `/hr-dashboard.html` |
| **Company Owner** | Robert Sterling | `company@trustplatform.com` | `CompanyPassword2026!` | Corporate Executive Governance | `/company-dashboard.html` |
| **Admin** | Platform Admin | `admin@trustplatform.com` | `AdminPassword2026!` | Platform Compliance & Moderation | `/admin-dashboard.html` |

---

## 4. Quick Start & Installation

### 1. Prerequisites
- Node.js `v18.0.0` or higher
- Optional: PostgreSQL service (if PostgreSQL is not running, the platform automatically utilizes its built-in local persistent adapter in `data/local_db.json` without failing)

### 2. Install Dependencies
```bash
npm install
```

### 3. Run the Server
```bash
npm start
```
The application will be live at:
`http://localhost:5000`

### 4. Run Automated Test Suite
To execute the complete automated test suite across all 9 phases (Phase 1 authentication + Phase 2 four role-based dashboards + Phase 3 digital professional profile + Phase 4 company verification + Phase 5 HR management + Phase 6 employee review & rating system + Phase 7 company review system + Phase 8 employment verification workflow + Phase 9 recruitment offer verification):
```bash
npm test
```
**Results:** **468 tests passed, 0 failed** across all authentication, RBAC, metric cards, charting, profile CRUD, education, skills, certs, achievements, verification requests, document vault, privacy shield, company multi-channel verification, HR 4-tier permission matrix, candidate compensation consent, 8-category anti-AI review scoring, duplicate protection, review edit audit logs, private internal evaluations, employee responses, correction requests, evidence disputes, 8-category company reviews, verified employment labeling, anonymous public masking, company response threads, anti-censorship immutability guards, 7-step employment verification workflow, Employment ID generation, certificate upload/verification, multi-format offer uploads (PDF/PNG/JPG/JPEG), SHA-256 document integrity hashing, duplicate collision detection, corporate issuer confirmation, vector SVG QR credential generation, public non-sensitive QR verification shield, and immutable audit ledgers.

---

## 5. Project Directory Structure

```
SCA Hackthon1/
├── database/
│   └── schema.sql                        # 32 PostgreSQL tables, indexes, constraints
├── data/
│   ├── local_db.json                     # Persistent fallback storage
│   └── documents/                        # Physical storage directory for uploaded documents
├── public/
│   ├── index.html                        # Modern landing page
│   ├── login.html                        # 4-part segmented login interface
│   ├── register.html                     # 2-step registration with 4 category cards
│   ├── verify-email.html                 # 6-digit OTP verification screen
│   ├── forgot-password.html              # Password reset workflow
│   ├── employee-dashboard.html           # 10-tab Employee career reputation & profile dashboard
│   ├── hr-dashboard.html                 # 10-tab HR operations & review portal
│   ├── company-dashboard.html            # 10-tab Company executive governance & reputation dashboard
│   ├── admin-dashboard.html              # 11-tab Platform Administrator control center
│   ├── profile.html                      # Standalone public / recruiter profile view
│   ├── verify-offer.html                 # Public non-sensitive QR offer verification portal
│   ├── css/
│   │   ├── variables.css                 # Navy blue, white, cyan color tokens
│   │   ├── base.css                      # Base buttons, inputs, alerts
│   │   ├── auth.css                      # Auth cards, OTP inputs, password meter
│   │   ├── landing.css                   # Hero banner, feature cards, footer
│   │   └── dashboard.css                 # Unified responsive dashboard design system & print styles
│   └── js/
│       ├── api.js                        # Unified API client & Toast dispatcher
│       ├── charts.js                     # High-DPI HTML5 Canvas Charting Engine
│       ├── employee-dashboard.js         # Employee dashboard & Phase 9 offer uploads/QR logic
│       ├── hr-dashboard.js               # HR dashboard & Phase 9 offer confirmation queue logic
│       ├── company-dashboard.js          # Company dashboard & Phase 9 offer verification queue logic
│       ├── admin-dashboard.js            # Admin dashboard data & event handlers
│       ├── login.js                      # 4-portal login logic
│       ├── register.js                   # 4-role registration logic
│       ├── verify-email.js               # OTP validation
│       └── forgot-password.js            # Password reset
├── src/
│   ├── server.js                         # Express server & API routes
│   ├── config/
│   │   ├── config.js                     # Environment configuration
│   │   └── db.js                         # Dual-mode PostgreSQL / local DB adapter & seeds (32 tables)
│   ├── controllers/
│   │   ├── auth.controller.js            # Registration, login, OTP, reset
│   │   ├── employee-dashboard.controller.js # Employee 5-card & 10-tab APIs
│   │   ├── employee-profile.controller.js # Phase 3 Digital Professional Profile APIs
│   │   ├── hr-dashboard.controller.js    # HR 4-card & 10-tab APIs
│   │   ├── company-dashboard.controller.js # Company 4-card & 10-tab APIs
│   │   ├── review.controller.js          # Phase 6 Employee Review & Rating APIs
│   │   ├── company-review.controller.js  # Phase 7 Company Review & Reputation APIs
│   │   ├── employment-verification.controller.js # Phase 8 Employment Verification APIs
│   │   ├── offer-verification.controller.js # Phase 9 Recruitment Offer Verification APIs
│   │   ├── compensation.controller.js    # Phase 10 Compensation Verification & Sharing APIs
│   │   ├── ai.controller.js              # Phase 12 AI Microservice Controller (6 Modules)
│   │   ├── admin.controller.js           # Admin 5-card & 11-tab APIs
│   │   └── notification.controller.js    # Universal notifications API
│   ├── services/
│   │   └── ai.service.js                 # Node.js to FastAPI microservice bridge & resilient fallback
│   ├── middleware/
│   │   ├── auth.middleware.js            # JWT verification
│   │   └── role.middleware.js            # Strict role isolation & HR permission guards
│   ├── routes/
│   │   ├── auth.routes.js                # Auth endpoints
│   │   ├── dashboard.routes.js           # Employee, HR, Company endpoints
│   │   ├── employee-profile.routes.js    # Phase 3 Digital Profile endpoints
│   │   ├── review.routes.js              # Phase 6 Review endpoints
│   │   ├── company-review.routes.js      # Phase 7 Company Review endpoints
│   │   ├── employment-verification.routes.js # Phase 8 Employment Verification endpoints
│   │   ├── offer-verification.routes.js  # Phase 9 Recruitment Offer Verification endpoints
│   │   ├── compensation.routes.js        # Phase 10 Compensation Verification endpoints
│   │   ├── ai.routes.js                  # Phase 12 AI Microservice endpoints (/api/ai/*)
│   │   ├── admin.routes.js               # Admin endpoints
│   │   └── notification.routes.js        # Notifications endpoints
│   └── utils/
│       └── crypto.util.js                # AES-256-GCM encryption & secure token utilities
├── ai_service/                           # Python FastAPI Microservice (Port 8000)
│   ├── main.py                           # FastAPI application & secure token verification
│   ├── config.py                         # Environment and provider configurations
│   ├── requirements.txt                  # Python dependencies (FastAPI, OpenCV, NumPy, etc.)
│   ├── providers/                        # Multi-Provider Engine (Gemini, Ollama, Heuristic)
│   │   ├── base.py                       # Abstract Base Provider
│   │   ├── gemini_provider.py            # Google Gemini 1.5 Flash Provider
│   │   ├── ollama_provider.py            # Local Ollama LLM Provider
│   │   ├── heuristic_provider.py         # Built-in High-Performance NLP Engine
│   │   └── factory.py                    # Provider router and status aggregator
│   └── modules/                          # 6 Specialized AI Intelligence Modules
│       ├── module1_review_assistant.py   # Employee Review Assistant
│       ├── module2_moderation.py         # Review Content Moderation
│       ├── module3_offer_analysis.py     # Offer Letter Analysis (PaddleOCR & OpenCV)
│       ├── module4_duplicate_detection.py # 4-Layer Duplicate Detection (SHA-256 + pHash + Text + Semantic)
│       ├── module5_fraud_intelligence.py # Recruitment Fraud Intelligence
│       └── module6_career_insights.py    # Career Development & Growth Insights
├── tests/
│   ├── auth.test.js                      # Phase 1 test suite (14 tests)
│   ├── phase2_dashboards.test.js         # Phase 2 test suite (32 tests)
│   ├── phase3_profile.test.js            # Phase 3 test suite (48 tests)
│   ├── phase4_company.test.js            # Phase 4 test suite (56 tests)
│   ├── phase5_hr.test.js                 # Phase 5 test suite (60 tests)
│   ├── phase6_reviews.test.js            # Phase 6 test suite (64 tests)
│   ├── phase7_company_reviews.test.js    # Phase 7 test suite (68 tests)
│   ├── phase8_employment_verification.test.js # Phase 8 test suite (64 tests)
│   ├── phase9_offer_verification.test.js # Phase 9 test suite (62 tests)
│   ├── phase10_compensation.test.js      # Phase 10 test suite (53 tests)
│   └── phase12_ai_system.test.js         # Phase 12 test suite (58 tests)
├── package.json
└── API_DOCUMENTATION.md                  # Comprehensive API documentation
```

---

## 6. Security & Ethical AI Guarantees

1. **Strict Role Isolation:**
   - Employees cannot access HR, Company, or Admin endpoints (`403 Forbidden`).
   - HR cannot access Company Owner settings or Admin endpoints (`403 Forbidden`).
   - Admin accounts cannot be created via public registration (`403 Forbidden`).
2. **Zero Frontend API Key Exposure:**
   - Secret API keys (Google Gemini API keys, Ollama internal endpoints, and microservice shared secret tokens) are kept strictly server-side and are never delivered to frontend client code.
3. **Human Approval & Anti-Hallucination Mandate:**
   - AI serves strictly as an assistive drafting tool. HR professionals must review and explicitly approve all generated review content before submission.
   - AI strictly preserves input facts without hallucinating unmentioned achievements or metrics.
4. **Advisory AI Boundaries (No Automated Punitive Actions):**
   - AI content moderation flags reviews for human compliance officers; it never automatically deletes genuine negative feedback or bans users.
   - AI recruitment fraud intelligence generates explainable risk factors for administrative review; it never automatically blacklists organizations.
   - AI career development insights provide constructive learning roadmaps; it never evaluates or scores "employee worth".
5. **AES-256-GCM Compensation Encryption & Zero Public Exposure:**
   - Sensitive financial compensation attributes (`annual_ctc`, `fixed_compensation`, `variable_compensation`, `bonus`) are encrypted at rest with authenticated AES-256-GCM (`enc:v1:<iv>:<authTag>:<ciphertext>`).
   - Plaintext salaries are never written to disk or database logs.
   - Compensation endpoints require authenticated sessions; unauthenticated requests receive `401 Unauthorized` / `403 Forbidden`.
   - Candidate consent governs all access: non-consented fields are strictly redacted and returned as `null`.
   - Expiring access tokens enforce strict TTLs, and candidates can revoke access at any time.
6. **Public QR Offer Verification Privacy Shield:**
   - Candidate compensation, salary packages, and internal document file paths are strictly shielded from public lookup.
   - Public QR verification exposes only non-sensitive authenticity parameters (Offer ID, Company Identity, Designation, Status, Verification Date, and SHA-256 Fingerprint).
7. **Company Verification Gating:**
   - Selecting `Employer` upon registration leaves the company in `Pending Verification` status.
   - Unverified employers are strictly prevented from performing company management or publishing reviews until audited.
8. **Password Security & Auditability:**
   - Plaintext passwords are never stored. Passwords are salted and hashed with bcrypt.
   - All high-privilege operations generate immutable audit logs with client IP signatures.
