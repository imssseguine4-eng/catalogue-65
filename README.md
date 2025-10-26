# CatalogueThisWeek - Static Blog (Dark Mode Edition)

This project is a static HTML and CSS blog created for CatalogueThisWeek.com. It is designed to be lightweight, fast, SEO-friendly, and fully responsive without any JavaScript or external frameworks. This version features a sophisticated "Dark Mode Elegance" theme.

## Project Overview

The blog serves as a content marketing platform to provide value to users by offering tips and strategies for saving money at various supermarkets worldwide. It aims to drive traffic to the main `cataloguethisweek.com` website with a refined and luxurious tone. All content is in French.

### Features

-   **Pure HTML & CSS:** No JavaScript, ensuring maximum performance and compatibility.
-   **Dark Mode Elegance Theme:** A professional and stylish dark theme with soft gold accents.
-   **Responsive Design:** Mobile-first layout built with CSS Grid and Flexbox for a seamless experience on all devices.
-   **SEO Optimized:** Clean, semantic HTML structure with unique meta titles, descriptions, and keywords for each page, all in French.
-   **Consistent UI:** A sophisticated and user-friendly design is used across all pages.

## File Structure

The project follows a simple and intuitive file structure:

```
/
|-- index.html                 # Main homepage
|-- offers.html                # Sub-page for offers by country
|-- about.html                 # Sub-page with company info
|-- contact.html               # Sub-page with contact details
|-- styles.css                 # Single stylesheet for all pages
|-- article-za-shoprite.html   # Example article page
|-- article-us-publix.html     # Example article page
|-- article-uk-sainsburys.html # Example article page
|-- article-de-rewe.html       # Example article page
|-- article-ca-no-frills.html  # Example article page
|-- article-au-woolworths.html # Example article page
|-- README.md                  # This documentation file
```

## How to Add a New Article

1.  **Duplicate an existing article file:** Copy and paste an existing article HTML file (e.g., `article-za-shoprite.html`).
2.  **Rename the new file:** Use a descriptive, URL-friendly name (e.g., `article-us-kroger.html`).
3.  **Update the content (in French):**
    -   Change the `<title>`, `<meta name="description">`, and `<meta name="keywords">` in the `<head>` section.
    -   Update the `<h1>` heading in the `.article-header`.
    -   Modify the publish date and category link in the `.article-meta` paragraph.
    -   Replace the article's body content with the new text, ensuring to use semantic tags like `<h2>`, `<h3>`, `<p>`, `<ul>`, and `<blockquote>`.
    -   Update the links in the "Related Articles" widget in the sidebar (`<aside>`).
4.  **Link to the new article:** Add a new article card to the homepage (`index.html`) linking to your new file.

## Customization

### Colors and Fonts

The primary colors, fonts, and other design tokens are defined as CSS variables in the `:root` selector at the top of `styles.css`. You can easily change the site's look and feel by modifying these variables.

```css
:root {
    --primary-color: #c5a47e; /* Soft Gold */
    --dark-color: #121212;
    --card-bg-color: #1e1e1e;
    --heading-font: 'Playfair Display', serif;
    --body-font: 'Inter', sans-serif;
    /* ... and so on */
}
```

### Content

All content is hard-coded into the HTML files. To change text on any page, simply open the corresponding `.html` file and edit it directly.
