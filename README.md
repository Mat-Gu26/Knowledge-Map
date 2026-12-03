# EE & Physics Interactive Knowledge Graph

> **Live Demo:** _Coming soon — once GitHub Pages is enabled, it will be available at `https://mat-gu26.github.io/Knowledge-Map/`_

An interactive, client-side prerequisite knowledge graph covering **141 courses** across **8 domains** (organized into **10 color-coded subject lanes**) spanning Mathematics, Physics, Chemistry & Materials, Software & AI, Signals & Control, Electronics & VLSI, Semiconductors & Nanotech, Optics & Photonics, Power & Energy, and Robotics & Hardware Security.

---

## How to Use the Website

### 1. Explore & Inspect Courses
- **Click any course card** to open the right-hand **Course Inspector**, showing:
  - Subject tag, prerequisite depth (`Root Course` or `Depth N`), and `Ready to Take Next` indicator
  - **Subjects** expandable accordion listing the ordered syllabus topics covered in the course
  - Links to a **Free Online Resource** and **Syllabus**, plus the **Most Popular Textbook**
  - Direct & total **Prerequisites** and **Unlocks** (click any prerequisite or unlock chip to jump directly to that course)

### 2. Track Your Progress
- **Cycle status** (`Not Taken` → `In Progress` → `Completed`) by:
  - Clicking the status circle on the top-right corner of any course card,
  - Holding `Shift` + clicking a card, or
  - Selecting a status inside the **Course Inspector**
- Courses whose prerequisites are all marked `Completed` glow cyan with a **`READY`** badge. Click **`Ready Next`** in the top bar to highlight only what you can take next.

### 3. Filter, Search & Navigate
- **Subject Filter Bar:** Click any subject pill (e.g., `Mathematics`, `Physics`, `Electronics & VLSI`) to focus on that lane. Toggle **`External prereqs`** to show or hide cross-subject prerequisite nodes.
- **Search:** Type any course name, subgroup, or textbook in the top search bar to jump to it.
- **Pan, Zoom & Orientation:** Drag the canvas to pan, scroll to zoom, click **`Fit View`** to center everything, or toggle **`Layout: ↓ / →`** between top-to-bottom and left-to-right flow.

### 4. Customize Courses & Groups
- **`+ Add Course`:** Add new courses with custom prerequisites, unlocks, syllabus/resource links, textbook, and ordered topics.
- **`✎ Edit` & `Delete Course`:** Open a course in the inspector and click **`✎ Edit`** to modify any field (or **`Delete Course`** to remove it).
- **`+ New Group`:** Create your own color-coded subject group (domain) in the filter ribbon, then populate it with **`+ Add Course`**. Empty custom groups can be removed via the `✕` icon on their pill.
- **`Reset`:** Clears all completed and in-progress toggles back to `Not Taken`.

### 5. Privacy & Saving Your Data
- Everything runs **100% in your browser**. Your toggles, custom courses, and custom groups auto-save locally in your own browser's `localStorage` and never overwrite the hosted repository or affect anyone else visiting the site.
- Use **`Save .md`** to download a Markdown backup of your graph and **`Open .md`** to load a saved Markdown file later.

---

## Run Locally

You can run the site either by opening `index.html` directly in a browser, or via a local static web server:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

---

## Project Structure

```text
.
├── index.html            # Main web app (client-side HTML/CSS/JS)
├── graph_data_blank.js   # Default blank 141-course knowledge graph dataset
├── course_topics.js      # Ordered syllabus topics for each course
├── README.md             # Project documentation & usage guide
└── .gitignore            # Excludes OS clutter and private local files
```
