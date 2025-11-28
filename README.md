# TaskMaster: Front-End Developer Dashboard
📖 Project Overview
This project is a stylized, interactive To-Do list built to demonstrate mastery of CSS Cascading, Advanced Selectors, and Git Workflow.
The goal was to take a generic HTML list and transform it into a visually engaging dashboard using a dark-mode theme. The project features interactive states where checking a box dynamically alters the styling of the text and adds visual icons using CSS—no JavaScript required.
🛠 Technologies Used
HTML5: Semantic structure (header, main, article, section).
CSS3: Flexbox layout, Google Fonts, and Advanced Selectors.
Git/GitHub: Branching strategies (des and dev branches) and Pull Requests.
✨ Key Features
1. Advanced CSS Selectors
Adjacent Sibling Selector (+): Used to target the text span immediately following a checked checkbox.
Pseudo-Classes (:checked, :nth-child):
Used :checked to trigger state changes.
Used :nth-child(odd) to create zebra-striping effects on list items for better readability.
Pseudo-Elements (::after): automatically appends a 🔥 emoji for "In Progress" tasks and a ✅ emoji for "Done" tasks when selected.
2. Design & Theming
Custom Background: Integrated a high-quality Unsplash image with a fixed attachment to create a parallax-like feel.
Typography: Implemented the Roboto font family from Google Fonts for a clean, modern look.
Visual Feedback:
In Progress: items turn Orange and get an underline.
Done: items turn Grey, get a strikethrough, and italicize.
