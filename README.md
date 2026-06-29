# Personal Portfolio Website

A modern, responsive portfolio website built with HTML, CSS, and JavaScript.

## Features

- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **Smooth Scrolling**: Navigation links smoothly scroll to sections
- **Animations**: Fade-in animations on scroll, hover effects on cards and buttons
- **Clean UI**: Modern design with gradient hero section and card-based layouts
- **Interactive Elements**: Mobile navigation menu, back-to-top button, form validation
- **Sections**: Home, About, Projects, Resume, Contact

## Files

- `index.html` - Main HTML structure
- `styles.css` - All styling and responsive design
- `script.js` - JavaScript for interactivity and animations

## Customization

To personalize this portfolio:

1. **Update Personal Information** in `index.html`:
   - Replace "Your Name" with your actual name
   - Update the hero subtitle with your title
   - Modify the About section with your bio
   - Update skills in the skill tags
   - Add your real projects in the Projects section
   - Update your experience and education in the Resume section
   - Add your contact information

2. **Add Your Images**:
   - Replace the SVG placeholders with your actual images
   - Add a profile photo in the About section
   - Add project screenshots in the Projects section

3. **Customize Colors** in `styles.css`:
   - Modify the CSS variables at the top to change the color scheme
   - Current primary color: `#6366f1` (indigo)

4. **Update Links**:
   - Replace `#` with actual links to your projects
   - Add your GitHub, LinkedIn, and Twitter links
   - Add your actual resume PDF link

## Local Development

To run the portfolio locally:

1. Open the folder in your code editor
2. Use a local server (recommended):
   - Python: `python -m http.server 8000`
   - Node.js: `npx serve`
   - VS Code: Install "Live Server" extension
3. Open `http://localhost:8000` in your browser

## Deployment

### GitHub Pages

1. **Create a GitHub Repository**:
   - Go to GitHub and create a new repository
   - Name it something like `portfolio` or `username.github.io`

2. **Upload Your Files**:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/yourusername/your-repo.git
   git push -u origin main
   ```

3. **Enable GitHub Pages**:
   - Go to repository Settings
   - Navigate to Pages (in the left sidebar)
   - Under Source, select "Deploy from a branch"
   - Select "main" branch and "root" folder
   - Click Save

4. **Access Your Site**:
   - Your site will be available at `https://yourusername.github.io/your-repo/`
   - If you named the repo `username.github.io`, it will be at `https://yourusername.github.io/`

### Netlify

1. **Sign Up for Netlify**:
   - Go to [netlify.com](https://www.netlify.com) and create an account

2. **Deploy via Drag and Drop**:
   - Log in to Netlify
   - Go to the "Sites" tab
   - Drag and drop your portfolio folder onto the deployment area
   - Your site will be live instantly!

3. **Custom Domain (Optional)**:
   - Go to Site Settings > Domain Management
   - Add a custom domain or use the free Netlify subdomain

### Alternative: Netlify CLI

1. **Install Netlify CLI**:
   ```bash
   npm install -g netlify-cli
   ```

2. **Deploy**:
   ```bash
   cd "e:/internship Task 03"
   netlify deploy
   ```

3. **Follow the prompts** to deploy your site

## Bonus Features Already Included

- ✅ Smooth scroll navigation
- ✅ Scroll-triggered fade-in animations
- ✅ Hover effects on cards, buttons, and skill tags
- ✅ Mobile-responsive hamburger menu
- ✅ Back-to-top button
- ✅ Form validation
- ✅ Active navigation state on scroll
- ✅ Parallax effect on hero section

## Technologies Used

- **HTML5** - Semantic markup
- **CSS3** - Modern styling with CSS variables, Flexbox, and Grid
- **JavaScript (ES6+)** - Interactive features and animations
- **No external dependencies** - Pure HTML/CSS/JS for maximum performance

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## License

This template is free to use for personal and commercial projects.

## Credits

Created as a portfolio project for internship Task 3.
