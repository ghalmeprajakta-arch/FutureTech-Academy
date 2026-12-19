# FutureTech Academy Website

A complete, responsive educational institute website built exclusively with **HTML5** and **CSS3** (no JavaScript or external CSS frameworks), integrating all 8 progressive assignments from the *HTML & CSS Progressive Website Development Assignments* booklet.

## Project Structure

```text
FutureTech-Academy/
├── index.html                 # Complete semantic HTML5 website
├── README.md                  # Project documentation and usage guide
├── css/
│   └── style.css              # Design system, Flexbox, CSS Grid, and responsive media queries
└── images/
    ├── logo.png               # FutureTech Academy logo
    ├── banner.jpg             # Hero section banner image
    ├── about.jpg              # About Us mentorship photo
    └── courses/
        ├── fullstack.jpg      # Full Stack Development thumbnail
        ├── datascience.jpg    # Data Science thumbnail
        ├── python.jpg         # Python Programming thumbnail
        ├── java.jpg           # Java Development thumbnail
        ├── uiux.jpg           # UI/UX Design thumbnail
        └── ai.jpg             # Artificial Intelligence thumbnail
```

## Features Included (Assignments 1–8)

1. **Semantic HTML5 Document Structure**: Uses `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<figure>`, `<blockquote>`, `<fieldset>`, and `<footer>`, along with accessible `alt` text and a skip-to-content link.
2. **Responsive Navigation Bar & Hero Section**: Sticky Flexbox navigation bar with academy logo, section links (`#home`, `#about`, `#features`, `#courses`, `#register`, `#testimonials`, `#contact`), a CSS-only mobile hamburger toggle, a CSS-only `:target` Login modal, and an introductory hero banner with primary/secondary calls to action.
3. **About Us, Mission, Vision & Highlights**: Flexbox two-column About Us section, dedicated Mission & Vision cards, an unordered list (`<ul>`) for *Why Choose Us?*, an ordered list (`<ol>`) for *Career Learning Tracks*, and a 4-card Features showcase (*Expert Trainers*, *Practical Learning*, *Placement Support*, *Certification*).
4. **Courses Grid**: 6 responsive course cards (*Full Stack Development*, *Data Science*, *Python Programming*, *Java Development*, *UI/UX Design*, *Artificial Intelligence*) arranged with CSS Grid, `object-fit: cover` thumbnails, duration/difficulty badges, illustrative course fees, and *Enroll Now* buttons.
5. **Frontend-Only Student Registration Form**: Native HTML5 form validation (`required`, `minlength`, `maxlength`, `pattern`, `type="email"`, `type="tel"`, `type="date"`, `type="file"`, radio buttons, dropdown `<select>`, `<textarea>`, terms checkbox, and Submit/Reset buttons) with properly linked `<label for="...">` attributes and `:focus` states.
6. **Testimonials, Contact & Footer**: 3 alumni testimonials, campus/email/phone contact cards, and a structured multi-column footer with quick links and copyright notice.
7. **Responsive Web Design**: Tested across `375px`, `425px`, `768px`, `1024px`, and `1440px` viewports with 3-column desktop, 2-column tablet, and 1-column mobile course layouts and zero horizontal scrolling.

## How to Open the Website

1. Download or navigate to the `FutureTech-Academy` folder on your computer.
2. Double-click `index.html` to open it directly in any modern web browser (Chrome, Edge, Firefox, or Safari).
3. *(Optional)* For live reloading during development, open the `FutureTech-Academy` folder in VS Code and launch `index.html` with the **Live Server** extension, or run a local static server from the project folder:
   ```powershell
   python -m http.server 8000
   ```
   Then visit `http://localhost:8000` in your browser.
