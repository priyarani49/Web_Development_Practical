# Horizon Institute of Technology — Responsive College Course Page

A clean, modern, and responsive HTML5/CSS3 webpage showcasing three core undergraduate Computer Science courses for **Horizon Institute of Technology (Department of Computer Science & Engineering)**, complete with CSS Grid, Flexbox, hover pseudo-class transitions, responsive media queries, and an interactive syllabus preview modal.

## Project Structure

```text
college-course-page/
├── college_courses.html       # Complete responsive HTML5 course page (CSS Grid, Flexbox & JS modal)
└── README_college_courses.md  # Project documentation
```

## Requirements Implemented

- **Three Course Information Sections:**
  - **CS-301:** *Artificial Intelligence & Machine Learning* (4 Credits · Dr. Ananya Verma)
  - **CS-202:** *Data Structures & Algorithms* (4 Credits · Prof. Rajesh Kulkarni)
  - **CS-205:** *Responsive Web Development* (3 Credits · Prof. Meera Nair)
- **Styling, Colors & Typography:** Uses CSS custom properties, Google Fonts (`Inter`), a dark-navy header/footer, a blue-to-indigo gradient hero, and distinct top-border accent colors (Indigo, Teal, and Orange).
- **Box Model:** Applies structured borders, margins, padding, rounded corners, and suitable responsive widths across every course card and section.
- **CSS Grid & Flexbox Layouts:**
  - **CSS Grid** arranges the 3-column course cards (`repeat(3, 1fr)`).
  - **Flexbox** aligns the sticky navigation header, card interiors, footer, and the **Program Highlights** bar.
- **Hover Pseudo-Classes (`:hover`):** Smooth card lift, border color highlights, shadow elevation, animated navigation pills, and arrow slide transitions on **View Syllabus** buttons.
- **Responsive Media Queries:**
  - **Tablet (`<= 960px`):** Reflows the course grid into 2 columns.
  - **Mobile (`<= 640px`):** Stacks the course grid into a single column and adjusts header navigation, spacing, and footer alignment.
- **Interactive Syllabus Preview Modal:** Clicking **View Syllabus** on any card opens a modal detailing key syllabus modules, instructor info, and assessment breakdown (closeable via button, backdrop click, or `Esc`).

## How to Run

1. Save `college_courses.html` on your computer.
2. Double-click the file or open it in any modern web browser (Chrome, Firefox, Safari, or Edge).
3. Resize the browser window to test the tablet and mobile responsive layouts, and click **View Syllabus** to preview any course's modules.

## Author

- **Name:** Priya Rani
- **GitHub:** [https://github.com/priyarani49](https://github.com/priyarani49)