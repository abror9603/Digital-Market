# Nexus Dev – Landing Page

A premium, modern landing page for an IT company offering **Web Development** and **Mobile App Development** services. Built with a high-end startup aesthetic (Vercel/Stripe/Linear style).

## Tech Stack

- **Next.js 14** (App Router)
- **React 18**
- **Tailwind CSS**
- **Framer Motion** (animations)
- **Lottie** (animated icons via `lottie-react`)
- Responsive, mobile-first layout
- SEO-friendly structure

## Design

- Dark theme (`#0F172A` background, `#1E293B` surface)
- Primary: `#6366F1`, Secondary: `#8B5CF6`, Accent: `#22D3EE`
- Typography: Inter + Poppins (Google Fonts)
- Glassmorphism, gradients, smooth animations

## Getting Started

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Project Structure

```
src/
├── app/
│   ├── globals.css
│   ├── layout.tsx
│   └── page.tsx
├── components/
│   ├── Navbar.tsx
│   ├── Hero.tsx
│   ├── Services.tsx
│   ├── WhyChooseUs.tsx
│   ├── Process.tsx
│   ├── Portfolio.tsx
│   ├── Technologies.tsx
│   ├── Testimonials.tsx
│   ├── CTA.tsx
│   ├── Footer.tsx
│   └── LottiePlayer.tsx
public/
└── lottie/
    ├── hero.json
    └── code.json
```

## Sections

1. **Hero** – Headline, subheading, CTAs, Lottie illustration  
2. **Services** – Web, Mobile, UI/UX, SaaS, MVP (cards + Lottie)  
3. **Why Choose Us** – Fast delivery, scalable architecture, clean code, etc.  
4. **Process** – Idea → Planning → Development → Testing → Launch  
5. **Portfolio** – Project cards with images and tags  
6. **Technologies** – Tech stack (React, Next.js, Flutter, etc.)  
7. **Testimonials** – Client quotes slider  
8. **CTA** – “Let’s Build Your Next Digital Product”  
9. **Footer** – Links, services, contact, social  

## Lottie

- Animations are loaded from `public/lottie/` (e.g. `hero.json`).
- If a file fails to load, `LottiePlayer` shows a simple SVG placeholder.
- You can add more JSON files from [LottieFiles](https://lottiefiles.com) and point components to them.

## Build

```bash
npm run build
npm start
```

## License

Private / use as needed for the project.
# Digital-Market
