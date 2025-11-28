# Design Guidelines: Copper Coffee & Brunch

## Design Approach
**Reference-Based Approach**: Premium European coffee roastery aesthetic inspired by high-end e-commerce sites like Verve Coffee, Five Elephant, and editorial design patterns from luxury lifestyle brands.

## Core Design Elements

### Typography
- **Headings**: Playfair Display or Cormorant Garamond (serif, elegant, large scale)
- **Body Text**: Inter or Work Sans (sans-serif, clean, readable)
- **Letter Spacing**: Generous on uppercase text (tracking-wider)
- **Line Heights**: 1.6-1.8 for body text, tighter for headings
- **Hierarchy**: Large serif headlines (48-72px), medium subheadings (24-32px), body (16-18px)

### Color Palette
- **Backgrounds**: Cream/beige (#F5F3EF), white (#FFFFFF)
- **Accents**: Copper (#B87333), terracotta (#C9825B)
- **Text**: Deep brown (#2C2420), mid-gray for secondary text
- **Footer**: Dark brown background (#2C2420) with light text
- **Overlays**: Dark overlays on hero images with semi-transparent white text

### Layout System
**Spacing Units**: Use Tailwind spacing scale focusing on:
- Section padding: py-20 to py-32 (desktop), py-12 to py-16 (mobile)
- Component spacing: gap-8, gap-12, gap-16 for grids
- Container max-width: 1400px centered
- Generous white space between all sections

**Grid Systems**:
- Product grid: 4 columns (desktop) → 2 (tablet) → 1 (mobile)
- Feature cards: 3 columns equal width → stacked on mobile
- Instagram grid: 4x2 (desktop) → 2x4 (mobile)
- Footer: 3 columns → stacked on mobile

## Component Library

### Navigation
- Sticky header (80px height), white/cream background, subtle shadow on scroll
- Top banner: promotional text on colored strip above main nav
- Logo: uppercase text with letter spacing (left aligned)
- Center menu: horizontal links with hover underline effects
- Right icons: search, account, cart with count badge, language selector

### Hero Section
- **Layout**: Asymmetric 60/40 split (text left, image right)
- **Text block**: Small eyebrow text, large serif heading (multi-line), body paragraph, outlined CTA button
- **Image**: Top-down coffee photography, overlapping slightly into text area
- **Decorative element**: Vertical text on far left margin
- **Background**: Light beige (#F5F3EF)

### Product Cards
- Square images (1:1 ratio) on light gray backgrounds
- Product name, origin/description (small gray text), bold price
- Hover: subtle scale (1.02x) and shadow elevation
- Clean spacing between elements

### Feature Cards (Three-card section)
- Full-bleed background images with dark overlay (40-50% opacity)
- White text overlay: small label, large heading, body text (2-3 lines)
- White outlined CTA buttons
- Equal width columns

### Instagram Section
- Square grid layout (1:1 ratio images)
- 8 total images showing coffee drinks, latte art, food, café atmosphere
- Follow button below grid
- Light beige background

### Newsletter Section
- Centered layout with large serif heading
- Inline email input + submit button
- Light pink/beige tinted background
- Max-width 600px for text content

### Features Grid
- 4 columns with simple line icons (Lucide)
- Icon on top, heading, 2-3 line description
- Icons: Package, Heart, Award, Phone
- White background, dark brown text

### Footer
- Dark background (#2C2420) with light text
- Three-column layout: company links, contact info, social media
- Bottom bar: copyright, legal links, payment icons
- Social icons: Instagram, Facebook, TikTok, YouTube

## Images
**Hero Section**: Top-down photography of specialty coffee in elegant ceramic cup on light textured surface, natural lighting, editorial style

**Product Grid**: 
- Coffee bags with minimalist packaging design on neutral backgrounds
- Brewing equipment (ceramic drippers, Chemex, carafes) centered on light gray
- All product images square format, consistent lighting

**Three-Card Section**:
- Left: Macro coffee beans close-up with warm tones
- Center: Hands pouring/brewing coffee, artisanal action shot
- Right: Coffee plantation landscape or elegant café interior

**Instagram Grid**: Mix of flat lay coffee drinks, latte art patterns, brunch food styling, café ambiance shots, all with cohesive warm filter

## Animations & Interactions
- **Minimal, sophisticated effects only**
- Smooth scroll behavior throughout
- Hover effects: subtle scale (1.02x), opacity changes (0.8), shadow elevations
- CTA buttons: outlined style with hover fill transitions
- Navigation: smooth sticky behavior with background fade-in on scroll
- No distracting animations, focus on elegant transitions

## Accessibility
- High contrast text (dark brown on cream/white)
- Form labels and validation messages in Spanish
- Focus states on all interactive elements
- Alt text for all product and feature images

## Content Strategy (All Spanish)
- Sophisticated, editorial tone matching premium European café
- Product names mix Spanish with French coffee terminology
- CTAs: "DESCUBRE", "SUSCRIBIR", "SABER MÁS"
- Navigation: "NOSOTROS", "L'EXPERTISE", "NOTRE BOUTIQUE"
- Asymmetric content layouts for editorial feel