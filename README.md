# Portfolio – [Your Name]

A clean, modern, single-scroll personal portfolio website built with HTML, CSS, and JavaScript.

## Features

- **Minimalist Design**: Clean layout with soft neutral colors and lots of white space
- **Large Typography**: Modern, readable text using Inter font family
- **Single-Scroll Layout**: Smooth scrolling between sections
- **Responsive Design**: Mobile-friendly with hamburger navigation
- **Fade-in Animations**: Subtle animations as you scroll through the page
- **Contact Form**: Functional contact form with validation
- **Portfolio Grid**: Showcase your work with hover effects
- **Testimonials**: Display client feedback in an elegant layout

## Sections

1. **Hero Section**: Welcome headline, intro text, and professional photo
2. **About Me**: Personal introduction with portrait
3. **Portfolio**: Grid of 6 project thumbnails with descriptions
4. **Testimonials**: Client quotes in a clean layout
5. **Contact**: Contact form and contact information

## File Structure

```
/
├── index.html          # Main HTML file
├── css/
│   └── styles.css      # All styles and responsive design
├── js/
│   └── main.js         # JavaScript functionality
├── images/             # Image assets (add your photos here)
│   ├── hero-photo.jpg
│   ├── about-portrait.jpg
│   ├── project-1.jpg
│   ├── project-2.jpg
│   ├── project-3.jpg
│   ├── project-4.jpg
│   ├── project-5.jpg
│   └── project-6.jpg
├── assets/             # Additional assets
└── README.md           # This file
```

## Setup Instructions

### 1. Customize Content

Replace all instances of `[Your Name]` in the HTML file with your actual name:

```html
<title>Portfolio – [Your Name]</title>
<div class="nav-logo">[Your Name]</div>
<h1 class="hero-title fade-in">Hello, I'm [Your Name]</h1>
```

### 2. Add Your Images

Place your images in the `images/` folder:

- **hero-photo.jpg**: Your main professional photo (recommended: 800x600px)
- **about-portrait.jpg**: Portrait for the About section (recommended: 600x800px)
- **project-1.jpg** through **project-6.jpg**: Portfolio project images (recommended: 800x600px)

### 3. Update Portfolio Content

Edit the portfolio section in `index.html` to showcase your actual projects:

```html
<div class="portfolio-item fade-in">
    <div class="portfolio-image">
        <img src="images/project-1.jpg" alt="Your Project Name">
    </div>
    <div class="portfolio-content">
        <h3>Your Project Title</h3>
        <p>Description of your project and what you accomplished</p>
    </div>
</div>
```

### 4. Update Testimonials

Replace the placeholder testimonials with real client feedback:

```html
<div class="testimonial fade-in">
    <div class="testimonial-content">
        <p>"Your actual client testimonial here."</p>
    </div>
    <div class="testimonial-author">
        <h4>Client Name</h4>
        <span>Client Title, Company</span>
    </div>
</div>
```

### 5. Update Contact Information

Update the contact section with your actual information:

```html
<div class="contact-item">
    <span class="contact-label">Email:</span>
    <a href="mailto:your-email@example.com">your-email@example.com</a>
</div>
<div class="contact-item">
    <span class="contact-label">LinkedIn:</span>
    <a href="https://linkedin.com/in/yourprofile" target="_blank">linkedin.com/in/yourprofile</a>
</div>
```

### 6. Customize Colors (Optional)

The website uses a soft neutral color palette. You can customize colors in `css/styles.css`:

```css
:root {
    --primary-color: #2d3748;
    --secondary-color: #4a5568;
    --background-light: #f7fafc;
    --background-white: #ffffff;
}
```

## Features Explained

### Smooth Scrolling
- Navigation links smoothly scroll to sections
- Account for fixed navbar offset

### Fade-in Animations
- Elements fade in as they enter the viewport
- Uses Intersection Observer API for performance

### Mobile Navigation
- Hamburger menu for mobile devices
- Responsive design that works on all screen sizes

### Contact Form
- Form validation for required fields
- Email format validation
- Success/error notifications
- Form reset after submission

### Hover Effects
- Portfolio items lift on hover
- Testimonials have subtle hover animations
- Buttons have smooth transitions

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## Performance Features

- Optimized images (recommended formats: WebP, JPEG)
- CSS and JavaScript minification ready
- Lazy loading for images
- Smooth animations using CSS transforms

## Customization Tips

### Adding More Sections
1. Add new section to HTML
2. Add corresponding styles to CSS
3. Update navigation menu
4. Add fade-in class for animations

### Changing Fonts
Replace the Google Fonts link in the HTML head with your preferred font:

```html
<link href="https://fonts.googleapis.com/css2?family=YourFont:wght@300;400;500;600;700&display=swap" rel="stylesheet">
```

### Adding More Portfolio Items
The grid automatically adjusts to accommodate more items. Simply copy the portfolio-item structure and add your content.

## Deployment

### GitHub Pages
1. Push your code to a GitHub repository
2. Go to Settings > Pages
3. Select source branch (usually main)
4. Your site will be available at `https://username.github.io/repository-name`

### Netlify
1. Drag and drop your project folder to Netlify
2. Your site will be deployed instantly
3. Custom domain can be added in settings

### Vercel
1. Connect your GitHub repository to Vercel
2. Deploy automatically on every push
3. Custom domain support included

## License

This project is open source and available under the [MIT License](LICENSE).

## Support

If you need help customizing this portfolio, feel free to:
- Check the code comments for guidance
- Modify the CSS variables for easy color changes
- Add your own JavaScript functionality as needed

---

**Note**: Remember to replace all placeholder content with your actual information before deploying your portfolio! 