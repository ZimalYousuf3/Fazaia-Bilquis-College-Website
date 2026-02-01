# Fazaia Bilquis College of Education - Official Website

A simple and clean college website for Fazaia Bilquis College of Education for Women, PAF Nur Khan Rawalpindi. Built using HTML, CSS, and JavaScript.

---

## Overview

This is a single-page website built for Fazaia Bilquis College of Education. The website displays college information including its history, departments, and a login form. All sections are accessible through a navigation bar at the top of the page. The website uses inline CSS for styling and a simple JavaScript alert for login functionality.

---

## Sections

### Header
- Displays the college logo on the left side
- Shows the college name and location in the center
- Uses flexbox layout for alignment
- Light blue background with dark blue text

### Navigation Bar
- Contains 4 navigation links: Home, About Us, Departments, Login
- Dark blue background with white text
- Links smoothly scroll to their respective sections
- Underline effect on hover

### About Us
- Displays the college building image on the right side using float
- Contains information about the college's history
- Includes establishment year (1984)
- Mentions the college's founding as Mujahida Academy
- Describes its affiliation with Punjab University

### Departments
- Displays departments in a styled HTML table
- The table has two columns: Department and Head of Department
- Currently includes:
  - Computer Science (Dr. Ehtisham)
  - Psychology (Dr. Ayesha)
- Dark blue header row with white text
- Light blue data rows with black text

### Login
- Contains a login form with the following fields:
  - Username/Email (text input)
  - Student ID (text input with placeholder: e.g BSCS-14-F25-1)
  - Password (text input)
- Submit button triggers a JavaScript alert showing "Login Successful"
- Create an Account button
- Form has a light blue background
- Form width is set to 30% of the page

### Footer
- Displays copyright text
- Light blue background matches the header
- Centered text

---

## Features

- Single-page website with all sections
- Navigation bar with anchor links to each section
- College logo and branding
- College building image
- Departments table with head of department information
- Login form with JavaScript alert popup
- Create an Account button
- Consistent color scheme (light blue and dark blue)
- Hover effects on navigation links and buttons
- Footer with copyright information

---

## Technologies Used

- **HTML5** - Page structure and content layout
- **CSS3** - Styling including flexbox, float, tables, forms, and hover effects
- **JavaScript** - Login form popup alert functionality

---

## Project Structure
```
College Website/
├── Fazaia Website.html    # Main HTML file containing all sections and styles
├── college.jpg            # College building image (used in About Us section)
└── logo.png               # College logo (displayed in header)
```

---

## How to Run

1. Download or clone this repository
```bash
   git clone https://github.com/ZimalYousuf3/Fazaia-Bilquis-College-Website.git
```

2. Navigate to the project folder
```bash
   cd Fazaia-Bilquis-College-Website
```

3. Open the website
   - Double click on **Fazaia Website.html**
   - Or open it in any web browser (Chrome, Firefox, Edge, etc.)

**Important:** Make sure college.jpg and logo.png are in the same folder as the HTML file. Otherwise the images will not display.

---

## CSS Concepts Used

- **Flexbox** - Used in the header for logo and text alignment
- **Float** - Used for positioning the college image on the right side
- **Border Collapse** - Used in the departments table for clean borders
- **Hover Effects** - Applied on navigation links and buttons
- **Padding and Margin** - Used throughout for spacing and layout
- **Text Alignment** - Used for centering navigation and footer content

---

## JavaScript Functionality

The website includes a simple JavaScript function:

- **showMessage()** - Triggered when the Submit button is clicked
  - Displays an alert pop-up with the message "Login Successful"
  - Attached to the Submit button using the onclick attribute

---

## Known Limitations

- Website is not responsive (does not adjust to different screen sizes)
- The login form does not have actual authentication functionality
- The JavaScript alert is a simple demonstration only
- Student ID input does not validate the format
- Password field uses text input type (not password type)
- The Create an Account button does not have any functionality yet

---

## Future Enhancements

This website can be improved with:
- Responsive design using media queries for mobile devices
- Password input type for security
- Form validation for all input fields
- Student ID format validation
- Actual login and account creation functionality
- More departments added to the table
- Multiple pages for each department
- Faculty member profiles
- Online admission form
- Contact form with email functionality
- Image carousel for college photos
- Event announcements section
- Gallery section
- CSS animations and transitions

---

## Related Repositories

- **[CPP-Basics](https://github.com/ZimalYousuf3/CPP-Basics)** - Fundamental C++ programs (100+ examples)
- **[CPP-Practice-Problems](https://github.com/ZimalYousuf3/CPP-Practice-Problems)** - Practice problems with data processing
- **[CPP-Management-Systems](https://github.com/ZimalYousuf3/CPP-Management-Systems)** - Complete management system applications

---

## Author

**Zimal Yousuf**
BSCS Student | Web Developer | C++ Programmer
Fazaia Bilquis College of Education for Women, PAF Nur Khan Rawalpindi

---

## Notes

- All files must be kept in the same directory for the website to work properly
- The website runs locally without any server setup required
- No external libraries or dependencies are used
- All CSS is written inside the HTML file using the style tag
- The website uses Sans-serif font family throughout for a clean look

---

*This website was built as a practice project to demonstrate HTML, CSS, and JavaScript skills learned during the Introduction to Frontend Development course.*
