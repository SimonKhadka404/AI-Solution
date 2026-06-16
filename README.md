 AI-Solutions Website & Administrative Dashboard
Overview

AI-Solutions is a full-stack web application developed as part of a Product Development project. The system provides a professional website for showcasing services, portfolio projects, articles, events, and customer feedback, along with a secure administrative dashboard for managing content and customer interactions.

The project was developed using an iterative Software Development Life Cycle (SDLC) approach, incorporating development, testing, security implementation, deployment planning, and evaluation phases.

Features
Public Website
Responsive homepage and navigation
Services and portfolio showcase
Articles and blog section
Event calendar and registration system
Gallery management
Customer feedback and ratings
Contact and inquiry forms
Automated email notifications
Administrative Dashboard
Secure administrator authentication
Inquiry management
Feedback moderation
Event management
Gallery management
Article management
Data export functionality
Session management and access control
Security Features
Password hashing
Input validation
Session management
CAPTCHA protection
HTTPS support
Secure database operations
GDPR-compliant consent handling
Protection against unauthorized access
Technologies Used
Frontend
HTML5
CSS3
Bootstrap
JavaScript
Backend
Python
Flask
Database
SQLite (Development)
MySQL (Production)
Development Tools
Sublime Text
Git
GitHub
Deployment & Operations
Nginx / Apache
Gunicorn
SSL/TLS Certificates
CI/CD Pipelines
Software Testing

A comprehensive testing strategy was implemented throughout the project lifecycle.

Testing Types Performed
Functional Testing
Manual Testing
Usability Testing
Security Testing
Compatibility Testing
Performance Testing
Reliability Testing
Compliance Testing
Integration Testing
System Testing
Key Test Areas
User Authentication
Session Management
Form Validation
Database Storage
Email Notifications
Event Registration
Admin Dashboard Operations
Cross-Browser Compatibility
Responsive Design
Security Controls
Testing Activities
Created and executed manual test cases
Verified expected vs actual results
Identified and documented defects
Performed bug fixing and retesting
Conducted validation and verification testing
Tested across multiple browsers and devices
Project Structure
AI-Solutions/
│
├── static/
│   ├── css/
│   ├── js/
│   └── images/
│
├── templates/
│   ├── index.html
│   ├── services.html
│   ├── portfolio.html
│   ├── gallery.html
│   ├── feedback.html
│   ├── events.html
│   └── admin/
│
├── database/
│
├── app.py
├── requirements.txt
└── README.md
Installation
Clone Repository
git clone https://github.com/yourusername/ai-solutions.git
cd ai-solutions
Create Virtual Environment
python -m venv venv
Activate Virtual Environment

Windows:

venv\Scripts\activate

Linux/Mac:

source venv/bin/activate
Install Dependencies
pip install -r requirements.txt
Run Application
python app.py

Open:

http://127.0.0.1:5000
Learning Outcomes

This project enhanced practical knowledge in:

Full-stack web development
Software Development Life Cycle (SDLC)
Software Testing Life Cycle (STLC)
Manual Testing
Security Testing
Database Management
Version Control with Git
Deployment Planning
Project Documentation
Author

Simon Khadka

BSc (Hons) Computer Systems Engineering

University of Sunderland / ISMT College

License

This project was developed for academic and educational purposes.