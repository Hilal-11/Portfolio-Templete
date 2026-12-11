# Portfolio Template

**A one-page portfolio for developers, designers, engineers and editors.** Show your projects, experience, skills and contact links, with smooth animations and light and dark themes. Change a few config files and it's yours.

[Live demo](https://portfolio-templete-five.vercel.app)

<!-- Screenshot: add a picture of the home page here, for example
<img src="public/screenshot.png" alt="Portfolio template home page" width="100%" />
-->

---

## Features

- **One page, five sections:** hero, projects, about, experience and contact, with smooth scrolling from the navbar.
- **Project pages:** each project opens at `/projects/:id` with its image gallery and description.
- **Download CV button:** serves the PDF you put in `public/cv.pdf`.
- **Skills strip:** a moving row of tech icons.
- **Light and dark mode** with a theme switch.
- **Animations** with Framer Motion.
- **Ready for Vercel:** `vercel.json` sends every route to the app, so project pages work on refresh.

## Tech stack

- [Vite 6](https://vitejs.dev) and [React 18](https://react.dev) with TypeScript
- [HeroUI v2](https://heroui.com) components
- [Tailwind CSS 4](https://tailwindcss.com) and [Tailwind Variants](https://tailwind-variants.org)
- [Framer Motion](https://www.framer.com/motion) and Motion
- React Router and react-scroll
- React Icons

## Getting started

You need **Node.js 18+** and npm.

```bash
git clone https://github.com/Hilal-11/Portfolio-Templete.git
```

```bash
cd Portfolio-Templete && npm install
```

```bash
npm run dev
```

Vite prints the local address, usually [http://localhost:5173](http://localhost:5173).

| Command | What it does |
|---|---|
| `npm run dev` | Start the dev server |
| `npm run build` | Type-check and build for production into `dist/` |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint and fix what it can |

### Using pnpm

Add this line to `.npmrc`, then run `pnpm install` again:

```bash
public-hoist-pattern[]=*@heroui/*
```

## Make it yours

All the content lives in `src/config/`, so you rarely need to touch the components:

| File | What to change |
|---|---|
| `src/config/site.ts` | Your name, the site description and the navbar links |
| `src/config/projectsData.ts` | Your projects: id, name, description and image URLs |
| `src/config/experiancesJson.ts` | Your experience, skills used and related project links |
| `src/config/skillsIcon.ts` | The tech icons in the skills strip |
| `src/config/footerData.ts` | Footer navigation and services links |
| `public/cv.pdf` | Your CV, for the download button |

The projects section shows the first eight entries of `projectsData.ts`, so keep at least eight there.

## Project structure

```text
src/
  pages/              hero (index), about, experience, contact, footer, project preview
  components/         navbar, theme switch, projects section, skills strip
  config/             all the content you edit
  layouts/            the page layout with the navbar
  styles/             global CSS
public/               CV and icons
vercel.json           rewrites every route to the app
```

## Deploy

Import the repo into [Vercel](https://vercel.com). It detects Vite, runs `npm run build` and serves `dist/`.

## Credits and license

Started from the [HeroUI Vite template](https://github.com/frontio-ai/vite-template). Licensed under the [MIT license](LICENSE).
