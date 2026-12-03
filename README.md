# Naji Youssef — React Portfolio

An interactive personal portfolio built with **React 18** and **Vite 5**. It uses no external UI dependencies; the interface is styled with inline React styles and CSS.

---

## Quick Start

```bash
# 1. Install dependencies
npm install

# 2. Start the development server
npm run dev
# → http://localhost:5173

# 3. Create a production build
npm run build

# 4. Preview the production build
npm run preview
```

---

## Project Structure

```text
naji-portfolio/
├── index.html                  # HTML entry point
├── vite.config.js              # Vite configuration
├── package.json
│
└── src/
    ├── main.jsx                # React bootstrap
    ├── App.jsx                 # Page sections
    │
    ├── data/
    │   └── portfolio.js        # Portfolio content (edit this file)
    │
    ├── constants/
    │   └── nav.js              # Navigation items
    │
    ├── hooks/
    │   └── useAnimations.js    # Reusable fade-in, counter, and typewriter hooks
    │
    ├── styles/
    │   └── globals.css         # CSS variables and global keyframes
    │
    └── components/
        ├── UI.jsx              # Shared UI primitives
        ├── Navbar.jsx          # Sticky navigation and active-section tracking
        ├── Hero.jsx            # Intro, photo, typewriter, and statistics
        ├── Formation.jsx       # Expandable education timeline
        ├── Skills.jsx          # Skill tabs and spoken languages
        ├── Projects.jsx        # Expandable project list
        ├── Contact.jsx         # Contact links and activities
        └── Footer.jsx          # Page footer
```

---

## Customize the Content

Portfolio content is stored in **`src/data/portfolio.js`**:

| Export | Description |
|---|---|
| `PHOTO` | Profile photo as base64 data or an external URL |
| `profile` | Name, role, email, phone, GitHub, and summary statistics |
| `formation` | Education history |
| `experience` | Professional experience |
| `skills` | Skills grouped by category |
| `skillColors` | Color for each skill category |
| `projects` | Projects, descriptions, tags, and repository links |
| `languages` | Spoken languages and proficiency levels |
| `activities` | Activities and awards |

### Replace the Profile Photo

Set `PHOTO` to an image URL:

```js
export const PHOTO = "https://example.com/profile-photo.jpg";
```

You can also keep the current base64 image.

---

## Change the Colors

Edit the CSS variables in `src/styles/globals.css`:

```css
:root {
  --accent:  #38bdf8;   /* primary blue */
  --green:   #34d399;   /* availability badge */
  --accent2: #818cf8;   /* project tags */
  --bg:      #0a0f1e;   /* background */
}
```

---

## Deployment

### Vercel

```bash
npm i -g vercel
vercel
```

### Netlify

```bash
npm run build
# Upload the dist/ folder to netlify.com/drop
```

### GitHub Pages

The GitHub Actions workflow builds and deploys the site when changes are pushed to `main`. To build locally:

```bash
npm run build
```
