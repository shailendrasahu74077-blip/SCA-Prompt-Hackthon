# API Documentation — Professional Trust & Reputation Platform

**Platform:** Professional Trust & Reputation Platform  
**Version:** Phase 1 & Phase 2 Complete (v2.0.0)  
**Base URL:** `http://localhost:5000/api`  
**Authentication Type:** JSON Web Token (JWT) Bearer Token & HTTP-Only Secure Cookies  

---

## Table of Contents
1. [Authentication API](#1-authentication-api)
   - [Register User](#post-apiauthregister)
   - [Log In](#post-apiauthlogin)
   - [Verify Email OTP](#post-apiauthverify-email)
   - [Resend OTP](#post-apiauthresend-otp)
   - [Forgot Password](#post-apiauthforgot-password)
   - [Reset Password](#post-apiauthreset-password)
   - [Get Authenticated User Profile](#get-apiauthme)
   - [Log Out](#post-apiauthlogout)
2. [Employee Dashboard API](#2-employee-dashboard-api)
   - [Overview & 5 Metrics](#get-apidashboardemployeeoverview)
   - [Profile Management](#get-post-apidashboardemployeeprofile)
   - [Experience Records](#get-post-apidashboardemployeeexperience)
   - [Skills Portfolio](#get-post-apidashboardemployeeskills)
   - [Employer Reviews & Write Company Review](#get-post-apidashboardemployeereviews)
   - [Offer Letters & Response](#get-post-apidashboardemployeeoffers)
   - [Compensation Ledger](#get-apidashboardemployeecompensation)
3. [HR Dashboard API](#3-hr-dashboard-api)
   - [HR Overview & 4 Metrics](#get-apidashboardhroverview)
   - [Company Directory](#get-apidashboardhrcompany)
   - [Employee Management & Enrollment](#get-post-apidashboardhremployees)
   - [Write Verified Review](#post-apidashboardhrreviews)
   - [Review History](#get-apidashboardhrreviewshistory)
   - [Employment Verification Queue](#get-post-apidashboardhrverifications)
   - [Offer Management](#get-post-apidashboardhroffers)
4. [Company Dashboard API](#4-company-dashboard-api)
   - [Company Overview & 4 Metrics](#get-apidashboardcompanyoverview)
   - [Company Profile Governance](#get-post-apidashboardcompanyprofile)
   - [HR Team Delegation](#get-post-apidashboardcompanyhr-team)
   - [Company Reputation Index](#get-apidashboardcompanyreputation)
   - [Workforce Analytics](#get-apidashboardcompanyanalytics)
5. [Admin Dashboard API](#5-admin-dashboard-api)
   - [Admin Overview & 5 Metrics](#get-apiadminoverview)
   - [User Management & Suspension](#get-post-apiadminusers)
   - [Company Verification Review](#get-post-apiadmincompanies)
   - [Review Moderation](#get-post-apiadminreviewsmoderation)
   - [Fraud Reports & Complaints](#get-post-apiadminfraud-reports)
   - [Security Blacklist Management](#get-post-delete-apiadminblacklist)
   - [System Audit Logs](#get-apiadminaudit-logs)
6. [Notifications API](#6-notifications-api)
   - [Get User Notifications](#get-apinotifications)
   - [Mark Single Read](#post-apinotificationsidread)
   - [Mark All Read](#post-apinotificationsread-all)
7. [Phase 3: Digital Professional Profile API](#7-phase-3-digital-professional-profile-api)
   - [Get Complete Professional Dossier](#get-apiemployee)
   - [Update Profile Information & Bio](#put-apiemployee)
   - [Public / Recruiter View with Privacy Masking](#get-apiemployeepublicuserid)
   - [Manage Profile Visibility & Privacy Shield](#put-apiemployeeprivacy)
   - [Education Background CRUD](#education-crud)
   - [Skills Portfolio (Technical & Soft)](#skills-crud)
   - [Certifications Ledger](#certifications-crud)
   - [Professional Achievements](#achievements-crud)
   - [Request Official Employment Verification](#post-apiemployeeexperiencerequest-verification)
   - [Verified Documents Vault](#documents-vault-crud)
   - [Authorized Company Access Clearance](#authorized-company-shares-crud)
8. [Phase 4: Company Profile & Verification API](#8-phase-4-company-profile--verification-api)
   - [Company Overview & Metrics](#get-apidashboardcompanyoverview)
   - [Corporate Legal Identity](#get--put-apidashboardcompanyprofile)
   - [Email & Domain Verification](#official-email-verification-workflow)
   - [Business Registration Documents](#business-registration-document-vault)
   - [HR Team Association & Delegation](#hr-permissions-association-approvals--delegation)
   - [Tampering Protections](#immutability-safeguards--tampering-protections)
9. [Phase 5: HR Management System & Candidate Compensation Consent API](#9-phase-5-hr-management-system--candidate-compensation-consent-api)
   - [HR Identity & Permission Architecture](#hr-identity-and-4-tier-permissions)
   - [Employee Directory & Search](#get-apidashboardhremployees)
   - [Employee Invitations Workflow](#employee-invitations-workflow)
   - [Tenure & Designation Management](#put-apidashboardhremployeesidemployment)
   - [Company Owner HR Governance & Restrictions](#company-owner-hr-governance)
   - [Candidate Compensation Consent Access](#candidate-compensation-consent-workflow)
10. [Phase 6: Employee Review and Rating System API](#10-phase-6-employee-review-and-rating-system-api)
    - [Review Categories & Scoring Architecture](#review-categories-and-scoring-architecture)
    - [Anti-AI Authenticity Verification](#anti-ai-authenticity-verification)
    - [Submit Employee Review](#post-apireviews)
    - [Duplicate Review Prevention](#duplicate-review-prevention)
    - [Review Edit & Immutable Audit Logging](#put-apireviewsid)
    - [Employee Review Dossier & Internal Privacy Shield](#get-apireviewsemployeeid)
    - [Review Detailed Scorecard](#get-apireviewsid)
    - [Employee Response Thread](#post-apireviewsidresponse)
    - [Employee Factual Correction Requests](#post-apireviewsidcorrection)
    - [Employee Factual Disputes & Evidence Vault](#post-apireviewsiddispute)
    - [Administrative Moderation & Determinations](#administrative-moderation-queue--determinations)
11. [Phase 7: Company Review System API](#11-phase-7-company-review-system-api)
    - [8 Review Categories & Overall Company Rating](#8-review-categories--overall-company-rating)
    - [Submit Company Review](#post-apicompany-reviews)
    - [Verified Employment Labeling](#verified-employment-labeling)
    - [Employee Privacy Settings & Public Masking](#employee-privacy-settings--public-masking)
    - [Get Company Reviews & Responses](#get-apicompany-reviewscompanycompanyid)
    - [Official Company Responses](#post-apicompany-reviewsidresponses)
    - [Immutability Guarantee & Anti-Censorship Guard](#immutability-guarantee--anti-censorship-guard)
    - [Report & Dispute Inappropriate Reviews](#post-apicompany-reviewsiddispute)
    - [Platform Admin Moderation Determinations](#platform-admin-dispute-resolution)
    - [Company Reputation Dashboard Metrics](#get-apicompany-reviewscompanycompanyidreputation)
12. [Phase 8: Employment Verification API](#11-phase-8-employment-verification-api)
    - [Employment Invitation & Workflow](#employment-invitation--workflow)
    - [Employment History & Dossier](#get-apiemployment-verificationhistory)
    - [Experience Certificate Upload & OCR](#post-apiemployment-verificationupload-certificate)
    - [Dispute Initiation & Resolution](#post-apiemployment-verificationdispute)
    - [Tamper-Evident Audit Trail](#audit-trail)
13. [Phase 9: Recruitment Offer Verification API](#12-phase-9-recruitment-offer-verification-api)
    - [Offer Letter Upload & SHA-256 Hashing](#post-apioffer-verificationupload)
    - [Automated Verification Checks](#post-apioffer-verificationidverify)
    - [Employer Confirmation Workflow](#post-apioffer-verificationidconfirm)
    - [Administrative Manual Review](#post-apioffer-verificationidmanual-review)
    - [Public QR Verification Gateway](#get-apioffer-verificationpublicqr-code)
    - [Cryptographic Audit Trail](#get-apioffer-verificationidaudits)
14. [Phase 10: Compensation Verification and Sharing API](#13-phase-10-compensation-verification-and-sharing-api)
    - [AES-256 Field-Level Encryption & Profile Creation](#post-apicompensationprofile)
    - [Decrypted Candidate Compensation Dossier](#get-apicompensationprofile)
    - [Official Compensation Verification Workflow](#post-apicompensationverify)
    - [HR Access Request Submission](#post-apicompensationrequests)
    - [Candidate Incoming Requests Queue](#get-apicompensationrequestsemployee)
    - [HR Outgoing Requests Queue](#get-apicompensationrequestshr)
    - [Candidate Consent: Field-Level Control & TTL Approval](#post-apicompensationrequestsrequestidrespond)
    - [Immediate Candidate Revocation](#post-apicompensationrequestsrequestidrevoke)
    - [Shared Compensation Access & Sensitive Data Masking](#get-apicompensationsharedtokenorrequestid)
    - [Immutable Consent Audit Ledger](#get-apicompensationhistory)
15. [Phase 12: AI-Powered Professional Trust System API](#14-phase-12-ai-powered-professional-trust-system-api)
    - [AI Provider Architecture & Status](#get-apiaiprovidersstatus)
    - [Module 1: Employee Review Assistant](#post-apiaireview-assistant)
    - [Module 2: Review Content Moderation](#post-apiaimoderationcheck)
    - [Module 3: Offer Letter Analysis (PaddleOCR & OpenCV)](#post-apaioffer-analysis)
    - [Module 4: 4-Layer Duplicate Detection Engine](#post-apaiduplicate-check)
    - [Module 5: Recruitment Fraud Intelligence](#post-apaifraud-intelligence)
    - [Module 6: Career Development Insights](#get-apaicareer-insights)
    - [Ethical Safety Constraints & Human Oversight](#ethical-safety-constraints)

---

## 1. Authentication API

### POST `/api/auth/register`
Creates a new candidate (Employee), HR specialist (HR), or enterprise organization (Company) in `Pending Verification` status and dispatches a 6-digit OTP verification code.

> **Security Guard:** Public registration is disabled for `Admin` accounts. Admin accounts must be provisioned securely.

**Employee Payload:**
```json
{
  "fullName": "Eleanor Vance",
  "email": "eleanor.vance@example.com",
  "mobile": "+1-555-019-2834",
  "password": "SecurePassword123!",
  "confirmPassword": "SecurePassword123!",
  "termsAccepted": true,
  "accountType": "Employee",
  "employmentStatus": "Employed",
  "experienceLevel": "Senior (6-10 years)"
}
```

### POST `/api/auth/login`
Authenticates credentials across the 4 classifications: `Employee`, `HR`, `Company`, `Admin`.
Enforces role-mismatch protection and blocks unverified accounts.

**Request Body:**
```json
{
  "email": "employee@trustplatform.com",
  "password": "EmployeePassword2026!",
  "selectedPortalRole": "Employee",
  "rememberMe": true
}
```

**Success Response (200 OK):**
```json
{
  "success": true,
  "message": "Authentication successful.",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "userId": "usr-employee-001",
    "fullName": "Eleanor Vance",
    "email": "employee@trustplatform.com",
    "accountType": "Employee",
    "accountStatus": "Active",
    "emailVerified": true
  },
  "redirectUrl": "/employee-dashboard.html"
}
```

---

## 2. Employee Dashboard API

All endpoints require `Authorization: Bearer <token>` and `account_type === 'Employee'`.

### GET `/api/dashboard/employee/overview`
Returns the 5 required dashboard metric cards, profile summary, interactive reputation trajectory data, and recent activity log.
- **Card 1: Profile Completion** (e.g. `88%`)
- **Card 2: Verified Experience** (e.g. `2`)
- **Card 3: Total Employer Reviews** (e.g. `2`)
- **Card 4: Average Rating** (e.g. `4.9 / 5.0`)
- **Card 5: Pending Requests** (e.g. `1`)

### POST `/api/dashboard/employee/experience`
Submits a career tenure record for employer verification.
```json
{
  "companyName": "Acme Global Corporation",
  "designation": "Lead Software Architect",
  "employmentType": "Full-Time",
  "startDate": "2023-01",
  "isCurrent": true,
  "location": "Seattle, WA",
  "description": "Architected high-throughput microservices."
}
```

### POST `/api/dashboard/employee/skills`
Adds a professional skill with peer/employer endorsement capacity.
```json
{
  "skillName": "Distributed Consensus & Raft",
  "proficiencyLevel": "Expert"
}
```

### POST `/api/dashboard/employee/reviews/company`
Publishes an objective evaluation of an enterprise employer.
```json
{
  "companyName": "Acme Global Corporation",
  "rating": 5.0,
  "headline": "Merit-based culture and engineering excellence",
  "relationship": "Current Lead Architect",
  "reviewText": "Supportive leadership with transparent compensation."
}
```

### POST `/api/dashboard/employee/offers/:id/status`
Accepts or declines an employment offer (`Accepted` or `Declined`).

---

## 3. HR Dashboard API

All endpoints require `Authorization: Bearer <token>` and `account_type === 'HR' || employer_subrole IN ('HR Manager', 'HR Executive')`.

### GET `/api/dashboard/hr/overview`
Returns the 4 required HR metric cards, review velocity chart, and pending verification breakdown.
- **Card 1: Total Employees Managed** (e.g. `3`)
- **Card 2: Verified Employees** (e.g. `3`)
- **Card 3: Reviews Submitted** (e.g. `2`)
- **Card 4: Pending Verifications** (e.g. `1`)

### POST `/api/dashboard/hr/employees`
Enrolls an employee into corporate workforce records.
```json
{
  "fullName": "David Chen",
  "email": "david.chen@example.com",
  "mobile": "+1-555-000-0005",
  "currentDesignation": "Senior Frontend Developer",
  "experienceLevel": "Mid-Level (3-5 years)",
  "employmentStatus": "Employed"
}
```

### POST `/api/dashboard/hr/reviews`
Publishes an immutable, verified employer evaluation for an employee.
```json
{
  "employeeId": "usr-employee-001",
  "rating": 5.0,
  "headline": "Exemplary technical leadership and high integrity delivery",
  "relationship": "Direct Employer (Verified HR Review)",
  "reviewText": "Eleanor has consistently delivered world-class architectural solutions."
}
```

### POST `/api/dashboard/hr/verifications/:id/resolve`
Approves or rejects background employment screening requests (`status: "Verified"` or `"Rejected"`).

### POST `/api/dashboard/hr/offers`
Dispatches a formal employment offer letter to a candidate.
```json
{
  "employeeId": "usr-employee-003",
  "designation": "Principal Platform Engineer",
  "compensationPackage": "$185,000 / year + $30,000 RSUs",
  "joiningDate": "2026-03-15"
}
```

---

## 4. Company Dashboard API

All endpoints require `Authorization: Bearer <token>` and `account_type === 'Company' || employer_subrole === 'Company Owner'`.

### GET `/api/dashboard/company/overview`
Returns the 4 required Company metric cards, corporate trust trajectory, and verification breakdown.
- **Card 1: Total Employees** (e.g. `3`)
- **Card 2: Active HR Accounts** (e.g. `1`)
- **Card 3: Verified Employment Records** (e.g. `2`)
- **Card 4: Reviews Submitted** (e.g. `2`)

### POST `/api/dashboard/company/profile`
Updates official business registration credentials, website, and authorized representative.

### POST `/api/dashboard/company/hr-team`
Delegates HR management authority to a corporate officer.
```json
{
  "fullName": "Sarah Jenkins",
  "email": "hr@acmeglobal.com",
  "subrole": "HR Manager",
  "designation": "VP of Human Resources"
}
```

### GET `/api/dashboard/company/reputation`
Delivers weighted corporate reputation score (e.g. `96%`) across 4 categories:
1. Tenure & Employment Transparency (35%)
2. Contractual Integrity & Compensation Honesty (25%)
3. Verified Employee Reviews & Feedback (25%)
4. Corporate Registration & Compliance Proof (15%)

---

## 5. Admin Dashboard API

All endpoints require `Authorization: Bearer <token>` and `account_type === 'Admin'`.

### GET `/api/admin/overview`
Returns the 5 required Admin metric cards, platform user growth trajectory, and category distribution.
- **Card 1: Total Users**
- **Card 2: Registered Companies**
- **Card 3: Verified Companies**
- **Card 4: Total Reviews**
- **Card 5: Pending Complaints**

### POST `/api/admin/users/status`
Suspends or activates any platform account (`accountStatus: "Active"` or `"Suspended"`).

### POST `/api/admin/companies/verify`
Certifies or rejects enterprise registration documents (`status: "Verified"` or `"Rejected"`).

### POST `/api/admin/reviews/moderate`
Moderates reported reviews (`status: "published"`, `"flagged"`, or `"hidden"`).

### POST `/api/admin/fraud-reports/resolve`
Updates complaint investigation status (`status: "Investigating"`, `"Resolved"`, or `"Dismissed"`).

### POST `/api/admin/blacklist` & DELETE `/api/admin/blacklist/:id`
Manages blocked email domains, spam bots, and malicious IP nodes.

### GET `/api/admin/audit-logs`
Returns chronological security ledger with actor email, role, action, target resource, and IP address.

---

## 6. Notifications API

All endpoints require `Authorization: Bearer <token>`.
- `GET /api/notifications`: Retrieves list of user alerts and unread counter.
- `POST /api/notifications/:id/read`: Marks a single notification as read.
- `POST /api/notifications/read-all`: Marks all notifications as read.

---

## 7. Phase 3: Digital Professional Profile API

All employee profile manipulation endpoints require `Authorization: Bearer <token>` and `account_type === 'Employee'`.
Public profile views enforce strict zero-trust data protection policies.

### GET `/api/employee`
Retrieves the complete verified professional dossier for the authenticated employee.

**Response Structure (200 OK):**
```json
{
  "success": true,
  "profile": {
    "userId": "usr-employee-001",
    "fullName": "Eleanor Vance",
    "headline": "Lead Software Architect | Distributed Systems",
    "profilePhoto": "data:image/svg+xml;utf8,...",
    "email": "employee@trustplatform.com",
    "mobile": "+1-555-000-0004",
    "employmentStatus": "Employed",
    "currentDesignation": "Lead Software Architect",
    "location": "Seattle, WA",
    "bio": "Principal systems architect specializing in high-throughput node.js architectures.",
    "visibility": "Limited",
    "profileCompletionPct": 92
  },
  "education": [
    {
      "education_id": "edu-001",
      "institution_name": "University of Washington",
      "degree": "B.S.",
      "course": "Computer Science & Engineering",
      "start_year": 2012,
      "completion_year": 2016,
      "grade_gpa": "3.9 GPA (Magna Cum Laude)"
    }
  ],
  "skills": {
    "technical": [
      { "skill_id": "sk-001", "skill_name": "Distributed Systems", "proficiency_level": "Expert", "endorsement_count": 8 }
    ],
    "soft": [
      { "skill_id": "sk-004", "skill_name": "Technical Architecture Leadership", "proficiency_level": "Expert", "endorsement_count": 9 }
    ]
  },
  "certifications": [
    {
      "cert_id": "cert-001",
      "title": "AWS Certified Solutions Architect - Professional",
      "issuing_organization": "Amazon Web Services",
      "issue_date": "2023-04",
      "expiration_date": "2026-04",
      "credential_id": "AWS-PSA-902148"
    }
  ],
  "achievements": [
    {
      "achievement_id": "ach-001",
      "title": "Scaled Enterprise Message Broker to 250M Daily Events",
      "description": "Zero-downtime architecture migration handling peak spikes with 99.999% reliability.",
      "date_achieved": "2024-08",
      "is_verified": true
    }
  ],
  "employmentHistory": [...],
  "reputation": {
    "averageRating": "4.9",
    "totalEmployerReviews": 2,
    "employerReviews": [...]
  },
  "documents": [
    {
      "doc_id": "doc-001",
      "document_name": "Eleanor_Vance_Executive_Resume_2026.pdf",
      "document_type": "Resume",
      "file_path": "/data/documents/doc-001.pdf",
      "file_size": "1.8 MB"
    }
  ],
  "authorizedCompanyShares": [
    {
      "share_id": "shr-001",
      "company_name": "Acme Global Corporation",
      "access_level": "Full Verification Access",
      "granted_at": "2026-01-15T00:00:00.000Z"
    }
  ]
}
```

### PUT `/api/employee`
Updates profile header, designation, headline, employment status, location, bio, and avatar.

### GET `/api/employee/public/:userId` (or `/profile/public/:userId`)
Public and recruiter profile view enforcing three levels of privacy:
1. **Private:** Blocks unauthenticated access with `403 Forbidden` (`isPrivate: true`).
2. **Limited (Default):** Sensitive contact information (phone number, direct email) is masked with asterisks (e.g. `e***@trustplatform.com`, `+*-***-***-0004`).
3. **AuthorizedOnly:** Allows inspection only by verified enterprise representatives whose company has been explicitly granted access via `authorized_company_shares`.

### PUT `/api/employee/privacy`
Updates visibility setting (`Private`, `Limited`, or `AuthorizedOnly`).

### Education CRUD
- `GET /api/employee/education`
- `POST /api/employee/education`: Adds new academic degree (`institutionName`, `degree`, `course`, `startYear`, `completionYear`, `gradeGpa`).
- `DELETE /api/employee/education/:id`: Removes qualification.

### Skills CRUD
- `POST /api/employee/skills`: Adds skill (`skillName`, `proficiencyLevel`, `skillType: "Technical" | "Soft"`).
- `DELETE /api/employee/skills/:id`: Removes skill.

### Certifications CRUD
- `GET /api/employee/certifications`
- `POST /api/employee/certifications`: Adds certification (`title`, `issuingOrganization`, `issueDate`, `expirationDate`, `credentialId`, `credentialUrl`).
- `DELETE /api/employee/certifications/:id`: Removes certification.

### Achievements CRUD
- `GET /api/employee/achievements`
- `POST /api/employee/achievements`: Adds professional milestone (`title`, `description`, `dateAchieved`).
- `DELETE /api/employee/achievements/:id`: Removes achievement.

### POST `/api/employee/experience/request-verification`
Dispatches background employment tenure verification request to employer and generates a real-time notification to HR.
```json
{
  "experienceId": "exp-001",
  "companyName": "Acme Global Corporation",
  "notes": "Please verify my senior architect tenure and technical responsibilities."
}
```

### Documents Vault CRUD
- `GET /api/employee/documents`: Lists documents stored in vault.
- `POST /api/employee/documents`: Uploads document (`documentName`, `documentType`, `fileSize`, `fileBase64`). Writes file to `data/documents/`.
- `DELETE /api/employee/documents/:id`: Deletes document from vault.

### Authorized Company Shares CRUD
- `GET /api/employee/shares`: Lists companies with granted clearance.
- `POST /api/employee/shares`: Grants profile access clearance to a company (`companyId`, `companyName`, `accessLevel`).
- `DELETE /api/employee/shares/:id`: Revokes access clearance.

---

## 8. Phase 4: Company Profile & Verification API

Enterprise organization governance, multi-channel verification workflows, business registration filings, and HR delegation controls.

### GET `/api/dashboard/company/overview`
Retrieves comprehensive enterprise overview including:
- **Corporate Legal Identity:** Registered company name, official email, website, industry, company description, registered headquarters address, company workforce size tier (`1-10`, `11-50`, `51-200`, `201-500`, `501-1000`, `1000+`), establishment year, logo URL, business registration details, and authorized representative.
- **Verification Status Badges:** Overall company status (`Pending`, `Verified`, `Rejected`, `Suspended`), `emailVerified` flag, `domainVerified` flag, and DNS token.
- **4 Metric Cards:** Total Employees, Active HR Accounts, Verified Employment Records, and Reviews Submitted.
- **Employment Verification Statistics:** Total screenings, verified clean, pending reviews, and rejected requests.
- **Employee Feedback Summary:** Aggregated star score, total review count, rating distribution bars (5★, 4★, 3★), and recent evaluations.

---

### GET & PUT `/api/dashboard/company/profile`
- `GET`: Returns the complete corporate legal profile.
- `PUT`: Updates corporate credentials, headquarters address, company size tier, establishment year, description, logo, and registration identifiers.

**Update Profile Payload:**
```json
{
  "companyName": "Acme Global Corporation",
  "officialEmail": "contact@acmeglobal.com",
  "website": "https://acmeglobal.com",
  "industry": "Enterprise Cloud & AI Infrastructure",
  "description": "Global enterprise cloud infrastructure leader.",
  "registeredAddress": "100 Montgomery St, Suite 2400, San Francisco, CA 94104",
  "companySize": "1000+",
  "establishmentYear": 2015,
  "companyLogo": "https://images.unsplash.com/photo-1549923746-c502d488b3ea?w=160",
  "businessRegistrationDetails": "Delaware C-Corp #7829104-DE-2015",
  "authorizedRepresentative": "Robert Sterling, Chief Executive Officer"
}
```

---

### Official Email Verification Workflow
- `POST /api/dashboard/company/verification/email/send-otp`: Dispatches a 6-digit cryptographic verification code to the registered official corporate email.
- `POST /api/dashboard/company/verification/email/verify-otp`: Validates the code, sets `email_verified = TRUE`, and writes to platform audit logs.
  ```json
  { "otpCode": "513493" }
  ```

---

### Website Domain Verification Workflow (DNS TXT)
- `POST /api/dashboard/company/verification/domain/generate-token`: Generates a domain verification token conforming to standard DNS TXT validation (e.g. `trust-platform-verify=tp-m9k2...`).
- `POST /api/dashboard/company/verification/domain/verify`: Validates the DNS TXT record or HTML meta tag against the official domain, setting `domain_verified = TRUE`.

---

### Business Registration Document Vault
- `GET /api/dashboard/company/verification/documents`: Retrieves all compliance documents submitted for the company.
- `POST /api/dashboard/company/verification/documents`: Submits a corporate verification filing (Certificate of Incorporation, Tax Registration / EIN, Articles of Association, Proof of Registered Address) along with base64 payload or file metadata.
  ```json
  {
    "documentType": "Certificate of Incorporation",
    "documentName": "Acme_Incorporation_2026.pdf",
    "fileSize": "2.4 MB",
    "fileBase64": "<base64_encoded_file>"
  }
  ```
- `DELETE /api/dashboard/company/verification/documents/:id`: Removes a document from the vault.

---

### HR Permissions, Association Approvals & Delegation
- `GET /api/dashboard/company/hr-team`: Lists all active HR personnel and pending HR association requests.
- `POST /api/dashboard/company/hr-team`: Company owner provisions an HR account with `HR Manager` or `HR Executive` clearance.
- `POST /api/dashboard/company/hr/:memberId/approve`: Company owner approves a pending association request from an HR candidate who registered selecting the enterprise, granting active operational access.
- `POST /api/dashboard/company/hr/:memberId/reject`: Company owner rejects a pending association request.
- `PUT /api/dashboard/company/hr/:memberId/role`: Modifies operational clearance (`HR Manager` with full review & employee authority, or `HR Executive` for tenure screening only).
  ```json
  { "subrole": "HR Manager" }
  ```
- `POST /api/dashboard/company/hr/:memberId/revoke`: Revokes HR permissions (`member_status = 'Revoked'`).

---

### Immutability Safeguards & Tampering Protections
Strict constraints enforce that a company must never alter employee reviews or employment tenure records without an authorized dispute/verification workflow:
- `PUT /api/dashboard/company/reviews/:id` ➔ Returns `403 Forbidden`
- `DELETE /api/dashboard/company/reviews/:id` ➔ Returns `403 Forbidden`
- `PUT /api/dashboard/company/employment-records/:id` ➔ Returns `403 Forbidden`
- `DELETE /api/dashboard/company/employment-records/:id` ➔ Returns `403 Forbidden`

---

### Admin Company Verification Workflow
- `GET /api/admin/companies/:id/documents`: Admin inspects corporate legal filings and business documents.
- `PUT /api/admin/companies/:id/verification` & `POST /api/admin/companies/verify`: Compliance officer sets organization verification status to `Verified`, `Rejected`, or `Suspended`.
  ```json
  {
    "status": "Verified",
    "notes": "Corporate articles and state filing verified clean."
  }
  ```

---

## 9. Phase 5: HR Management System & Candidate Compensation Consent API

Comprehensive workforce management, fine-grained permission tiers, employee enrollment, and candidate compensation consent privacy workflows.

### HR Identity and 4-Tier Permissions
Every HR professional is provisioned with an official corporate association, verification credentials, and assigned to one of four backend-enforced permission levels:

| Permission Level | `canViewEmployees` | `canInviteEmployees` | `canEditEmployment` | `canWriteReviews` | `canResolveVerifications` | `canManageOffers` | `canRequestCompensationAccess` |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **Employee Viewer** | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **Review Manager** | ✅ | ❌ | ❌ | ✅ | ✅ | ❌ | ❌ |
| **Recruitment Manager** | ✅ | ✅ | ❌ | ❌ | ❌ | ✅ | ✅ |
| **HR Administrator** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

Unauthorized actions return `403 Forbidden` with a detailed security payload.

---

### Employee Directory & Search
- `GET /api/dashboard/hr/employees`: Lists all employees associated with the HR member's verified company.
  - Query parameters: `?search=<term>&designation=<role>`
  - Returns employee ID, full name, email, designation, department, tenure start date, verified status, and review count.

---

### Employee Invitations Workflow
- `POST /api/dashboard/hr/employees/invite`: Dispatches official email invitation to prospective or current employees to onboard them to the verified company registry.
  ```json
  {
    "fullName": "Elena Rostova",
    "email": "elena.rostova@example.com",
    "designation": "Senior Full-Stack Engineer",
    "department": "Engineering"
  }
  ```
  *Response (201 Created):* Returns unique `invitationToken` and registers `employee_invitations` record.
- `POST /api/dashboard/hr/employees/invitations/:token/resend`: Re-dispatches invitation email.
- `DELETE /api/dashboard/hr/employees/invitations/:token`: Revokes pending onboarding invitation.

---

### PUT `/api/dashboard/hr/employees/:id/employment`
Updates employee corporate tenure, official designation, department, and employment status.
- **Allowed Roles:** `HR Administrator` or Company Owner.
```json
{
  "designation": "Principal Software Architect",
  "department": "Platform Core",
  "startDate": "2022-03-01",
  "endDate": null,
  "employmentStatus": "Active"
}
```

---

### Company Owner HR Governance
- `PUT /api/dashboard/company/hr/:memberId/permissions`: Updates an HR team member's permission level.
  ```json
  { "permissionLevel": "Review Manager" }
  ```
- `PUT /api/dashboard/company/hr/:memberId/restrictions`: Updates member restrictions and status (`Active`, `Restricted`, `Suspended`).
  ```json
  { "status": "Restricted", "restrictions": ["No external review authoring"] }
  ```

---

### Candidate Compensation Consent Workflow
Candidate compensation details are strictly private and completely inaccessible without explicit consent granted by the employee candidate.

1. **HR Requests Access:** `POST /api/dashboard/hr/compensation-access/request`
   ```json
   {
     "candidateId": "usr-employee-001",
     "reason": "Executive compensation parity assessment for Principal Engineer offer"
   }
   ```
   *Response (201 Created):* Generates pending request in `compensation_access_requests`.

2. **Unconsented Access Blocked:** `GET /api/dashboard/hr/compensation-access/:candidateId`
   - Returns `403 Forbidden` with `{ "success": false, "error": "Access Denied: Candidate compensation requires explicit consent", "requiresConsent": true }`.

3. **Candidate Reviews Requests:** `GET /api/dashboard/employee/compensation-access/requests`
   - Employee views all incoming compensation access requests from potential employers.

4. **Candidate Grants Consent:** `POST /api/dashboard/employee/compensation-access/:requestId/consent`
   ```json
   { "action": "grant" }
   ```
   - Sets request status to `Granted` and logs candidate authorization.

5. **HR Retrieves Compensation Records:** `GET /api/dashboard/hr/compensation-access/:candidateId`
   - Returns verified compensation records after valid consent is verified on the backend.

---

## 10. Phase 6: Employee Review and Rating System API

Central reputation engine featuring 8-category scorecard metrics, 6 structured written descriptions, anti-AI verification guards, immutable edit auditing, internal evaluations privacy boundaries, employee responses, correction requests, and evidence disputes.

### Review Categories and Scoring Architecture
Every review requires ratings (integer 1 to 5) across all 8 core professional categories:
1. `technicalSkills` (1-5)
2. `communication` (1-5)
3. `teamwork` (1-5)
4. `leadership` (1-5)
5. `workQuality` (1-5)
6. `punctuality` (1-5)
7. `problemSolving` (1-5)
8. `professionalism` (1-5)

The platform automatically computes a composite `overall_rating` as the mathematical average across all 8 dimensions (rounded to 1 decimal place).

---

### Anti-AI Authenticity Verification
To ensure high-trust human feedback and prevent low-effort or synthetic AI filler, the platform enforces:
- Minimum of 15 authentic characters across all 6 structured written feedback fields:
  1. `jobResponsibilities`
  2. `employeeStrengths`
  3. `keyAchievements`
  4. `majorContributions`
  5. `areasOfImprovement`
  6. `overallFeedback`
- Submissions containing empty text, trivial placeholders (e.g. "N/A", "good", "none"), or repetitive filler trigger `400 Bad Request`.

---

### POST `/api/reviews`
Submits a verified professional review or private internal performance evaluation for an employee.

**Request Payload:**
```json
{
  "revieweeId": "usr-employee-001",
  "designation": "Senior Full-Stack Engineer",
  "employmentPeriod": "2023 - Present",
  "reviewPeriod": "Q3 2026",
  "technicalSkills": 5,
  "communication": 5,
  "teamwork": 5,
  "leadership": 4,
  "workQuality": 5,
  "punctuality": 5,
  "problemSolving": 5,
  "professionalism": 5,
  "jobResponsibilities": "Architecting mission-critical distributed web applications and managing CI/CD deployment pipelines.",
  "employeeStrengths": "Exceptional debugging speed, profound system design acumen, and outstanding team mentorship.",
  "keyAchievements": "Delivered high-throughput payment reconciliation pipeline handling 100K daily transactions without failure.",
  "majorContributions": "Led the platform modernization initiative reducing backend server latency by 45 percent.",
  "areasOfImprovement": "Could delegate operational triage tasks earlier to focus more bandwidth on architectural roadmaps.",
  "overallFeedback": "One of the most accomplished and dependable software engineers on our engineering team.",
  "rehireRecommendation": "Eligible for Rehire",
  "isInternalEvaluation": false
}
```

*Response (201 Created):* Returns generated `review_id`, computed `overallRating`, status `Published`, and dispatches notification to the employee.

---

### Duplicate Review Prevention
The platform enforces a unique constraint on `(reviewee_id, company_id, review_period)`. Submitting a duplicate review for the same period returns `409 Conflict`:
```json
{
  "success": false,
  "error": "A review for this employee and review period (Q3 2026) has already been submitted by your organization"
}
```

---

### PUT `/api/reviews/:id`
Allows an authorized reviewer or company administrator to edit an existing review while capturing an immutable audit log.

**Request Payload:**
```json
{
  "workQuality": 5,
  "leadership": 5,
  "overallFeedback": "Updated evaluation reflecting end-of-year leadership contributions and technical architecture excellence.",
  "reason": "Annual year-end review calibration after platform performance review"
}
```

*Audit Guarantee:* The backend automatically creates a historical record in `review_edits` storing `edit_id`, `review_id`, `previous_content`, `updated_content`, `edited_by`, `reason`, and `edited_at`.

---

### GET `/api/reviews/employee/:id`
Retrieves all permitted professional reviews for an employee profile.

> **Privacy Shield:** If the requesting user is the employee, any review marked with `is_internal_evaluation: true` is strictly filtered out from the response. Internal performance evaluations remain visible exclusively to authorized company and HR reviewers.

---

### GET `/api/reviews/:id`
Retrieves detailed scorecard for a specific review, including all 8 category ratings, 6 written feedback fields, reviewer credentials, rehire recommendation, responses, disputes, and historical edit audit logs.

> **Access Guard:** If an employee attempts to retrieve an internal performance evaluation directly, the backend returns `403 Forbidden`.

---

### POST `/api/reviews/:id/response`
Allows an employee to post an official response to a published review.
```json
{
  "responseText": "Thank you for the constructive feedback and recognition. I look forward to taking on larger architectural initiatives next quarter."
}
```
*Response (201 Created):* Response is recorded in `review_responses` and rendered directly on the review scorecard.

---

### POST `/api/reviews/:id/correction`
Allows an employee to request a factual correction regarding job titles, dates, or factual project descriptions.
```json
{
  "correctionField": "designation",
  "requestedCorrection": "Lead Platform Engineer",
  "reason": "Promoted to Lead Platform Engineer in Q2 2026 prior to review period."
}
```
- Recorded in `review_corrections` with status `Pending`.
- HR / Reviewer resolves via `PUT /api/reviews/corrections/:id/respond` (`action: "accept"` | `"reject"`).

---

### POST `/api/reviews/:id/dispute`
Enables an employee to dispute inaccurate, unsubstantiated, or malicious claims by uploading supporting evidence.
```json
{
  "disputeReason": "Factual dispute regarding project deliverable timelines",
  "disputeDetails": "Deliverables were signed off by the engineering director on August 15 as verified in attached documentation.",
  "evidenceUrl": "https://vault.trustplatform.com/evidence/signoff-aug2026.pdf"
}
```
*Effects:*
1. Inserts record into `review_disputes` with status `Pending Review`.
2. Transitions the review status to `Disputed`.
3. Notifies the Administrative Compliance team and pushes the dispute to the moderation queue.

---

### Administrative Moderation Queue & Determinations
- `GET /api/reviews/disputes/moderation`: Admin inspects all disputed reviews, supporting evidence links, employee statements, and reviewer profiles.
- `POST /api/reviews/disputes/:id/moderate`: Compliance officer issues an official determination:
  ```json
  {
    "determination": "Upheld",
    "notes": "Evidence verified through git commits and project logs. Factual inaccuracy confirmed."
  }
  ```
  *Effects:* If determination is `Upheld`, review status transitions to `Hidden`, removing it from the public professional profile. If `Dismissed`, review returns to `Published`.

---

## 11. Phase 7: Company Review System API

Enables employees to review their current and previous employers across 8 core dimensions, structured pros and cons, verified employment labels, employee privacy preferences, official company responses, anti-censorship guarantees, dispute moderation, and comprehensive company reputation analytics.

### 8 Review Categories & Overall Company Rating
Every company review includes quantitative evaluations on a 1.0 to 5.0 scale across:
1. `workEnvironment` (1.0 - 5.0)
2. `managementBehaviour` (1.0 - 5.0)
3. `salaryTransparency` (1.0 - 5.0)
4. `workLifeBalance` (1.0 - 5.0)
5. `careerGrowth` (1.0 - 5.0)
6. `jobSecurity` (1.0 - 5.0)
7. `companyCulture` (1.0 - 5.0)
8. `employeeTreatment` (1.0 - 5.0)

The system automatically computes a composite `overall_rating` as the arithmetic average of all 8 category ratings rounded to 1 decimal place.

---

### POST `/api/company-reviews`
Allows authenticated employees to submit a comprehensive company review.

**Request Payload:**
```json
{
  "companyId": "comp-acme-001",
  "companyName": "Acme Global Corporation",
  "employmentStatus": "Current Employee",
  "jobTitle": "Principal Distributed Systems Architect",
  "department": "Platform Core",
  "workEnvironment": 4.8,
  "managementBehaviour": 4.6,
  "salaryTransparency": 4.9,
  "workLifeBalance": 4.5,
  "careerGrowth": 5.0,
  "jobSecurity": 4.8,
  "companyCulture": 4.9,
  "employeeTreatment": 4.7,
  "headline": "World-Class Technical Autonomy and Resilient Infrastructure",
  "reviewDescription": "The engineering challenges at Acme Global are among the most rewarding in the cloud industry. Teams have direct architectural ownership and executive sponsorship for modernization initiatives.",
  "pros": "Top-tier base and equity compensation, modern microservices tech stack, empathetic and highly competent engineering leadership.",
  "cons": "Quarterly release deliverables demand high mental focus and responsiveness during large enterprise cutovers.",
  "adviceToManagement": "Continue investing in automated developer productivity tooling and test environments.",
  "privacySetting": "Anonymous"
}
```

*Response (201 Created):*
- Inserts record into `company_reviews` with status `Published`.
- Automatically assesses employment verification and generates `verified_label` (`Verified Current Employee` / `Verified Former Employee` / `Unverified Employee`).
- Dispatches notification to the company owner and HR team.

---

### Verified Employment Labeling
The backend cross-checks the employee's verified employment history in `experience` and `company_members`:
- **Verified Record Found & Status = Current Employee:** `verified_label: "Verified Current Employee"`, `is_verified_employment: true`.
- **Verified Record Found & Status = Former Employee:** `verified_label: "Verified Former Employee"`, `is_verified_employment: true`.
- **No Verified Record Found:** `verified_label: "Unverified Employee"`, `is_verified_employment: false`.

---

### Employee Privacy Settings & Public Masking
Employees can choose one of three privacy tiers:
1. `Anonymous`:
   - Public & Company Inspection: `employee_name` masked to `"Anonymous Employee"`, user ID masked to `"usr-anonymous"`.
   - Verified Label: The authenticated `verified_label` (e.g. "Verified Current Employee") is **preserved** to validate credibility without compromising privacy.
2. `Designation Only`:
   - Masked to `"<job_title> (<employment_status>)"` (e.g. `"Lead Software Architect (Current Employee)"`).
3. `Display Name`:
   - Displays employee's full verified name.

> **Author Access:** When the review author inspects their own review (`GET /api/company-reviews/:id` or `GET /api/company-reviews/my`), their full personal name and unmasked identity are always visible to them.

---

### GET `/api/company-reviews/company/:companyId`
Retrieves all published company reviews for the organization, enriched with attached official company responses and privacy masking.

---

### GET `/api/company-reviews/my`
Retrieves all company reviews authored by the authenticated employee, including submission dates, status, and company response threads.

---

### POST `/api/company-reviews/:id/responses`
Enables company leadership (Company Owner or HR Manager) to publish an official leadership response to an employee review.

**Request Payload:**
```json
{
  "responseText": "Thank you for your candid feedback and technical leadership. We are prioritizing automated testing infrastructure this upcoming quarter to ease deliverable sprint pressure."
}
```

*Response (201 Created):*
- Inserts record into `company_review_responses` with status `Published`.
- Dispatches notification to the reviewing employee.
- Response is permanently rendered directly beneath the review on public and dashboard scorecards.

---

### Immutability Guarantee & Anti-Censorship Guard
> **Platform Rule:** *"Companies must not be allowed to remove genuine negative reviews simply because they are unfavorable."*

- `DELETE /api/company-reviews/:id` (attempted by Company or HR): Returns `403 Forbidden`:
  ```json
  {
    "success": false,
    "error": "Unauthorized: Companies are strictly prohibited from deleting employee reviews. Genuine negative reviews cannot be removed. If you believe this review violates platform policy, submit a dispute for moderation."
  }
  ```
- Direct modification or tampering of review text by companies is strictly rejected.

---

### POST `/api/company-reviews/:id/dispute`
Enables companies or users to file a formal dispute against a review for administrative moderation:
```json
{
  "disputeReason": "Factual Fabrication",
  "disputeDetails": "We dispute the statement regarding required uncompensated weekend deadlines with attached official logs.",
  "evidenceUrl": "https://compliance.acme.com/timecard-logs-2026.pdf"
}
```
*Effects:*
1. Inserts dispute record into `review_disputes` (`review_type: "company_review"`, `status: "Pending Review"`).
2. Updates review `status` to `Disputed`.
3. Routes dispute to Platform Compliance queue for independent investigation.

---

### Platform Admin Dispute Resolution
- `GET /api/company-reviews/admin/disputes`: Platform compliance officers review pending dispute filings, evidence links, and statements.
- `POST /api/company-reviews/admin/disputes/:id/resolve`:
  ```json
  {
    "determination": "Dismissed",
    "adminNotes": "Feedback reflects authentic employee experience. Protected under platform free speech policy."
  }
  ```
  - **If `Dismissed`:** Review status remains `Published`, protecting genuine negative feedback against corporate suppression.
  - **If `Upheld`:** Review status updates to `Hidden` (for proven fabrications, harassment, or non-employee impersonation).

---

### GET `/api/company-reviews/company/:companyId/reputation`
Provides full data for the **Company Reputation Dashboard**:
- `averageRating`: Mean overall score (e.g. `4.8`).
- `totalReviews`: Total published review count.
- `totalVerifiedReviews`: Count of reviews with `is_verified_employment = true`.
- `categoryWiseRatings`: Average score for each of the 8 categories:
  - `workEnvironment`
  - `managementBehaviour`
  - `salaryTransparency`
  - `workLifeBalance`
  - `careerGrowth`
  - `jobSecurity`
  - `companyCulture`
  - `employeeTreatment`
- `feedbackTrends`:
  - `positivePercentage` (≥ 4.0★)
  - `neutralPercentage` (3.0 - 3.9★)
  - `negativePercentage` (< 3.0★)
  - `recommendationRate` (≥ 3.5★)
  - `topPros`: Aggregated positive workplace themes.
  - `topCons`: Aggregated workplace growth opportunities.
- `reviewHistory`: Complete list of reviews with category scorecards, pros/cons boxes, and attached official company responses.

---

## 11. Phase 8: Employment Verification API

Base Path: `/api/verification`

The Phase 8 Employment Verification system establishes a secure, cryptographically verifiable 7-step tenure certification workflow between employers and employees.

### Workflow
1. **Company or Authorized HR** dispatches an employment invitation (`POST /api/verification/invitations`).
2. **Employee** receives an immediate platform notification (`GET /api/notifications`).
3. **Employee** accepts the employment association (`POST /api/verification/invitations/:id/accept`).
4. **Company** confirms designation, department, and tenure dates (`POST /api/verification/records/:id/confirm`).
5. **System** generates an immutable unique Employment ID (e.g., `EMP-VERIF-YYYY-XXXXX`).
6. **Verification Record** is created with `verification_status = 'Verified'`, recording verification timestamp and authorized verifier.
7. **Employee** views the verified record on their profile and dashboard (`GET /api/verification/my-records`).

---

### POST `/api/verification/invitations`
Dispatches an employment verification invitation to a candidate/employee.
- **Access Guard:** Authorized Company Representatives (`Company Owner`, `HR Administrator`, `Review Manager`, `Admin`).
- **Request Body:**
  ```json
  {
    "employeeEmail": "employee@trustplatform.com",
    "companyId": "comp-acme-001",
    "companyName": "Acme Global Corporation",
    "designation": "Lead Distributed Systems Architect",
    "department": "Platform Infrastructure",
    "startDate": "2022-03-01",
    "endDate": "Present",
    "employmentStatus": "Current Employee",
    "invitationMessage": "Official Acme Global employment association and tenure certification."
  }
  ```
- **Response (201 Created):**
  ```json
  {
    "success": true,
    "message": "Employment verification invitation dispatched successfully.",
    "invitationId": "inv-emp-1795938000000",
    "verification": {
      "verification_id": "verif-1795938000000",
      "verification_status": "Pending",
      "is_association_accepted": false
    }
  }
  ```

---

### POST `/api/verification/invitations/:id/accept`
Allows the invited employee to accept the formal employment association.
- **Access Guard:** Must be the designated employee (`req.user.user_id === record.employee_id`).
- **Response (200 OK):**
  ```json
  {
    "success": true,
    "message": "Employment association accepted successfully. Awaiting final company confirmation.",
    "verificationId": "verif-1795938000000",
    "isAssociationAccepted": true
  }
  ```

---

### POST `/api/verification/records/:id/confirm`
Company representative confirms designation and employment dates, generates the unique Employment ID, and certifies the tenure record.
- **Access Guard:** Strictly restricted to authorized company representatives (`Company Owner`, `HR Administrator`, `Review Manager`). Unauthorized attempts return `403 Forbidden`. Association must be accepted first (`400 Bad Request` if unaccepted).
- **Request Body:**
  ```json
  {
    "designation": "Principal Distributed Systems Architect",
    "department": "Cloud Platform Architecture",
    "startDate": "2022-03-01",
    "endDate": "Present",
    "employmentStatus": "Current Employee"
  }
  ```
- **Response (200 OK):**
  ```json
  {
    "success": true,
    "message": "Employment record confirmed and officially verified. Unique Employment ID generated.",
    "employmentId": "EMP-VERIF-2026-88323",
    "verification": {
      "verification_id": "verif-1795938000000",
      "employment_id": "EMP-VERIF-2026-88323",
      "verification_status": "Verified",
      "is_company_confirmed": true,
      "verification_date": "2026-11-29T07:30:00.000Z",
      "authorized_verifier_name": "Arthur Sterling",
      "authorized_verifier_role": "Company Owner"
    }
  }
  ```

---

### GET `/api/verification/my-records`
Retrieves all employment associations, verification requests, and verified tenure records for the logged-in employee.
- **Access Guard:** Authenticated Employee.
- **Response (200 OK):**
  ```json
  {
    "success": true,
    "records": [
      {
        "verification_id": "verif-1795938000000",
        "employment_id": "EMP-VERIF-2026-88323",
        "employee_id": "usr-employee-001",
        "company_id": "comp-acme-001",
        "company_name": "Acme Global Corporation",
        "designation": "Principal Distributed Systems Architect",
        "department": "Cloud Platform Architecture",
        "start_date": "2022-03-01",
        "end_date": "Present",
        "employment_status": "Current Employee",
        "verification_status": "Verified",
        "is_association_accepted": true,
        "is_company_confirmed": true,
        "verification_date": "2026-11-29T07:30:00.000Z",
        "authorized_verifier_name": "Arthur Sterling",
        "authorized_verifier_role": "Company Owner",
        "certificate_name": "Acme_Employment_Verification_Certificate.pdf",
        "certificate_status": "Verified"
      }
    ]
  }
  ```

---

### GET `/api/verification/company/:companyId`
Retrieves all verification records and requests associated with the company directory.
- **Access Guard:** Authorized Company Members, HR, and Admins.

---

### GET `/api/verification/tracking`
Provides real-time tracking across verification statuses: `Pending`, `Verified`, `Rejected`, and `Disputed`.
- **Query Parameter:** `?companyId=comp-acme-001`
- **Response (200 OK):**
  ```json
  {
    "success": true,
    "counts": {
      "total": 6,
      "pending": 2,
      "verified": 3,
      "disputed": 1,
      "rejected": 0
    },
    "records": [ ... ]
  }
  ```

---

### POST `/api/verification/records/:id/certificate`
Allows the employee or employer to attach an official employment certificate, experience letter, or service release document.
- **Request Body:**
  ```json
  {
    "certificateName": "Acme_Global_Relieving_Letter.pdf",
    "certificateUrl": "https://trustplatform.com/docs/acme-relieving-signed.pdf"
  }
  ```
- **Response (200 OK):**
  ```json
  {
    "success": true,
    "message": "Employment certificate uploaded successfully.",
    "certificateName": "Acme_Global_Relieving_Letter.pdf",
    "certificateStatus": "Pending"
  }
  ```

---

### POST `/api/verification/records/:id/certificate/verify`
Certifies the uploaded certificate as verified and authentic.
- **Access Guard:** Restricted to authorized company representatives (`403 Forbidden` for candidate).
- **Request Body:**
  ```json
  {
    "certificateStatus": "Verified",
    "notes": "Official digital signature verified against corporate seal"
  }
  ```
- **Response (200 OK):**
  ```json
  {
    "success": true,
    "message": "Employment certificate verified clean.",
    "certificateStatus": "Verified"
  }
  ```

---

### POST `/api/verification/records/:id/dispute`
Enables an employee or employer to formally dispute inaccurate statements, tenure dates, or designations on a verified record.
- **Request Body:**
  ```json
  {
    "disputeReason": "Incorrect Designation",
    "disputeDetails": "Promotion to Fellow Architect was omitted in the verified designation."
  }
  ```
- **Response (200 OK):**
  ```json
  {
    "success": true,
    "message": "Dispute filed successfully. Record status updated to Disputed.",
    "verificationStatus": "Disputed"
  }
  ```

---

### POST `/api/verification/records/:id/dispute/resolve`
Allows authorized company leadership or platform moderation to review and resolve the dispute.
- **Request Body:**
  ```json
  {
    "resolution": "Resolved - Facts Corrected",
    "resolutionNotes": "Updated designation verified against Board HR promotion records."
  }
  ```
- **Response (200 OK):**
  ```json
  {
    "success": true,
    "message": "Dispute resolved as Resolved - Facts Corrected. Record status set to Verified.",
    "verificationStatus": "Verified"
  }
  ```

---

### POST `/api/verification/records/:id/reject`
Formal rejection of an unconfirmed or invalid employment verification request.
- **Access Guard:** Authorized Company Representatives and Admins.
- **Request Body:**
  ```json
  {
    "reason": "Candidate background records did not match verified corporate payroll"
  }
  ```
- **Response (200 OK):**
  ```json
  {
    "success": true,
    "message": "Employment verification record rejected.",
    "verificationStatus": "Rejected"
  }
  ```

---

### GET `/api/verification/records/:id/audits`
Inspects the complete, immutable audit trail for a specific employment verification record.
- **Access Guard:** Associated Employee, Company Representatives, or Admins.
- **Response (200 OK):**
  ```json
  {
    "success": true,
    "verification": {
      "verification_id": "verif-1795938000000",
      "employment_id": "EMP-VERIF-2026-88323",
      "employee_name": "Eleanor Vance"
    },
    "audits": [
      {
        "audit_id": "audit-1795938000001",
        "action": "INVITATION_CREATED",
        "actor_name": "Sarah Jenkins",
        "actor_role": "HR Administrator",
        "details": "Employment verification invitation created for Eleanor Vance for role Lead Distributed Systems Architect.",
        "created_at": "2026-11-29T07:15:00.000Z"
      },
      {
        "audit_id": "audit-1795938000002",
        "action": "ASSOCIATION_ACCEPTED",
        "actor_name": "Eleanor Vance",
        "actor_role": "Employee",
        "details": "Eleanor Vance accepted the formal employment association for Lead Distributed Systems Architect.",
        "created_at": "2026-11-29T07:18:00.000Z"
      },
      {
        "audit_id": "audit-1795938000003",
        "action": "EMPLOYMENT_CONFIRMED",
        "actor_name": "Arthur Sterling",
        "actor_role": "Company Owner",
        "details": "Confirmed designation and tenure dates. Unique Employment ID generated: EMP-VERIF-2026-88323. Status set to Verified.",
        "created_at": "2026-11-29T07:22:00.000Z"
      },
      {
        "audit_id": "audit-1795938000004",
        "action": "CERTIFICATE_UPLOADED",
        "actor_name": "Eleanor Vance",
        "actor_role": "Employee",
        "details": "Official employment certificate (Acme_Global_Relieving_Letter.pdf) uploaded for verification.",
        "created_at": "2026-11-29T07:25:00.000Z"
      },
      {
        "audit_id": "audit-1795938000005",
        "action": "CERTIFICATE_VERIFIED",
        "actor_name": "Sarah Jenkins",
        "actor_role": "HR Administrator",
        "details": "Employment experience certificate certified authentic by Sarah Jenkins.",
        "created_at": "2026-11-29T07:27:00.000Z"
      }
    ]
  }
  ```

---

## 12. Phase 9: Recruitment Offer Verification API

Base Path: `/api/offer-verification`

The Phase 9 Recruitment Offer Verification module provides cryptographic validation, SHA-256 integrity hashing, duplicate document detection, corporate issuer confirmation, and public QR credential verification for job offer letters.

### Privacy Shield Standard
Public QR verification endpoints strictly exclude sensitive financial and personal details:
- **Excluded publicly:** Salary, compensation packages, and internal file paths.
- **Included publicly:** Offer ID, Corporate Identity (Name & Verified Status), Designation, Verification Status, Verification Date, and SHA-256 fingerprint.

### Verification Statuses
- `Pending`: Initial status upon document submission.
- `Under Review`: Automated checks executed; awaiting corporate confirmation.
- `Requires Manual Review`: Document flagged for similarity/duplicate or compliance discrepancy.
- `Verified`: Formally certified authentic by authorized issuer or compliance officer.
- `Rejected`: Flagged as inauthentic, fraudulent, or unrecognized.

---

### POST `/api/offer-verification/upload`
Uploads an offer letter document (PDF, PNG, JPG, JPEG), generates SHA-256 hash, extracts 7 core fields, and checks for duplicates.
- **Access Guard:** Authenticated User (Candidate / Recruiter).
- **Supported Extensions:** `.pdf`, `.png`, `.jpg`, `.jpeg`.
- **Request Body:**
  ```json
  {
    "fileName": "Acme_Official_Offer_Letter.pdf",
    "fileType": "application/pdf",
    "documentContent": "OFFICIAL OFFER...\nCandidate Name: Eleanor Vance\nCompany Name: Acme Global Corporation\nDesignation: Senior Principal Cloud Architect\nSalary: $210,000 / Year\nJoining Date: 2026-06-01\nOffer ID: OFF-ACME-2026-78412\nIssuing Authority: Arthur Sterling (Executive Director)",
    "companyId": "comp-acme-001"
  }
  ```
- **Response (201 Created):**
  ```json
  {
    "success": true,
    "message": "Offer document uploaded and processed successfully.",
    "extracted": {
      "candidateName": "Eleanor Vance",
      "companyName": "Acme Global Corporation",
      "designation": "Senior Principal Cloud Architect",
      "salary": "$210,000 / Year",
      "joiningDate": "2026-06-01",
      "offerId": "OFF-ACME-2026-78412",
      "issuingAuthority": "Arthur Sterling (Executive Director)"
    },
    "documentHash": "e25a784c00334c5fa0bc8d...",
    "verificationStatus": "Pending",
    "isDuplicate": false,
    "similarityScore": 0.00,
    "verification": { ... }
  }
  ```

---

### POST `/api/offer-verification/:id/verify-checks`
Executes automated integrity checks on an uploaded offer record: company registration verification, Offer ID standard format compliance, and SHA-256 duplicate similarity analysis.
- **Access Guard:** Authenticated Candidate, Verifier, or Admin.
- **Response (200 OK):**
  ```json
  {
    "success": true,
    "checks": {
      "isCompanyVerified": true,
      "companyCheckNotes": "Corporate entity is authenticated with verified business registration.",
      "isOfferIdValid": true,
      "offerIdCheckNotes": "Offer ID conforms to enterprise numbering standards.",
      "documentHash": "e25a784c00334c5f...",
      "isDuplicate": false,
      "similarityScore": 0.00
    },
    "verificationStatus": "Under Review"
  }
  ```

---

### POST `/api/offer-verification/:id/confirm-issuer`
Allows authorized company representatives or HR administrators to formally confirm that the offer letter was authentically issued by their enterprise.
- **Access Guard:** Authorized Corporate Signatory / HR Officer (`403 Forbidden` for candidates).
- **Response (200 OK):**
  ```json
  {
    "success": true,
    "message": "Offer letter issuance confirmed and certified authentic.",
    "verificationStatus": "Verified",
    "verificationDate": "2026-11-29T13:20:00.000Z",
    "qrCodeUrl": "/verify-offer.html?id=OFF-ACME-2026-78412"
  }
  ```

---

### POST `/api/offer-verification/:id/manual-review`
Enables compliance officers or enterprise administrators to conduct a manual determination.
- **Access Guard:** Authorized Verifiers, Company Owners, or Platform Admins.
- **Request Body:**
  ```json
  {
    "determination": "Verified",
    "reviewNotes": "Executive board validated candidate offer letter. Complete audit certified."
  }
  ```
- **Response (200 OK):**
  ```json
  {
    "success": true,
    "message": "Manual verification review completed with determination \"Verified\".",
    "verificationStatus": "Verified",
    "verificationDate": "2026-11-29T13:22:00.000Z"
  }
  ```

---

### GET `/api/offer-verification/public/:offerId`
Public verification endpoint accessible by anyone (including anonymous mobile scanners).
- **Security & Privacy Guard:** Strictly omits salary, compensation, and file paths.
- **Response (200 OK):**
  ```json
  {
    "success": true,
    "platform": "Professional Trust & Reputation Platform",
    "publicVerification": {
      "offerId": "OFF-ACME-2026-78412",
      "companyIdentity": {
        "companyName": "Acme Global Corporation",
        "isVerifiedCompany": true,
        "industry": "Enterprise Cloud Architecture"
      },
      "designation": "Senior Principal Cloud Architect",
      "verificationStatus": "Verified",
      "verificationDate": "2026-11-29T13:20:00.000Z",
      "documentHash": "e25a784c00334c5f...",
      "isIssuerConfirmed": true,
      "qrCodeToken": "qr-token-off-acme-2026-78412"
    }
  }
  ```

---

### GET `/api/offer-verification/:id/qr`
Generates a pure vector SVG QR code and direct public verification URL for verified offers.
- **Response (200 OK):**
  ```json
  {
    "success": true,
    "offerId": "OFF-ACME-2026-78412",
    "qrCodeToken": "qr-token-off-acme-2026-78412",
    "verificationStatus": "Verified",
    "publicUrl": "/verify-offer.html?id=OFF-ACME-2026-78412",
    "qrSvg": "<svg xmlns=\"http://www.w3.org/2000/svg\" viewBox=\"0 0 200 200\" width=\"180\" height=\"180\">...</svg>"
  }
  ```

---

### GET `/api/offer-verification/my-offers`
Retrieves all offer verification records uploaded by the authenticated candidate.
- **Access Guard:** Authenticated Candidate.
- **Response (200 OK):**
  ```json
  {
    "success": true,
    "offers": [ ... ]
  }
  ```

---

### GET `/api/offer-verification/company/:companyId`
Retrieves the corporate offer verification and issuer confirmation queue.
- **Access Guard:** Authorized Company Representatives / HR Officers.
- **Response (200 OK):**
  ```json
  {
    "success": true,
    "offers": [ ... ]
  }
  ```

---

### GET `/api/offer-verification/:id/audits`
Inspects the complete, immutable cryptographic audit trail for an offer verification lifecycle.
- **Response (200 OK):**
  ```json
  {
    "success": true,
    "offer": {
      "offer_verif_id": "offer-verif-001",
      "offer_id": "OFF-ACME-2026-78412",
      "candidate_name": "Eleanor Vance",
      "company_name": "Acme Global Corporation",
      "verification_status": "Verified",
      "documentHash": "e25a784c00334c5f..."
    },
    "audits": [
      {
        "audit_id": "audit-off-001",
        "action": "OFFER_UPLOADED",
        "actor_name": "Eleanor Vance",
        "actor_role": "Employee",
        "details": "Uploaded offer letter. Extracted details for Eleanor Vance. SHA-256: e25a784c00334c5f...",
        "created_at": "2026-11-29T07:15:00.000Z"
      },
      {
        "audit_id": "audit-off-002",
        "action": "CHECKS_PERFORMED",
        "actor_name": "Eleanor Vance",
        "actor_role": "Employee",
        "details": "Verification checks executed. Company Verified: true. Offer ID Valid: true. Duplicate: false.",
        "created_at": "2026-11-29T07:18:00.000Z"
      },
      {
        "audit_id": "audit-off-003",
        "action": "ISSUER_CONFIRMED",
        "actor_name": "Arthur Sterling",
        "actor_role": "Company Owner",
        "details": "Employer Arthur Sterling confirmed offer letter issuance authentic.",
        "created_at": "2026-11-29T07:22:00.000Z"
      }
    ]
  }
  ```

---

## 13. Phase 10: Compensation Verification and Sharing API

The Phase 10 Compensation Verification and Sharing system establishes an enterprise-grade, privacy-first compensation management infrastructure featuring:
- **AES-256-GCM Field-Level Encryption:** Sensitive financial metrics (`annual_ctc`, `fixed_compensation`, `variable_compensation`, `bonus`) are encrypted in storage using `aes-256-gcm` with authenticated ciphertext format (`enc:v1:<iv>:<authTag>:<ciphertext>`).
- **Certified Verification Guard:** Strict enforcement of the platform requirement: *"Only verified information should be labelled as verified."* Records self-reported by candidates remain `Pending` / `Unverified` until certified by authorized corporate employers, verified HR professionals, or platform administrators.
- **Granular Candidate Consent & Field-Level Access Control:** Candidates retain total sovereignty over what compensation fields are exposed (e.g. share Annual CTC and Fixed Base, but redact Variable and Bonus to `null`).
- **Time-To-Live (TTL) Access Tokens:** Expiring cryptographic access tokens (`comp-grant-...`) with automated expiration enforcement.
- **Immediate Candidate Revocation:** Real-time revocation capability that immediately invalidates active tokens.
- **Zero Public Salary Exposure:** All compensation endpoints require authentication and authorization; salary data is strictly shielded from unauthenticated access.
- **Immutable Consent Audit Ledger:** Tamper-evident audit logging for every profile creation, update, verification determination, HR access request, candidate approval, data viewing event, and revocation.

---

### POST `/api/compensation/profile`
Creates or updates the authenticated employee's compensation profile. All financial values are automatically encrypted with AES-256-GCM before storage.
- **Authentication:** Required (`Employee`, `User`)
- **Headers:** `Authorization: Bearer <JWT>`
- **Request Body:**
  ```json
  {
    "companyName": "Acme Global Corporation",
    "currency": "USD",
    "annualCtc": "$205,000 / Year",
    "fixedCompensation": "$175,000 / Year",
    "variableCompensation": "$30,000 / Year (Performance-Linked)",
    "bonus": "$20,000 Signing Bonus",
    "effectiveDate": "2025-01-01"
  }
  ```
- **Response (200 OK / 201 Created):**
  ```json
  {
    "success": true,
    "message": "Employee compensation profile created successfully.",
    "compensation": {
      "compensationId": "comp-rec-1795940143000",
      "userId": "usr-employee-001",
      "companyName": "Acme Global Corporation",
      "currency": "USD",
      "annualCtc": "$205,000 / Year",
      "fixedCompensation": "$175,000 / Year",
      "variableCompensation": "$30,000 / Year (Performance-Linked)",
      "bonus": "$20,000 Signing Bonus",
      "effectiveDate": "2025-01-01",
      "verificationStatus": "Pending",
      "isVerified": false
    }
  }
  ```

---

### GET `/api/compensation/profile`
Retrieves the authenticated candidate's own decrypted compensation profile, verification credentials, and metadata.
- **Authentication:** Required (`Employee`, `User`)
- **Headers:** `Authorization: Bearer <JWT>`
- **Response (200 OK):**
  ```json
  {
    "success": true,
    "compensation": {
      "compensationId": "comp-rec-1795940143000",
      "userId": "usr-employee-001",
      "companyName": "Acme Global Corporation",
      "currency": "USD",
      "annualCtc": "$205,000 / Year",
      "fixedCompensation": "$175,000 / Year",
      "variableCompensation": "$30,000 / Year (Performance-Linked)",
      "bonus": "$20,000 Signing Bonus",
      "effectiveDate": "2025-01-01",
      "verificationStatus": "Verified",
      "isVerified": true,
      "verifiedByName": "Sarah Jenkins",
      "verifiedByCompany": "Acme Global Corporation",
      "verificationDate": "2026-11-29T08:15:00.000Z",
      "verificationNotes": "Certified authentic against payroll records."
    }
  }
  ```

---

### POST `/api/compensation/verify`
Certifies an employee's compensation record as `Verified` or `Unverified`.
- **Role Guard:** Strictly restricted to `HR`, `Company`, `Employer`, or `Admin` roles. Employees attempting to self-verify their own records receive `403 Forbidden`.
- **Request Body:**
  ```json
  {
    "userId": "usr-employee-001",
    "determination": "Verified",
    "verificationNotes": "Certified authentic against payroll records and corporate tax filings."
  }
  ```
- **Response (200 OK):**
  ```json
  {
    "success": true,
    "message": "Employee compensation profile determination set to \"Verified\".",
    "verificationStatus": "Verified",
    "isVerified": true,
    "verificationDate": "2026-11-29T08:15:30.000Z"
  }
  ```

---

### POST `/api/compensation/requests`
Submits a formal request from an authorized HR representative or enterprise recruiter to access a candidate's verified compensation package.
- **Role Guard:** Restricted to `HR`, `Company`, `Employer`, or `Admin`.
- **Anti-Spam / Concurrency Guard:** Blocks duplicate pending requests to the same candidate (`409 Conflict`).
- **Request Body:**
  ```json
  {
    "employeeId": "usr-employee-001",
    "purpose": "Staff Distributed Systems Architect offer calibration and salary benchmarking.",
    "shareAnnualCtc": true,
    "shareFixedCompensation": true,
    "shareVariableCompensation": false,
    "shareBonus": false
  }
  ```
- **Response (201 Created):**
  ```json
  {
    "success": true,
    "message": "Compensation access request submitted successfully. Awaiting employee consent.",
    "requestId": "comp-req-1795940192002",
    "status": "Pending"
  }
  ```

---

### GET `/api/compensation/requests/employee`
Retrieves all incoming compensation access requests for the authenticated candidate.
- **Authentication:** Required (`Employee`, `User`)
- **Response (200 OK):**
  ```json
  {
    "success": true,
    "requests": [
      {
        "requestId": "comp-req-1795940192002",
        "requesterName": "Sarah Jenkins",
        "requesterEmail": "hr@trustplatform.com",
        "requesterRole": "HR Administrator",
        "requesterCompanyName": "Acme Global Corporation",
        "purpose": "Staff Distributed Systems Architect offer calibration and salary benchmarking.",
        "status": "Pending",
        "createdAt": "2026-11-29T08:16:00.000Z"
      }
    ]
  }
  ```

---

### GET `/api/compensation/requests/hr`
Retrieves all outgoing compensation access requests initiated by the authenticated HR professional's enterprise.
- **Authentication:** Required (`HR`, `Company`, `Employer`, `Admin`)
- **Response (200 OK):**
  ```json
  {
    "success": true,
    "requests": [
      {
        "requestId": "comp-req-1795940192002",
        "employeeName": "Eleanor Vance",
        "purpose": "Staff Distributed Systems Architect offer calibration and salary benchmarking.",
        "status": "Pending",
        "accessToken": null,
        "expiresAt": null
      }
    ]
  }
  ```

---

### POST `/api/compensation/requests/:requestId/respond`
Candidate consent endpoint. Allows the candidate to approve (with granular field-level access controls and custom TTL) or reject an access request.
- **Authentication:** Required (`Employee`, `User` - owner only)
- **Approve Request Body:**
  ```json
  {
    "action": "Approve",
    "shareAnnualCtc": true,
    "shareFixedCompensation": true,
    "shareVariableCompensation": false,
    "shareBonus": false,
    "expiresInHours": 48
  }
  ```
- **Approve Response (200 OK):**
  ```json
  {
    "success": true,
    "message": "Compensation access granted successfully with field-level controls. Valid for 48 hours.",
    "status": "Approved",
    "accessToken": "comp-grant-9a4f210e7b8c...",
    "expiresAt": "2026-12-01T08:16:00.000Z"
  }
  ```
- **Reject Request Body:**
  ```json
  {
    "action": "Reject",
    "rejectionReason": "Candidate declined compensation sharing for this role."
  }
  ```
- **Reject Response (200 OK):**
  ```json
  {
    "success": true,
    "message": "Compensation access request declined.",
    "status": "Rejected"
  }
  ```

---

### POST `/api/compensation/requests/:requestId/revoke`
Immediately revokes an active compensation access grant.
- **Authentication:** Required (`Employee`, `User` - owner only)
- **Request Body:**
  ```json
  {
    "revocationReason": "Offer negotiation concluded. Access revoked."
  }
  ```
- **Response (200 OK):**
  ```json
  {
    "success": true,
    "message": "Compensation access grant revoked immediately.",
    "status": "Revoked",
    "revokedAt": "2026-11-29T08:17:00.000Z"
  }
  ```

---

### GET `/api/compensation/shared/:tokenOrRequestId`
HR / Recruiter access endpoint to view shared candidate compensation.
- **Security Protections:**
  1. **Token / Request Validation:** Verifies active grant exists.
  2. **TTL Guard:** Expired grants are blocked with `410 Gone`.
  3. **Revocation Guard:** Revoked grants are blocked with `403 Forbidden`.
  4. **Field-Level Isolation:** Non-consented fields are strictly redacted and returned as `null`.
  5. **Audit Logging:** Logs a `DATA_ACCESSED` entry with requester metadata.
- **Response (200 OK):**
  ```json
  {
    "success": true,
    "compensation": {
      "annualCtc": "$205,000 / Year",
      "fixedCompensation": "$175,000 / Year",
      "variableCompensation": null,
      "bonus": null,
      "currency": "USD",
      "effectiveDate": "2025-01-01",
      "companyName": "Acme Global Corporation",
      "verificationStatus": "Verified",
      "isVerified": true,
      "verifiedByName": "Sarah Jenkins",
      "verifiedByCompany": "Acme Global Corporation"
    },
    "grant": {
      "purpose": "Staff Distributed Systems Architect offer calibration and salary benchmarking.",
      "expiresAt": "2026-12-01T08:16:00.000Z",
      "accessCount": 1
    }
  }
  ```

---

### GET `/api/compensation/history`
Retrieves complete sharing history, active grants, and immutable cryptographic audit trail for the authenticated candidate.
- **Authentication:** Required (`Employee`, `User`)
- **Response (200 OK):**
  ```json
  {
    "success": true,
    "history": [
      {
        "requestId": "comp-req-1795940192002",
        "requesterName": "Sarah Jenkins",
        "requesterCompanyName": "Acme Global Corporation",
        "purpose": "Staff Distributed Systems Architect offer calibration...",
        "status": "Revoked",
        "createdAt": "2026-11-29T08:16:00.000Z",
        "revokedAt": "2026-11-29T08:17:00.000Z"
      }
    ],
    "auditTrail": [
      {
        "audit_id": "audit-comp-001",
        "action": "PROFILE_CREATED",
        "actor_name": "Eleanor Vance",
        "actor_role": "Employee",
        "details": "Employee compensation profile created with AES-256 field encryption.",
        "created_at": "2026-11-29T08:14:00.000Z"
      },
      {
        "audit_id": "audit-comp-002",
        "action": "COMPENSATION_VERIFIED",
        "actor_name": "Sarah Jenkins",
        "actor_role": "HR Administrator",
        "details": "Compensation record determination set to \"Verified\" by Sarah Jenkins.",
        "created_at": "2026-11-29T08:15:00.000Z"
      },
      {
        "audit_id": "audit-comp-003",
        "action": "REQUEST_SUBMITTED",
        "actor_name": "Sarah Jenkins",
        "actor_role": "HR Administrator",
        "details": "Compensation access request submitted for Eleanor Vance.",
        "created_at": "2026-11-29T08:16:00.000Z"
      },
      {
        "audit_id": "audit-comp-004",
        "action": "CONSENT_GRANTED",
        "actor_name": "Eleanor Vance",
        "actor_role": "Employee",
        "details": "Candidate granted compensation access with TTL 48h.",
        "created_at": "2026-11-29T08:16:30.000Z"
      },
      {
        "audit_id": "audit-comp-005",
        "action": "DATA_ACCESSED",
        "actor_name": "Sarah Jenkins",
        "actor_role": "HR Administrator",
        "details": "HR user Sarah Jenkins accessed shared compensation record.",
        "created_at": "2026-11-29T08:16:45.000Z"
      },
      {
        "audit_id": "audit-comp-006",
        "action": "CONSENT_REVOKED",
        "actor_name": "Eleanor Vance",
        "actor_role": "Employee",
        "details": "Candidate immediately revoked active compensation access grant.",
        "created_at": "2026-11-29T08:17:00.000Z"
      }
    ]
  }
  ```

---

## 15. Phase 12: AI-Powered Professional Trust System API

The Phase 12 AI-Powered Professional Trust System integrates machine learning, natural language processing, computer vision, and multi-tier similarity forensics into the platform through an independent Python FastAPI microservice (port 8000) connected to Node.js (port 5000) over secure REST interfaces.

### Core Ethical & Safety Constraints
1. **Never Expose API Keys in Frontend Code:** All provider credentials (Google Gemini API keys, Ollama endpoints) remain exclusively in backend configuration.
2. **HR Approval Requirement:** AI assists in refining grammar and structuring feedback, but the HR professional must review and explicitly approve all generated content before saving or publishing.
3. **Strict No-Hallucination Guard:** AI must not invent achievements, performance facts, or metrics not provided in HR observation notes.
4. **Advisory Role Only:** AI must not independently publish negative reviews, determine employee worth, confirm fraud, or blacklist accounts. All suspicious cases are routed to human administrators for investigation.
5. **Multi-Provider Architecture:** Seamlessly supports Google Gemini API, local Ollama LLMs, and a built-in deterministic Heuristic NLP engine for zero-dependency offline reliability.

---

### GET `/api/ai/providers/status`
Inspects active AI providers and runtime availability without leaking secret credentials.
- **Authentication:** Required (`JWT`)
- **Response (200 OK):**
  ```json
  {
    "success": true,
    "activeProvider": "heuristic",
    "providers": {
      "gemini": {
        "available": false,
        "type": "Cloud LLM (Google Gemini API)"
      },
      "ollama": {
        "available": false,
        "type": "Local LLM (Ollama)"
      },
      "heuristic": {
        "available": true,
        "type": "Built-in High-Performance NLP Engine (Offline / Always Ready)"
      }
    }
  }
  ```

---

### POST `/api/ai/review-assistant`
**AI Module 1: Employee Review Assistant.** Transforms raw HR performance observations into an executive, structured review draft while enforcing no-hallucination rules.
- **Authentication:** Required (`HR`, `Company`, `Employer`, `Admin`)
- **Request Body:**
  ```json
  {
    "observations": "Works hard, good at backend APIs, delivered microservices on time, needs to fix response delays on slack.",
    "designation": "Staff Distributed Systems Architect",
    "categoryRatings": {
      "technicalSkills": 5,
      "communication": 3,
      "teamwork": 4
    },
    "provider": "auto"
  }
  ```
- **Response (200 OK):**
  ```json
  {
    "success": true,
    "assistantResult": {
      "provider": "heuristic",
      "structuredDraft": {
        "jobResponsibilities": "Serves as Staff Distributed Systems Architect, accountable for end-to-end deliverables...",
        "employeeStrengths": "• Demonstrates advanced proficiency in backend APIs...",
        "keyAchievements": "• Delivered microservices on time...",
        "majorContributions": "Applied structured problem-solving to departmental operations...",
        "areasOfImprovement": "• Is encouraged to proactively address response delays on slack...",
        "overallProfessionalFeedback": "Exhibits sustained dedication and high work velocity..."
      },
      "grammarImprovements": [
        "Aligned bullet points to active voice executive tense.",
        "Standardized punctuation, casing, and professional syntax."
      ],
      "suggestedWording": [
        { "original": "good at", "suggested": "demonstrates advanced proficiency in" },
        { "original": "works hard", "suggested": "exhibits sustained dedication and high work velocity" }
      ],
      "factualIntegrityVerified": true,
      "approvalRequired": true,
      "notice": "All generated feedback is sourced strictly from HR notes. HR approval is required before submission."
    },
    "hrApprovalRequired": true,
    "safetyGuard": "AI does not publish reviews independently. Content must be approved by HR."
  }
  ```

---

### POST `/api/ai/moderation/check`
**AI Module 2: Review Content Moderation.** Evaluates review text for abusive language, personal attacks, discriminatory remarks, defamatory allegations, and irrelevant PII.
- **Authentication:** Required (`JWT`)
- **Request Body:**
  ```json
  {
    "textContent": "This incompetent fool is an idiot and a thief who stole money. Call his private phone at 555-019-2834.",
    "reviewType": "employee_review"
  }
  ```
- **Response (200 OK):**
  ```json
  {
    "success": true,
    "reviewType": "employee_review",
    "moderation": {
      "provider": "heuristic",
      "isFlagged": true,
      "riskScore": 0.9,
      "riskLevel": "Critical",
      "flaggedCategories": [
        "Abusive Language",
        "Personal Attacks",
        "Potentially Defamatory Content",
        "Irrelevant Personal Information"
      ],
      "moderationReasons": [
        "Abusive Language detected: matches 'idiot'",
        "Personal Attack detected: matches 'incompetent fool'",
        "Potentially Defamatory Allegation detected: matches 'thief'",
        "Irrelevant Personal Data (PII) detected: Personal Mobile / Phone Number"
      ],
      "requiresHumanModeration": true,
      "suggestedAction": "FLAG_FOR_HUMAN_REVIEW",
      "complianceNote": "AI acts exclusively as an assistive filter. Reviews are queued for human moderation and never auto-deleted."
    },
    "policy": "AI only flags questionable reviews for human compliance officers; it does not delete or ban users automatically."
  }
  ```

---

### POST `/api/ai/offer-analysis`
**AI Module 3: Offer Letter Analysis (PaddleOCR & OpenCV).** Performs forensic computer vision analysis and document OCR to extract 6 core fields and detect suspicious manipulation.
- **Authentication:** Required (`HR`, `Company`, `Employer`, `Admin`)
- **Request Body:**
  ```json
  {
    "textContent": "Acme Global Corporation\nOfficial Employment Offer\nDear Eleanor Vance,\nWe are pleased to extend an offer for Staff Distributed Systems Architect.\nCompensation: $185,000 / Year.\nJoining Date: 2026-03-01.\nOffer ID: OFF-ACME-2026-78412.",
    "fileName": "official_offer.pdf",
    "companyDomain": "acmeglobal.com"
  }
  ```
- **Response (200 OK):**
  ```json
  {
    "success": true,
    "engine": "OpenCV Forensics + Regex NLP",
    "extractedFields": {
      "companyName": "Acme Global Corporation",
      "candidateName": "Eleanor Vance",
      "offerId": "OFF-ACME-2026-78412",
      "designation": "Staff Distributed Systems Architect",
      "compensation": "$185,000 / Year",
      "joiningDate": "2026-03-01"
    },
    "isSuspicious": false,
    "manipulationScore": 0.0,
    "computerVisionIndicators": [],
    "documentInconsistencies": [],
    "recommendedAction": "PROCEED_TO_ISSUER_CONFIRMATION",
    "complianceNotice": "Analysis is an assistive recommendation. All determinations require human HR or admin sign-off."
  }
  ```

---

### POST `/api/ai/duplicate-check`
**AI Module 4: 4-Layer Duplicate Detection Engine.** Combines cryptographic SHA-256 hashing, perceptual image hashing (dHash), token Jaccard similarity, and semantic 3-gram cosine vectors.
- **Authentication:** Required (`HR`, `Company`, `Employer`, `Admin`)
- **Request Body:**
  ```json
  {
    "document1": {
      "text": "Acme Global Corporation Offer Letter for Senior Cloud Architect.",
      "sha256": "a1b2c3d4..."
    },
    "document2": {
      "text": "Acme Global Corporation Offer Letter for Senior Cloud Architect.",
      "sha256": "a1b2c3d4..."
    }
  }
  ```
- **Response (200 OK):**
  ```json
  {
    "success": true,
    "isDuplicate": true,
    "compositeSimilarity": 1.0,
    "matchType": "EXACT_BIT_DUPLICATE",
    "layerBreakdown": {
      "layer1_sha256": {
        "score": 1.0,
        "exactMatch": true,
        "hash1": "a1b2c3d4...",
        "hash2": "a1b2c3d4..."
      },
      "layer2_perceptualHash": {
        "score": 0.0,
        "phash1": null,
        "phash2": null,
        "visualCollision": false
      },
      "layer3_textSimilarity": {
        "score": 1.0,
        "metric": "Jaccard Token Overlap"
      },
      "layer4_semanticSimilarity": {
        "score": 1.0,
        "metric": "Character 3-Gram Cosine Vector"
      }
    },
    "recommendation": "FLAG_COLLISION_DUPLICATE"
  }
  ```

---

### POST `/api/ai/fraud-intelligence`
**AI Module 5: Recruitment Fraud Intelligence.** Evaluates aggregate hiring patterns across 4 dimensions: suspicious offer terms, company impersonation, duplicate document collisions, and abnormal recruitment velocity.
- **Authentication:** Required (`HR`, `Company`, `Employer`, `Admin`)
- **Request Body:**
  ```json
  {
    "company": {
      "companyName": "Suspicious Enterprise Corp",
      "contactEmail": "recruiter.scam@gmail.com",
      "verificationStatus": "Pending"
    },
    "offers": [
      {
        "offerId": "OFF-FAKE-001",
        "designation": "Intern Frontend",
        "compensation": "$450,000 / Year",
        "isSuspicious": true
      }
    ],
    "duplicateCollisions": [
      { "collisionId": "col-1", "similarity": 0.98 }
    ],
    "activityMetrics": { "offersIssued24h": 28 }
  }
  ```
- **Response (200 OK):**
  ```json
  {
    "success": true,
    "riskScore": 100,
    "riskLevel": "Critical",
    "explainableIndicators": [
      {
        "code": "OUTLIER_COMPENSATION_PATTERN",
        "dimension": "Suspicious Offer Patterns",
        "severity": "High",
        "scoreImpact": 25,
        "title": "Abnormal Salary to Designation Ratio",
        "explanation": "Offer OFF-FAKE-001 specifies extreme compensation '$450,000 / Year' for junior role 'Intern Frontend'."
      },
      {
        "code": "UNVERIFIED_FREE_EMAIL_IMPERSONATION",
        "dimension": "Repeated Company Impersonation",
        "severity": "High",
        "scoreImpact": 30,
        "title": "Corporate Entity Using Free Public Webmail",
        "explanation": "Organization operates with unverified free webmail 'recruiter.scam@gmail.com' instead of an official domain."
      },
      {
        "code": "MULTI_CANDIDATE_DOCUMENT_REUSE",
        "dimension": "Duplicate Documents",
        "severity": "Medium",
        "scoreImpact": 15,
        "title": "Reused Offer Letter Across 1 Candidates",
        "explanation": "The exact same document hash or high perceptual similarity score was detected across different submissions."
      },
      {
        "code": "ABNORMAL_RECRUITMENT_VELOCITY",
        "dimension": "Unusual Recruitment Activities",
        "severity": "Medium",
        "scoreImpact": 20,
        "title": "Unusual Burst of Recruitment Offers",
        "explanation": "28 offer letters issued within 24 hours, exceeding normal enterprise hiring velocity thresholds."
      }
    ],
    "totalIndicators": 4,
    "recommendedAction": "FLAG_FOR_COMPLIANCE_INVESTIGATION",
    "ethicalGuardrail": "AI generates explainable risk indicators for human reviewers. AI does not confirm fraud or blacklist accounts automatically."
  }
  ```

---

### GET `/api/ai/career-insights`
**AI Module 6: Career Development Insights.** Analyzes verified professional records (skills, tenure, ratings, education) to generate targeted skill development paths, curated credentials, and milestone roadmaps.
- **Authentication:** Required (`Employee`, `User`, `Admin`)
- **Headers:** `Authorization: Bearer <JWT>`
- **Response (200 OK):**
  ```json
  {
    "success": true,
    "insights": {
      "provider": "heuristic",
      "currentDesignation": "Staff Distributed Systems Architect",
      "skillsToImprove": [
        {
          "skill": "Distributed Systems Architecture",
          "category": "Technical",
          "priority": "High",
          "reason": "Essential for Staff / Principal Engineering transitions."
        },
        {
          "skill": "Cloud-Native Infrastructure (Kubernetes/Terraform)",
          "category": "DevOps",
          "priority": "Medium",
          "reason": "Accelerates deployment velocity and production observability."
        },
        {
          "skill": "Cross-Functional Technical Mentorship",
          "category": "Leadership",
          "priority": "High",
          "reason": "Demonstrated multiplier effect for engineering teams."
        }
      ],
      "learningRecommendations": [
        {
          "topic": "Designing Data-Intensive Applications",
          "resourceType": "Curated Reading & Architecture Patterns",
          "estimatedTime": "40 Hours",
          "description": "Deep-dive into distributed consensus, storage engines, and partition tolerance."
        },
        {
          "topic": "Certified Kubernetes Application Developer (CKAD)",
          "resourceType": "Industry Certification",
          "estimatedTime": "60 Hours",
          "description": "Hands-on container orchestration mastery."
        }
      ],
      "careerDevelopmentOpportunities": [
        {
          "roleTitle": "Principal Systems Architect",
          "timeline": "12-18 Months",
          "transitionDifficulty": "Medium",
          "keyMilestones": [
            "Lead org-wide scalability refactor",
            "Mentor 3 senior engineers"
          ]
        }
      ],
      "professionalGrowthInsights": {
        "strengthsSummary": "Based on verified ratings (4.9/5.0) and tenure, the candidate shows exceptional technical reliability...",
        "currentTrajectory": "Ascending / High Potential",
        "recommendedCadence": "Quarterly Skill Milestone Reviews"
      },
      "ethicalCompliance": "This assessment provides development guidance only. It does not calculate employee worth or determine compensation eligibility."
    },
    "privacyNotice": "Generated exclusively from authorized records. Information is private to the candidate.",
    "ethicalGuardrail": "AI provides developmental recommendations only. It does not calculate employee worth."
  }
  ```







