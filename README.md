# Personal Portfolio Website

A modern, responsive portfolio website built with vanilla HTML, CSS, and JavaScript featuring smooth scroll animations and interactive UI elements.

## 🚀 Features

- **Responsive Design**: Optimized for desktop, tablet, and mobile devices
- **Scroll Animations**: Smooth reveal animations using Intersection Observer API
- **Interactive UI**: Hover effects, animated progress bars, and auto-scrolling tech icons
- **Modern Design**: Clean layout with gradient backgrounds and glass-morphism effects
- **Contact Form**: Integrated with Formspree for form submissions
- **GitHub Pages Ready**: No build process required

## 📁 Project Structure

```
├── index.html              # Main HTML file
├── styles/
│   ├── main.css           # Main stylesheet
│   └── animations.css     # Animation definitions
├── scripts/
│   ├── main.js           # Core functionality
│   └── animations.js     # Animation controllers
└── README.md             # This file
```

## 🛠️ Local Development

### Method 1: Live Server (VS Code)
1. Install the "Live Server" extension in VS Code
2. Right-click on `index.html` and select "Open with Live Server"
3. The site will open at `http://127.0.0.1:5500`

### Method 2: Python Server
```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```
Then open `http://localhost:8000` in your browser.

### Method 3: Node.js Server
```bash
npx serve .
```

## 🚀 GitHub Pages Deployment

1. **Create a GitHub Repository**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/yourusername/your-portfolio.git
   git push -u origin main
   ```

2. **Enable GitHub Pages**
   - Go to your repository settings
   - Scroll to "Pages" section
   - Select "Deploy from a branch"
   - Choose "main" branch and "/ (root)" folder
   - Click "Save"

3. **Access Your Site**
   - Your site will be available at: `https://yourusername.github.io/your-portfolio`
   - It may take a few minutes to deploy

## ✏️ Customization

### Personal Information
Edit the following in `index.html`:
- Name and title in the hero section
- Profile image URL
- About me content
- Education timeline
- Skills and experience
- Project information
- Contact details

### Contact Form
1. Sign up at [Formspree](https://formspree.io/)
2. Replace `YOUR_FORM_ID` in the contact form action with your Formspree form ID:
   ```html
   <form class="contact-form" action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
   ```

### Styling
- Colors: Edit CSS custom properties in `styles/main.css`
- Fonts: Change font imports in `index.html`
- Animations: Modify timing and effects in `styles/animations.css`

## 🎨 Color Palette

- Primary Blue: `#1e3a8a`
- Cyan: `#06b6d4`
- Purple: `#8b5cf6`
- Gray backgrounds: `#f8fafc`, `#1a202c`

## 📱 Browser Support

- Chrome (recommended)
- Firefox
- Safari
- Edge
- Mobile browsers

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

Feel free to fork this project and customize it for your own portfolio!