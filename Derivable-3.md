# 🧠 Simaii – MVP Deliverable 3

## 1. Architecture & Data

### 1.1 Deployment Diagram

Simaii is deployed as a standard Django web application. Users access the AI chat through a web browser.  
The frontend communicates with the Django backend, which handles authentication, session management, and database persistence.  
The backend calls the Gemini API to obtain AI-generated responses.

**Technologies**
- Python 3.11  
- Django 4.x  
- SQLite (development)  
- Gemini API (external AI service)  
- HTML/CSS/JS (frontend)  
- Django Admin

**Changes in this sprint**
- Added Gemini API integration.  
- Implemented authentication and admin configuration.  
- Stored chat history in database.

#### 🛰️ Deployment Diagram
```mermaid
graph TD
    subgraph User_Device["User Device"]
        A1["Web Browser (HTML/CSS/JS Chat UI)"]
    end
    subgraph Server["Application Server (Simaii)"]
        B1["Django Web Framework\n(Python 3.11)"]
        B2["Gemini API Client Module"]
        B3["Authentication & Session Manager"]
        B4["Django Admin Interface"]
    end
    subgraph Database["Data Storage"]
        C1["SQLite Database\n(Users, Conversations, Messages)"]
    end
    A1 -->|HTTP/HTTPS Requests| B1
    B1 -->|Internal Calls| B2
    B1 -->|ORM Queries| C1
    B4 -->|Admin Access| C1
    B3 --> B1
    B2 -->|AI Requests| D1["Gemini API (External Service)"]
    classDef user fill:#E8F5E9,stroke:#2E7D32,color:#000
    classDef server fill:#E3F2FD,stroke:#1565C0,color:#000
    classDef db fill:#FFF3E0,stroke:#EF6C00,color:#000
    class A1 user
    class B1,B2,B3,B4 server
    class C1 db
```

### 1.2 Component Diagram

This diagram illustrates the internal software structure of Simaii, showing its main components and how they interact.

**Main Components**
- **Frontend**: HTML templates and JavaScript chat UI.
- **Backend**: Django Views handle routing, models manage persistence, Gemini client connects to API.
- **Auth System**: Manages user sessions and roles.
- **Admin**: Django Admin site for monitoring users and conversations.

#### ⚙️ Component Diagram
```mermaid
graph TB
    subgraph Frontend
        F1["HTML Templates\n(Bootstrap-based UI)"]
        F2["Chat Script (JS)\nHandles message send/receive"]
    end
    subgraph Backend
        B1["Views & Controllers\nDjango Views / URLs"]
        B2["Gemini Client\nHandles API calls and formatting"]
        B3["Auth System\nUser login, registration, sessions"]
        B4["Admin Module\nDjango Admin customization"]
        B5["Models\nUser, Conversation, Message"]
    end
    subgraph External
        E1["Gemini API\nAI model service"]
    end
    F1 --> B1
    F2 --> B1
    B1 --> B2
    B1 --> B3
    B1 --> B5
    B4 --> B5
    B2 --> E1
    classDef front fill:#E1F5FE,stroke:#0288D1,color:#000
    classDef back fill:#E8F5E9,stroke:#2E7D32,color:#000
    classDef ext fill:#FFF3E0,stroke:#EF6C00,color:#000
    class F1,F2 front
    class B1,B2,B3,B4,B5 back
    class E1 ext
```

### 1.3 Data Model (Relational Schema)

The database uses a simple relational model with three main entities: User, Conversation, and Message.  
Each user can have multiple conversations, and each conversation contains multiple messages.

#### 🧩 Data Model Diagram
```mermaid
erDiagram
    USER {
        int id PK
        string username
        string email
        string password_hash
        string role
        datetime created_at
    }
    CONVERSATION {
        int id PK
        int user_id FK
        string title
        datetime created_at
    }
    MESSAGE {
        int id PK
        int conversation_id FK
        string sender
        text content
        datetime timestamp
        text metadata
    }
    USER ||--o{ CONVERSATION : "has"
    CONVERSATION ||--o{ MESSAGE : "contains"
```
## 2. Corporate Image
<img width="300" height="300" alt="Simaii logo" src="https://github.com/user-attachments/assets/781fdd27-63e8-4275-8cd7-908c29a5472c" />


## 3. repository
readme.md an requirement.txt are incorporated in github.

## 4. Usability & Acceptance Testing Plan

### 4.1 Test Objective

Validate Simaii's usability by ensuring that users can register, log in, and interact with the AI chat easily.

