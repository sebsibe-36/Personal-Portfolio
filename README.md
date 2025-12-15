# Software Engineer Portfolio Website

A modern, fully responsive personal portfolio website for software engineers with a clean UI/UX, smooth animations, and professional tech aesthetic.

## Features

### 🎨 Design
- Modern color palette with blues and purples
- Light and dark mode toggle
- Elegant typography and subtle shadows
- Smooth animations (fade-in, slide-in, smooth scroll)
- Fully responsive (mobile, tablet, desktop)

### 📱 Sections
1. **Home/Hero Section**
   - Attractive headline with name and profession
   - Professional tagline
   - Profile picture with animated border
   - Call-to-action buttons (Download CV, Contact Me, Hire Me)
   - Social media links

2. **About Me**
   - Brief biography
   - Core software engineering values
   - Education details
   - Certifications list

3. **Skills Section**
   - Programming languages with skill bars
   - Frameworks and libraries with badges
   - Tools and technologies
   - Icon-based display

4. **Projects Portfolio**
   - Grid layout with project cards
   - Project screenshots
   - Tech stack tags
   - Demo and GitHub links
   - Hover effects with overlay

5. **Experience Section**
   - Timeline layout
   - Job roles and responsibilities
   - Achievements
   - Tech stack used

6. **Contact Section**
   - Contact form (Name, Email, Subject, Message)
   - Email and phone information
   - Social media icons
   - Location details

7. **Footer**
   - Copyright information
   - Social links
   - Minimal design

### ✨ Interactive Features
- Smooth scroll navigation
- Active navigation highlighting
- Mobile hamburger menu
- Typing effect on hero title
- Skill bar animations on scroll
- Project card hover effects
- Scroll-to-top button
- Parallax effect on hero section
- Theme persistence (localStorage)
- Form validation

## Installation

1. Clone or download this repository
2. Open `index.html` in your web browser
3. No build process required!

## Customization

### Personal Information
Edit `index.html` to update:
- Name and title
- Biography and tagline
- Education and certifications
- Work experience
- Contact information
- Social media links

### Profile Picture
Replace the placeholder image URL in the hero section:
```html
<img src="image/sori.jpg" alt="Your Name">
```

### Projects
Update project cards with your own:
- Project images
- Descriptions
- Tech stacks
- Demo and GitHub links

### Skills
Modify skill bars and badges to match your expertise:
- Adjust skill percentages in the `style` attribute
- Add or remove skills as needed

### Colors
Customize the color scheme in `styles.css`:
```css
:root {
    --primary-color: #6366f1;
    --secondary-color: #8b5cf6;
    --accent-color: #ec4899;
}
```

### CV Download
Place your CV file in an `assets` folder and update the link:
```html
<a href="assets/cv.pdf" download>Download CV</a>
```

## Technologies Used

- HTML5
- CSS3 (Custom Properties, Grid, Flexbox)
- Vanilla JavaScript (ES6+)
- Font Awesome Icons
- Google Fonts (Inter)

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## Performance

- Lightweight (no heavy frameworks)
- Fast loading times
- Optimized animations
- Minimal dependencies

## Optional Enhancements

The code includes optional features you can enable:
- Cursor trail effect (uncomment in `script.js`)
- Additional parallax effects
- Project card tilt on hover

## Contact Form

The contact form currently logs to console. To make it functional:
1. Set up a backend service (Node.js, PHP, etc.)
2. Use a service like Formspree, EmailJS, or Netlify Forms
3. Update the form submission handler in `script.js`

## License

Free to use for personal and commercial projects.

## Credits

Created with ❤️ for software engineers who want to showcase their work professionally.
