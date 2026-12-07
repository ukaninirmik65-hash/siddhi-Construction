<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Red+Hat+Display&weight=700&size=26&duration=2600&pause=900&color=D4312A&center=true&vCenter=true&width=760&lines=Engineering+spaces+that+endure.;Building+vision+into+every+foundation.;Shaping+tomorrow%2C+one+structure+at+a+time." alt="Siddhi Constructions brand statement" />
  <h1>Siddhi Constructions</h1>
  <h3>Built on experience. Designed for what's next.</h3>
  <p>A responsive construction website recreation built with React, Vite, Tailwind CSS, and Swiper.</p>
  <p><a href="#getting-started">Get started</a> · <a href="#features">Features</a> · <a href="#project-documentation">Documentation</a></p>
</div>

---

## Overview

A personal frontend clone project inspired by Siddhi Constructions, a Surat civil contractor established in 1986. The website recreates a media-led brand experience showcasing services, projects, leadership, achievements, awards, and clients.

The project includes Home and About Us pages. It is a client-rendered frontend implementation, not an official company website or a full-stack application. No backend, CMS, or form-submission service is included.

## Features

| Feature | Description |
| :--- | :--- |
| Hero video | Muted autoplay video, poster fallback, and sound control. |
| Interactive carousels | Swiper-powered project, award, company, and gallery sliders. |
| Project navigation | Category selection and external project links. |
| Responsive navigation | Sticky header, dropdown menus, and mobile drawer submenus. |
| Scroll interactions | Reveal animations, scroll progress, and back-to-top control. |
| Animated statistics | Rolling counters, including the 40+ years of experience display. |
| About Us | Mission/Vision tabs, feature cards, gallery, and video dialog. |
| Accessibility | Labelled controls, keyboard-friendly tabs, media fallbacks, and reduced-motion support. |

## Technology Stack

| Technology | Purpose |
| :--- | :--- |
| React | Component-based user interface. |
| React DOM | Client-side rendering. |
| Vite | Development server and production bundling. |
| Tailwind CSS v4 | Utility-first styling and responsive layouts. |
| Custom CSS | Design tokens, animations, and precise layout styling. |
| Swiper | Interactive sliders and carousels. |
| ESLint | Code quality and React linting. |

## Website Pages

| Route | Implemented sections |
| :--- | :--- |
| `/` | Hero, company overview, services, projects, leadership, statistics, awards, clients, contact CTA, and footer. |
| `/about-us` | Introduction, gallery, Mission/Vision tabs, core features, video dialog, and contact CTA. |

## Project Structure

```text
src/
├── assets/
│   ├── images/
│   └── videos/
├── components/
│   ├── animations/
│   ├── common/
│   ├── layout/
│   └── sections/
├── data/
├── hooks/
├── pages/
├── styles/
│   └── site.css
├── App.jsx
├── index.css
└── main.jsx
public/
docs/
```

## Getting Started

Prerequisite: a Node.js version compatible with the project's Vite version, and npm.

Clone the repository, open its directory, and install dependencies:

```bash
npm install
npm run dev
```

Open the local URL printed by Vite in your browser.

## Available Scripts

| Command | Description |
| :--- | :--- |
| `npm install` | Install project dependencies. |
| `npm run dev` | Start the development server. |
| `npm run lint` | Run ESLint checks. |
| `npm run build` | Generate the production bundle in `dist/`. |
| `npm run preview` | Preview the production build locally. |

On Windows PowerShell, use `npm.cmd run dev` (or the corresponding script) if execution policy blocks npm.

## Design System

| Token | Value |
| :--- | :--- |
| Primary red | `#D4312A` |
| Charcoal | `#1E1E20` |
| Paper | `#EFECE7` |
| Ink | `#131313` |
| Typography | Inter, Red Hat Display, Gantari |

The interface uses responsive layouts, reusable components, purposeful motion, and locally bundled media assets.

## Project Documentation

| Document | Description |
| :--- | :--- |
| [PRD](./docs/prd.md) | Product requirements, scope, and limitations. |
| [Architecture](./docs/architecture.md) | Application structure, stack, and data flow. |
| [Rules](./docs/rules.md) | Engineering conventions and accessibility guidelines. |
| [Design](./docs/design.md) | Visual tokens, typography, and responsive behavior. |
| [Tasks](./docs/task.md) | Completed work and pending quality checks. |
| [Memory](./docs/memory.md) | Implementation history and lessons learned. |

## Project Status

The Home and About Us pages and their core frontend interactions are implemented. Further work includes visual-regression checks, accessibility auditing, content-encoding review, and reference-layout comparison. No automated test suite is currently configured; linting and production builds are the available validation commands.

---

<div align="center">
  <h3>Siddhi Constructions</h3>
  <p><strong>Solid foundations. Clear vision. Lasting impact.</strong></p>
  <sub>Personal frontend recreation for learning and portfolio purposes.</sub>
</div>
