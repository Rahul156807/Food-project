# Food Delivery Website Project

## Overview
This project is a static website for a food delivery service, designed to showcase features, meals, cities served, testimonials, pricing plans, and a contact form. It uses modern web technologies and is suitable for portfolios or as a starting point for a more dynamic web application.

## Features
- Responsive design using CSS Grid and media queries
- Animated sections with AOS (Animate On Scroll)
- Smooth scrolling navigation with jQuery
- Multiple sections: Features, Meals, Steps, Cities, Testimonials, Plans, Contact
- Rich use of images for meals, cities, customers, and branding
- Modern fonts and icons (Google Fonts, Ionicons)

## Project Structure
```
index.html
Resources/
  css/
    style.css
    img/
      ... (images for meals, backgrounds, app, etc.)
  data/
  img/
    ... (additional images)
  js/
vendors/
  css/
    grid.css
    normalize.css
    queries.css
    ... (PDFs, docs)
  font/
  js/
```

## Technologies Used
- HTML5
- CSS3 (custom styles, grid, responsive queries)
- JavaScript (jQuery for smooth scrolling)
- AOS (Animate On Scroll)
- Ionicons (icon library)
- Google Fonts

## How to Use
1. Open `index.html` in your browser to view the website.
2. All styles and images are included in the `Resources` and `vendors` folders.
3. No backend or server is required; this is a static site.

## Customization
- Update images in `Resources/img/` as needed.
- Edit `Resources/css/style.css` for custom styles.
- Modify `index.html` to change content or structure.

## Known Issues / Improvements
- Some typos and minor HTML issues may exist (e.g., class name inconsistencies, missing closing tags).
- The contact form is not connected to a backend.
- Some folders/files may be unused or for future expansion (e.g., `data/`, `vendors/font/`).

## Credits
- [AOS - Animate On Scroll](https://michalsnik.github.io/aos/)
- [Ionicons](https://ionic.io/ionicons)
- [Google Fonts - Lato](https://fonts.google.com/specimen/Lato)

---

## How to Push This Project to GitHub

1. **Initialize Git (if not already):**
   Open PowerShell in your project folder and run:
   ```powershell
   git init
   ```

2. **Add all files:**
   ```powershell
   git add .
   ```

3. **Commit your changes:**
   ```powershell
   git commit -m "Initial commit"
   ```

4. **Create a new repository on GitHub:**
   - Go to https://github.com and log in.
   - Click the "+" icon and select "New repository".
   - Name your repo (e.g., `food-delivery-website`), add a description, and create it.

5. **Connect your local repo to GitHub:**
   Copy the repo URL (e.g., `https://github.com/yourusername/food-delivery-website.git`) and run:
   ```powershell
   git remote add origin https://github.com/yourusername/food-delivery-website.git
   ```

6. **Push your code:**
   ```powershell
   git branch -M main
   git push -u origin main
   ```

Your project will now be on GitHub!
