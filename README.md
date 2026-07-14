# CBSE Computer Science Teacher Portal (Code 083)

A modern, fast, and fully responsive educational resource portal designed for a CBSE Computer Science educator. Built with **HTML5, CSS3, ES6 JavaScript, and Bootstrap 5**, the portal is highly customizable, optimized for search engines (SEO), and fully ready for instant deployment on **GitHub Pages**.

---

## 🌟 Key Features

1. **Centralized Javascript Database (`assets/js/data.js`)**
   * All dynamic content—including study materials, Python programs, multiple-choice questions, question papers, syllabus files, and announcements—is driven by structured JavaScript arrays.
   * **Easy Maintenance**: Teachers can append, delete, or modify materials by simply editing the Javascript array without rewriting page-level HTML templates.
   * **No Local Server Needed**: Operates seamlessly directly in a browser from the local filesystem (`file://`) without CORS issues, making it extremely easy for non-technical teachers to view updates locally.

2. **Core Modules**
   * **Home & Teacher Bio**: Dynamic latest notice ticker, key statistics dashboard, quick menu navigations, and bio presentation.
   * **Study Materials**: Filterable resources categorized under Class XI and XII CBSE curricula (Functions, Files, SQL, Networks, etc.).
   * **Question Bank**:
     * *MCQ Quiz Mode*: Interactive choice evaluation (colors green/red, shows model solutions and theory explanations on click).
     * *Python Code Hub*: Formatted Python programs with clipboard "Copy Code" triggers and drop-down logical breakdowns.
     * *Case Studies*: Real-world network layout scenarios and solutions.
     * *Board PYQs*: Structured past board examination questions and answers.
   * **Exam Papers Repository**: Interactive, filterable records covering Monthly, Unit, Term, Pre-board, and Board sample papers with quick PDF links.
   * **Downloads Center**: Textbooks, syllabi, cheatsheets, and software setup URLs.
   * **Notice Timeline**: Chronological notice board with administrative updates.
   * **Contact & Student Helpdesk**: Fully responsive inquiry forms, educator social media hubs (YouTube, GitHub, LinkedIn), and FAQs.

3. **Premium UX & Design Systems**
   * Smooth, localized Dark and Light Mode theme switcher using custom CSS variables (persists settings in browser `localStorage`).
   * Sleek modern typography (`Outfit` for headings, `Inter` for body copy).
   * Premium glassmorphism effects, hover gradients, micro-animations, and AOS (Animate on Scroll) transitions.
   * Single place edits for header navbar, search widgets, and footer overlays (dynamically loaded via JavaScript).

---

## 📂 Project Structure

```
cbse-cs-portal/
├── index.html                    # Homepage (Bio, updates, resources overview)
├── study-materials.html          # Study Materials Page (Class tabs, download links)
├── question-bank.html            # Q-Bank Page (Interactive MCQ, Python, Case studies, PYQ)
├── question-papers.html          # Papers Page (Interactive filterable exams table)
├── announcements.html            # Notice board Page (Visual timeline cards)
├── downloads.html                # Software setup links, NCERT PDFs
├── contact.html                  # Contacts & FAQs Accordion
├── README.md                     # Documentation (This file)
└── assets/
    ├── css/
    │   └── style.css             # Main stylesheet (Glassmorphic definitions, theme variables)
    ├── js/
    │   ├── data.js               # CENTRAL DATABASE (Modify this to change website data!)
    │   └── main.js               # Application logic (Search, rendering, dark mode, navbar injector)
    └── images/
        └── teacher.jpg           # Teacher avatar portrait illustration
```

---

## ✍️ Teacher Guide: How to Add & Edit Content

All contents displayed across the page routes are controlled inside `assets/js/data.js`. To add or edit items, open `assets/js/data.js` in any text editor (like Notepad, VS Code, or Notepad++) and modify the arrays.

