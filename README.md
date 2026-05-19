# PYQVault
A Firebase-powered Previous Year Question Paper repository for JECRC University students

PYQVault info.in
Pyqvault
Here's your complete study guide — tap through the 6 tabs:
Project overview — what PYQVault is, the 5 files and their jobs, the two user roles
Architecture — how browser → Express → db.json → response works end to end
What the site does — every feature, step by step, for both student and admin
Tech concepts — Node, Express, REST API, localStorage, SPA, file upload explained simply
What to say — slide-by-slide spoken lines you can memorise or adapt
Likely questions — 7 common evaluator questions with ready answers (click to expand)
The biggest thing to be confident about: your project is a complete full-stack system — you built the server, the API, the frontend,
auth, file upload, and role-based access yourself, without a database framework. That's genuinely impressive for a minor project.
Own that. Good luck! 🎓
————
The 5 main files — in plain language
server.js — the engine. Runs on your computer, listens for requests, handles all the logic
index.html — the single webpage. All pages (login, dashboard, library) are shown inside this one file
app.js — the brain of the website. Controls what you see, handles button clicks, talks to the server
styles.css — makes everything look nice. Colours, fonts, layout
db.json — the storage. Like a spreadsheet saved as a file — stores all users, papers, bookmarks
What is the website built with?
HTML, CSS, JavaScript — the actual website pages you see and click on
Node.js + Express — the behind-the-scenes server that handles logins, saves data, and serves files
A JSON file (db.json) — acts like a simple notebook where all user data and paper info is saved
LocalStorage — the browser remembers you are logged in even if you refresh the page
Who uses it and what can they do?
Student
Create an account and wait for admin to approve it
Log in and browse all available question papers
Filter papers by semester, subject, or year
Download any paper as a PDF
Bookmark papers to save them in "My Library"
Admin
Log in with admin credentials
See new student registrations and approve or reject them
Upload new question papers with details like subject, semester, year
Manage all the content on the site
In one line
PYQVault is a website where JECRC students can log in and download previous year question papers — and admins can upload
and manage those papers.
Think of it like this
Imagine a school library — but online. The librarian (admin) keeps adding books (question papers). Students come in, search for
what they need, and take a copy. That's PYQVault.
