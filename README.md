# Beyond Yangon 🇲🇲

A cultural tourism website showcasing Myanmar's rich history, diverse cuisines, famous places, and vibrant events. Explore the journey through time from ancient Pyu city-states to modern-day Myanmar.

**Live Site**: [Beyond Yangon](https://kokaunghtet.github.io/Beyond_Yangon)

---

## 📖 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Installation](#installation)
- [Development](#development)
- [Project Structure](#project-structure)
- [Pages](#pages)
- [Data](#data)
- [Contributing](#contributing)
- [License](#license)

---

## 🎯 Overview

Beyond Yangon is a multi-page web application dedicated to showcasing Myanmar's cultural heritage. It combines historical narratives, culinary traditions, tourism highlights, and cultural events into an immersive digital experience.

The project uses a modern frontend stack with Vite for fast builds and Three.js for potential 3D visualizations and interactive maps.

---

## ✨ Features

### Current Features
- **Historical Eras**: Explore 5 major periods of Myanmar history (Pyu City-States, Bagan, Taungoo, Konbaung, and British periods)
- **Tourism Guide**: Discover famous places across 13 regions of Myanmar
- **Cuisine Showcase**: Browse traditional Myanmar dishes and culinary specialties
- **Cultural Events**: Learn about festivals, celebrations, and cultural events
- **Interactive Map**: Explore Myanmar's geography and regions
- **Responsive Design**: Beautiful UI with warm, culturally-inspired color palette
- **Dynamic Navigation**: Component-based navbar and footer

### Upcoming Features
- Search and filtering functionality
- 3D interactive map using Three.js
- Dark mode support
- User reviews and ratings
- Blog/news section
- Social sharing integration

---

## 🛠 Tech Stack

- **Build Tool**: [Vite](https://vitejs.dev/) (v8.0.16)
- **3D Graphics**: [Three.js](https://threejs.org/) (v0.184.0)
- **HTML/CSS/JavaScript**: Vanilla implementation
- **Package Manager**: npm

---

## 📦 Installation

### Prerequisites
- Node.js (v16 or higher recommended)
- npm (v8 or higher)

### Setup Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/kokaunghtet/Beyond_Yangon.git
   cd Beyond_Yangon
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm run dev
   ```
   The site will be available at `http://localhost:5173` (or your configured port)

4. **Build for production**
   ```bash
   npm run build
   ```
   Output will be in the `dist/` directory

---

## 🚀 Development

### Available Scripts

```bash
# Start development server with hot reload
npm run dev

# Build for production (minified)
npm run build

# Preview production build locally
npm run preview
```

### Development Workflow

1. Make changes to HTML files in the root directory
2. Update styles in the `css/` directory
3. Add JavaScript logic to the `js/` directory
4. Place images and assets in `assets/`
5. Use reusable components from `components/`

### Hot Module Replacement (HMR)
Vite provides automatic HMR during development. Changes to files are reflected immediately in the browser.

---

## 📁 Project Structure

```
Beyond_Yangon/
├── index.html              # Home page - Historical Eras
├── tourism.html            # Tourism showcase by region
├── cuisine.html            # Culinary guide
├── events.html             # Cultural events calendar
├── map.html                # Interactive map
├── aboutus.html            # About the project
│
├── css/
│   ├── base.css            # Global styles and variables
│   ├── components.css      # Reusable component styles
│   ├── tourism.css         # Tourism page styles
│   ├── cuisine.css         # Cuisine page styles
│   ├── event.css           # Events page styles
│   ├── map.css             # Map page styles
│   └── aboutus.css         # About page styles
│
├── js/
│   ├── main.js             # Home page logic & component loading
│   ├── tourism.js          # Tourism page functionality
│   ├── cuisine.js          # Cuisine page functionality
│   └── map.js              # Map interactions and Three.js setup
│
├── components/
│   ├── navbar.html         # Navigation bar (injected into all pages)
│   └── footer.html         # Footer (injected into all pages)
│
├── assets/
│   ├── images/
│   │   ├── eras/           # Historical period images
│   │   ├── famous_places/  # Tourism images by region
│   │   ├── cuisines/       # Dish and ingredient photos
│   │   ├── events/         # Event and festival images
│   │   └── tourism/        # Tourism destination images
│   ├── icons/              # SVG icons and map assets
│   └── person.png          # Profile image
│
├── myanmar.json            # Geographic and regional data
├── package.json            # Project dependencies
├── package-lock.json       # Dependency lock file
├── vite.config.js          # Vite configuration (if exists)
├── .gitignore              # Git ignore rules
└── README.md               # This file
```

---

## 📄 Pages

### 1. **Home - Eras** (`index.html`)
Tells the story of Myanmar through 5 historical periods:
- Pyu City-States (c. 200 BCE – 900 CE)
- Bagan (1044–1287)
- Taungoo (1531–1752)
- Konbaung (1752–1885)
- British Colonial Period (1885–1948)

### 2. **Tourism** (`tourism.html`)
Showcases famous places across 13 regions:
- Yangon, Mandalay, Bagan, Shan, Kachin, Sagaing, Bago, and more
- Includes descriptions, seasonal information, and mood/atmosphere

### 3. **Cuisine** (`cuisine.html`)
Highlights 40+ traditional Myanmar dishes:
- Regional specialties
- Ingredient information
- Preparation details and cultural significance

### 4. **Events** (`events.html`)
Celebrates cultural events and festivals:
- Traditional celebrations
- Festival dates and significance
- Photo galleries for each event

### 5. **Map** (`map.html`)
Interactive geographic visualization:
- Regional boundaries
- Three.js 3D potential
- Location-based information

### 6. **About Us** (`aboutus.html`)
Project information and team details

---

## 📊 Data

### myanmar.json
Large geospatial dataset (~4.5MB) containing:
- Regional boundaries and coordinates
- Geographic information
- Location data for landmarks and attractions

This file is used by the map page and tourism sections for dynamic content rendering.

---

## 🎨 Design System

### Color Palette
```css
--bg: #FAF3E0           /* Page background - warm cream */
--surface: #FFF8ED      /* Cards, containers - lighter cream */
--gold: #C49A2A         /* Decoration, accents - warm gold */
--heading: #5C3D1E      /* Heading text - dark brown */
--text: #3D2B1F         /* Body text - warm brown */
--muted: #8C7B6B        /* Captions, labels - muted brown */
--nav-bg: #EDE0C8       /* Navbar background */
--accent: #7A9E8E       /* Map elements - sage green */
```

### Typography
- **Fonts**: Inter (body), Playfair Display (headings)
- **Font sizes**: Responsive scaling with base units

### Transitions
- `--transition-fast: 0.2s ease`
- `--transition-medium: 0.3s ease`
- `--transition-slow: 0.5s ease`

---

## 🔧 Configuration

### Vite Configuration
Default Vite configuration is used. To customize, create `vite.config.js` in the root directory.

Example:
```javascript
import { defineConfig } from 'vite'

export default defineConfig({
  server: {
    port: 5173,
    open: true
  },
  build: {
    outDir: 'dist',
    minify: 'terser'
  }
})
```

---

## 📱 Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

---

## 🤝 Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'Add your feature'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

### Guidelines
- Keep code clean and modular
- Add comments for complex logic
- Test across different browsers
- Follow the existing code style
- Update this README if adding new features

---

## 🐛 Known Issues & Improvements

See [IMPROVEMENTS.md](./IMPROVEMENTS.md) or project issues for planned enhancements:
- Image optimization (WebP format, lazy loading)
- Component modularization
- Test suite setup
- Accessibility improvements
- SEO enhancements

---

## 📄 License

ISC License - See LICENSE file for details

---

## 👥 Author

**Kaung Htet** - Project Creator

- GitHub: [@kokaunghtet](https://github.com/kokaunghtet)
- Repository: [Beyond_Yangon](https://github.com/kokaunghtet/Beyond_Yangon)

---

## 📞 Support

For issues, questions, or suggestions:
- Open an [issue](https://github.com/kokaunghtet/Beyond_Yangon/issues) on GitHub
- Check existing documentation in the project

---

## 🙏 Acknowledgments

- Myanmar's rich cultural heritage and history
- The communities and regions featured throughout the site
- Open-source libraries and tools (Vite, Three.js, etc.)

---

## 🚀 Getting Started

**New to the project?** Start here:
1. Clone the repo and run `npm install`
2. Run `npm run dev` to start the development server
3. Open `http://localhost:5173` in your browser
4. Explore the pages and understand the structure
5. Make changes and watch them update in real-time!

Happy exploring! 🇲🇲
