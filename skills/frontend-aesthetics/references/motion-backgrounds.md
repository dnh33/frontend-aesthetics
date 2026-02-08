# Motion & Backgrounds Reference

Detailed CSS patterns for high-impact motion design and layered background aesthetics in webshop contexts.

## Page Load Orchestration

The most impactful moment for animation is the initial page load. A well-orchestrated stagger sequence creates a premium feel and draws attention in the correct order.

### Stagger Pattern (12% higher CTR)
```css
/* Base animation */
@keyframes fade-up {
  from {
    opacity: 0;
    transform: translateY(24px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* Easing: cubic-bezier(0.22, 1, 0.36, 1) — smooth deceleration */
/* Duration: 0.6s for cards, 0.8s for hero elements, 0.4s for small items */

/* Stagger pattern: 80ms between items */
.animate-stagger > *:nth-child(1) { animation-delay: 0ms; }
.animate-stagger > *:nth-child(2) { animation-delay: 80ms; }
.animate-stagger > *:nth-child(3) { animation-delay: 160ms; }
.animate-stagger > *:nth-child(4) { animation-delay: 240ms; }
.animate-stagger > *:nth-child(5) { animation-delay: 320ms; }
.animate-stagger > *:nth-child(6) { animation-delay: 400ms; }

/* Hero sequence — different elements at different timings */
.hero-image { animation: fade-up 0.8s cubic-bezier(0.22, 1, 0.36, 1) 0ms both; }
.hero-title { animation: fade-up 0.6s cubic-bezier(0.22, 1, 0.36, 1) 150ms both; }
.hero-subtitle { animation: fade-up 0.6s cubic-bezier(0.22, 1, 0.36, 1) 300ms both; }
.hero-cta { animation: fade-up 0.5s cubic-bezier(0.22, 1, 0.36, 1) 450ms both; }
```

### Slide-In Variations
```css
@keyframes slide-in-left {
  from { opacity: 0; transform: translateX(-40px); }
  to { opacity: 1; transform: translateX(0); }
}

@keyframes slide-in-right {
  from { opacity: 0; transform: translateX(40px); }
  to { opacity: 1; transform: translateX(0); }
}

@keyframes scale-in {
  from { opacity: 0; transform: scale(0.9); }
  to { opacity: 1; transform: scale(1); }
}

/* Use scale-in for modals, overlays, quick-view panels */
/* Use slide-in for sidebar elements, off-canvas navigation */
```

## Scroll-Triggered Animations

### IntersectionObserver Pattern
```javascript
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('visible');
      observer.unobserve(entry.target); // Animate once
    }
  });
}, {
  threshold: 0.15,  // Trigger when 15% visible
  rootMargin: '0px 0px -50px 0px'  // Start slightly before fully in view
});

document.querySelectorAll('.reveal-on-scroll').forEach(el => {
  observer.observe(el);
});
```

### CSS for Scroll Reveals
```css
.reveal-on-scroll {
  opacity: 0;
  transform: translateY(30px);
  transition: opacity 0.8s ease, transform 0.8s cubic-bezier(0.22, 1, 0.36, 1);
}

.reveal-on-scroll.visible {
  opacity: 1;
  transform: translateY(0);
}

/* Variant: reveal with scale */
.reveal-scale {
  opacity: 0;
  transform: scale(0.95);
  transition: opacity 0.6s ease, transform 0.6s cubic-bezier(0.22, 1, 0.36, 1);
}
.reveal-scale.visible {
  opacity: 1;
  transform: scale(1);
}
```

## E-Commerce Micro-Interactions

### Add to Cart
```css
/* Button state change */
@keyframes add-to-cart-success {
  0% { transform: scale(1); }
  30% { transform: scale(0.95); }
  60% { transform: scale(1.05); }
  100% { transform: scale(1); }
}

.btn-add-to-cart.success {
  animation: add-to-cart-success 0.5s ease;
  background-color: var(--color-success);
}

/* Cart counter bump */
@keyframes counter-bump {
  0% { transform: scale(1); }
  50% { transform: scale(1.3); }
  100% { transform: scale(1); }
}

.cart-count.updated {
  animation: counter-bump 0.3s ease;
}

/* Product fly-to-cart (optional, premium feel) */
@keyframes fly-to-cart {
  0% {
    opacity: 1;
    transform: translate(0, 0) scale(1);
  }
  100% {
    opacity: 0;
    transform: translate(var(--cart-x), var(--cart-y)) scale(0.2);
  }
}
```