### 1. Add a New Notice (Timeline/Homepage Ticker)
To add a new notification to the Announcements timeline, add an object to the `announcementsData` array:
```javascript
const announcementsData = [
  {
    id: 4, // unique ID
    date: "2026-07-14", // Year-Month-Day
    title: "Class XII Mid-Term Project Check",
    content: "Your initial Python-MySQL connectivity drafts will be checked in the laboratory.",
    badge: "Urgent", // Text shown in the badge
    type: "warning" // bootstrap color keyword (primary, danger, warning, success, info)
  },
  // existing items...
];
```

### 2. Add New Chapter Notes
To add download resources inside Study Materials, append a new record to the `studyMaterialsData` array:
```javascript
const studyMaterialsData = [
  {
    id: "m-xii-7", // unique ID
    class: "XII", // "XI" or "XII"
    unit: "Unit III: Database Management", // Accordion group category
    chapter: 6,
    chapterName: "Python-MySQL Connectivity",
    title: "SQL Interface Notes",
    description: "Detailed commands of cursor object, execute(), and fetchall() procedures.",
    fileUrl: "pdfs/mysql_connectivity_notes.pdf", // Path to your PDF file
    type: "Notes", // "Notes", "Assignment", or "Lab File"
    dateAdded: "2026-07-14"
  },
  // existing items...
];
```

### 3. Add an MCQ Question
To expand the MCQ tab quiz bank, append to `questionBankData.mcq`:
```javascript
mcq: [
  {
    id: "q-mcq-5",
    class: "XII",
    topic: "Recursion",
    question: "What error occurs if a recursive function does not reach a base case?",
    options: ["SyntaxError", "RecursionError", "TypeError", "ZeroDivisionError"],
    answer: "RecursionError", // Must match exactly one of the options
    explanation: "Without a base case, the recursion depth exceeds limits, resulting in a RecursionError."
  },
  // ...
]
```

---

## 🚀 Deployment Guide: Hosting on GitHub Pages

GitHub Pages is a free, fast, and secure way to host static websites. Follow these steps to host your portal:

### Step 1: Create a GitHub Account & Repository
1. Log in or sign up at [github.com](https://github.com).
2. Click **New** (or the **+** icon in the top right) to create a new repository.
3. Set the **Repository name** (e.g., `cbse-cs-portal`).
4. Set the repository to **Public** (required for free hosting).
5. Leave "Add a README file", "Add .gitignore", and "Choose a license" unchecked.
6. Click **Create repository**.

### Step 2: Upload Your Portal Files
There are two ways to push the files:

#### Option A: Drag and Drop (No Git Commands Needed)
1. On your new repository page, click the **uploading an existing file** link.
2. Drag and drop all the files and folders of the project (`index.html`, pages, `assets` folder, `README.md`) from your computer into the browser.
3. Wait for the upload progress bar to finish.
4. Scroll down and enter a commit message (e.g., `Initial commit`).
5. Click **Commit changes**.

#### Option B: Using Git Command Line (Recommended for Developers)
Open your terminal in the `cbse-cs-portal/` folder and execute:
```bash
git init
git add .
git commit -m "Initialize CBSE CS Teacher Portal"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
git push -u origin main
```

### Step 3: Activate GitHub Pages
1. Go to your repository page on GitHub.
2. Click the **Settings** tab (gear icon in the top menu).
3. In the left navigation pane under "Code and automation", click **Pages**.
4. Under **Build and deployment**, select:
   * **Source**: Deploy from a branch.
   * **Branch**: `main` (and select `/root` from the dropdown).
5. Click **Save**.

### Step 4: Access Your Live Portal!
* Wait about 1-2 minutes for GitHub to build the page.
* Refresh the Pages settings page, and you will see a banner displaying:
  * `"Your site is live at https://YOUR_USERNAME.github.io/YOUR_REPO_NAME/"`
* Click the link to open your modern educational portal live on the web! Share it with your students and parents!
