# Mucha Group Transportation Website

A professional, modern, and responsive website for Mucha Group transportation business.

## 🚗 About

Mucha Group is a premier transportation service provider offering reliable, professional, and safe transportation solutions for various needs including corporate travel, airport transfers, special events, group transportation, city tours, and delivery services.

## ✨ Features

- **Responsive Design**: Fully responsive layout that works on all devices (desktop, tablet, mobile)
- **Modern UI**: Clean and professional design with smooth animations
- **Easy Navigation**: Fixed navigation bar with smooth scrolling
- **Service Showcase**: Comprehensive display of all transportation services
- **Contact Form**: Interactive contact form for customer inquiries
- **Mobile Menu**: Hamburger menu for mobile devices

## 📁 Project Structure

```
Person/
├── index.html          # Main HTML file
├── css/
│   └── style.css      # Stylesheet with all styling
├── js/
│   └── script.js      # JavaScript for interactivity
├── .github/
│   └── copilot-instructions.md
└── README.md          # This file
```

## 🚀 Getting Started

### Option 1: Open Directly in Browser
1. Simply open `index.html` in your web browser
2. The website will load and be fully functional

### Option 2: Use Live Server (Recommended)
1. Install the "Live Server" extension in VS Code
2. Right-click on `index.html`
3. Select "Open with Live Server"
4. The website will open in your default browser with live reload

### Option 3: Local Server
You can use any local server. For example with Python:

```powershell
# Python 3
python -m http.server 8000

# Then open http://localhost:8000 in your browser
```

Or with Node.js (using `http-server`):

```powershell
npx http-server -p 8000
```

## 📝 Customization

### Update Contact Information
Edit `index.html` and find the contact section to update:
- Phone number
- Email address
- Physical address
- Business hours

### Modify Services
In `index.html`, locate the services section to:
- Add new service cards
- Edit existing service descriptions
- Change service icons

### Change Colors and Styling
Edit `css/style.css` and modify the CSS variables at the top:
```css
:root {
    --primary-color: #1a73e8;     /* Main brand color */
    --secondary-color: #2c3e50;   /* Secondary color */
    --accent-color: #f39c12;      /* Accent/CTA color */
}
```

### Add Images
To add images:
1. Create an `images/` folder in the project root
2. Add your images to this folder
3. Update the HTML to reference your images:
```html
<img src="images/your-image.jpg" alt="Description">
```

## 🎨 Sections

The website includes the following sections:

1. **Navigation Bar**: Fixed header with logo and menu
2. **Hero Section**: Eye-catching landing section with call-to-action
3. **About Section**: Company information and key features
4. **Services Section**: Grid display of all transportation services
5. **Contact Section**: Contact information and inquiry form
6. **Footer**: Additional links and company info

## 🔧 Technologies Used

- **HTML5**: Semantic markup
- **CSS3**: Modern styling with flexbox and grid
- **Vanilla JavaScript**: Interactive features and animations
- **Responsive Design**: Mobile-first approach

## 📱 Browser Compatibility

The website is compatible with:
- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📞 Contact Form

The contact form currently displays an alert message. To make it functional:

1. **Using a Backend Service**: Integrate with services like:
   - Formspree
   - EmailJS
   - Your own backend API

2. **Example with EmailJS**:
   - Sign up at emailjs.com
   - Add the EmailJS SDK to your HTML
   - Update the form submission handler in `js/script.js`

## 🚀 Future Enhancements

Consider adding:
- Image gallery for fleet showcase
- Customer testimonials section
- Online booking system
- Real-time quote calculator
- Blog/news section
- Multi-language support
- Integration with Google Maps

## 📄 License

This project is created for Mucha Group. All rights reserved.

## 🤝 Support

For questions or support, contact Mucha Group at:
- Email: info@muchagroup.com
- Phone: +1 (555) 123-4567

---

**Note**: Remember to update placeholder contact information with your actual business details before going live!
