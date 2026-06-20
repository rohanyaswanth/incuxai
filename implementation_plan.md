# Redesign IncuXai Single‑Page Site (Blue Theme)

## Goal Description
Create a professional, modern single‑page website for **IncuXai** using the specified design system (blue primary, dark & light backgrounds, accent gradient, glass‑morphism cards) and the detailed section layout. Preserve existing functionality (navigation, scroll reveal, tab switching) while adding new interactions (countdown timer, hover effects, sticky navbar shadow) and ensuring full mobile responsiveness.

## User Review Required
> [!IMPORTANT]
> Review the proposed component breakdown and confirm any placeholder assets (partner logos, testimonial content) and the exact countdown target date (already July 4 2026). Let us know if any sections need adjustment.

## Open Questions
- Should the **Trusted By / Partners** strip use actual logo images or simple text placeholders?
- For the **Testimonials** section, any preferred placeholder quotes or should we generate generic ones?
- Do you want the countdown timer to display days, hours, minutes, seconds in a specific style?
- Confirm the exact CTA button labels (e.g., "Explore Solutions →" vs "Explore Solutions")

## Proposed Changes
---
### HTML Structure (`index.html`)
- Replace existing `<head>` meta tags with Google Fonts links for **Syne** and **Inter**.
- Update CSS variables to match the new palette:
  ```css
  --bg-dark: #0f172a;
  --bg-light: #f8fafc;
  --primary: #2563eb;
  --text: #0a0f1e;
  --accent-gradient: linear-gradient(135deg, #0f172a, #1e3a8a, #1d4ed8);
  --border: #e2e8f0;
  --radius: 0.5rem;
  ```
- Refactor the page into the 12 sections listed in the prompt, each with a unique `id`.
- Add a new `<section id="partners">` for the trusted partners strip.
- Add a new `<section id="hackathon-banner">` containing the live countdown timer element.
- Add a new `<section id="testimonials">`.

### CSS (`<style>` block)
- Define base styles for body, headings, and buttons using the new colors.
- Implement glass‑morphism card style:
  ```css
  .glass-card { backdrop-filter: blur(12px); background: rgba(255,255,255,0.08); border: 1px solid var(--border); border-radius: var(--radius); }
  ```
- Create responsive grid utilities (`grid-2`, `grid-3`, etc.) that collapse to a single column on `max-width: 768px`.
- Add sticky navbar style with `box-shadow` on scroll.
- Style the countdown timer with large numeric displays.
- Hover effects for C2C cards: `border-top: 4px solid var(--primary); background: rgba(255,255,255,0.1);`.

### JavaScript (at end of `<body>`)
- Existing scripts (navbar scroll, reveal, tab switching) will stay.
- Add a countdown timer script that updates the DOM every second until **2026‑07‑04 00:00:00**.
- Ensure smooth‑scroll behavior for all internal links.
- Add event listeners for the new tab buttons in the Solutions section (already present).

### Assets
- Placeholder partner logos: use simple colored `<div>` blocks with the partner name.
- Testimonials: generate three cards with dummy quotes and 5‑star SVG icons.
- Hero section glass cards: two `<div class="glass-card">` elements with progress bars (CSS width based on placeholder percentages).

### Accessibility & SEO
- Add descriptive `title` and `meta description` tags.
- Use semantic tags (`<header>`, `<section>`, `<footer>`).
- Ensure all interactive elements have `aria-label`s.

## Verification Plan
### Automated Tests
- Run `npm run dev` (via `npx serve -l 5501 .`) and open `http://localhost:5501`.
- Verify that each navigation link scrolls to the correct section.
- Check that the countdown timer updates correctly and stops at zero.
- Confirm that tab switching shows the proper content.
- Use Chrome dev tools to simulate mobile viewport and ensure layout stacks correctly.

### Manual Verification
- Visually inspect the color scheme, glass‑morphism cards, and hover states.
- Test the sticky navbar shadow appears after scrolling.
- Verify the countdown timer displays correct time remaining to July 4 2026.
- Ensure form submission shows the toast message.

---
