# Anne Portfolio Website - Dev Log

> Designer personal portfolio website inspired by awwwards.com

## Project Overview
- **Project**: Anne Portfolio
- **Type**: Designer personal portfolio / creative website
- **Reference**: awwwards.com style
- **Designer**: Anne (personal info to be added later)
- **Tech**: Pure HTML/CSS/JS (no frameworks)

## Design Specifications (frontend-design-pro)

### Typography
- Display Font: Sora (Google Fonts)
- Body Font: Space Grotesk (Google Fonts)
- NO Inter, NO Arial, NO system-ui

### Colors (OKLCH)
- Background: `oklch(12% 0.015 250)` - Deep blue-black (NOT pure black)
- Surface: `oklch(16% 0.015 250)`
- Text: `oklch(92% 0.01 250)` - Warm white
- Muted: `oklch(65% 0.02 250)`
- Accent: `oklch(72% 0.18 280)` - Purple accent

### Spacing (8px base)
- xs: 8px, sm: 16px, md: 24px, lg: 48px, xl: 80px, 2xl: 120px, 3xl: 200px

### Motion
- Easing: `cubic-bezier(0.16, 1, 0.3, 1)` (fast in, slow out)
- Micro-interactions: 100-200ms
- Page transitions: 300-500ms
- NO bounce/elastic easing
- Respects `prefers-reduced-motion`

## Pages & Sections

### Completed
| Section | Description | Status |
|---------|-------------|--------|
| Hero | Full-screen hero with animated title, grid background, gradient glow | ✅ |
| About | Designer intro with portrait, bio, stats | ✅ |
| Work | 3 featured projects with hover effects | ✅ |
| Services | 6 service cards with icons | ✅ |
| Contact | CTA with email and social links | ✅ |
| Footer | Copyright and location | ✅ |

### Features
| Feature | Status |
|---------|--------|
| Page loader | ✅ |
| Custom cursor (desktop only) | ✅ |
| Scroll-triggered animations | ✅ |
| Navigation blur on scroll | ✅ |
| Responsive (mobile/tablet/desktop) | ✅ |
| Dark theme only | ✅ |
| Smooth scroll | ✅ |
| Image grayscale to color on hover | ✅ |

## File Structure
```
AnneWeb/
├── index.html    # Single page website
├── DEVLOG.md     # This file
└── README.md     # (to be added)
```

## TODO
- [ ] Add actual designer photos (currently using Unsplash placeholders)
- [ ] Add real project links
- [ ] Add designer bio and personal info
- [ ] Add more sections (testimonials, clients, etc.)
- [ ] Add actual contact email

## Git
- Remote: https://github.com/jl1094000600/AnneWeb.git

---

*Last updated: 2026-03-25*
