# Travel Journal App - CRA & Vite Comparison

This repository contains two identical Travel Journal applications built with different React build tools to demonstrate the differences between **Create React App (CRA)** and **Vite**.

## 📁 Project Structure

```
.
├── travel-journal/          # Create React App version
│   ├── src/
│   ├── public/
│   └── package.json
│
├── travel-journal-vite/      # Vite version
│   ├── src/
│   ├── index.html
│   └── package.json
│
└── DEVELOPMENT_GUIDE.md      # Comprehensive comparison guide
```

## 🚀 Quick Start

### Create React App Version

```bash
cd travel-journal
npm install
npm start
# Opens at http://localhost:3000
```

### Vite Version

```bash
cd travel-journal-vite
npm install
npm run dev
# Opens at http://localhost:5173
```

## 📊 App Features

Both apps are identical and include:

- 🗺️ **Three travel destinations**: Japan (Mount Fuji), Australia (Sydney Opera House), and Norway (Geirangerfjord)
- 📸 **Unsplash images**: High-quality photos via provided URLs
- 🔗 **Google Maps links**: Direct links to each location
- 📱 **Responsive design**: Works beautifully on mobile and desktop
- 🎨 **Modern UI**: Clean, card-based layout with beautiful styling

## 📚 Documentation

See **[DEVELOPMENT_GUIDE.md](./DEVELOPMENT_GUIDE.md)** for comprehensive information about:

- ✅ **CRA vs Vite**: Detailed comparison of both build tools
- ✅ **Development Mode**: How development mode works in both tools
- ✅ **Production Mode**: Production builds and optimizations
- ✅ **Performance**: Bundle sizes and build times
- ✅ **Migration Guide**: How to migrate from CRA to Vite

## 🔑 Key Differences Summary

| Feature | Create React App | Vite |
|---------|------------------|------|
| **Dev Server Startup** | ~10-30 seconds | < 1 second |
| **HMR Speed** | Moderate | Lightning-fast |
| **Build Tool** | Webpack | Rollup (prod) / ESM (dev) |
| **Configuration** | Hidden (need eject) | Flexible (vite.config.js) |
| **Bundle Size** | Larger | Smaller |
| **Modern Features** | Standard | Excellent |

## 📖 Learn More

- **Development vs Production**: Understanding the differences between development and production modes
- **Build Optimization**: How each tool optimizes for production
- **Best Practices**: When to use which tool

For detailed information, see the [DEVELOPMENT_GUIDE.md](./DEVELOPMENT_GUIDE.md).

---

**Note**: Both apps use the same React code and styling. The only difference is the build tool configuration.

