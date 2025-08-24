# Soumya Roy - Research Portfolio

A professional, research-oriented portfolio website designed for PhD applications and academic presentations.

## Features

- **Modern Design**: Clean, professional layout with research-focused aesthetics
- **Responsive**: Fully responsive design that works on all devices
- **Interactive**: Smooth animations, filtering, and smooth scrolling
- **Academic Focus**: Sections for research, publications, experience, and contact
- **Professional**: Suitable for PhD applications and academic networking

## File Structure

```
portfolio/
├── index.html          # Main HTML file
├── styles.css          # CSS styling
├── script.js           # JavaScript functionality
├── README.md           # This file
└── Soumya Roy CV.pdf  # Your CV (reference)
```

## Customization Guide

### 1. Personal Information

Replace all placeholder text marked with `[Your Field]`, `[specific areas]`, etc. with your actual information:

- **Hero Section**: Update your name, title, and description
- **About Section**: Add your research background and areas of expertise
- **Research Section**: Describe your specific research focus and methodologies
- **Publications**: Add your actual publications with titles, authors, and links
- **Experience**: Update with your academic and research experience
- **Contact**: Add your real contact information

### 2. Research Areas

In the About section, replace the placeholder research areas:
```html
<span class="area-tag">[Area 1]</span>
<span class="area-tag">[Area 2]</span>
```

With your actual research areas like:
```html
<span class="area-tag">Machine Learning</span>
<span class="area-tag">Data Science</span>
<span class="area-tag">Computer Vision</span>
```

### 3. Skills

The portfolio now includes a skills section showcasing your technical expertise. You can customize the skill levels and add new skills as needed:

```html
<div class="skill-item">
    <div class="skill-icon">
        <i class="fab fa-java"></i>
    </div>
    <h4>Java</h4>
    <div class="skill-level">
        <div class="skill-bar" style="width: 90%"></div>
    </div>
</div>
```

### 4. Experience Timeline

Update the experience section with your actual academic journey:
```html
<div class="timeline-item">
    <div class="timeline-marker"></div>
    <div class="timeline-content">
        <h3>Research Assistant</h3>
        <p class="timeline-org">University Name</p>
        <p class="timeline-period">2022 - Present</p>
        <p class="timeline-description">
            Describe your role, research projects, and achievements...
        </p>
    </div>
</div>
```

### 5. Statistics

Update the statistics in the About section to reflect your actual achievements:
```html
<div class="stat-item">
    <h3>8</h3>
    <p>Publications</p>
</div>
```

### 6. Contact Information

Update your contact details:
```html
<div class="contact-item">
    <div class="contact-icon">
        <i class="fas fa-envelope"></i>
    </div>
    <div>
        <h3>Email</h3>
        <p>soumya.roy@university.edu</p>
    </div>
</div>
```

### 7. Social Links

Update the footer social links with your actual profiles:
```html
<div class="social-links">
    <a href="https://linkedin.com/in/yourprofile" class="social-link">
        <i class="fab fa-linkedin"></i>
    </a>
    <a href="https://researchgate.net/profile/yourprofile" class="social-link">
        <i class="fab fa-researchgate"></i>
    </a>
    <a href="https://github.com/yourusername" class="social-link">
        <i class="fab fa-github"></i>
    </a>
    <a href="https://scholar.google.com/citations?user=yourid" class="social-link">
        <i class="fab fa-google-scholar"></i>
    </a>
</div>
```

## Color Scheme

The portfolio uses a professional color scheme that can be customized in `styles.css`:

```css
:root {
    --primary-color: #2c3e50;      /* Dark blue-gray */
    --secondary-color: #3498db;    /* Blue */
    --accent-color: #e74c3c;       /* Red */
    --text-primary: #2c3e50;       /* Dark text */
    --text-secondary: #7f8c8d;     /* Gray text */
    --bg-light: #f8f9fa;           /* Light background */
    --bg-white: #ffffff;            /* White background */
}
```

## Deployment

### Local Development

1. Open `index.html` in your web browser
2. Make changes to the files and refresh to see updates

### Web Hosting

1. **GitHub Pages** (Free):
   - Create a GitHub repository
   - Upload your files
   - Enable GitHub Pages in repository settings

2. **Netlify** (Free):
   - Drag and drop your portfolio folder to Netlify
   - Get a live URL instantly

3. **Vercel** (Free):
   - Connect your GitHub repository
   - Automatic deployments on updates

### Custom Domain

1. Purchase a domain (e.g., `soumyaroy.com`)
2. Configure DNS settings to point to your hosting provider
3. Update the portfolio with your custom domain

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance Features

- Optimized CSS with CSS variables
- Debounced scroll events
- Lazy loading animations
- Responsive images
- Minimal JavaScript footprint

## Accessibility Features

- Semantic HTML structure
- Keyboard navigation support
- Focus management
- Screen reader friendly
- High contrast ratios

## SEO Optimization

- Semantic HTML tags
- Meta descriptions
- Proper heading hierarchy
- Fast loading times
- Mobile-friendly design

## Maintenance

- Regularly update publications
- Keep experience timeline current
- Update research areas as they evolve
- Monitor and update contact information
- Test on different devices periodically

## Support

For customization help or technical issues:
1. Check the HTML structure and CSS classes
2. Use browser developer tools to inspect elements
3. Ensure all file paths are correct
4. Validate HTML and CSS syntax

## License

This portfolio template is created for academic and professional use. Feel free to modify and use for your personal portfolio.

---

**Note**: Remember to replace all placeholder content with your actual information before deploying. The portfolio is designed to be easily customizable while maintaining a professional, research-oriented appearance suitable for PhD applications.
