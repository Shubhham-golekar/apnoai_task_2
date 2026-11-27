# ApnoAI Internship Task 2 — React Profile Card ⚛️

A modern **glassmorphism profile card** built with React 18, Tailwind CSS, and vanilla HTML — no npm, no build tools. Everything runs in a single `index.html` file.

![React](https://img.shields.io/badge/React-18-blue?logo=react)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-38B2AC?logo=tailwindcss)
![License](https://img.shields.io/badge/License-MIT-green)

## ✨ Features

- **Glassmorphism Design** — Frosted glass card with backdrop blur, inspired by Stripe & Linear dashboards
- **React Props** — Name, role, bio, skills, avatar, and social links passed as component props
- **React State (useState)** — Dark/light mode toggle and interactive like button
- **Dark Mode Toggle** — Click the moon/sun icon to switch themes (smooth transitions)
- **Interactive Like Button** — Click to like with animated heart and counter (**Bonus +10 XP**)
- **4 Social Links** — GitHub, Twitter/X, LinkedIn, and Instagram (bonus 4th link)
- **Animated Avatar Ring** — Rotating gradient border around profile photo
- **Floating Particles** — Decorative animated background particles
- **Responsive Design** — Looks great on mobile and desktop
- **Zero Dependencies** — Everything via CDN in a single HTML file

## 🧩 React Concepts Used

| Concept | Where in Code | What It Does |
|---------|---------------|--------------|
| **Props** | `<ProfileCard name="..." role="..." />` | Pass data INTO a component (like function arguments) |
| **useState** | `const [isDark, setIsDark] = useState(false)` | Store data that CHANGES (dark mode toggle) |
| **useState** | `const [likes, setLikes] = useState(0)` | Track like count (interactive button) |
| **useEffect** | `useEffect(() => { ... }, [isDark])` | Run code when state changes (update body class) |
| **Components** | `SkillBadge`, `SocialLink`, `LikeButton` | Reusable building blocks |
| **Array.map()** | `skills.map(skill => <SkillBadge />)` | Render lists dynamically |

## 🚀 Quick Start

1. Clone the repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/apnoai-task-2-yourname.git
   ```
2. Open `index.html` in your browser — that's it!

## 🎨 Customization

Edit the `<ProfileCard>` component in `index.html` (around line 250) to add your own data:

```jsx
<ProfileCard
  name="Your Name"
  role="Your Role at ApnoAI"
  bio="Your 2-sentence bio here."
  skills={["Skill 1", "Skill 2", "Skill 3"]}
  avatar="https://your-photo-url.jpg"
  github="https://github.com/yourusername"
  twitter="https://twitter.com/yourusername"
  linkedin="https://linkedin.com/in/yourusername"
  instagram="https://instagram.com/yourusername"
/>
```

## 🤖 AI Usage

Used ChatGPT to understand React error messages and debug issues. Following the "explain, don't solve" approach — understanding fixes rather than copy-pasting solutions.

## 📦 Tech Stack

- **React 18** (via CDN — no npm install needed)
- **Tailwind CSS** (via CDN)
- **Babel** (in-browser JSX transformation)
- **Vanilla HTML/CSS** (animations, glassmorphism)

## 🔗 Live Demo

🌐 [View on Vercel](https://apnoaitask2-rho.vercel.app/)

## 📝 License

MIT — built for the ApnoAI Internship Program.