### Price Updates
```css
/* On variant change, highlight the new price */
@keyframes price-highlight {
  0% { background-color: transparent; color: var(--text-primary); }
  20% { background-color: var(--color-accent-soft); color: var(--color-accent); }
  100% { background-color: transparent; color: var(--text-primary); }
}

.price-display.changed {
  animation: price-highlight 0.8s ease;
}

/* Savings badge pulse */
@keyframes savings-pulse {
  0%, 100% { transform: scale(1); }
  50% { transform: scale(1.05); }
}

.savings-badge {
  animation: savings-pulse 2s ease-in-out infinite;
}
```

### Image Hover Effects
```css
/* Zoom on hover — standard for product grids */
.product-card-image {
  overflow: hidden;
  border-radius: var(--radius-card);
}

.product-card-image img {
  transition: transform 0.5s cubic-bezier(0.22, 1, 0.36, 1);
  will-change: transform;
}

.product-card-image:hover img {
  transform: scale(1.08);
}

/* Image swap on hover (show alternate angle) */
.product-card-image .alt-image {
  position: absolute;
  inset: 0;
  opacity: 0;
  transition: opacity 0.4s ease;
}

.product-card-image:hover .alt-image {
  opacity: 1;
}
```

## Background Layering Techniques

### Gradient Mesh
```css
.hero-section {
  background:
    radial-gradient(ellipse at 20% 50%, rgba(233, 69, 96, 0.15) 0%, transparent 50%),
    radial-gradient(ellipse at 80% 20%, rgba(232, 123, 53, 0.1) 0%, transparent 50%),
    radial-gradient(ellipse at 50% 80%, rgba(26, 26, 46, 0.05) 0%, transparent 50%),
    var(--surface-base);
}
```

### Noise Texture Overlay
```css
/* Subtle grain for depth — use SVG noise for performance */
.textured-surface::after {
  content: '';
  position: absolute;
  inset: 0;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.04'/%3E%3C/svg%3E");
  pointer-events: none;
  mix-blend-mode: overlay;
}
```

### Product Photography Backdrop
```css
/* Soft vignette around product hero */
.product-hero {
  position: relative;
}

.product-hero::before {
  content: '';
  position: absolute;
  inset: 0;
  background: radial-gradient(
    ellipse at center,
    transparent 40%,
    rgba(var(--surface-base-rgb), 0.6) 100%
  );
  pointer-events: none;
}
```

### Dark Mode Depth Layers
```css
/* Premium dark backgrounds with subtle depth */
.dark-section {
  background:
    linear-gradient(180deg, rgba(255,255,255,0.02) 0%, transparent 100%),
    radial-gradient(ellipse at 30% 0%, rgba(255,255,255,0.04) 0%, transparent 60%),
    var(--surface-base);
}

/* Glass card on dark background */
.glass-card {
  background: rgba(255, 255, 255, 0.04);
  backdrop-filter: blur(20px) saturate(180%);
  border: 1px solid rgba(255, 255, 255, 0.06);
  box-shadow:
    0 4px 24px rgba(0, 0, 0, 0.3),
    inset 0 1px 0 rgba(255, 255, 255, 0.05);
}
```

## Reduced Motion

Always provide a reduced-motion alternative:

```css
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }

  /* Ensure elements are visible without animation */
  .reveal-on-scroll,
  .animate-stagger > * {
    opacity: 1 !important;
    transform: none !important;
  }
}
```

## Performance Notes

- Use `will-change` sparingly (only on elements about to animate)
- Prefer `transform` and `opacity` for GPU-accelerated animations
- Avoid animating `width`, `height`, `margin`, `padding`, `top`, `left`
- Use `contain: layout style paint` on animated containers
- Limit simultaneous animations to ~12 elements for smooth 60fps
- Background layers: max 3-4 gradients before performance impact
