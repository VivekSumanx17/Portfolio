# Vivek Suman | Developer Portfolio

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-7-646CFF?logo=vite&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=black)
![Vercel](https://img.shields.io/badge/Deployed%20on-Vercel-black?logo=vercel)

A personal developer portfolio built with React and Vite to showcase my technical skills, projects, certifications, and professional profile. The website provides a central place for recruiters and collaborators to explore my work and get in touch.

## Live Demo

**[Visit My Portfolio](https://portfolio-zeta-mauve-y8av122bey.vercel.app/)**

## Features

- Hero section introducing my professional profile.
- About section highlighting my background.
- Dedicated technical skills section.
- Project showcase for exploring my development work.
- Certifications section highlighting my achievements.
- Contact section with EmailJS integration.
- Component-based React architecture and Vite development workflow.

## Tech Stack

| Technology | Purpose |
| --- | --- |
| React | Component-based user interface |
| JavaScript | Application logic |
| HTML & CSS | Structure and styling |
| Vite | Development server and production build |
| React Icons & Font Awesome | Icons and visual elements |
| EmailJS | Email integration |
| ESLint | Code quality checks |
| Vercel | Hosting and deployment |

## Project Structure

```text
Portfolio/
├── public/
├── src/
│   ├── components/
│   │   └── Header (component)
│   ├── pages/
│   │   ├── Hero/
│   │   ├── About/
│   │   ├── Project/
│   │   ├── Certificate/
│   │   ├── Contact/
│   │   └── Footer/
│   └── App.jsx
├── index.html
├── package.json
├── package-lock.json
├── eslint.config.js
├── vite.config.js
└── README.md
```

## Getting Started

### Prerequisites

- Node.js 22.12+ (or a compatible newer version)
- npm
- Git

### Installation

Clone the repository:

```bash
git clone https://github.com/VivekSumanx17/Portfolio.git
cd Portfolio
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open `http://localhost:5173` in your browser, or use the URL printed by Vite.

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint checks |

## EmailJS Configuration

The project uses EmailJS for email functionality. If you fork this repository, configure your own EmailJS service ID, template ID, and public key in the contact component.

Do not commit private API keys or passwords. For your own deployment, configure EmailJS allowed origins and abuse protection as appropriate.

## Deployment

The portfolio is hosted on Vercel. To deploy your own version:

1. Import the repository into Vercel.
2. Select the Vite framework preset.
3. Set the build command to `npm run build`.
4. Set the output directory to `dist`.
5. Deploy the project.

## Connect With Me

- **GitHub:** [VivekSumanx17](https://github.com/VivekSumanx17)
- **Portfolio:** [Visit my website](https://portfolio-zeta-mauve-y8av122bey.vercel.app/)

Feel free to reach out through the contact section of my portfolio for opportunities, collaborations, or feedback.

---

Designed and developed by **Vivek Suman**.

If you like this portfolio, consider giving the repository a star.
