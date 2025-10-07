# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project Overview

This is a **personal portfolio website** for Syed Toushik Hossen, built as a single-page application using pure HTML, CSS, and JavaScript. The site showcases education, professional experience, technical skills, awards, projects, articles, and contact information.

### Key Characteristics
- **Single-file architecture**: Everything is contained in `index.html` (1,544 lines)
- **No build system**: Direct HTML/CSS/JavaScript without frameworks or bundlers
- **Self-contained**: All styles and scripts are embedded inline
- **Static hosting ready**: Can be deployed directly to any web server

## Development Commands

### Local Development
```powershell
# Start a local server (if Python is available)
python -m http.server 8000

# Or using Node.js (if available)
npx serve .

# Or simply open the file directly in browser
Start-Process index.html
```

### Testing
```powershell
# No formal testing framework - test manually in browsers
# Check responsive design at different screen sizes
# Verify all links work (both internal anchors and external links)
# Test accessibility features like keyboard navigation
```

### Deployment
```powershell
# Simple file copy deployment - no build step needed
# Just upload index.html and all asset folders to web server
```

## Architecture & Code Structure

### Single-File Architecture
The entire application is contained within `index.html`:

- **Lines 1-13**: HTML head with meta tags and Google Fonts
- **Lines 14-856**: Embedded CSS styles with custom CSS variables
- **Lines 857-1544**: HTML body structure and embedded JavaScript

### CSS Architecture
- **CSS Custom Properties**: Consistent theming using CSS variables (lines 14-27)
- **Mobile-first responsive design**: Breakpoints at 1024px, 768px, and 520px
- **Component-based styles**: Card components, buttons, navigation, sections
- **Animations**: Keyframe animations, transitions, and scroll-based effects

### JavaScript Features
- **Intersection Observer API**: For fade-in animations and performance optimization
- **Smooth scrolling**: Custom implementation for anchor navigation
- **Mobile navigation**: Toggle menu with accessibility support
- **Performance optimizations**: RequestAnimationFrame for parallax effects
- **Accessibility**: Keyboard navigation, ARIA attributes, skip links

### Content Structure
```
/
├── index.html                    # Main application file
├── profile.jpg                   # Profile image
├── champion.jpg                  # Award image  
├── classroom-genius.jpg          # Award image
├── Education/                    # Educational institution logos
├── Experience/                   # Work experience photos and logos
└── Honors & Awards/             # Certificate and award images
```

## Key Development Areas

### Responsive Design System
- Uses CSS Grid and Flexbox for layouts
- Three main breakpoints with progressive enhancement
- Mobile-first approach with desktop enhancements

### Performance Optimization
- Lazy loading for images with `loading="lazy"`
- Error handling for missing images with `onerror` attributes
- RequestAnimationFrame for smooth animations
- Intersection Observer for efficient scroll animations

### Accessibility Features
- Semantic HTML structure with proper headings
- Skip links for keyboard navigation
- ARIA attributes for interactive elements
- Color contrast considerations in the dark theme
- Focus management for mobile navigation

### Content Management
- Awards and experiences are hard-coded in HTML
- External links to GitHub projects and articles
- Image assets organized in logical folder structure

## Common Modifications

### Adding New Content
- **New project**: Add to the `#projects` section following the existing card pattern
- **New experience**: Add to the `#experience` section with timeline-item structure  
- **New award**: Add to the `#awards` section in the project-card format
- **New skill**: Add skill-badge spans to appropriate skill-card in `#skills` section

### Styling Changes
- **Color scheme**: Modify CSS custom properties in `:root` (lines 14-27)
- **Typography**: Update Inter font usage or add new font imports
- **Layout**: Adjust grid/flex properties in section-specific styles
- **Animations**: Modify keyframes or transition properties

### Asset Management
- **Images**: Place in appropriate folders (Education/, Experience/, etc.)
- **Optimization**: Compress images before adding to project
- **Fallbacks**: Include onerror handlers for new images

## Browser Compatibility

The site uses modern web APIs and CSS features:
- **CSS Grid and Flexbox**: Well-supported across modern browsers  
- **CSS Custom Properties**: IE11+ support
- **Intersection Observer**: Modern browsers (polyfill may be needed for IE)
- **RequestAnimationFrame**: Widely supported
- **Backdrop-filter**: Limited support (graceful degradation implemented)

## Performance Considerations

- **Critical CSS**: All styles are inlined for faster first paint
- **Image optimization**: Consider WebP format for better compression
- **JavaScript bundling**: Could benefit from minification in production
- **Caching strategy**: Implement proper cache headers when deploying

## External Dependencies

### Fonts
- Google Fonts Inter family loaded from CDN
- Could be self-hosted for better performance/privacy

### External Links
- GitHub repositories: Links to actual projects
- Blog articles: Links to external Blogger site
- Social media: Direct links to profiles

The codebase is well-structured for a single-file application with good separation of concerns through CSS classes and JavaScript modules within the single file.