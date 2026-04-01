# kirinyaga-reseach-hub
A community platform for sharing problems, solutions, discussions, and opportunities, connecting students, researchers, and the wider community.
Table of Contents
Project Overview
Features
Tech Stack
Getting Started
AI Guide
Database & Migration
Folder Structure
Contributing
License
Project Overview

Kirinyaga Research Hub is a web-based platform designed to:

Allow students to access opportunities (internships, fellowships, mentorships).
Enable researchers to log, explore, and solve local problems.
Provide real-time AI guidance to navigate the Hub.
Focus specifically on Kirinyaga County, Kenya.
Features
Interactive AI Guide – Offers suggestions, answers queries, and explains platform navigation.
Dynamic Problem Tracking – Researchers can submit problems and view latest updates.
Student Opportunities – Section for fellowships, internships, and mentorships.
User Registration & Login – Users can create accounts to participate.
Contact Support – Users can reach out directly for assistance.
Tech Stack

Frontend:

HTML5, CSS3, JavaScript
Material Symbols for icons

Backend (Optional / Node.js Setup):

Node.js
Express.js
MongoDB Atlas (cloud database)
Mongoose for data modeling

Optional Tools:

dotenv for environment variables
JSON-based data migration script (migrate.js)
Getting Started

Clone the repository

git clone https://github.com/<your-username>/kirinyaga-research-hub.git
cd kirinyaga-research-hub

Install backend dependencies (if using Node.js)

npm install express mongoose dotenv

Create .env file

MONGO_URI=your_mongodb_connection_string

Run the migration script (optional if you have db.json)

node migrate.js

Start the server (optional)

node server.js
Open index.html in a browser to view the frontend.
AI Guide

The platform includes a smart AI assistant that can:

Greet users and provide guidance.
Answer queries such as:
"How do I join?"
"What problems are available?"
"Which areas are affected?"
Show the latest problems dynamically from the database.
Provide fallback messages if live data isn’t available.
Database & Migration
Uses MongoDB to store:
Users
Problems
Solutions
Discussions
Opportunities
Migration Script: migrate.js allows importing data from db.json to MongoDB.
Schema-less Mongoose models (strict: false) allow flexible JSON data insertion.
Folder Structure
kirinyaga-research-hub/
│
├─ index.html            # Main frontend page
├─ style.css             # CSS styles
├─ ai-guide.js           # AI assistant JS
├─ migrate.js            # Data migration script
├─ db.json               # Sample local database
├─ server.js             # Optional backend server
└─ README.md             # Project documentation
Contributing

Contributions are welcome!

Fork the repository.
Create a new branch: git checkout -b feature-name
Make your changes.
Commit and push: git commit -am 'Add feature'
Open a Pull Request.
