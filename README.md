# FullStack Java Developer Portfolio Website

A modern, responsive portfolio website built with HTML, CSS, JavaScript, and TailwindCSS.

## Features

- ✅ Fully Responsive (Mobile First Design)
- ✅ Sticky Navigation Bar with Smooth Scroll
- ✅ Dark/Light Mode Toggle
- ✅ Section Animations (Fade-in, Slide-in effects)
- ✅ Clean Typography (Google Fonts)
- ✅ Professional Modern UI Design

## Sections

1. **Home** - Landing page with hero section
2. **About Me** - Personal introduction and background
3. **Projects** - Showcase of your work
4. **Skills** - Technical skills and technologies
5. **Experience & Education** - Professional experience and educational background
6. **Contact** - Contact form and information

## Setup Instructions

### 1. Add Your Assets

Place the following files in the `assets/` folder:

- `profile.jpg` - Your profile picture (400x400px recommended)
- `about.jpg` - About section image (800x600px recommended)
- `resume.pdf` - Your resume/CV in PDF format

### 2. Customize Content

Update the following in `index.html`:

- **Name**: Replace "John Doe" with your name
- **Email**: Update email addresses
- **Phone**: Update phone number
- **Location**: Update your location
- **Social Media Links**: Update GitHub, LinkedIn, Twitter URLs
- **Projects**: Update project details, descriptions, and links
- **Experience**: Update your work experience
- **Education**: Update your educational background
- **Skills**: Modify skills as needed

### 3. Customize Colors (Optional)

The website uses TailwindCSS with a blue color scheme. To change colors:

- Edit the color classes in `index.html` (e.g., `blue-600`, `blue-400`)
- Update the color scheme in `style.css` if needed

## File Structure

```
Webappportfolio/
├── index.html          # Main HTML file
├── style.css           # Custom CSS styles
├── script.js           # JavaScript functionality
├── assets/             # Assets folder
│   ├── profile.jpg     # Your profile image
│   ├── about.jpg       # About section image
│   └── resume.pdf      # Your resume
└── README.md           # This file
```

## How to Use

1. Open `index.html` in a web browser
2. The website works offline (no build process required)
3. For production, you can host it on any static hosting service:
   - GitHub Pages
   - Netlify
   - Vercel
   - Any web server

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Technologies Used

- HTML5
- CSS3
- JavaScript (ES6+)
- TailwindCSS (via CDN)
- Google Fonts (Inter & Poppins)
- Font Awesome (for icons)

## Features Explained

### Dark/Light Mode
- Toggle button in the navigation bar
- Preference is saved in localStorage
- Smooth transitions between themes

### Smooth Scrolling
- Clicking navigation links smoothly scrolls to sections
- Active section highlighting in navigation

### Animations
- Fade-in animations on scroll
- Slide-in animations for sections
- Hover effects on cards and buttons

### Responsive Design
- Mobile-first approach
- Hamburger menu for mobile devices
- Optimized layouts for all screen sizes

## Customization Tips

1. **Change Theme Colors**: Search and replace color classes (e.g., `blue-600` → `green-600`)
2. **Add More Sections**: Follow the existing section structure
3. **Modify Animations**: Edit animation classes in `style.css`
4. **Update Fonts**: Change Google Fonts import in `index.html`

## License

This portfolio template is free to use and modify for personal and commercial projects.

## Support

For issues or questions, please refer to the code comments or modify as needed for your requirements.

---

**Note**: Remember to replace placeholder content with your actual information and add your images to the assets folder before deploying!

