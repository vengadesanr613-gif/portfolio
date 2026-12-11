# Logavani V | Portfolio

A responsive, single-file personal portfolio website for **Logavani V**, a Software Engineering undergraduate at Thiagarajar College of Engineering, Madurai (pass-out year: 2028).
**Live site:** https://vengadesanr613-gif.github.io/portfolio/

## Features

- Dark and light theme with the choice saved in `localStorage`
- Glassmorphism design with a gradient mesh background
- Typing effect that cycles through roles in the hero section
- Sticky navbar with smooth scrolling, active section highlighting and a mobile drawer menu
- Technology pills that filter the project list
- Experience and leadership tabs with keyboard support
- Filterable project grid with a "View Architecture & Details" side panel
- Achievements and certifications bento grid
- Coding profile cards for LeetCode and HackerRank
- Education timeline
- Contact section with one-click copy buttons for email and phone, plus a validated contact form
- Scroll reveal animations and hover tilt effects, with reduced-motion support

## Tech stack

- HTML5
- Tailwind CSS (via CDN)
- Vanilla JavaScript (ES6+)
- Google Fonts: Plus Jakarta Sans, Inter, JetBrains Mono

There is no build step and there are no dependencies to install.

## Run locally

1. Download or clone this repository.
2. Open `index.html` in any modern browser.

An internet connection is needed for the Tailwind CSS CDN and Google Fonts.

```bash
git clone https://github.com/vengadesanr613-gif/portfolio.git
cd portfolio
```

## Customize

- **Coding profiles:** near the bottom of `index.html`, set your usernames:

  ```js
  const HANDLES = { leetcode: 'your-username', hackerrank: 'your-username' };
  ```

- **Projects and experience:** edit the `PROJ` and `EXP` arrays in the script section.
- **Colors:** change the CSS variables in the `:root` and `.dark` blocks at the top of the file.

## Deployment

The site is hosted with GitHub Pages from the `main` branch (root folder).

## Contact

- Email: vengadesanr613@gmail.com
- GitHub: https://github.com/vengadesanr613-gif
- LinkedIn: https://www.linkedin.com/in/logavani-v-58333934a/
- Location: Madurai, Tamil Nadu, India
