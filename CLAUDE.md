# CLAUDE.md - AI Assistant Guide

## Project Overview

**Project Name:** astro-tutorial
**Description:** My first Astro Site
**Framework:** Astro (Static Site Generator)
**Status:** Initial setup - ready for Astro initialization

This is a learning project following the Astro tutorial to build a static website using the Astro framework.

---

## Repository Structure

### Current State
This repository is in its initial state with minimal files:
- `README.md` - Basic project description
- `.git/` - Git version control

### Expected Astro Project Structure
Once initialized, the project will follow standard Astro conventions:

```
astro-tutorial/
├── src/
│   ├── pages/          # File-based routing (.astro, .md, .mdx)
│   │   └── index.astro # Homepage (routes to /)
│   ├── components/     # Reusable Astro/framework components
│   ├── layouts/        # Page layout templates
│   ├── styles/         # CSS/SCSS stylesheets
│   └── content/        # Content collections (optional)
├── public/             # Static assets (images, fonts, etc.)
├── dist/               # Build output (generated, not committed)
├── node_modules/       # Dependencies (not committed)
├── astro.config.mjs    # Astro configuration
├── tsconfig.json       # TypeScript configuration
├── package.json        # Project dependencies and scripts
└── README.md           # Project documentation
```

---

## Development Workflows

### Initial Setup
If the project hasn't been initialized with Astro yet:

```bash
# Initialize Astro project (if needed)
npm create astro@latest

# Or initialize in current directory
npm create astro@latest .

# Install dependencies
npm install
```

### Common Commands
```bash
# Start development server (usually http://localhost:4321)
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview

# Type checking (if TypeScript is configured)
npm run astro check
```

### Development Server
- Default port: `4321`
- Hot Module Replacement (HMR) enabled
- Changes to `.astro`, `.md`, `.mdx` files trigger auto-reload

---

## Key Technologies & Conventions

### Astro Framework
- **Component Format:** `.astro` files with frontmatter and template
- **File-based Routing:** Files in `src/pages/` automatically become routes
- **Islands Architecture:** Ships zero JavaScript by default, hydrate components as needed
- **Content Collections:** Type-safe content management with Zod schemas

### Astro Component Structure
```astro
---
// Component Script (Frontmatter)
// Runs at build time (server-side)
import Layout from '../layouts/Layout.astro';
const title = "My Page";
---

<!-- Component Template (HTML-like) -->
<Layout title={title}>
  <h1>Hello World</h1>
</Layout>

<style>
  /* Scoped styles by default */
  h1 {
    color: blue;
  }
</style>
```

### Routing Conventions
- `src/pages/index.astro` → `/`
- `src/pages/about.astro` → `/about`
- `src/pages/blog/post-1.md` → `/blog/post-1`
- `src/pages/blog/[slug].astro` → Dynamic routes

### Markdown & MDX
- `.md` files in `src/pages/` are automatically rendered as pages
- Frontmatter for metadata:
  ```markdown
  ---
  layout: ../../layouts/MarkdownLayout.astro
  title: 'My Blog Post'
  pubDate: 2024-01-01
  ---
  # Content here
  ```

---

## AI Assistant Guidelines

### Code Style & Best Practices

1. **Component Organization**
   - Keep components small and focused
   - Use layouts for shared page structure
   - Place reusable components in `src/components/`
   - Use TypeScript for better type safety

2. **Performance Optimization**
   - Minimize client-side JavaScript
   - Use `client:*` directives sparingly and purposefully:
     - `client:load` - Load immediately
     - `client:idle` - Load when browser is idle
     - `client:visible` - Load when component is visible
   - Optimize images using Astro's image optimization

3. **File Naming Conventions**
   - Components: PascalCase (e.g., `BlogPost.astro`, `Navigation.astro`)
   - Pages: kebab-case (e.g., `about.astro`, `blog-post.astro`)
   - Layouts: PascalCase with "Layout" suffix (e.g., `BaseLayout.astro`)

