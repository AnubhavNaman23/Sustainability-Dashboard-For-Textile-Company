
# 🌱 Sustainability Dashboard for Textile Manufacturing

[![React](https://img.shields.io/badge/React-18.2.0-blue.svg)](https://reactjs.org/)
[![Vite](https://img.shields.io/badge/Vite-6.0.1-brightgreen.svg)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4.17-blue.svg)](https://tailwindcss.com/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A comprehensive, real-time sustainability monitoring dashboard designed specifically for textile manufacturing operations. Track key environmental metrics, identify efficiency opportunities, and drive sustainable practices across your manufacturing processes.

## 🎯 Overview

This dashboard provides textile manufacturers with actionable insights into their environmental impact through intuitive visualizations and real-time monitoring of critical sustainability metrics including energy consumption, water usage, waste generation, and carbon emissions.

## ✨ Features

### 📊 Real-time Monitoring
- **Live KPI Tracking**: Monitor energy, water, waste, and emissions in real-time
- **Smart Alerts**: Instant notifications when metrics exceed thresholds
- **Status Indicators**: Color-coded visual cues for quick assessment

### 📈 Advanced Analytics
- **Trend Analysis**: Historical data visualization with month-over-month comparisons
- **Department Breakdown**: Pie charts showing resource usage by department
- **Hotspot Identification**: Bar charts highlighting areas needing attention
- **Cost Impact Analysis**: Financial implications of resource usage and potential savings

### 🎛️ Interactive Dashboard
- **Multi-view Interface**: Switch between overview and detailed metric views
- **Dynamic Filters**: Filter by timeframe, unit, and department
- **Responsive Design**: Optimized for desktop, tablet, and mobile devices
- **Export Capabilities**: Generate reports for stakeholders

### 🏭 Manufacturing-Specific
- **Department Segmentation**: Spinning, Weaving, Dyeing, Finishing tracking
- **Production Unit Filtering**: Monitor individual manufacturing units
- **Goal Tracking**: Progress monitoring against sustainability targets
- **Compliance Monitoring**: Stay aligned with environmental regulations

## 🛠️ Technology Stack

- **Frontend Framework**: [React 18.2.0](https://react.dev/) - Modern UI development
- **Build Tool**: [Vite 6.0.1](https://vitejs.dev/) - Lightning-fast development and building
- **Styling**: [Tailwind CSS 3.4.17](https://tailwindcss.com/) - Utility-first CSS framework
- **Data Visualization**: [Recharts 2.8.0](https://recharts.org/) - Composable charting library
- **Icons**: [Lucide React 0.263.1](https://lucide.dev/) - Beautiful & consistent icons
- **Development Tools**: ESLint, PostCSS, Autoprefixer

## 🚀 Quick Start

### Prerequisites
- **Node.js**: v16.0.0 or higher
- **npm**: v8.0.0 or higher (or yarn equivalent)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/sustainability-dashboard-textile.git
   cd sustainability-dashboard-textile
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start development server**
   ```bash
   npm run dev
   ```

4. **Open your browser**
   Navigate to [http://localhost:5173](http://localhost:5173)

### Production Build

```bash
# Build for production
npm run build

# Preview production build locally
npm run preview

# Lint code
npm run lint
```

## 📁 Project Structure

```
sustainability-dashboard-textile/
├── 📁 public/                 # Static assets
│   └── vite.svg              # Vite logo
├── 📁 src/                   # Source code
│   ├── 📄 App.jsx            # Main dashboard component
│   ├── 📄 main.jsx           # Application entry point
│   ├── 📄 App.css            # Component styles
│   ├── 📄 index.css          # Global styles
│   └── 📁 assets/            # Images and icons
│       └── react.svg
├── 📄 index.html             # HTML template
├── 📄 package.json           # Project dependencies and scripts
├── 📄 tailwind.config.js     # Tailwind CSS configuration
├── 📄 postcss.config.js      # PostCSS configuration
├── 📄 vite.config.js         # Vite configuration
├── 📄 eslint.config.js       # ESLint configuration
├── 📄 README.md              # Project documentation
└── 📄 TODO.md                # Development tasks
```

## 📊 Dashboard Components

### KPI Overview Cards
- Energy consumption monitoring with trend indicators
- Water usage tracking with department breakdown
- Waste generation analysis with cost implications
- Carbon emissions monitoring with reduction goals

### Interactive Charts
- **Line Charts**: Historical trends and forecasting
- **Bar Charts**: Department comparisons and hotspot identification
- **Pie Charts**: Resource distribution across departments
- **Progress Bars**: Goal achievement tracking

### Alert System
- Real-time notifications for threshold breaches
- Priority-based alert categorization
- Expandable alert details with actionable insights

## 🎨 Customization

### Theming
The dashboard uses Tailwind CSS for styling. Customize colors, spacing, and components by modifying:
- `tailwind.config.js` - Main theme configuration
- `src/App.css` - Component-specific styles
- `src/index.css` - Global styles

### Data Integration
Currently uses mock data. To integrate with real data sources:
1. Replace mock data objects in `App.jsx`
2. Implement API calls to your backend services
3. Add error handling and loading states

### Adding New Metrics
1. Update the `kpiData` object structure
2. Add corresponding chart configurations
3. Extend filtering and visualization components

## 📈 Performance Optimizations

- **Code Splitting**: Automatic chunk splitting with Vite
- **Tree Shaking**: Remove unused code from production build
- **Asset Optimization**: Automatic image and CSS optimization
- **Modern Bundle**: ES6+ modules for modern browsers

## 🔧 Development Scripts

```bash
npm run dev      # Start development server with HMR
npm run build    # Create production build
npm run preview  # Preview production build locally
npm run lint     # Run ESLint for code quality
```

## 🌍 Environmental Impact

This dashboard helps organizations:
- **Reduce Energy Consumption** by up to 20%
- **Optimize Water Usage** with real-time monitoring
- **Minimize Waste Generation** through targeted interventions
- **Lower Carbon Footprint** with data-driven decisions

## 🤝 Contributing

We welcome contributions! Please follow these steps:

1. **Fork the repository**
2. **Create a feature branch**: `git checkout -b feature/amazing-feature`
3. **Commit changes**: `git commit -m 'Add amazing feature'`
4. **Push to branch**: `git push origin feature/amazing-feature`
5. **Open a Pull Request**

### Development Guidelines
- Follow existing code style and conventions
- Add comments for complex logic
- Update documentation for new features
- Ensure responsive design compatibility

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 📞 Support & Contact

- **Issues**: [GitHub Issues](https://github.com/your-username/sustainability-dashboard-textile/issues)
- **Discussions**: [GitHub Discussions](https://github.com/your-username/sustainability-dashboard-textile/discussions)
- **Email**: sustainability-dashboard@yourcompany.com

## 🙏 Acknowledgments

- Built with ❤️ for sustainable manufacturing
- Icons provided by [Lucide](https://lucide.dev/)
- Charts powered by [Recharts](https://recharts.org/)
- Inspired by modern sustainability practices

---

**Made with 🌱 for a more sustainable future**