# CLAUDE.md — Studio S2 Photography & Videography Portfolio

## Project Rules & Conventions for Claude Code

> This file governs all AI-assisted development on this project.
> Claude Code must read and follow every rule here before writing any code.

---

## Project Identity

- **Product:** Studio S2 — Photography & Videography Portfolio + Booking Platform
- **Studio:** Studio S2, Tiruchengode, Salem District, Tamil Nadu
- **Website:** www.studios2.in
- **Type:** Full-stack Next.js SaaS (public portfolio + admin CMS + client gallery delivery)
- **Owner:** SmartWorkz Technologies India Pvt. Ltd.
- **Stack:** Next.js 14 (App Router) · TypeScript · Prisma · PostgreSQL · Tailwind CSS · AWS S3 · NextAuth.js

---

## Folder Structure Rules

```
/app
  /(public)/          — All public-facing pages (no auth required)
    /                 — Home (hero, stats, services, testimonials, CTA)
    /about            — Studio story, team, equipment showcase
    /services         — Service cards with pricing
    /studio           — Facility tour, amenities, walkthrough images
    /portfolio        — Masonry gallery grid with category filters
    /portfolio/[slug] — Lightbox viewer, SEO metadata, "Book Similar Session" CTA
    /packages         — Pricing table with inclusions
    /book             — Multi-step appointment booking form
    /client-gallery/[token] — Password-protected client photo delivery
    /contact          — Form + WhatsApp + Google Map + address
  /(admin)/           — All admin pages (auth-protected via middleware)
    /admin            — Dashboard (stats, recent bookings, quick actions)
    /admin/galleries  — Gallery CRUD
    /admin/galleries/[id]/images — Drag & drop upload
    /admin/bookings   — Booking management
    /admin/client-galleries — Client delivery link management
    /admin/settings   — Site info, social links, email config
/components
  /ui/                — Reusable base UI components (Button, Card, Modal, Badge)
  /public/            — Public page-specific components
  /admin/             — Admin panel components
/lib
  prisma.ts           — Prisma client singleton
  s3.ts               — S3/R2 upload utilities
  email.ts            — Email send helpers (Resend)
  seo.ts              — SEO metadata builders
  utils.ts            — General utilities (slugify, formatDate, etc.)
  validations/        — Zod schemas (albumSchema, bookingSchema, etc.)
/hooks/               — Custom React hooks (useBooking, useGallery, etc.)
/types/               — Shared TypeScript types and interfaces
/emails/              — React Email templates (BookingConfirmation, etc.)
/prisma
  schema.prisma       — Single source of truth for DB schema
  seed.ts             — Default admin settings seed
/public
  /fonts/             — Self-hosted fonts only
  /icons/             — SVG icons
```

---

## Naming Conventions

### Files & Folders

- All folders: `kebab-case` (e.g., `gallery-detail`, `booking-form`)
- React component files: `PascalCase.tsx` (e.g., `GalleryCard.tsx`, `BookingModal.tsx`)
- Utility/lib files: `camelCase.ts` (e.g., `slugify.ts`, `formatDate.ts`)
- API route files: Next.js convention — `route.ts` inside folder

### TypeScript / Code

- Interfaces: `PascalCase`, prefix with `I` only for service contracts (e.g., `IEmailService`)
- Types: `PascalCase` (e.g., `BookingStatus`, `AlbumCategory`)
- Enums: `PascalCase` with `UPPER_CASE` values
- Functions: `camelCase`
- Constants: `UPPER_SNAKE_CASE`
- React components: `PascalCase`, always named exports

### Database (Prisma)

- Model names: `PascalCase` singular (e.g., `Album`, `Image`, `Booking`)
- Field names: `camelCase` (e.g., `albumId`, `seoTitle`, `createdAt`)
- All models must have: `id`, `createdAt`, `updatedAt`
- Use `cuid()` for all IDs
- Enums defined in Prisma schema, not as raw strings

---

## TypeScript Rules

- Strict mode: `ON` — no `any`, no `as any`
- All API route handlers: fully typed request/response
- All Prisma query results: typed via generated Prisma types
- All props: explicit interface (no inline object types for components)
- No `!` non-null assertions — use proper null checks
- Prefer `type` over `interface` for data shapes; `interface` for contracts

```typescript
// Correct
type Album = {
  id: string
  name: string
  slug: string
  category: AlbumCategory
}

// Wrong
const getAlbum = async (id: any) => { ... }
```

---

## Design System Rules

### Colors (CSS Variables — defined in globals.css)