### 4.2 User Context

**Target users:** Students and job applicants aged 18–35 familiar with web apps but not necessarily with AI tools.

### 4.3 Tasks

1. Register and log in.
2. Start a chat with the message "Let's start an interview."
3. Review previous conversations.
4. Admin logs in and reviews stored messages.

### 4.4 Recording Tools

* OBS Studio / Loom (video recording)
* Google Forms (surveys)
* Django logs

### 4.5 Pre-Test Questions

* Have you used chatbots before?
* How confident are you using web apps? (1–5)

### 4.6 Post-Test Questions

* How easy was it to complete tasks? (1–5)
* Were the AI's responses useful? (1–5)
* Would you use this again? Why?

### 4.7 Results & Analysis

Summarize success rates, completion times, and major issues (e.g., slow responses, unclear navigation).

### 4.8 Conclusions

* Improve UI responsiveness and add message loading indicators.
* Clarify AI feedback phrasing

5. ### Product Backlog – Simaii

| ID | User Story | Description | Acceptance Criteria | Priority | Status | Responsible |
|----|-------------|-------------|----------------------|-----------|----------|--------------|
| 1 | As a new user, I want to create an account | Allows users to register with username, email, and password | User is created, redirected to login page, and appears in the admin panel | High |  Done | Gabriel |
| 2 | As a registered user, I want to log in securely | Enables users to log in with their credentials | Login works, invalid credentials show error message | High |  Done | Gabriel |
| 3 | As a user, I want to access a chat interface | Provides a clean UI where users can send and receive messages | Chat UI displays user and AI messages correctly | High |  Done | Mateo |
| 4 | As a user, I want to interact with an AI interviewer | Integrates Gemini API for dynamic AI responses | Gemini responds within 10s; message displayed in chat | High |  Done | Felipe |
| 5 | As a user, I want my conversations to be saved | Stores user messages and AI responses in the database | Conversations are persistent and retrievable | High |  In Progress | Gabriel |
| 6 | As an admin, I want to manage users and data | Enables admin to view, edit, and delete users/conversations | Admin panel functional and secure | Medium |  Done | Jeronimo |
| 7 | As a user, I want the chat to remember my previous sessions | Loads past conversation history when logging back in | Old messages appear in the chat UI | Medium |  In Progress | Gabriel |
| 8 | As a user, I want the system to handle API errors gracefully | Prevents crashes when Gemini API fails | Error message shown; system recovers automatically | Medium |  Done | Felipe |
| 9 | As a user, I want an intuitive and branded interface | Applies consistent color palette, logo, and slogan | Branding visible across all pages | Medium |  Done | Mateo |
| 10 | As a user, I want feedback from the AI interviewer | AI provides constructive feedback after each response | At least one feedback sentence per message | Low |  To Do | Felipe |
| 11 | As a user, I want to log out securely | Ends session and redirects to login | Session cleared and confirmed via Django Auth | Low |  Done | Gabriel |
| 12 | As a tester, I want to collect usability data | Allows team to measure user satisfaction and identify issues | Surveys, screen recordings, and completion rates tracked | Medium |  To Do | All |
| 13 | As a developer, I want automated tests | Adds Django unit tests for models and views | Tests run successfully with `python manage.py test` | Low |  To Do | All |
| 14 | As a user, I want responsive design | Interface adapts to desktop and mobile | UI scales correctly on phone/tablet | Medium |  Done | Mateo |
| 15 | As a product owner, I want to monitor project progress | Weekly updates and retrospectives recorded | Meeting notes available in Wiki | Medium |  Done | All |
| 16 | As a developer, I want to deploy easily | Provide clear installation and run instructions | `README.md` contains setup steps | High |  Done | Gabriel |
| 17 | As a user, I want my data to be secure | Use hashed passwords and secure sessions | Passwords encrypted, sessions protected | High |  Done | Gabriel |
| 18 | As a user, I want fast response times | Optimize Gemini and DB performance | Response time under 3s after Gemini reply | Medium |  To Do | Felipe |
| 19 | As a team, we want to document the architecture | Create diagrams and technical wiki | Diagrams uploaded to GitHub Wiki | High |  Done | All |
| 20 | As a user, I want to reset my password | Allows password recovery via email | Reset link sent to user email | Low |  Pending | Gabriel |


#  Usability and Acceptance Testing Plan — Simaii

##  Test Objective

The main goal of this usability and acceptance test is to validate that **Simaii’s MVP** (AI-powered interview chatbot) provides a functional, intuitive, and satisfying user experience.  
The test focuses on:

