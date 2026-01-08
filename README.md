# Livestock Link Consultants Website

A professional website for Livestock Link Consultants, providing livestock farming consulting services in Malawi.

## 🚀 Recent Improvements

### Performance & Structure
- **External CSS/JS**: Moved inline styles and scripts to separate files (`styles.css`, `script.js`) for better caching and maintainability
- **Optimized Loading**: CSS and JavaScript are now loaded externally, improving page load performance

### SEO Enhancements
- **Enhanced Meta Tags**: Added comprehensive meta tags including keywords, Open Graph, and Twitter cards
- **Structured Data**: Added JSON-LD structured data for better search engine understanding
- **Social Media Ready**: Optimized for sharing on Facebook, Twitter, and other platforms

### Functionality Upgrades
- **Form Backend Integration**: Contact form now uses Formspree for actual email submission (replace the endpoint in `script.js` with your own)
- **Improved Error Handling**: Better form submission feedback with loading states
- **Enhanced Accessibility**: Added proper alt texts and improved keyboard navigation

### Technical Features
- **Responsive Design**: Fully responsive across all devices
- **Smooth Animations**: Scroll-triggered animations for better user experience
- **Mobile Menu**: Improved mobile navigation with hamburger menu
- **Form Validation**: Client-side form validation with user feedback

## 📁 File Structure

```
Livestick-Link-Website/
├── Link-website.html    # Main HTML file
├── styles.css          # External CSS styles
├── script.js           # External JavaScript
└── images/
    ├── Logo.png        # Company logo
    └── Background.jpg  # Header background image
```

## 🛠️ Setup Instructions

1. **Local Development**: Open `Link-website.html` in any modern web browser
2. **Web Server**: For full functionality, serve the files through a web server (Apache, Nginx, etc.)
3. **HTTPS**: For production, ensure the site is served over HTTPS for security

## 📧 Form Configuration

The contact form uses Formspree for email submission. To set it up:

1. Go to [Formspree](https://formspree.io) and create a free account
2. Create a new form and get your endpoint URL
3. Replace `https://formspree.io/f/YOUR_FORM_ID` in `script.js` with your actual endpoint
4. Test the form submission

## 🎨 Customization

- **Colors**: Modify CSS custom properties in `styles.css` under `:root`
- **Content**: Edit text content directly in `Link-website.html`
- **Services/Packages**: Update pricing and services in the HTML sections
- **Contact Information**: Update phone numbers, email, and social media links

## 📱 Features

- **Responsive Design**: Works on desktop, tablet, and mobile
- **Fast Loading**: Optimized CSS and JavaScript
- **SEO Optimized**: Better search engine visibility
- **Accessible**: WCAG compliant design
- **Interactive**: Smooth scrolling, animations, and form handling

## 🔧 Browser Support

- Chrome 70+
- Firefox 65+
- Safari 12+
- Edge 79+

## 📄 License

© 2026 Livestock Link Consultants. All rights reserved.

---

**Designed with ❤️ for Malawian Farmers**