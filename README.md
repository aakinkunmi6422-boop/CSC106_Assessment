# Student Portfolio & Academic Management Website

A responsive, multi-page personal academic portfolio built for the COS 106 – Introduction to Web Technologies term project. The site showcases my profile, academic background, projects, and includes an interactive academic planner and contact form.

**Live Site:** []

**Repository:** [https://github.com/aakinkunmi6422-boop/CSC106_Assessment.git]
---

## About the Project

This website was developed as a practical demonstration of core web development skills using HTML, CSS, and JavaScript. It functions as both a personal portfolio and a simple academic management tool, allowing a student to showcase their profile, academic achievements, and projects, while also managing tasks and receiving messages through a contact form.

---

## Pages

| Page | File | Description |
|---|---|---|
| Home | `index.html` | Student name, photo, welcome message, and brief biography |
| About Me | `about.html` | Educational background, career aspirations, technical skills, and hobbies |
| Projects | `projects.html` | Three sample projects with descriptions, screenshots, and links |
| Academic Planner | `planner.html` | Interactive task manager — add, complete, and delete tasks |
| Contact | `contact.html` | Contact form with full client-side validation |

---

## Features

- Fully responsive layout (mobile, tablet, and desktop)
- Consistent colour scheme and typography across all pages
- Semantic HTML structure (`nav`, `header`, `main`, `section`, `footer`)
- CSS Flexbox and Grid used for layout
- Hover effects and smooth transitions
- Interactive task management system built with vanilla JavaScript
- Real-time form validation (empty fields, email format, digits-only phone number)
- External stylesheet and external JavaScript files (no inline styles/scripts)

---

## Technologies Used

- **HTML5** – page structure and semantic markup
- **CSS3** – styling, responsive design, Flexbox, and Grid
- **JavaScript (Vanilla)** – DOM manipulation, event handling, form validation, task management

No frameworks, libraries, or build tools were used — the site runs entirely on plain HTML, CSS, and JavaScript.

---

## Folder Structure

```
student-portfolio/
├── index.html
├── about.html
├── projects.html
├── planner.html
├── contact.html
├── css/
│   └── style.css
├── js/
│   ├── planner.js
│   └── contact.js
├── images/
│   ├── profile.jpg
│   ├── project1.png
│   ├── project2.jpg
│   └── project3.jpg
└── README.md
```

---

## How to Run Locally

1. Clone or download this repository
2. Open the project folder in a code editor (e.g., VS Code)
3. Open `index.html` using a local server such as the **Live Server** extension, or simply double-click the file to open it in your browser
4. Navigate through the site using the menu at the top of the page

No installation, dependencies, or build steps are required.

---

## Academic Planner – How It Works

The planner uses a JavaScript array to store tasks in memory. Users can:
- **Add** a task by typing into the input field and clicking "Add Task"
- **Complete** a task by clicking "Complete" (click again to undo)
- **Delete** a task permanently by clicking "Delete"

Note: tasks are stored in memory only and will reset if the page is refreshed.

---

## Contact Form Validation

The contact form checks, in real time on submit, that:
- No field (Name, Email, Phone, Message) is left empty
- The email address matches a valid email format
- The phone number contains digits only

Since this is a static site with no backend server, submitting the form displays a simulated success message rather than sending a real email.

---

## Author

**Akinola Akinkunmi Marvelous**
Data Science Student, MIVA Open University

---

## Acknowledgements

Developed as a term project for **COS 106 – Introduction to Web Technologies**, MIVA Open University.