```css
--color-bg-primary: #0d2b2b;
--color-bg-secondary: #1a3a3a;
--color-bg-card: rgba(255, 255, 255, 0.05);
--color-accent: #2d6b5e;
--color-accent-bright: #3d8b7a;
--color-text-primary: #ffffff;
--color-text-secondary: rgba(255, 255, 255, 0.6);
--color-text-muted: rgba(255, 255, 255, 0.35);
--color-border: rgba(255, 255, 255, 0.1);
--color-glow: rgba(45, 107, 94, 0.4);
```

### Typography

- Display/Headings: `Cormorant Garamond` (Google Fonts — self-host for production)
- Body: `DM Sans`
- Monospace (admin/code): `JetBrains Mono`
- NEVER use: Inter, Roboto, Arial, system-ui as primary font

### Component Patterns

```tsx
// Card — always glassmorphism
className="bg-white/5 backdrop-blur-md border border-white/10 rounded-2xl"

// Primary Button — white pill
className="bg-white text-[#0d2b2b] px-6 py-2.5 rounded-full font-semibold hover:bg-white/90 transition-all"

// Ghost Button
className="border border-white/20 text-white px-6 py-2.5 rounded-full hover:bg-white/5 transition-all"

// Section spacing
className="py-20 px-4 md:px-8 lg:px-16"
```

### Animations

- Use Framer Motion for page transitions and scroll reveals
- CSS keyframes for background effects (sparkle pulse, gradient drift)
- Stagger children reveals: `staggerChildren: 0.1`
- No janky JS scroll listeners — use `IntersectionObserver` or Framer `whileInView`

---

## Auth & Security Rules

- Admin routes protected in `middleware.ts` — match `/admin/:path*`
- Use `getServerSession()` in all server components/actions (never client-side only)
- Allowed admin emails stored in `ADMIN_EMAILS` env var (comma-separated)
- Never expose S3 credentials to client — all uploads via server API routes
- All file uploads: validate MIME type + file size server-side
- Images: max 20MB, allowed: `image/jpeg`, `image/png`, `image/webp`
- Videos: max 200MB, allowed: `video/mp4`, `video/quicktime`
- Sanitize all user input (booking form, contact form) with `zod`

---

## API Route Rules

### Structure

```
/app/api/
  /admin/
    /albums/route.ts              GET (list), POST (create)
    /albums/[id]/route.ts         GET, PUT, DELETE
    /albums/[id]/upload/route.ts  POST (multipart upload)
    /albums/[id]/images/route.ts  GET (list images)
    /images/[id]/route.ts         PUT (update meta), DELETE
    /bookings/route.ts            GET (list)
    /bookings/[id]/route.ts       PUT (update status)
    /client-galleries/route.ts    GET (list), POST (create delivery link)
    /client-galleries/[id]/route.ts  PUT, DELETE
    /blocked-dates/route.ts       GET, POST, DELETE
    /settings/route.ts            GET, PUT
  /bookings/route.ts              POST (public booking submit)
  /portfolio/route.ts             GET (public album list)
  /portfolio/[slug]/route.ts      GET (public album + images)
  /client-gallery/[token]/route.ts  POST (verify PIN + get images)
```

### Response Format

```typescript
// Always return consistent shape
type ApiResponse<T> = {
  success: boolean
  data?: T
  error?: string
  message?: string
}

// Success
return NextResponse.json({ success: true, data: album }, { status: 200 })

// Error
return NextResponse.json({ success: false, error: 'Album not found' }, { status: 404 })
```

### Validation

- All request bodies validated with `zod` schemas
- Define schemas in `/lib/validations/` (e.g., `albumSchema.ts`, `bookingSchema.ts`)

---

## Image Upload Pipeline Rules

When an image is uploaded via admin:

1. Validate file type and size (server-side)
2. Generate unique filename: `${cuid()}-${sanitizedOriginalName}`
3. Upload original to S3: `originals/{albumId}/{filename}`
4. Generate WebP thumbnail with Sharp: max 800px wide, quality 85
5. Upload thumbnail to S3: `thumbs/{albumId}/{filename}.webp`
6. Save both URLs to `Image` table in DB
7. Auto-populate `altText` from: album name + sequential index (e.g., "Studio S2 Wedding Photography 1")
8. Return full image record to client

```typescript
// Sharp thumbnail config
const thumbnail = await sharp(buffer)
  .resize(800, null, { withoutEnlargement: true })
  .webp({ quality: 85 })
  .toBuffer()
```

---

## SEO Rules

Every public album page must have:

```typescript
// In generateMetadata() for /portfolio/[slug]/page.tsx
export async function generateMetadata({ params }): Promise<Metadata> {
  const album = await getAlbumBySlug(params.slug)
  return {
    title: album.seoTitle || `${album.name} | Studio S2`,
    description: album.seoDesc || `View ${album.name} photography by Studio S2`,
    keywords: album.seoKeywords,
    openGraph: {
      title: album.seoTitle,
      description: album.seoDesc,
      images: [{ url: album.ogImage || album.coverImage }],
      type: 'website',
    },
    alternates: {
      canonical: `${process.env.NEXT_PUBLIC_SITE_URL}/portfolio/${album.slug}`,
    },
  }
}
```

