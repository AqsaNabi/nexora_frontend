# 🚀 Nexora — AI-Powered HR Automation System

<p align="center">

**Transforming Traditional HR Operations into Intelligent, Automated Workflows**

An AI-powered HR platform designed to simplify recruitment, streamline employee communication, and make organizational policies accessible through intelligent automation.

</p>

---

## 🌟 The Problem: HR Operations Are Becoming More Complex

Human Resource Management is one of the most important functions of any organization. However, many HR teams still depend on time-consuming manual processes that reduce productivity and make employee management more challenging.

Some of the common problems faced by HR professionals include:

- **Time-consuming recruitment:** Creating job descriptions, collecting resumes, and reviewing hundreds of applications manually.
- **Difficult candidate evaluation:** Identifying the most suitable candidates from a large pool of applicants.
- **Inefficient communication:** Preparing announcements and distributing important updates to the right employees.
- **Scattered policy information:** Managing multiple HR policy documents across different files and locations.
- **Repetitive employee queries:** Answering the same questions about leave, attendance, and organizational policies repeatedly.
- **Lack of intelligent automation:** Performing routine HR tasks that could otherwise be simplified using AI.

These challenges create unnecessary workload for HR teams and make it difficult to maintain an efficient, employee-friendly workplace.

## 💡 Introducing Nexora

**Nexora is an AI-powered HR Automation System built to make HR operations smarter, faster, and more efficient.**

Nexora brings recruitment, employee communication, and policy management together in one centralized platform.

By combining Large Language Models (LLMs), Applicant Tracking System (ATS) scoring, automated email notifications, PostgreSQL, pgvector, and Retrieval-Augmented Generation (RAG), Nexora reduces repetitive HR work and improves the overall employee experience.

Instead of spending hours on manual tasks, HR professionals can focus on strategic decisions, employee engagement, and organizational growth.

### ✨ Our Vision

To create an intelligent HR ecosystem where technology handles repetitive processes, information is easily accessible, and both HR professionals and employees can work more efficiently.

---

## 🎯 What Nexora Offers

Nexora is divided into **two major components**:

<details>
<summary><strong>👩‍💼 HR Module</strong></summary>

A dedicated workspace for HR professionals to manage recruitment, announcements, events, and organizational policies.

It consists of three major modules:

- Recruitment & Applicant Tracking System (ATS)
- Events & Announcements
- HR Policy Management

</details>

<details>
<summary><strong>👨‍💻 Employee Module</strong></summary>

A personalized employee workspace that provides access to organizational announcements and an intelligent policy chatbot.

Employees can:

- Access their dashboard after login.
- View announcements relevant to their designation.
- Receive important updates through email.
- Ask questions about organizational policies using the AI chatbot.

</details>

---

# 🔐 Authentication & User Management

Nexora provides a Login and Registration system to ensure that users can securely access the platform.

### Registration

New users can create an account by providing the required information, such as:

- Full name
- Employee ID
- Email address
- Designation
- Mobile number
- Password

User information is stored in PostgreSQL, and passwords are handled using secure password-hashing practices.

### Login

Registered users can authenticate using their credentials.

After successful authentication, users are directed to their respective dashboards based on their roles.

### Role-Based Access

Nexora supports two primary roles:

| Role | Access |
|---|---|
| HR | Recruitment, ATS evaluation, announcements, events, and policy management |
| Employee | Employee dashboard, announcements, and policy chatbot |

This separation helps ensure that users access only the features intended for their role.

---

# 🧩 HR Module — Intelligent HR Management

The HR module is the central workspace for automating important HR activities.

## 1. Recruitment & Applicant Tracking System (ATS)

**From job description creation to candidate shortlisting — Nexora simplifies the recruitment journey.**

Recruitment often involves manually creating job descriptions, collecting resumes, and evaluating candidates. Nexora uses AI to automate these initial stages.

### 📝 AI-Powered Job Description Generation

HR professionals enter a prompt describing the job requirements.

The LLM transforms the prompt into a professional, structured, and attractive job description.

The generated description can include:

- Job title and overview
- Required skills
- Responsibilities
- Experience requirements
- Educational qualifications
- Preferred candidate profile

### 🔗 Google Form Job Application

Nexora generates a Google Form application link associated with the job description.

HR professionals can share this link through LinkedIn, job portals, company websites, or other recruitment platforms.