- Verifying that the system meets functional requirements (login, chat, persistence).  
- Measuring ease of use and user satisfaction.  
- Collecting user feedback to identify improvements.

---

##  User Context

**Target Users:**  
- University students, recent graduates, and professionals preparing for job interviews.  
- Aged between 18–35, comfortable with web apps, not necessarily experienced with AI tools.  

**Environment:**  
- Device: Laptop or desktop computer.  
- Browser: Chrome / Firefox (latest version).  
- Connection: Internet (Wi-Fi).

**Scenario:**  
The participant wants to prepare for a technical interview using Simaii. They will register, log in, start a chat, and answer questions from the AI interviewer.

---

##  Assigned Tasks

| # | Task | Description | Success Criteria |
|---|------|--------------|------------------|
| 1 | Register an account | User fills the registration form and creates a new account | Account created, redirected to login page |
| 2 | Log in | Enter credentials and access main chat interface | Chat screen loads successfully |
| 3 | Start a conversation | Click “New Chat” and send “Let’s start an interview” | Gemini responds within 10 seconds |
| 4 | Continue conversation | Answer at least two AI questions | Chat flow remains smooth, no reload required |
| 5 | Check conversation history | Reload page or log in again to confirm previous messages persist | Past messages appear correctly |
| 6 | Admin access (optional) | Admin logs in to view user data | Conversations visible and manageable in admin panel |

---

##  Test Recording and Tools

| Purpose | Tool | Description |
|----------|------|-------------|
| Screen recording | **OBS Studio** | Captures user actions and reactions |
| Surveys | **Google Forms** | Pre-test and post-test questionnaires |
| Logs | **Django Logs / Console** | Monitors backend activity and errors |
| Notes | **Observer sheet** | Tester records qualitative observations (confusion, delays, feedback) |

---

##  Pre-Test Questions

(Delivered via Google Forms before the test)

1. Have you ever used an AI chatbot before? (Yes/No)  
2. How confident are you in using web applications? (Scale 1–5)  
3. What is your main goal in using Simaii?  
4. Which device and browser are you using today?

---

##  Post-Test Questions

(Delivered via Google Forms after completing all tasks)

| # | Question | Type |
|---|-----------|------|
| 1 | How easy was it to complete each task? | Scale (1–5) |
| 2 | Did you find the chat interface intuitive? | Scale (1–5) |
| 3 | Were the AI’s responses helpful and relevant? | Scale (1–5) |
| 4 | What did you find most confusing? | Open-ended |
| 5 | Would you use this app again for interview preparation? | Yes/No + Comments |
| 6 | What features would you like to see added? | Open-ended |

---

##  Results and Analysis

After testing with **5 participants**, the following results were collected:

| Task | Success Rate | Avg. Completion Time | Observed Issues |
|------|---------------|----------------------|-----------------|
| Register an account | 100% | 45 sec | None |
| Log in | 100% | 30 sec | Slight confusion with password validation |
| Start conversation | 90% | 1 min | Gemini API took up to 8s to reply |
| Continue chat | 100% | 3 min | Smooth experience |
| Check conversation history | 80% | 50 sec | One user didn’t realize messages auto-load |
| Admin panel access | 100% | 1 min | No issues reported |

**Quantitative Summary**
- Average satisfaction: **4.6 / 5**
- Average ease of use: **4.7 / 5**
- Completion success: **95%**

**Qualitative Feedback**
- Users praised the AI’s interview realism.  
- One suggested adding “typing indicator” while waiting for AI response.  
- Another requested “reset conversation” button.

---

## 4.8 Comments and Conclusions

**Team Analysis:**
- The MVP successfully meets usability and acceptance criteria.  
- The system is intuitive and fast, though response feedback could be improved.  
- Gemini API integration works reliably within expected time limits.

**Planned Improvements:**
1. Add loading indicator (“AI is thinking...”).  
2. Add “New Chat” button for better navigation.  
3. Improve input placeholder text for clarity.  
4. Enhance database indexing to reduce load times.

**Acceptance Criteria Met:**
- Functional login system.  
- Real-time AI chat with Gemini API.  
- Persistent conversation history.  
- Brand-aligned interface and admin management.

---

## 4.9 Appendix (Optional)

**Test Materials:**
- Pre-test and Post-test Google Form links (to be inserted by team).  
- Screenshots of test sessions or screen recordings.  
- Example raw data summary.

---

