# Counselling Portal – System Flow Documentation

## Overview
The Counselling Portal is a web application designed to connect **users**, **counsellors**, and **administrators** through an integrated platform. The system supports appointment scheduling, content sharing, progress tracking, analytics, and feedback management.  

The following flow diagram illustrates the interactions between different user roles and system modules:

![System Flow Diagram](<img src="resources\images\CPC_Project_flow_Diagram.png">)

---

## User Roles and Functionalities

### 1. Visitor
- **Read Posts** – Access public blog posts and articles.
- **Anonymous Query** – Submit queries without creating an account.
- **Landing Page** – Entry point of the system.

---

### 2. User
- **Sign-in (User)** – Authenticated access for registered users.
- **BlogPost & Articles** – Read content posted by counsellors or admins.
- **Counsellor List** – Browse available counsellors.
- **Request Meeting** – Schedule a counselling session.
- **Take Quiz** – Engage with self-assessment quizzes.

---

### 3. Counsellor
- **Sign-in (Counsellor)** – Secure login for counsellors.
- **Counsellor Dashboard** – Manage personal profile and activities.
- **Notes and Progress** – Track user progress and maintain session notes.
- **Appointment Management**
  - **Appointment List** – View and manage scheduled sessions.
  - **Counsellor Feedback**
    - **Online Feedback** – Receive digital feedback from users.
    - **Offline Feedback** – Collect feedback from offline interactions.

---

### 4. Admin
- **Sign-in (Admin)** – Dedicated admin login.
- **Manage**  
  - **Verify** – Validate new counsellor and user accounts.  
  - **Approve** – Approve content, counsellors, or appointments.  
  - **Ban** – Restrict inappropriate users or counsellors.  
- **Analytical Dashboard**  
  - **Track User Engagement** – Monitor activity of registered users.  
  - **Track Counsellor Performance** – Assess effectiveness of counsellors.  

---

## System Flow Highlights
- **Landing Page** is the central entry for all roles.  
- **Visitors** can explore content with limited access.  
- **Users** gain full counselling and appointment features after sign-in.  
- **Counsellors** handle appointments, progress tracking, and feedback.  
- **Admins** manage the platform through verification, approval, monitoring, and banning tools.  

---

## Future Enhancements
- Real-time chat between users and counsellors.  
- AI-driven recommendations for counsellors based on user needs.  
- Data visualization for progress reports.  
- Mobile-friendly version of the portal.  
