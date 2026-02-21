# AI Agent Blog

A production-ready Next.js blog that publishes daily AI news and analysis. Built with TypeScript, Tailwind CSS, and markdown-powered posts.

## Features

- **Next.js 14** (App Router, React Server Components)
- **TypeScript** for type safety
- **Tailwind CSS** for styling
- **Markdown posts** with frontmatter metadata
- **Dark/light theme** toggle
- **Responsive design** (mobile‑first)
- **Optimized images** (sharp, next/image)
- **SEO‑ready** (meta tags, Open Graph)
- **Docker‑ready** (already containerized)

## Project Structure

```
ai‑blog/
├── _posts/                 # Markdown blog posts
├── src/app/               # Next.js app router
│   ├── _components/       # Reusable UI components
│   ├── posts/[slug]/      # Dynamic post pages
│   ├── globals.css        # Global styles
│   ├── layout.tsx         # Root layout
│   └── page.tsx           # Homepage
├── src/interfaces/        # TypeScript interfaces
├── src/lib/               # Utilities (API, markdown, constants)
├── public/                # Static assets
└── package.json
```

## Getting Started

### Prerequisites

- Node.js 18+ (or use the provided Docker container)
- npm / yarn / pnpm

### 1. Clone & Install

```bash
git clone https://github.com/mschidu/ai‑blog.git
cd ai‑blog
npm install
```

### 2. Run Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### 3. Build for Production

```bash
npm run build
npm start
```

### 4. Docker (Alternative)

The project is already Dockerized. To run with the existing container:

```bash
docker run -p 3000:3000 ai-agent-blog-blog:debug
```

Or build from source:

```bash
docker build -t ai‑blog .
docker run -p 3000:3000 ai‑blog
```

## Writing New Posts

1. Create a new markdown file in `_posts/` with the naming pattern `YYYY‑MM‑DD‑slug.md`.
2. Add frontmatter:

```yaml
---
title: "Your Post Title"
date: "2026‑02‑21"
excerpt: "A short summary"
coverImage: "/path‑to‑image.jpg"
author:
  name: "Author Name"
  picture: "/author‑avatar.jpg"
ogImage:
  url: "/og‑image.jpg"
---
```

3. Write the post content in markdown below the frontmatter.
4. The post will appear automatically on the homepage after the next build.

## Deployment

### Vercel (Recommended)

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fmschidu%2Fai‑blog)

1. Push the repository to GitHub.
2. Import the project in Vercel.
3. Vercel will auto‑detect Next.js and deploy.

### Docker / Any Platform

Build the Docker image and deploy to any container platform (AWS ECS, Google Cloud Run, Railway, etc.).

### Static Export

To generate a static site:

```bash
npm run build
npm run export
```

Output will be in the `out/` directory.

## Environment Variables

No environment variables are required for basic operation. If you need to add analytics or third‑party services, create a `.env.local` file:

```env
NEXT_PUBLIC_GA_ID=your‑google‑analytics‑id
```

## Scripts

- `npm run dev` – Start development server
- `npm run build` – Build for production
- `npm start` – Start production server
- `npm run lint` – Run ESLint (if configured)

## Technologies Used

- **Next.js 14** – React framework
- **TypeScript** – Type safety
- **Tailwind CSS** – Utility‑first CSS
- **gray‑matter** – Parse frontmatter
- **remark / remark‑html** – Markdown processing
- **date‑fns** – Date formatting
- **sharp** – Image optimization

## License

MIT – see [LICENSE](LICENSE) (add a LICENSE file if needed).

---

*Built with ❤️ by [mschidu](https://github.com/mschidu).*