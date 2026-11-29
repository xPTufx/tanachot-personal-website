# Tanachot Jekchatree | Personal Portfolio Website

A lightweight, two-page personal portfolio built with plain **HTML, CSS, and JavaScript**. No frameworks, no build step, no dependencies. Just open `index.html` in a browser.

The site introduces Tanachot Jekchatree (Top), an Applied Statistics and Data Analytics student at KMITL, and showcases data analysis and machine learning projects.

## Features

- **Two pages:** Home (`index.html`) and My Works (`works.html`)
- **Dark / light theme:** follows the device setting by default, with a toggle button; the choice is saved in `localStorage`, and the theme is applied before the page paints to avoid a white flash
- **Data-driven content:** skills, projects, and contact links are all defined in one JavaScript file, so no HTML editing is needed to update them
- **Project filter buttons:** generated automatically when there are 2+ project categories
- **Empty state:** a "To Be Continue" message appears if the project list is empty
- **Time-based greeting:** Good Morning / Afternoon / Evening
- **Scroll-reveal animations** and a **back-to-top** button
- **Responsive layout** for desktop, tablet, and mobile
- **Accessibility touches:** ARIA labels, `aria-pressed` on filters, and `prefers-reduced-motion` support
- **Safe rendering:** project text is HTML-escaped, so special characters can't break the page

## Project Structure

```
.
├── index.html      # Home page: hero, about, education, skills
├── works.html      # My Works page: filters and project cards
├── style.css       # All styles, themes, and responsive rules
├── shared.js       # All data + all behavior for both pages
└── images/         # Photos, logos, icons, and project images
```

### Images referenced by the site

| Path | Used for |
| --- | --- |
| `images/Pitching_KMITL.jpg` | Profile photo (home page) |
| `images/KMITL_icon.png` | Education logo |
| `images/Thailand's_Fishery_Products.jpg` | Project card image |
| `images/Delivery_Time.jpg` | Project card image |
| `images/LinkedIn_icon.webp`, `GitHub_iconLight.webp`, `GitHub_iconDark.webp`, `Gmail_icon.svg`, `Instagram_icon.svg`, `Facebook_icon.png` | Footer contact icons |

If a project image is missing, the card simply displays without it.

## Running Locally

1. Download or clone the repository.
2. Make sure the `images/` folder sits next to `index.html`.
3. Open `index.html` in any modern browser.

Optionally, serve it with a local server:

```bash
# Python
python -m http.server 8000
# then visit http://localhost:8000
```

> The site loads the **Poppins** font from Google Fonts, so an internet connection is needed for the font (a system fallback is used otherwise).

## Customizing the Content

Everything editable lives at the top of `shared.js`.

### Skills (home page)

Edit the `skillGroups` array. Each object becomes one block in the Skills section:

```js
{
    title: "Programming Languages",
    items: ["Python"],
    singular: "Language",   // badge label when there is 1 item
    plural: "Languages"     // badge label when there are 2+ items
}
```

### Projects (My Works page)

Add a new object at the **top** of the `projects` array (newest first). Only `title` is required; any other field you leave out simply won't be shown.

```js
{
    title: "Project name",
    category: "Data Analysis",     // used for filter buttons
    year: "2026",
    summary: "One or two sentences about the project.",
    problem: "What question or problem it addresses.",
    role: "What you did.",
    result: "Outcome, award, or finding.",
    reflection: "What you'd do differently now.",
    tools: ["Python", "Pandas"],
    image: "images/my-project.jpg",
    imageAlt: "Short description of the image",
    links: [
        { label: "GitHub", url: "https://github.com/..." }
    ]
}
```

- Use **plain text** only. HTML tags will be shown as text.
- Set `const projects = [];` to display the "To Be Continue" message.

### Contacts (footer)

Edit the `contacts` array. Use `iconImg` for a single icon, or `iconLight` + `iconDark` for icons that switch with the theme. `http(s)` links open in a new tab; `mailto:` links open the email app.

### Colors and theme

Colors are CSS variables at the top of `style.css` (`:root` for light mode, `[data-theme="dark"]` for dark mode). Change them there to restyle the whole site.

### Static text

Hero text, the About Me paragraphs, and the Education section are written directly in `index.html`. The My Works page intro is in `works.html`.

## Deployment

Because the site is fully static, it can be hosted anywhere for free, for example **GitHub Pages**, Netlify, or Vercel. Upload all files (including `images/`) and set `index.html` as the entry point.

## Tech Stack

- HTML5
- CSS3 (custom properties, Grid, Flexbox, media queries)
- Vanilla JavaScript (ES6+, `IntersectionObserver`, `localStorage`)
- [Google Fonts](https://fonts.google.com/specimen/Poppins): Poppins

## Contact

- GitHub: [xPTufx](https://github.com/xPTufx)
- LinkedIn: [Tanachot Jekchatree](https://www.linkedin.com/in/tanachot-jekchatree-03210a443/)
- Email: topjekchatree@gmail.com

## License

&copy; Tanachot. All rights reserved.
