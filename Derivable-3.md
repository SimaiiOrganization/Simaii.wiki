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
<img width="48" height="48" alt="image" src="https://github.com/user-attachments/assets/04f09bbe-40d5-4436-9c83-0d8064017584" />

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