Candidates can use the form to submit their application and resume.

### 📄 Resume Processing

When a candidate submits an application:

1. The resume is collected.
2. Candidate information is extracted.
3. Relevant details are stored in PostgreSQL.
4. The application is associated with the corresponding job description.

### 📊 AI-Assisted ATS Scoring

Nexora evaluates the candidate's resume against the job description.

The ATS scoring process considers factors such as:

- Required skills
- Relevant experience
- Educational qualifications
- Job-related keywords
- Overall profile relevance

A matching score is calculated to help HR understand how closely a candidate's profile aligns with the job requirements.

### 🎯 Candidate Shortlisting

HR professionals can review candidates and their ATS scores through the recruitment dashboard.

Candidates can be shortlisted based on their suitability for the position and selected for further interview rounds.

**Recruitment Workflow**

```text
HR Prompt
   ↓
AI Job Description
   ↓
Google Form Link
   ↓
Candidate Application
   ↓
Resume Collection
   ↓
Candidate Data Storage
   ↓
ATS Score Calculation
   ↓
Candidate Shortlisting
   ↓
Interview Selection
```

---

## 2. Events & Announcements

**Keeping every employee informed — with the power of AI.**

Effective communication is essential for a productive workplace. Nexora makes it easier for HR professionals to create and distribute announcements.

### ✍️ AI-Generated Announcements

HR professionals provide a prompt describing an event or announcement.

The LLM generates attractive and professional announcement content for activities such as:

- Company events
- Workshops and training sessions
- Employee celebrations
- Holiday announcements
- Meetings
- Organizational updates
- Important HR notifications

### 👥 Targeted Employee Communication

HR can select the intended audience for an announcement.

Supported audience groups include:

- Managers
- Team Leaders
- All Employees

This helps ensure that announcements reach the appropriate employees.

### 📢 Employee Dashboard Notifications

Announcements are stored in PostgreSQL and displayed on the employee dashboard.

Employees can view announcements relevant to their designation, along with updates intended for the entire organization.

### 📧 Automated Email Notifications with Brevo

Nexora integrates **Brevo** for automated email delivery.

After an announcement is approved, the system can send the announcement details to selected employees through Brevo.

This provides an additional communication channel beyond the employee dashboard.

**Announcement Workflow**

```text
HR Prompt
   ↓
AI Announcement Generation
   ↓
HR Review
   ↓
Audience Selection
   ↓
Announcement Saved
   ↓
Employee Dashboard
   ↓
Brevo Email Notification
```

---

## 3. HR Policy Management

**Making organizational knowledge accessible through intelligent search.**

HR policies are essential for maintaining organizational standards. However, employees often struggle to find the information they need within lengthy policy documents.

Nexora solves this problem using document processing, vector embeddings, and Retrieval-Augmented Generation.

### 📂 Policy Upload & Storage

HR professionals can upload policy documents, including:

- Leave policies
- Attendance policies
- Work-from-home policies
- Employee conduct policies
- Recruitment policies
- Training policies
- Other organizational guidelines

Uploaded documents are stored in PostgreSQL for centralized management.

### ⚙️ Intelligent Document Processing

After upload, policy documents are processed through an ingestion pipeline.

The system:

1. Extracts text from the document.
2. Identifies relevant sections.
3. Divides the content into meaningful chunks.
4. Generates embeddings for each chunk.
5. Stores the chunks, embeddings, and metadata in pgvector.

### 🧠 PostgreSQL + pgvector

Nexora uses PostgreSQL as its primary database.

The pgvector extension enables vector storage and semantic similarity search directly within PostgreSQL.

Policy embeddings represent the meaning of policy text in numerical vector form.

This allows Nexora to retrieve relevant policy sections based on the meaning of an employee's question, rather than relying only on exact keyword matches.

### 💬 RAG-Based Policy Chatbot

The Employee module includes an AI-powered policy chatbot based on Retrieval-Augmented Generation.

Employees can ask questions such as:

- What is the annual leave policy?
- How many days of leave are available?
- What are the attendance rules?
- What is the work-from-home policy?
- How can I request leave?

The chatbot retrieves relevant policy chunks from pgvector and provides them to the LLM as context.

The LLM then generates a natural-language answer grounded in the retrieved organizational policy information.

**RAG Workflow**

