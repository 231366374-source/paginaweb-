# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a static website showcasing an academic project about water scarcity in Iztapalapa, Mexico City. The project is part of the Prepa en Línea SEP (online high school) program by María del Rocío García Alvarado.

## Architecture

The website is built with vanilla HTML, CSS, and JavaScript:

- **index.html**: Main HTML structure with semantic sections (hero, project, resources, author, footer)
- **styles.css**: Modern CSS with CSS Grid, Flexbox, animations, and responsive design
- **script.js**: Interactive features including smooth scrolling, intersection observers for animations, and responsive behavior

### Key Design Patterns

- **Responsive Grid Layout**: Using CSS Grid for resources cards and content sections
- **Intersection Observer API**: For scroll-triggered animations on cards and stats
- **CSS Custom Properties**: All colors and design tokens defined in `:root` for easy theming
- **Mobile-First Responsive**: Breakpoint at 768px for tablet/mobile layouts

## Running the Website

Since this is a static website, you can open it directly:

```bash
# Option 1: Open directly in browser
open index.html

# Option 2: Use Python's HTTP server
python3 -m http.server 8000

# Option 3: Use Node's http-server (if installed)
npx http-server -p 8000
```

Then navigate to `http://localhost:8000`

## Document Structure

The project includes academic documents in the root directory:
- PDF files: Research and planning documents
- DOCX files: Activity documents and course materials
- PPTX files: Project presentations

All documents are linked from the "Recursos" section of the website for easy download.

## Styling System

### Color Scheme
- Primary: `#2563eb` (blue)
- Secondary: `#7c3aed` (purple)
- Accent: `#06b6d4` (cyan)

### Key Components
- `.recurso-card`: Resource cards with hover effects and download buttons
- `.hero`: Full-width hero section with gradient overlay
- `.section-header`: Consistent section titles with decorative divider
- `.autora-info`: Author information card with avatar and details

## Making Changes

### Adding New Resources
To add a new resource card, copy the `.recurso-card` structure in the "Recursos" section and update:
- Icon emoji in `.recurso-icon`
- Title in `h3`
- Description in `p`
- File type and size in `.recurso-meta`
- Download link href in `.btn-download`

### Modifying Colors
Update CSS custom properties in `:root` at the top of `styles.css`.

### Adding Sections
Follow the existing section structure:
```html
<section id="section-name" class="section-class">
    <div class="container">
        <div class="section-header">
            <h2>Title</h2>
            <div class="divider"></div>
        </div>
        <!-- content -->
    </div>
</section>
```
