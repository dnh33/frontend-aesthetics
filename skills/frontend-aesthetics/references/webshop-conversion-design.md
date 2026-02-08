# Webshop Conversion Design Reference

Data-backed visual design patterns optimized for e-commerce conversion. All statistics sourced from 2026 research.

## CTA Optimization

### Color Psychology (Conversion Impact)

| CTA Color | vs Green | vs Blue | Best For |
|-----------|----------|---------|----------|
| **Orange** | **+2.4%** | **+3.1%** | Primary actions (Add to Cart, Buy Now) |
| Red | +0.8% | +1.5% | Urgency, flash sales |
| Green | baseline | +0.7% | Eco brands, success states |
| Blue | -0.7% | baseline | Trust-focused (insurance, finance) |

### CTA Design Rules
- Minimum size: 48x48px touch target (mobile)
- Padding: 16px 32px minimum for primary CTAs
- Full-width on mobile for primary actions
- One primary CTA per viewport — avoid decision paralysis
- Contrast ratio against background: minimum 4.5:1
- Hover/active states must be visually distinct

### CTA Hierarchy
```
Primary:   Filled, high-contrast (orange/brand accent)   → Add to Cart, Buy Now
Secondary: Outlined, medium-contrast                      → Save to Wishlist, Compare
Tertiary:  Text-only, subtle                              → View Details, Learn More
```

## Trust Signal Placement

### Where Trust Signals Convert Best
1. **Near payment section** — Security badges, SSL indicators, payment icons
2. **Near primary CTA** — Free shipping threshold, return policy badge
3. **Product page sidebar** — Guarantee badges, certification logos
4. **Footer** — Full trust section with all badges, policies, contact info
5. **Cart/checkout** — Most critical placement, reduces abandonment

### Trust Signal Types (by Impact)
| Signal | Conversion Impact | Placement |
|--------|------------------|-----------|
| Free shipping indicator | +18-25% | Near CTA, cart header |
| Return policy badge | +12-17% | Near CTA, product info |
| Security badges (SSL) | +10-15% | Payment section, footer |
| Customer reviews (5+) | +270% | Below product gallery |
| UGC photos in reviews | +29% | Within review section |
| Payment method icons | +8-12% | Footer, checkout |
| Satisfaction guarantee | +7-10% | Near CTA |
| "X people viewing now" | +5-8% | Below product title (use honestly) |

### Implementation Pattern
```html
<!-- Trust strip below product CTA -->
<div class="trust-strip" aria-label="Shopping guarantees">
  <span class="trust-item">
    <svg aria-hidden="true"><!-- shipping icon --></svg>
    <span>Free shipping over 499 kr</span>
  </span>
  <span class="trust-item">
    <svg aria-hidden="true"><!-- return icon --></svg>
    <span>30-day returns</span>
  </span>
  <span class="trust-item">
    <svg aria-hidden="true"><!-- lock icon --></svg>
    <span>Secure payment</span>
  </span>
</div>
```

## Product Card Visual Hierarchy

### Information Architecture (Eye-Tracking Order)
1. **Product image** — 67% of shoppers say image quality is #1 buying factor
2. **Product name** — Distinctive typography, 1-2 lines max
3. **Price** — High contrast, prominent size
4. **Sale indicator** — Strikethrough original + sale badge (not just color change)
5. **Quick actions** — Add to cart, wishlist on hover/tap
6. **Variant previews** — Color swatches if applicable

### Product Card Pattern
```css
.product-card {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  position: relative;
}

/* Image: 4:5 aspect ratio for jewelry, 1:1 for general */
.product-card-image {
  aspect-ratio: 4 / 5;
  overflow: hidden;
  border-radius: 8px;
  background: var(--surface-sunken);
}

/* Title: max 2 lines, ellipsis */
.product-card-title {
  font-size: var(--font-size-card-title);
  font-weight: 500;
  line-height: 1.3;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

/* Price: prominent, distinct weight */
.product-card-price {
  font-size: var(--font-size-card-price);
  font-weight: 600;
  color: var(--text-primary);
}

/* Sale price */
.product-card-price--original {
  text-decoration: line-through;
  color: var(--text-tertiary);
  font-weight: 400;
  font-size: 0.85em;
}

.product-card-price--sale {
  color: var(--color-accent);
}

/* Sale badge */
.product-card-badge {
  position: absolute;
  top: 0.75rem;
  left: 0.75rem;
  padding: 0.25rem 0.75rem;
  background: var(--color-accent);
  color: var(--text-inverse);
  font-size: 0.75rem;
  font-weight: 600;
  border-radius: 4px;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}
```

## Product Image Best Practices

