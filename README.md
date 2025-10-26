# My DevFest Journey 2025

A beautiful, responsive multi-page website showcasing my experience at Google DevFest 2025 and the Chrome DevTools MCP Server workshop.

## 🌟 Features

- **Responsive Design**: Fully optimized for mobile, tablet, and desktop devices
- **Multi-Page Navigation**: Smooth transitions between Home, GDG & DevFest, Chrome DevTools MCP, and About Me pages
- **Modern UI**: Beautiful gradient design with animations and hover effects
- **Mobile-First**: Hamburger menu and touch-friendly interactions

## 📱 Pages

1. **Home**: Welcome page with overview and key highlights
2. **GDG & DevFest**: Information about Google Developer Groups and DevFest events
3. **Chrome DevTools MCP**: Details about Chrome DevTools MCP Server integration
4. **About Me**: Personal journey and goals

## 🚀 Deployment

This website is automatically deployed to GitHub Pages using GitHub Actions.

### How to Deploy

1. **Push to GitHub**:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
   git push -u origin main
   ```

2. **Enable GitHub Pages**:
   - Go to your repository settings
   - Scroll down to "Pages" section
   - Under "Source", select "GitHub Actions"
   - The workflow will automatically deploy your site

3. **Access Your Site**:
   - After deployment, your site will be available at:
     `https://YOUR_USERNAME.github.io/YOUR_REPO/`

### Manual Deployment

If you prefer manual deployment:
- Go to Settings → Pages
- Select "Deploy from a branch"
- Choose the `main` branch and `/root` folder
- Click "Save"

## 📝 Customization

### Update Content

Edit `index.html` to personalize:
- **Home Page**: Update hero section and statistics
- **GDG Page**: Customize Google Developer Groups information
- **MCP Page**: Modify Chrome DevTools MCP details
- **About Me**: Add your personal information, goals, and interests

### Modify Colors

The site uses Google's brand colors. You can change them in the CSS:
- Primary gradient: `linear-gradient(135deg, #4285f4 0%, #ea4335 100%)`
- Update colors in the `nav`, `.hero`, `.section-header`, etc.

## 🛠️ Local Development

Simply open `index.html` in your web browser or use a local server:

```bash
# Using Python
python -m http.server 8000

# Using Node.js
npx http-server

# Using PHP
php -S localhost:8000
```

Then visit `http://localhost:8000`

## 📄 License

This project is open source and available for personal or educational use.

## 🙏 Acknowledgments

- Built for Google DevFest 2025
- Chrome DevTools MCP Server Workshop
- Google Developer Groups community

