# Copilot Instructions for Benchmark Universe

## Project Overview
An educational web application titled "Benchmark Universe" - a multi-page interactive learning platform about Earth's changes over time. Currently a static HTML/CSS site with 7 pages covering topics like mountains, caves, canyons, and erosion.

## Architecture & Structure

### Pages & Navigation Pattern
- **index.html**: Cover page with branding and "Next" link to page2.html
- **pages 2-7**: Content pages with consistent navigation pattern:
  - Top navbar: Menu button, title, separator, "Cover" link
  - Left/right navigation arrows linking to adjacent pages using relative paths
  - Content area: flexbox-based layouts with images and interactive elements

### Key Pattern: Sequential Page Linking
Pages use absolute href paths to navigate: `index.html` → `page2.html` → `page3.html` → ... → `page7.html`
When adding pages, maintain this chain and use relative paths like `href="page2.html"` and `<img src="./img/Next Page.png">`

### Styling System
- **Global styles.css**: Single stylesheet (~592 lines) applied to all pages
- Uses SCSS-like nesting syntax (ensure CSS preprocessor or flatten for production)
- Key component classes:
  - `.nav`: Dark header bar (#33415a) with flexbox layout
  - `.bg`: White content container with shadow and responsive padding
  - `.nav-arrow`: Positioned navigation buttons (left/right)
  - `.box_topic`: Section headers with grade indicators
  - `.reading-table`: Editable content tables (page3+ pattern)

## Important Conventions

### Image Asset Patterns
- Images live in two locations: `./img/` folder (used with `./img/filename`) and root directory (used as `filename.png`)
- Common images: "Menu Button.png", "Next Page.png", "For.png" (left arrow), grade indicators
- Alt text required for accessibility

### Form & Interactive Elements
- **Contenteditable elements**: Used for direct editing (e.g., table cells in page3.html)
- **Checkboxes**: Topics use `<input type="checkbox">` for selection
- No client-side validation yet—script.js is empty (ready for enhancement)

## Common Development Tasks

### Adding a New Page
1. Create `pageN.html` with standard template from existing pages
2. Link previous page's right arrow to new page: `href="pageN.html"`
3. Link new page's left arrow to previous: `href="pageN-1.html"`
4. Ensure all images use correct path (`./img/` or root)
5. Update page navigation in relevant parent pages

### Styling Updates
- Edit `styles.css` directly; affects all pages immediately
- For component-specific styles, add classes following existing pattern (`.box_topic`, `.content`, etc.)
- Test responsiveness: viewport meta tag ensures mobile support

### JavaScript Enhancement
- `script.js` is empty—ready for features like form submission, interactivity, or localStorage for progress tracking
- Avoid inline scripts; place all logic in script.js and reference it in pages

## Key Quirks & Technical Notes
- Inconsistent path styles: some images use `./img/`, others use direct filename—standardize to `./img/` for new additions
- CSS contains hardcoded dimensions (e.g., `.cover_text` at 560.3773193359375px width)—use relative units for responsive design
- No build process or minification—suitable for educational/static deployment
