# Drift & Dune Surf School — Development Handoff

## Build Requirements
- Build in `site/` using Next.js 14+ App Router with TypeScript and Tailwind CSS.
- Configure static export for Vercel.
- Use plain `<img>` tags for all external Unsplash imagery. Do not use Next.js `<Image>`.
- Mobile-first implementation. Performance and accessibility matter.
- Branching is simple: work on `main`.

## Required Routes
1. `/` — Home
2. `/lessons/`
3. `/coaching-hire/`
4. `/about/`
5. `/contact/`

## Global Layout
- Sticky header with transparent-to-solid transition
- Consistent max width: 1200px
- Footer with quick links, contact details, booking CTA, and social link
- Reusable section wrapper component with consistent spacing
- Reusable CTA button styles and card styles

## Design System Implementation
### Colours
- `#0E3A4C` Deep Ocean
- `#1F6B75` Sea Teal
- `#F8F7F2` Salt White
- `#E6D6C3` Dune Sand
- `#F3B562` Sun Fade
- `#DDE8E6` Foam Mist
- `#203036` Charcoal Ink

### Fonts
Use Google Fonts.
- Manrope for headings
- Inter for body text
- Space Grotesk for labels/stats

## Core UI Patterns
- Rounded cards with large imagery
- Pill buttons
- Image-first service cards
- Alternating split content sections with offset image layering
- Testimonial cards with strong spacing
- FAQ accordion component
- Sticky mobile booking CTA near bottom of viewport

## Content Requirements
### Home
- Hero headline: `Learn easy. Surf with confidence.`
- Supporting copy should mention beginner-friendly surf coaching in Pāpāmoa.
- Include trust bullets: small groups, gear included, local instructors.
- Show lesson cards for Beginner Group Lessons, Private Coaching, Grom Sessions.
- Include stats such as students coached, rating, local beaches, year-round operation.
- Include at least one testimonial slider or grid.

### Lessons
- Comparison cards for Beginner Group Lessons, Private Coaching, Grom Sessions.
- Include prices, durations, group size, and who each is for.
- Add timeline section: meet, suit up, beach briefing, first waves.
- Include safety and inclusions section with supporting imagery.

### Coaching & Hire
- Feature private coaching with premium positioning.
- Add video feedback or progression highlight card.
- Add board and wetsuit hire cards with simple pricing.
- Add group event enquiry block.

### About
- Tell founder story in a concise, polished way.
- Suggested founder: Mila Rhodes, former competitive longboarder turned coach.
- Include values: calm coaching, local knowledge, confidence-building, ocean respect.
- Include safety credentials and local surf knowledge section.

### Contact
- Show phone, email, hours, and location clearly.
- Add enquiry form UI with fields: name, mobile, email, session interest, preferred date, message.
- Include practical info cards: what to bring, arrival time, weather policy.
- Add map/embed placeholder block for Pāpāmoa meeting point.

## Business Details to Use
- Business: Drift & Dune Surf School
- Tagline: Learn easy. Surf with confidence.
- Phone: 027 482 7713
- Email: hello@driftanddune.co.nz
- Address: Pāpāmoa Beach Road, Pāpāmoa, Tauranga 3118, New Zealand
- Hours: 7:00am–6:30pm daily, weather dependent
- Instagram: @driftanddune.surf

## Image Implementation
Use the image URLs from `docs/design-spec.md` directly. Every page must include:
- One hero image
- Relevant section imagery for each major content block
- No text-only pages

Recommended implementation pattern:
```tsx
<img
  src="https://images.unsplash.com/photo-1507525428034-b723cf961d3e?w=1920&h=900&fit=crop"
  alt="Beginner surf lesson at sunrise in shallow ocean water"
  className="h-[70svh] w-full object-cover"
/>
```

## SEO Requirements
- Unique metadata for every route
- Include NZ-localised keywords such as:
  - surf school Papamoa
  - surf lessons Tauranga
  - beginner surf lessons Bay of Plenty
  - private surf coaching Papamoa
- Add Organization or SportsActivityLocation JSON-LD
- Provide sitemap and robots.txt
- Use descriptive alt text with local keywords where natural

## Accessibility Requirements
- All text over imagery must pass contrast checks using overlays or contained text panels
- Keyboard accessible nav and FAQ accordion
- Visible focus states
- Form labels and aria attributes where needed
- Minimum tap target size 44x44

## Performance Requirements
- Lazy-load below-the-fold images
- Keep hero image quality balanced for export performance
- Avoid heavy animation libraries
- Use CSS transitions sparingly

## Technical Notes
- `next.config.mjs` must use static export config:
```js
const nextConfig = {
  output: 'export',
  images: { unoptimized: true },
  trailingSlash: true,
};
export default nextConfig;
```
- Build should succeed with `npm run build`
- Ensure all routes export as static pages for Vercel hosting

## Suggested Components
- `components/Header.tsx`
- `components/Footer.tsx`
- `components/Hero.tsx`
- `components/SectionHeading.tsx`
- `components/ServiceCard.tsx`
- `components/ImageSplit.tsx`
- `components/StatsBand.tsx`
- `components/TestimonialCard.tsx`
- `components/FaqAccordion.tsx`
- `components/ContactCard.tsx`
- `components/StickyMobileCta.tsx`

## Content Priority Order
1. Fast trust-building above the fold
2. Clear service options with prices
3. Strong imagery on every page
4. Repeated booking CTA placement
5. Practical info that removes friction

## Definition of Done for Developer
- All 5 pages built and responsive
- Images loading on every page
- No text-only major sections
- SEO baseline included
- Static export builds cleanly
- Ready for deployment and visual QA
