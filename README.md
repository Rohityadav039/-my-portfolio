# Personal Portfolio Website

## Project Overview

This project is a simple personal portfolio website created as part of **Week 1: HTML - Your First Website**.

The purpose of this project is to demonstrate the fundamental concepts of HTML5, including document structure, semantic HTML, headings, paragraphs, links, images, lists, forms, attributes, and internal navigation.

The portfolio presents personal information, technical skills, areas of interest, and a contact form.

---

## Project Objectives

The main objectives of this project are:

* Understand the basic structure of an HTML5 document.
* Learn how HTML tags and elements work.
* Create headings and paragraphs.
* Add images with appropriate alternative text.
* Create internal and external hyperlinks.
* Build navigation between different sections.
* Use semantic HTML elements.
* Create a contact form.
* Apply HTML5 form validation attributes.
* Organize a basic web project using a proper folder structure.
* Test the website in a web browser.

---

## Technologies Used

* HTML5
* Visual Studio Code
* Web Browser
* Git
* GitHub

No external frameworks or libraries are required for this Week 1 project.

---

## Project Structure

```text
personal-portfolio/
│
├── index.html
├── README.md
├── images/
│   └── profile.jpg
│
└── screenshots/
    ├── home-page.png
    ├── about-section.png
    ├── skills-section.png
    └── contact-form.png
```

---

## HTML Concepts Learned

### 1. HTML Document Structure

The project uses the standard HTML5 document structure:

```html
<!DOCTYPE html>
<html>
<head>
</head>
<body>
</body>
</html>
```

`<!DOCTYPE html>` tells the browser that the document uses HTML5.

The `<head>` contains metadata and the page title.

The `<body>` contains the visible content of the webpage.

---

### 2. Headings

Heading elements are used to organize content:

```html
<h1>Rohit Yadav</h1>
<h2>About Me</h2>
<h3>Programming Languages</h3>
```

`<h1>` is used for the main page heading, while `<h2>` and `<h3>` organize subsections.

---

### 3. Paragraphs

Paragraphs are created using the `<p>` element.

Example:

```html
<p>
    Hello! I am Rohit Yadav, an MCA student at the Central University
    of Karnataka.
</p>
```

---

### 4. Links

The `<a>` element creates hyperlinks.

Internal navigation example:

```html
<a href="#about">About</a>
```

External link example:

```html
<a href="https://github.com/">GitHub</a>
```

---

### 5. Images

The portfolio contains a profile image using the `<img>` element.

```html
<img
    src="images/profile.jpg"
    alt="Profile picture of Rohit Yadav"
>
```

The `src` attribute specifies the image location.

The `alt` attribute provides alternative text for accessibility and situations where the image cannot be displayed.

---

### 6. Lists

Unordered lists are used for technical skills:

```html
<ul>
    <li>Python</li>
    <li>JavaScript</li>
    <li>PHP</li>
</ul>
```

An ordered list is used for areas of interest:

```html
<ol>
    <li>Web Development</li>
    <li>Cloud Computing</li>
</ol>
```

---

### 7. HTML Forms

The contact section contains a form with:

* Full Name
* Email Address
* Subject
* Message
* Submit button
* Reset button

Example:

```html
<form action="#" method="post">
```

The form uses HTML5 validation attributes such as:

```html
required
minlength
type="email"
```

These attributes allow the browser to perform basic input validation.

---

### 8. HTML Attributes

The project uses several HTML attributes, including:

* `id`
* `href`
* `src`
* `alt`
* `type`
* `name`
* `placeholder`
* `required`
* `minlength`
* `target`
* `rel`

---

## Semantic HTML

Semantic HTML elements are used to give meaningful structure to the webpage.

The project uses:

```text
<header>
<nav>
<main>
<section>
<footer>
```

### Header

Contains the website name and primary navigation.

### Navigation

Contains links to different sections of the portfolio.

### Main

Contains the primary page content.

### Section

Separates the About, Skills, Contact, and Links content.

### Footer

Contains copyright and project information.

---

## How to Run the Project

### Step 1: Install Visual Studio Code

Install Visual Studio Code on your computer.

### Step 2: Create the Project Folder

Create a folder named:

```text
personal-portfolio
```

### Step 3: Create the HTML File

Inside the folder, create:

```text
index.html
```

### Step 4: Create the Images Folder

Create:

```text
images/
```

Place the profile image inside this folder:

```text
images/profile.jpg
```

### Step 5: Add the HTML Code

Open `index.html` in Visual Studio Code and add the project code.

### Step 6: Open the Website

Open `index.html` in a web browser.

You can also use the Live Server extension in Visual Studio Code if available.

---

## Testing

The website was tested for the following functionality:

1. HTML page loads successfully.
2. Navigation links move to the correct sections.
3. Profile image loads correctly.
4. Alternative text is available for the image.
5. Skills lists display correctly.
6. Contact form fields are available.
7. Required field validation works.
8. Email field validates email format.
9. Minimum message length validation works.
10. Reset button clears the form.
11. External links open correctly.
12. HTML structure is checked for errors.

---

## Testing Evidence

Screenshots should be added to the `screenshots` folder.

Recommended screenshots:

```text
screenshots/
├── home-page.png
├── about-section.png
├── skills-section.png
└── contact-form.png
```

These screenshots demonstrate the functionality and structure of the completed portfolio.

---

## Expected Features

The completed portfolio contains:

* Personal introduction
* Profile image
* About section
* Technical skills
* Areas of interest
* Internal navigation
* External links
* Contact form
* HTML5 validation
* Semantic HTML structure
* Footer

---

## Future Improvements

The current project intentionally focuses on HTML because this is the Week 1 assignment.

Future versions can include:

* CSS styling
* Responsive design
* JavaScript interactions
* Dark and light mode
* Project showcase
* Animations
* Backend contact form
* Database integration
* GitHub Pages deployment

---

## Author

**Rohit Yadav**

MCA Student
Central University of Karnataka

Areas of Interest:

* Web Development
* Cloud Computing
* Software Development

---

## Conclusion

This project demonstrates the fundamental concepts of HTML5 by creating a structured personal portfolio website.

Through this project, I practiced HTML document structure, semantic elements, headings, paragraphs, links, images, lists, forms, attributes, navigation, and basic form validation.
