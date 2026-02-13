# Terralogic Survey Website Documentation

## Overview
This is a static website built with HTML5, CSS3, and vanilla JavaScript. It is designed to be fast, responsive, and SEO-friendly.

### Project Structure
- `index.html`: The main homepage file containing all content.
- `styles.css`: The main stylesheet for design and layout.
- `script.js`: JavaScript for interactive elements (mobile menu, sticky header, animations).
- `popup.css`: Styles specifically for the popup modal.
- `assets/`: Directory containing images and other static assets.

## How to Make Changes

### 1. Updating Contact Information
To change phone numbers or email addresses:
1.  Open `index.html`.
2.  Search for the "Contact Section" (around line 170).
3.  Update the phone numbers in the `href="tel:..."` and the display text.
    - Example: `<a href="tel:+919744181775">+91 97441 81775</a>`
4.  **Important**: Also update the WhatsApp button link at the bottom of the file (around line 256).
    - Format: `https://wa.me/919744181775` (use international format without `+` or spaces).

### 2. Changing Images
1.  Place your new image in the `assets/images/` folder.
2.  Open `index.html`.
3.  Locate the image tag you want to change (e.g., Hero background or About Us image).
4.  Update the `src` attribute to point to the new filename.
    - Example: `<img src="assets/images/new-image.jpg" ...>`

### 3. SEO Settings
SEO settings are located in the `<head>` section of `index.html`.
- **Title**: `<title>...</title>`
- **Description**: `<meta name="description" content="...">`
- **Keywords**: `<meta name="keywords" content="...">`
- **Social Media (Open Graph)**: Update `og:title`, `og:description`, and `og:image` tags.

### 4. WhatsApp Button
The floating WhatsApp button is an `<a>` tag with class `whatsapp-float` located near the end of `index.html`.
- **Style**: Styles are defined in `styles.css` under `/* WhatsApp Float Button */`.

## Deployment
Since this is a static site, you can deploy it to any static hosting service (GitHub Pages, Netlify, Vercel) or a traditional web server by simply uploading the files.
