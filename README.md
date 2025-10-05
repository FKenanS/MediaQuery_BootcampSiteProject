# MediaQuery_BootcampSiteProject

##🚀 Project Name: Responsive Design & CSS Best Practices (Media Query & Variables)
This project is a practical demonstration of CSS Media Queries and CSS Custom Properties (Variables), the two core pillars of modern web design. The goal is to show how to build a fully responsive layout that adapts to different screen sizes, and how to make CSS code cleaner, more sustainable, and easier to manage using variables.

##✨ Key Features
Fully Responsive Design: Media Queries are effectively used to ensure the best user experience across different devices (desktop, tablet, mobile).

The navigation bar, header (hero) section, and card layouts switch to a vertical (column) flow on mobile screens.

The reversal of image and text order in even-numbered cards is specifically re-adjusted for mobile view to maintain a consistent reading flow.

CSS Variables (Custom Properties): All colors, font families, font sizes, line heights, and shadow effects (box-shadow) are managed through variables defined within :root.

This approach makes changing the entire theme or a single value extremely easy and fast.

The project uses theme.css and variables.css to implement a modular and centralized style management system.

Best Practices: External fonts and different style files are incorporated structurally using the @import rule.

##📁 Project File Structure
The project offers a clean structure by separating style files:
```
├── css/
│   ├── media.css         // The main stylesheet, containing all layout and Media Queries.
│   ├── theme.css         // Contains basic design tokens (variables) like colors, fonts, and shadows.
│   └── variables.css     // A file for defining theme colors and additional variables.
├── images/               // Project images
└── media-query.html      // Main HTML structure
```
##📱 Responsive View Characteristics
The primary Media Query breakpoints and behaviors in the project:

##Screen Size	CSS Rule	Applied Changes
Tablet / Small Desktop	@media screen and (max-width: 700px)	Navigation and Hero sections transition to a vertical (column) layout. Card layouts become vertical, and image/text ordering is optimized for mobile.
Mobile Devices	@media screen and (max-width: 400px)	The buttons in the navigation bar (.section-btn) are stacked vertically.
Additional Breakpoints	Inside variables.css	Includes extra body background color changes for testing purposes. (max-width: 1200px, max-width: 900px, etc.)

##🛠 Technologies Used

*HTML5

*CSS3 (Flexbox, Media Query, Custom Properties/Variables)

##🔗 View the Project

<img width="1871" height="1373" alt="image" src="https://github.com/user-attachments/assets/fb10d0b5-769c-4640-b2c9-ec3a7af756b7" />

##✍️ Contributing
Thank you for your feedback and contributions! Please feel free to open a Pull Request for any suggestions or improvements.