```text
HR Uploads Policy
       ↓
PostgreSQL Storage
       ↓
Text Extraction
       ↓
Text Chunking
       ↓
Embedding Generation
       ↓
pgvector Storage
       ↓
Employee Question
       ↓
Question Embedding
       ↓
Semantic Similarity Search
       ↓
Relevant Policy Retrieval
       ↓
LLM Context Processing
       ↓
Policy-Based Answer
```

---

# 👨‍💻 Employee Module — A Smarter Employee Experience

The Employee module provides a personalized dashboard where employees can access important organizational information and HR services.

### Employee Dashboard

Employees can log in and access their personalized workspace.

### Announcements

Employees can view announcements relevant to their designation and receive important organizational updates.

### Email Notifications

Important announcements can also be delivered through Brevo, helping employees stay informed outside the dashboard.

### AI Policy Assistant

Employees can interact with the RAG chatbot to obtain answers to policy-related questions.

Instead of searching through lengthy documents manually, employees can ask questions in natural language and receive relevant information from the organization's policies.

---

# 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend development |
| Streamlit | Frontend and dashboards |
| FastAPI | REST API development |
| PostgreSQL | Relational database |
| pgvector | Vector storage and semantic search |
| Large Language Models | AI content generation and policy answers |
| Embedding Models | Semantic representation of policy content |
| Google Forms | Candidate application collection |
| Brevo | Automated email notifications |
| JWT | Authentication and protected API access |
| Render | Application and database deployment |
| Git & GitHub | Version control |

---

# 🏗️ Project Architecture

Nexora follows a modular backend architecture designed for maintainability and scalability.

```text
Streamlit Frontend
        |
        v
FastAPI Routes
        |
        v
Service Layer
        |
        +----------------------+
        |                      |
        v                      v
Business Logic           AI / LLM Models
        |                      |
        +-----------+----------+
                    |
                    v
              Repository Layer
                    |
                    v
             PostgreSQL Database
                    |
                    +----------------+
                    |                |
                    v                v
              Relational Data    pgvector
```

### Routes

Handle API requests, validate input, and apply authentication dependencies.

### Services

Contain business logic and coordinate recruitment, announcement, email, policy ingestion, and RAG operations.

### Repositories

Manage database interactions such as inserting, updating, retrieving, and searching records.

### AI Models

Handle LLM generation, embedding creation, resume analysis, and policy answer generation.

---

# 🗄️ Database Architecture

PostgreSQL is the primary database used throughout Nexora.

It stores:

- User registration and account information
- Employee details
- Job descriptions
- Candidate applications
- Resume information and ATS scores
- Announcements and their target audiences
- Uploaded HR policy documents
- Policy chunks and associated metadata

The pgvector extension stores policy embeddings and supports semantic similarity search for the RAG chatbot.

This combination enables Nexora to manage structured HR records and AI-powered document retrieval within a unified database system.

---

# 🚀 Deployment

Nexora can be deployed using Render or other compatible hosting platforms.

The application can be deployed with separate frontend and backend services, connected to a PostgreSQL database.

The deployment architecture supports:

- FastAPI backend hosting
- Streamlit frontend hosting
- PostgreSQL database hosting
- Secure configuration of application credentials
- External integrations for Google Forms and Brevo

---

# 🔮 Future Enhancements

Nexora can be extended with additional intelligent HR capabilities:

- AI-powered interview question generation
- Automated interview scheduling
- Candidate interview feedback analysis
- Advanced recruitment analytics
- Employee performance management
- Leave management automation
- Attendance tracking
- Employee onboarding workflows
- Multilingual policy chatbot
- Advanced HR analytics dashboard
- Policy source citations and page-level references
- Enhanced role-based access control

---

# 🌱 Conclusion

Nexora is more than an HR management platform — it is an intelligent automation ecosystem designed to simplify the way organizations recruit, communicate, and manage employee knowledge.

By combining AI-powered recruitment, ATS scoring, automated announcements, Brevo email integration, PostgreSQL, pgvector, and RAG, Nexora bridges the gap between traditional HR operations and modern intelligent automation.

It empowers HR professionals to work smarter, enables employees to access information faster, and creates a more efficient and connected workplace.

<p align="center">

### Nexora

**Smarter HR. Simplified Workflows. Intelligent Employee Experience.**

</p>