4. **Imports**
   - Use relative imports for local files
   - Configure path aliases in `tsconfig.json` for cleaner imports:
     ```json
     {
       "compilerOptions": {
         "baseUrl": ".",
         "paths": {
           "@components/*": ["src/components/*"],
           "@layouts/*": ["src/layouts/*"]
         }
       }
     }
     ```

### Common Tasks

#### Creating a New Page
```bash
# Create a new page file in src/pages/
# Example: src/pages/about.astro
```

#### Adding a Component
```bash
# Create component in src/components/
# Import and use in pages or other components
```

#### Styling
- **Scoped Styles:** Add `<style>` in `.astro` files (scoped by default)
- **Global Styles:** Import in layout or use `<style is:global>`
- **CSS Frameworks:** Can integrate Tailwind, UnoCSS, or others

#### Adding Dependencies
```bash
# Use npm, pnpm, or yarn
npm install <package-name>

# For framework integrations (React, Vue, Svelte, etc.)
npx astro add <integration>
```

### Testing Considerations
- Astro components render to static HTML at build time
- Use Vitest or Jest for unit testing
- E2E testing with Playwright or Cypress
- Test build output: `npm run build && npm run preview`

### Git Workflow
- **Branch Naming:** Use descriptive names (e.g., `feature/add-blog`, `fix/navigation-bug`)
- **Commits:** Clear, descriptive commit messages
- **Ignored Files:** `node_modules/`, `dist/`, `.env`, etc. (in `.gitignore`)

### Common Pitfalls to Avoid

1. **Client-Side Code in Frontmatter**
   - Frontmatter runs at build time, not in browser
   - Use `<script>` tags for client-side JavaScript

2. **Importing Node.js Modules Client-Side**
   - Node.js APIs (fs, path) only work in frontmatter
   - Don't send them to client bundles

3. **Over-hydration**
   - Don't add `client:*` directives unless needed
   - Static HTML is faster than JavaScript

4. **Forgetting to Build**
   - Always test production builds before deploying
   - Development and production behaviors can differ

### Debugging Tips
- Check browser console for client-side errors
- Review build output for warnings
- Use `console.log()` in frontmatter to debug build-time issues
- Inspect generated HTML in `dist/` folder

---

## Configuration Files

### astro.config.mjs
Main configuration file for Astro:
- Define integrations (React, Tailwind, etc.)
- Configure build options
- Set up adapters for SSR/SSG

### tsconfig.json
TypeScript configuration:
- Type checking settings
- Path aliases
- Compiler options

### package.json
Project metadata and scripts:
- Dependencies and dev dependencies
- NPM scripts for common tasks
- Project version and metadata

---

## Resources

### Official Documentation
- [Astro Docs](https://docs.astro.build)
- [Astro Tutorial](https://docs.astro.build/en/tutorial/0-introduction/)
- [Astro Discord](https://astro.build/chat)

### Learning Resources
- Follow the official Astro tutorial step-by-step
- Review example projects in Astro's GitHub
- Explore Astro themes and templates

---

## Project-Specific Notes

### Current Status
- Repository initialized with Git
- Ready for Astro project scaffolding
- No dependencies or build configuration yet

### Next Steps
1. Initialize Astro project structure
2. Set up basic pages and layouts
3. Configure TypeScript (if desired)
4. Add styling solution
5. Build first components
6. Follow Astro tutorial modules

### When Making Changes
- **Always** run `npm run dev` to test locally
- **Check** that builds complete successfully: `npm run build`
- **Review** generated output in `dist/` folder
- **Commit** with clear, descriptive messages
- **Push** to the designated branch for this session

---

## Contact & Support
For questions about Astro:
- [Astro Documentation](https://docs.astro.build)
- [Astro Discord Community](https://astro.build/chat)
- [GitHub Discussions](https://github.com/withastro/astro/discussions)

---

*Last Updated: 2025-11-14*
*This document should be updated as the project evolves and new patterns emerge.*
