# Negative Films

A cinematic production company website featuring modern web technologies, smooth animations, and an immersive user experience.

![Negative Films](https://img.shields.io/badge/Project-Negative%20Films-000000?style=for-the-badge)
![Technologies](https://img.shields.io/badge/Tech-Vite%20%7C%20GSAP%20%7C%20Three.js-0066CC?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen?style=for-the-badge)

## 🎬 Project Overview

Negative Films is a sophisticated web presence for a fictional film production company. The website showcases:

- **Cinematic Design**: Dark, professional aesthetic with film industry focus
- **Smooth Animations**: Advanced scroll animations and transitions
- **Interactive Elements**: Hover effects, parallax scrolling, and dynamic content
- **Responsive Layout**: Optimized for all device sizes
- **Modern Stack**: Built with cutting-edge web technologies

## ✨ Features

### 🎨 Design & UI
- **Minimalist Dark Theme**: Professional film industry aesthetic
- **Typography Focus**: Custom pixelated text effects and smooth transitions
- **Visual Storytelling**: Hero videos and cinematic imagery
- **Interactive Navigation**: Animated menu with scramble effects

### 🚀 Technical Features
- **Smooth Scrolling**: Lenis-powered buttery-smooth scroll experience
- **Page Transitions**: Seamless navigation between pages
- **Parallax Effects**: Multi-layer depth perception
- **Video Backgrounds**: Autoplay video elements for immersive experience
- **Canvas Animations**: Custom WebGL/Canvas implementations

### 📱 Pages
- **Home**: Hero section with video background and company showcase
- **Work**: Portfolio slider with project showcases
- **Culture**: Team and company culture presentation
- **Directors**: Team members and director profiles
- **Film**: Sample film presentation with media gallery
- **Contact**: Contact information and inquiry form

## 🛠️ Technology Stack

### Frontend Framework
- **Vite** - Fast build tool and development server
- **Vanilla JavaScript** - No framework dependencies, pure JS implementation

### Animation & Interactivity
- **GSAP (GreenSock Animation Platform)** - Professional animation library
- **Lenis** - Smooth scrolling library
- **Three.js** - 3D graphics and WebGL implementations
- **Split-Type** - Advanced text splitting for animations

### Styling & UI
- **CSS3** - Modern CSS with custom properties
- **CSS Grid & Flexbox** - Responsive layout systems
- **Custom Animations** - Keyframe animations and transitions

### Build & Deployment
- **Vite Build** - Optimized production builds
- **ES6 Modules** - Modern JavaScript module system
- **Asset Optimization** - Automatic minification and compression

## 📁 Project Structure

```
negative-films/
├── 📄 HTML Files
│   ├── index.html          # Home page
│   ├── work.html           # Portfolio/Work page
│   ├── culture.html        # Company culture page
│   ├── directors.html      # Team directors page
│   ├── film.html           # Sample film page
│   └── contact.html        # Contact page
├── 🎨 Stylesheets
│   ├── css/                # Page-specific styles
│   └── globals.css         # Global styles and variables
├── ⚡ JavaScript
│   ├── scripts/            # Page-specific scripts
│   ├── shaders.js          # WebGL shaders
│   └── lenis-scroll.js     # Smooth scrolling
├── 🖼️ Assets
│   ├── public/             # Images and videos
│   │   ├── hero/           # Hero section assets
│   │   ├── work/           # Portfolio images
│   │   ├── culture/        # Team photos
│   │   └── directors/      # Director portraits
│   └── site-icon.png       # Favicon
├── 📦 Configuration
│   ├── package.json        # Dependencies and scripts
│   ├── vite.config.js      # Vite configuration
│   └── vercel.json         # Deployment configuration
└── 📚 Documentation
    └── README.md           # This file
```

## 🚀 Getting Started

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn package manager

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Anishpuj/negative-films.git
   cd negative-films
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start development server**
   ```bash
   npm run dev
   ```

4. **Open in browser**
   Navigate to `http://localhost:5173`

### Available Scripts

```bash
# Development
npm run dev          # Start development server
npm run host         # Start dev server with network access

# Production
npm run build        # Build for production
npm run preview      # Preview production build
```

## 🎯 Customization

### Branding
- **Company Name**: Update "Negative Films" in HTML titles and content
- **Contact Info**: Modify contact details in `contact.html`
- **Social Links**: Update social media links in footer sections

### Content
- **Images**: Replace assets in `public/` directory
- **Videos**: Update video files in respective folders
- **Text Content**: Edit HTML files for copy changes

### Styling
- **Colors**: Modify CSS custom properties in `globals.css`
- **Typography**: Update font families and sizes
- **Animations**: Adjust timing functions and durations

## 🌐 Deployment

### Vercel (Recommended)
1. Connect your GitHub repository to Vercel
2. Vercel will automatically detect and deploy the project
3. Custom domain can be configured in Vercel dashboard

### Netlify
1. Connect GitHub repository to Netlify
2. Set build command: `npm run build`
3. Set publish directory: `dist`
4. Deploy automatically on push to main branch

### GitHub Pages
1. Build the project: `npm run build`
2. Deploy the `dist` folder to GitHub Pages
3. Configure GitHub Pages settings in repository

### Manual Deployment
1. Build the project: `npm run build`
2. Upload contents of `dist/` folder to your web server
3. Ensure server supports single page application routing

## 🔧 Configuration

### Vite Configuration
```javascript
// vite.config.js
export default {
  base: '/', // Adjust for subdirectory deployment
  build: {
    outDir: 'dist',
    assetsDir: 'assets'
  }
}
```

### Environment Variables
Create `.env.local` for environment-specific settings:
```env
VITE_API_URL=your-api-url
VITE_CONTACT_EMAIL=contact@negativefilms.com
```

## 🎨 Design System

### Color Palette
```css
:root {
  --primary-black: #000000;
  --primary-white: #ffffff;
  --accent-gray: #333333;
  --text-light: #cccccc;
}
```

### Typography
- **Headings**: Custom pixelated font effects
- **Body**: Clean, readable sans-serif
- **Navigation**: Scramble text animation effects

### Animation Principles
- **Duration**: 0.3s - 1.5s for smooth transitions
- **Easing**: Custom cubic-bezier curves
- **Performance**: GPU-accelerated transforms

## 📱 Browser Support

- **Modern Browsers**: Chrome 90+, Firefox 88+, Safari 14+, Edge 90+
- **Mobile**: iOS Safari 14+, Chrome Mobile 90+
- **Features**: Requires ES6+ support and WebGL for 3D effects

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Commit changes: `git commit -m 'Add amazing feature'`
4. Push to branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **GSAP Team** - For the amazing animation library
- **Vite Team** - For the fast build tool
- **Three.js Community** - For 3D graphics capabilities
- **Lenis** - For the smooth scrolling experience

## 📞 Contact

- **Developer**: Anish Pujari
- **Project**: Negative Films Website
- **Repository**: https://github.com/Anishpuj/negative-films
- **Live Demo**: https://negativefilms.netlify.app

---

**Built with ❤️ using modern web technologies**