- **Quality is #1** — 67% of shoppers rank image quality as most important buying factor
- Minimum resolution: 1200x1500px for zoom capability
- Multiple angles: minimum 3-5 images per product
- Lifestyle shots: show product in context (worn, styled)
- Consistent backgrounds within category (white/neutral for clean, styled for premium)
- Lazy-load all images after first viewport
- Format: AVIF with WebP fallback, responsive srcset
- Alt text: descriptive, include product name and key attributes

## Checkout Visual Design

### Single-Page Checkout (+126% Revenue)
```css
.checkout-flow {
  max-width: 720px;
  margin: 0 auto;
  padding: 2rem 1.5rem;
}

.checkout-section {
  padding: 1.5rem 0;
  border-bottom: 1px solid var(--surface-sunken);
}

.checkout-section-title {
  font-size: 1.1rem;
  font-weight: 600;
  margin-bottom: 1rem;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

/* Section numbering for progress indication */
.checkout-section-number {
  width: 28px;
  height: 28px;
  border-radius: 50%;
  background: var(--color-primary);
  color: var(--text-inverse);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 0.85rem;
  font-weight: 600;
}
```

### Express Payment First
```css
/* Express payment buttons ABOVE traditional form */
.express-checkout {
  display: flex;
  gap: 0.75rem;
  margin-bottom: 1.5rem;
  padding-bottom: 1.5rem;
  border-bottom: 1px solid var(--surface-sunken);
}

.express-checkout-btn {
  flex: 1;
  height: 48px;
  border-radius: 8px;
  border: 1px solid var(--surface-sunken);
  display: flex;
  align-items: center;
  justify-content: center;
}
```

### Order Summary (Sticky on Desktop)
```css
@media (min-width: 1024px) {
  .checkout-layout {
    display: grid;
    grid-template-columns: 1fr 380px;
    gap: 3rem;
  }

  .order-summary {
    position: sticky;
    top: 2rem;
    align-self: start;
    background: var(--surface-raised);
    border-radius: 12px;
    padding: 1.5rem;
    border: 1px solid var(--surface-sunken);
  }
}
```

## Dark Mode Implementation

82.7% of users have dark mode enabled. +170% pages per session when supported.

### Strategy
```css
/* System preference detection */
@media (prefers-color-scheme: dark) {
  :root {
    --surface-base: #0f0f17;
    --surface-raised: #1a1a2e;
    --surface-sunken: #0a0a12;
    --surface-overlay: rgba(15, 15, 23, 0.9);

    --text-primary: #e8e6e1;
    --text-secondary: #a8a6a1;
    --text-tertiary: #6a6a7a;

    /* Adjust accent colors for dark backgrounds */
    --color-accent: #ff6b7a;
    --cta-primary: #f08040;
  }
}

/* Manual toggle (respects user choice over system) */
[data-theme="dark"] {
  /* Same dark values */
}
[data-theme="light"] {
  /* Same light values */
}
```

### Dark Mode Product Images
- Products on white backgrounds need special handling
- Option 1: Use transparent-background product images
- Option 2: Add subtle rounded container with light background
- Option 3: Apply subtle `mix-blend-mode: multiply` on dark backgrounds

## Mobile-First Responsive Patterns

### Breakpoint Strategy
```css
/* Mobile-first: design for 375px, enhance upward */
/* Breakpoints: */
--bp-sm: 480px;   /* Large phones */
--bp-md: 768px;   /* Tablets */
--bp-lg: 1024px;  /* Small desktop */
--bp-xl: 1280px;  /* Desktop */
--bp-2xl: 1536px; /* Wide desktop */
```

### Product Grid Responsive
```css
.product-grid {
  display: grid;
  gap: 1rem;
  grid-template-columns: repeat(2, 1fr); /* Mobile: 2 columns */
}

@media (min-width: 768px) {
  .product-grid {
    grid-template-columns: repeat(3, 1fr);
    gap: 1.5rem;
  }
}

@media (min-width: 1024px) {
  .product-grid {
    grid-template-columns: repeat(4, 1fr);
    gap: 2rem;
  }
}
```

### Touch-Friendly Interactions
- All tap targets: 48x48px minimum
- Swipe gestures for product image galleries
- Pull-to-refresh for product listings
- Bottom sheet for filters (not sidebar on mobile)
- Sticky add-to-cart bar on product pages
```css
.sticky-add-to-cart {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  padding: 0.75rem 1rem;
  background: var(--surface-raised);
  border-top: 1px solid var(--surface-sunken);
  box-shadow: 0 -4px 12px rgba(0, 0, 0, 0.1);
  z-index: 50;
  display: flex;
  align-items: center;
  gap: 1rem;
}

@media (min-width: 768px) {
  .sticky-add-to-cart { display: none; }
}
```
