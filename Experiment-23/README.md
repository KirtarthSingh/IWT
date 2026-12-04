Personal Portfolio Website (IWT Experiments 22 & 23)

Live Deployed Website: [github.io](https://kirtarthsingh.github.io/IWT-Pages/)

Experiment 23: Website Maintenance & Changelog (Updates from Experiment 22)


1. New Sections & Content Additions (index.html)

• Added Education Section (#education): Introduced a dedicated education card highlighting my Bachelor of Engineering in Computer Science (First Year, First Semester) and current academic focus.
• Added Goals Section (#goals): Added a structured list of six core academic and technical goals for my first year.
• Expanded Skills Section: Renamed to "Skills I'm Learning", replaced Graphics Design with Problem Solving, and added short descriptions under each skill card.
• Updated Projects Section: Replaced the Book Website card with a Student Study Page project, updated project descriptions, and linked project buttons to active internal page anchors (#home, #contact, #goals) instead of dead # links.
• Updated Branding & Contact Info: Updated the page title to First Year CSE Student | Portfolio, changed the navbar logo to CSE Student Portfolio, refined the Hero and About Me copy, and updated the contact email to my university address.

2. Semantic HTML & Accessibility Improvements (index.html)

• Semantic Structure: Wrapped the navigation bar in a <header> tag, wrapped page sections in a <main> landmark, and upgraded skill and project <div> boxes to semantic <article> elements.
• Accessibility: Added aria-label="Main navigation" to the <nav> element and added visible keyboard focus states (:focus-visible and :focus outlines) for buttons and links in CSS.

3. Styling & Responsive Layout Enhancements (style.css)

• Fluid Typography: Replaced fixed pixel font sizes with responsive clamp() functions for headings and hero text so they scale smoothly across screen sizes.
• Multi-Breakpoint Responsiveness: Upgraded from a single mobile breakpoint (650px) to two breakpoints (800px for tablets and 550px for mobile phones), shifting grids smoothly from 3 columns to 2 columns to 1 column.
• Layout Standardization: Added a reusable .container class (max-width: 1100px) across sections for consistent horizontal alignment and updated the contact section background to #dbeafe for visual contrast.
