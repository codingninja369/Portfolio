# Portfolio Website

Professional portfolio website for showcasing Drupal development experience and projects.

## Features

- Responsive design (mobile, tablet, desktop)
- Smooth scrolling navigation
- Animated sections on scroll
- Professional layout with modern design
- Sections: About, Experience, Projects, Skills, Contact

## Customization

### Update Your Information

1. **index.html** - Edit these sections:
   - Hero section: Update name and title
   - About section: Add your bio
   - Experience section: Add your work history
   - Projects section: Showcase your projects
   - Skills section: List your technologies
   - Contact section: Add your email, LinkedIn, GitHub links

2. **Add Resume PDF**
   - Place your resume PDF as `resume.pdf` in the portfolio folder
   - Or update the download link in index.html

### Colors & Styling

Edit `styles.css` `:root` section to change colors:
```css
--primary-color: #2563eb;
--secondary-color: #1e40af;
--accent-color: #3b82f6;
```

## Local Testing

Simply open `index.html` in your web browser to preview the site.

## Deploy to GitHub Pages

1. Create a new repository on GitHub (e.g., `username.github.io`)
2. Initialize git and add remote:
   ```bash
   cd ~/Desktop/portfolio
   git init
   git add .
   git commit -m "Initial portfolio commit"
   git branch -M main
   git remote add origin https://github.com/username/username.github.io.git
   git push -u origin main
   ```
3. Go to repository Settings > Pages
4. Select "main" branch as source
5. Your site will be live at `https://username.github.io`

## Files Included

- `index.html` - Main HTML structure
- `styles.css` - All styling and responsive design
- `script.js` - Smooth scrolling and animations
- `README.md` - This file

## Next Steps

1. Update all personal information in index.html
2. Add your resume.pdf file
3. Customize colors and styling as needed
4. Test locally by opening index.html
5. Deploy to GitHub Pages when ready
