# Welcome to the Simaii wiki

# 1. Introduction

This requirements specification describes the **Text-based AI Web Assistant**, designed to help users improve their skills for job interviews. The document defines the context, main functions, user characteristics, and limitations that frame the system’s development.

## 1.1. Product Perspective

The **AI Web Assistant** is an interactive web chat application that is part of a broader ecosystem of professional development and career guidance tools. Its purpose is to provide personalized interview simulations, real-time feedback, and tailored recommendations based on the user’s profile.

**Relationship with other systems:**
- The system does not establish direct connections with external platforms.
- It only provides **links** to external resources and content that may complement the user’s preparation.
- Links may lead to publicly available articles, guides, or sample interview questions on the internet.

**Interfaces and constraints:**
1. **System interfaces:** Access to internal question databases and text analysis modules.
2. **User interfaces:** Web chat interface, responsive for desktop and mobile devices.
3. **Hardware interfaces:** Standard keyboard and display (no microphone or camera required).
4. **Software interfaces:** Compatible with Chrome, Firefox, and Edge.
5. **Communications interfaces:** Stable internet connection (≥ 1 Mbps).
6. **Memory:** Optimized for low browser memory usage.
7. **Operations:** Interview simulations, real-time text analysis, results storage.
8. **Site adaptation requirements:** Configurable language, tone, and interview type by region or industry.

## 1.2. Product Functions

Main functionalities:
- Text-based interview simulations with personalized questions.
- Real-time answer analysis using NLP.
- Detailed feedback with metrics on clarity, confidence, and coherence.
- Personalized recommendations and exercises to improve performance.
- Progress tracking and comparison of results over time.

## 1.3. User Characteristics

Target users:
- **Education level:** From high school to postgraduate.
- **Experience:** From entry-level candidates to experienced professionals.
- **Technical skills:** Basic internet and typing knowledge.
- **Possible limitations:** Anxiety during interviews, reading/writing difficulties (accessible options provided).

## 1.4. Limitations

1. **Regulatory policies:** Compliance with GDPR and Colombia’s Law 1581.
2. **Hardware limitations:** Requires a functional keyboard and internet-connected device.
3. **Interfaces to other applications:** Only links to external resources, no direct integration.
4. **Parallel operation:** No simultaneous sessions on multiple devices per user.
5. **Audit functions:** Usage logging and metrics for improvements.
6. **Control functions:** Secure account and session management.
7. **Signal handshake protocols:** Standard HTTPS communication.
8. **Quality requirements:** Text response time under 2 seconds.
9. **Criticality:** Medium impact; influences professional decisions, not physical safety.
10. **Safety/security:** Data encryption and access control.
11. **Physical/mental considerations:** Designed to avoid cognitive overload and encourage motivation.

# 2. References

This section contains supporting information that complements the requirements specification of the **Text-based AI Web Assistant** for interview preparation.

## 2.1. Sample Input/Output Formats

**Example interaction:**
- **Input (user):** "How should I answer the question 'Tell me about yourself'?"
- **Output (AI):** "Start with a brief summary of your education and experience, then mention your most relevant achievements, and end by explaining why you are a strong candidate for the role."

## 2.2. Supporting Information

- [Interview Tips](https://nationalcareers.service.gov.uk/careers-advice/interview-advice)  
- [Study: Use of Artificial Intelligence for Interview Training](https://arxiv.org/abs/2303.07821)  
- [Common Job Interview Questions Guide](https://www.glassdoor.com/Interview/index.htm)  

## 2.3. Problem Description

Many people face difficulties with:
- Organizing their answers during interviews.
- Identifying their strengths and communicating them clearly.
- Managing anxiety and stress in interview situations.

The **AI Web Assistant** solves these problems by offering personalized interview simulations, instant feedback, and complementary resources.

## 2.4. Special Packaging Instructions

Not applicable.  
The product will be delivered as a web application accessible via browser and internet connection.

## 2.5. Inclusion of These Items in the Requirements

The items in this section are provided as **reference information** and are **not mandatory** parts of the functional scope of the system.

## 3 Specific requirements

This is the requirements that the **Web App** needs

## 3.1 Functions

- Log in
- User registration
- Incorrect credentials message
- AI Agent Connection
- Create pre-interview questionary
- Web page view switch
- Deploy chat box
- Account recovery
- AI feedback and suggestions
- Interview coaching
- customization options
- Interview difficulty settings
- Web language selection
- User incentivization during interview
- Data base admin visualization
- Delete user
- Log out

## 3.2 Usability Requirements

- **UR01** - The software system shall only allow registered users to access functionalities after a confirmed log-in.
- **UR02** - The software system shall allow a first-time user to complete the account registration process in no more than 3 minutes without external assistance.
- **UR03** - The software system shall display all page content and be fully interactive within 2 seconds after navigation to a new page under a stable internet connection.
- **UR04** - The AI Agent connection to the Web app shall be established and ready for use in less than 20 seconds under normal network conditions.
- **UR05** - All buttons in the web app must be linked to functions and distributed in **common sensitive** locations.
- **UR06** - The software system shall have a psycho-technic questionary to feed the AI Agent in less than 20 seconds.
- **UR07** - The AI agent should have a coach interview tool in less than 10 seconds after the log-in.
- **UR08** - The AI agent could have a feedback and suggestion system within the next 3 seconds of sending a message.
- **UR09** - The system should have a customization view for the user in less than 15 seconds.
- **UR10** - The system should show general information within the next 10 seconds.
- **UR11** - The system could display an **about** as section with information about who we are mission, vision and quality policies in less than 10 seconds.
- **UR12** - If the user has already logged in, then the system could provide the user with the ability to log out the web application within seconds.
- **UR13** - The system could allow the user to choose the difficulty of the interviewer chatbot in within the next 10 seconds of the log-in.
- **UR14** - The user could select the language of the system in general in less than 10 seconds.
- **UR15** - The AI agent should send incentive messages during the conversation within the next 5 seconds of sending a message.
- **UR16** - The system software must have a recovery account system in the next 5 seconds of pressing the button.
- **UR17** - If a user enters incorrect credentials during the login, then the system must display an error message within seconds
- **UR18** - The system must allow the user to use a text box to chat with the AI agent.
- **UR19** - The system must provide a database to administrator about the all the users and administrators that register in the web application within seconds after admin log-in.
- **UR20** - The system must allow the administrator to delete users in the database within seconds.

## 3.3 Logical database requirements 

- **DBR01** – The database shall store user account information including username, password, email for all registered users.
- **DBR02** - The database shall enforce referential integrity, ensuring that each order is associated with an existing customer ID.
- **DBR03** - The database shall ensure that email addresses stored in the user table are unique and follow standard email format validation rules.
- **DBR04** - The database shall store language preferences for each user profile, ensuring the system delivers UI content in the correct language during each session.
- **DBR05** -The database shall store job position templates with associated industry, required skills, and difficulty level, to be used when generating interview simulations.

## 3.4 Constrains

- **CR01** – The system shall be developed as a web application, accessible only through browsers compatible with HTML5, CSS3, and ECMAScript 2021.
- **CR02** - The system shall integrate with the client’s existing database, maintaining compatibility with PostgreSQL 14 or higher.
- **CR03** - All textual content and graphical interfaces shall be available in Spanish as the default configuration, with support for English translation.

## 4 Video

https://youtu.be/k9RcnIBClxQ
