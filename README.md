# 🛡️ LemmeReport

**Community-Powered Safety & Reporting Platform**

A modern, sleek web application that empowers citizens to report community issues and safety concerns directly to relevant authorities. Built for hackathons with a stunning glassmorphism design and smooth animations.

![LemmeReport Preview](https://img.shields.io/badge/Status-Hackathon%20Ready-success?style=for-the-badge)

## ✨ Features

### 🎯 Core Functionality
- **Multi-Category Reporting**: Safety, Infrastructure, Waste, Community, Services, and Digital issues
- **Real-Time Maps**: Interactive Leaflet.js maps showing all reported issues across India
- **Geolocation Support**: Automatic location detection for accurate issue reporting
- **Role-Based Views**: 
  - 👤 **Citizen View**: Submit and view all community reports
  - 🏛 **Municipality View**: Infrastructure, waste, and service issues
  - 🚨 **Police View**: Safety-critical reports and alerts

### 🎨 Modern Design
- **Glassmorphism UI**: Frosted glass effects with backdrop blur
- **Dark Theme**: Sleek dark gradient background with animated radial accents
- **Smooth Animations**: Fade-in, slide-in, and hover effects
- **Responsive Design**: Fully mobile-friendly with adaptive layouts
- **Custom Scrollbars**: Gradient-styled scrollbars matching the theme

### 🚀 Performance
- **No Backend Required**: Runs entirely in the browser
- **LocalStorage**: Cooldown management for spam prevention
- **Lazy Loading**: Images load on demand for better performance
- **Optimized Maps**: Proper map initialization and cleanup

## 💾 Tech Stack

- **HTML5**: Semantic markup
- **CSS3**: Modern features (Grid, Flexbox, Custom Properties, Animations)
- **JavaScript (ES6+)**: Modern JS with async/await
- **Leaflet.js**: Interactive maps
- **OpenStreetMap**: Map tiles and geolocation services
- **JSON**: Data storage format

## 📁 Project Structure

```
lemmeReport/
├── index.html          # Main HTML structure
├── styles.css          # Modern glassmorphism styles
├── app.js             # Application logic
├── data.json          # Report data storage
└── README.md          # Documentation
```

## 🚀 Getting Started

### Quick Start

1. **Clone or download** this repository
2. **Open `index.html`** in a modern web browser
3. **That's it!** No build process or server required

### For Development

```bash
# If using a local server (optional)
npx http-server .

# Or with Python
python -m http.server 8000

# Or with Node.js
npm install -g live-server
live-server
```

## 📱 Usage

### Submitting a Report

1. Navigate to **Citizen View**
2. Click **"Submit Report"** button
3. Select a **category** (triggers dynamic subcategory fields)
4. Fill in the **description**
5. Optionally **upload a photo**
6. **Set Location** (choose one):
   - Click **"Detect My Location"** for automatic geolocation
   - OR manually enter **Latitude** and **Longitude** coordinates
7. Submit your report!
8. **Export your data** using the button in the footer or console commands

### Viewing Reports

- **Citizen View**: See all community reports with an interactive map
- **Municipality View**: Filtered to show infrastructure and service issues
- **Police View**: Critical safety alerts and high-priority community issues

### Managing Data

#### Exporting Reports
When you submit a new report, it's added to the in-memory dataset. To persist it:

**Option 1: Use the Export Button**
1. Scroll to the footer
2. Click **"Export Report Data (JSON)"**
3. Copy the JSON or download the file
4. Replace the contents of `data.json` with the new data

**Option 2: Use Console Commands**
1. Open browser console (F12 or Ctrl+Shift+J)
2. Run `showJSONData()` - View and copy JSON data
3. Run `downloadReportsJSON()` - Download updated data.json file

#### Loading Custom Data
1. Edit `data.json` with your own report data
2. Refresh the page to load the new data
3. The app automatically loads from `data.json` on startup

## 🎨 Design Features

### Color Palette
```css
Primary:   #6366f1 (Indigo)
Accent:    #ec4899 (Pink)
Success:   #10b981 (Green)
Warning:   #f59e0b (Amber)
Danger:    #ef4444 (Red)
```

### Glassmorphism Effect
- Background blur with `backdrop-filter`
- Semi-transparent backgrounds
- Subtle borders and shadows
- Layered depth with gradients

### Animations
- **Fade-in**: Smooth content entry
- **Slide-in**: Category-specific fields
- **Glow**: Pulsing hero title
- **Hover**: 3D transform effects on cards and buttons

## 🗺️ Map Integration

The application uses **Leaflet.js** with **OpenStreetMap** tiles:
- Custom colored markers based on priority (Critical = Red, High = Orange, Medium = Green, Low = Blue)
- Interactive popups with report details
- Auto-fitting bounds to show all markers
- Proper cleanup when switching views

## 🔐 Security & Privacy

- **Anonymous Reporting**: Contact details are optional
- **No Backend**: All data stays in the browser (demo mode)
- **Spam Prevention**: 1-minute cooldown between submissions
- **HTTPS Ready**: Safe to deploy on GitHub Pages or similar

## 🚀 Deployment

### GitHub Pages

1. Push to GitHub
2. Go to **Settings > Pages**
3. Select your branch and root directory
4. Your site will be live at `https://yourusername.github.io/lemmeReport/`

### Netlify/Vercel

Simply drag and drop the folder or connect your Git repository.

## 🎯 Hackathon Ready

This project is perfect for hackathons because:
- ✅ **Impressive UI**: Modern glassmorphism design stands out
- ✅ **Functional**: Fully working demo with sample data
- ✅ **Social Impact**: Addresses real community safety issues
- ✅ **Easy to Demo**: No setup required, just open and present
- ✅ **Scalable**: Clear path for backend integration
- ✅ **Mobile Friendly**: Works on all devices

## 🔮 Future Enhancements

- [ ] Backend API integration (Node.js + MongoDB)
- [ ] User authentication and profiles
- [ ] Push notifications for nearby alerts
- [ ] Admin dashboard for authorities
- [ ] Report status updates and comments
- [ ] Analytics and heatmaps
- [ ] Multi-language support
- [ ] Progressive Web App (PWA) features

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature-name`
3. Commit your changes: `git commit -m 'Add feature'`
4. Push to the branch: `git push origin feature-name`
5. Open a Pull Request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Acknowledgments

- **OpenStreetMap** for map tiles
- **Leaflet.js** for map functionality
- **Inter Font** from Google Fonts
- Inspired by community safety initiatives across India

## 📧 Contact

For questions or feedback, feel free to open an issue or reach out!

---

**Made with ❤️ for a safer India**

🌟 Star this repo if you found it helpful!