- All images must have meaningful `alt` text — never empty `alt=""`
- Sitemap at `/sitemap.xml` — auto-generated from published albums
- JSON-LD schema on homepage: `LocalBusiness`
- JSON-LD schema on album pages: `ImageGallery`
- ISR revalidation: `revalidate = 3600` on all portfolio pages

---

## Email Rules

- Use Resend (`resend` npm package) for all transactional emails
- Email templates in `/emails/` folder (React Email components)
- Templates needed:
  - `BookingConfirmation.tsx` — sent to client on booking
  - `BookingNotification.tsx` — sent to admin on new booking
  - `BookingStatusUpdate.tsx` — sent to client on status change
- Always include plain text fallback
- From address: `bookings@studios2.in` (configure in Resend)

---

## Prisma Rules

- Run migrations via: `npx prisma migrate dev --name <description>`
- Never edit migration files manually
- Always run `npx prisma generate` after schema changes
- Seed file at `/prisma/seed.ts` — creates default admin settings row
- Use Prisma transactions for multi-table operations (e.g., delete album + its images)
- Soft deletes NOT used — hard delete with cascade configured in schema

---

## Environment Variables

Required in `.env.local` (never commit this file):

```bash
# Database
DATABASE_URL=postgresql://...

# Auth
NEXTAUTH_SECRET=
NEXTAUTH_URL=http://localhost:3000
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
ADMIN_EMAILS=support@studios2.in

# AWS S3 / Cloudflare R2
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_BUCKET_NAME=studio-s2
AWS_REGION=ap-south-1
AWS_ENDPOINT_URL=          # Only for R2

# Email
RESEND_API_KEY=

# Public
NEXT_PUBLIC_SITE_URL=http://localhost:3000
NEXT_PUBLIC_SITE_NAME=Studio S2
NEXT_PUBLIC_WHATSAPP_NUMBER=91XXXXXXXXXX
```

- All `NEXT_PUBLIC_` vars are safe to expose to client.
- Never prefix server-only secrets with `NEXT_PUBLIC_`.

---

## Code Quality Rules

- ESLint: `next/core-web-vitals` + `@typescript-eslint/recommended`
- Prettier: single quotes, 2-space indent, trailing commas, 100 char line width
- No `console.log` in production code — use structured logging util
- No hardcoded strings for UI copy — use constants file `/lib/copy.ts`
- No inline styles — Tailwind classes only (exception: dynamic values via `style` prop)
- Components under 200 lines — split if larger
- Server Components by default; add `'use client'` only when needed (event handlers, hooks, browser APIs)

---

## Build & Deploy Rules

- Build command: `next build`
- Port: `3000` (dev)
- Image optimization: Next.js `<Image>` component always — never `<img>` for content images
- Font loading: `next/font/google` with `display: 'swap'`
- Bundle analysis: `ANALYZE=true next build` (add `@next/bundle-analyzer`)
- Target deployment: Vercel (primary) or self-hosted on Ubuntu VPS with PM2

---

## Testing Conventions

- Unit tests: Vitest (for utils, validation schemas)
- Component tests: React Testing Library
- E2E: Playwright (booking flow, admin upload flow)
- Test files: co-located as `ComponentName.test.tsx`
- Run: `npm test` (unit), `npm run test:e2e` (Playwright)

---

## Things Claude Must NEVER Do

- Never use `any` type — use `unknown` and narrow properly
- Never put business logic in React components — extract to hooks or server actions
- Never call Prisma directly from client components — always via API routes or server actions
- Never store uploaded files locally — always S3/R2
- Never skip input validation on API routes
- Never use `<img>` for portfolio images — always `next/image`
- Never hardcode admin email — always read from `ADMIN_EMAILS` env
- Never commit `.env.local` or any secrets
- Never use `useEffect` for data fetching — use server components or React Query
- Never generate placeholder/lorem ipsum content in production code paths

---

## Before Every PR / Commit Checklist

- [ ] TypeScript compiles with zero errors (`npx tsc --noEmit`)
- [ ] ESLint passes (`npm run lint`)
- [ ] New API routes have zod validation
- [ ] New images use `next/image`
- [ ] New pages have `generateMetadata()` export
- [ ] No hardcoded secrets or API keys
- [ ] Prisma schema changes have migration file

---

Last updated: March 2026 | SmartWorkz Technologies India Pvt. Ltd.
