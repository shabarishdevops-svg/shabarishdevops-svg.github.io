# Shabarish Vemula - Portfolio Website

A clean, professional portfolio website for showcasing my work as a Senior Software Engineer specializing in developer productivity tools and internal platforms.

## 🌐 Live Site

Visit my portfolio at: **[shabarishdevops-svg.github.io](https://shabarishdevops-svg.github.io)**

## ✨ Features

- **Responsive Design** - Fully optimized for desktop, tablet, and mobile devices
- **Modern UI** - Clean, professional dark theme with smooth animations
- **Single Page Application** - Smooth scrolling navigation between sections
- **Performance Optimized** - Fast loading with optimized React build
- **SEO Friendly** - Proper meta tags and semantic HTML structure

## 🛠️ Built With

- **React 19** - Frontend framework
- **Tailwind CSS** - Utility-first CSS framework
- **Lucide React** - Modern icon library
- **CRACO** - Create React App Configuration Override
- **GitHub Pages** - Free hosting platform

## 📋 Sections

- **Hero** - Introduction and call-to-action
- **About** - Professional background and interests
- **Skills** - Technical stack organized by category
- **Contact** - Multiple ways to get in touch

## 🚀 Local Development

### Prerequisites

- Node.js (v16 or higher)
- Yarn package manager

The Create React App project lives in `frontend/`. `src/` and `public/` have to sit next to `package.json`, which is why the app is not built from the repository root.

### Installation

```bash
# Clone the repository
git clone https://github.com/shabarishdevops-svg/shabarishdevops-svg.github.io.git

# Navigate to the app
cd shabarishdevops-svg.github.io/frontend

# Install dependencies
yarn install

# Start development server
yarn start
```

The site will open at `http://localhost:3000`

### Build for Production

```bash
cd frontend
yarn build
```

The build files will be in `frontend/build/`.

## 📦 Deployment

Pushes to `main` run `.github/workflows/deploy.yml`. That workflow installs and builds `frontend/`, then publishes `frontend/build` with GitHub Pages.

### One-time setting

Pages is still set to publish the `main` branch folder `/`. That serves this README, because the repository root has no `index.html`. After this workflow is on `main`:

1. Open the repository **Settings**.
2. Open **Pages**.
3. Under **Build and deployment**, set **Source** to **GitHub Actions** (not "Deploy from a branch").
4. If the **Deploy site** workflow did not run after the merge, open **Actions**, select **Deploy site**, and click **Run workflow**.

The site is then served at [https://shabarishdevops-svg.github.io](https://shabarishdevops-svg.github.io). Leave the source on GitHub Actions. Switching it back to the `main` branch publishes the README again.

## 🎨 Customization

### Color Scheme

The portfolio uses a professional dark theme with the following colors:

- **Background:** `#0a0e17` (Dark Navy)
- **Secondary Background:** `#0f1419` (Darker Navy)
- **Accent:** `#60a5fa` (Blue)
- **Text Primary:** `#ffffff` (White)
- **Text Secondary:** `#a1a1aa` (Gray)

To customize, edit the CSS files in `frontend/src/components/`.

### Content Updates

- **Personal Info:** Edit `frontend/src/components/Hero.jsx`
- **About Section:** Edit `frontend/src/components/About.jsx`
- **Skills:** Edit `frontend/src/components/Skills.jsx`
- **Contact Info:** Edit `frontend/src/components/Contact.jsx`

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 📞 Contact

- **Email:** [shabarish.devops@gmail.com](mailto:shabarish.devops@gmail.com)
- **Phone:** 503-421-4570
- **GitHub:** [@shabarishdevops-svg](https://github.com/shabarishdevops-svg)
- **LinkedIn:** [Shabarish Vemula](https://www.linkedin.com/in/shabarish-vemula-626ab8153/)

---

Built with ❤️ using React and hosted on GitHub Pages
