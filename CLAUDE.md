# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a modern, minimalist portfolio template built with Astro and Tailwind CSS v4. It's designed to be easily customizable through a single configuration file while maintaining a clean, professional appearance.

## Tech Stack

- **Astro**: Static site generator
- **Tailwind CSS v4**: Utility-first CSS framework using the new @tailwindcss/vite plugin
- **TypeScript**: For type-safe configuration
- **Tabler Icons**: Icon library

## Development Commands

```bash
npm run dev       # Start development server
npm run build     # Build for production
npm run preview   # Preview production build
```

## Architecture

The project follows a component-based architecture with all customization centralized in `src/config.ts`:

- **Components** (`src/components/`): Individual Astro components for each section (Header, Hero, KeyFigures, About, CaseStudies, Experience, Education, Footer), plus the SocialIcon helper
- **Home page** (`src/pages/index.astro`): Imports all section components
- **Case-study pages** (`src/pages/case-studies/[slug].astro`): One page generated per entry in `caseStudies`
- **Base layout** (`src/layouts/BaseLayout.astro`): Document head, fonts and skip link; each page provides `<main id="main" tabindex="-1">`
- **Styles** (`src/styles/global.css`): Design tokens and component classes
- **Configuration** (`src/config.ts`): Single source of truth for all content and customization

### Key Architectural Decisions

1. **Single Configuration File**: All content is managed through `src/config.ts` to make customization simple
2. **Conditional Rendering**: Sections automatically hide if their data is removed from the config
3. **Component Independence**: Each section is a self-contained component that reads from the config
4. **Design Tokens**: Colors are CSS custom properties in `src/styles/global.css`, using `light-dark()` to follow the visitor's system setting. `accentColor` in the config does not control them

## Important Implementation Details

- The site uses Tailwind CSS v4 with the Vite plugin configuration
- No linting or testing framework is currently configured
- All components are in `.astro` format (not React/Vue/etc)
- Fonts are Inter (body) and Inter Tight (headings), loaded from Google Fonts
- Check changes in both light and dark mode
- Phones (760px and below) use the `<details>` menu in `Header.astro` instead of the top navigation
- `PRODUCT.md` holds the product brief; WCAG 2.2 AA is a requirement
- Social links in the config are all optional and will conditionally render

## Working with Components

When modifying components:
1. Components read directly from the imported `siteConfig` object
2. Style with the classes and tokens in `src/styles/global.css`, reusing them before adding new ones
3. Keep the Inter / Inter Tight typography
4. Use Tabler Icons for consistency with existing icons

## Configuration Structure

The `src/config.ts` exports a `siteConfig` object with these sections:
- Basic info: name, title, description, accentColor, photo, cv
- Social links: email, linkedin, twitter, github (all optional)
- aboutMe: string
- tagline: string (hero pitch)
- highlights: array of {value, label} (key figures band)
- skillGroups: array of {name, skills}
- caseStudies: array of {slug, name, org, summary, skills, problem, approach, role, outcome}
- experience: array of {company, title, dateRange, bullets}
- education: array of {school, degree, dateRange, achievements}