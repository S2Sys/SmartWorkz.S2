# Studio S2 — Website Requirements Document

## Photography & Videography Studio — Salem, Tamil Nadu

---

## Business Profile

| Field | Details |
|-------|---------|
| Studio Name | Studio S2 |
| Website | www.studios2.in |
| Email | support@studios2.in |
| Phone | +91 9865932233 / +91 9444079796 |
| Address | 9/15, SS Complex, Koottappalli, Tiruchengode – 637214 |
| Working Hours | 09:00 AM – 09:00 PM (Daily) |

---

## Project Goal

Build a dynamic, SEO-optimized portfolio + booking website for Studio S2 with:

- Public-facing portfolio & services showcase
- Online appointment booking system
- Admin panel: gallery/album management with image upload → auto SEO tagging
- Client gallery delivery portal (clients view/download their photos)

---

## Design Direction

### Color Theme (from Deccan Experts reference — same brand family)

- Background: `#0d2b2b` (deep dark teal)
- Card surface: `rgba(255,255,255,0.05)` + `backdrop-blur`
- Accent: `#2d6b5e`
- Text: `#ffffff` / `rgba(255,255,255,0.6)`
- CTA Button: White pill style

### Fonts

- Display: Cormorant Garamond (elegant, luxury feel)
- Body: DM Sans

### Tone

Premium luxury photography studio — dark, cinematic, high-end

---

## Studio Facility (Content for About / Studio Page)

- Studio Size: 900 sq ft (45x20 ft)
- Cyclorama Walls: 4
- Backdrops: 100+
- Props & Themes: 50+
- Amenities: UPS | WiFi | AC | Dedicated Makeup Room | Private Washroom | Car Parking

---

## Equipment (Content for Equipment / Trust Section)

### Cameras

- Canon: EOS R, EOS RP, 5D Mark IV, R6 Mark II, R5, R5 Mark II
- Sony: a73, a74, Z90, FX30, NX200, NX100

### Lighting

- 2x Elinchrom FRX-400
- 2x Godox AD400Pro
- 1x Godox AD200Pro
- 2x Godox V1

---

## Services (Service Pages + Cards)

### Photography

- Traditional Photography
- Candid Photography
- Outdoor Photography
- Indoor Studio Photoshoots
- Pre-Wedding Photography
- Post-Wedding Photography

### Videography

- Traditional Videography
- Candid Videography
- Outdoor Videography
- Premium Wedding Films
- Drone Videography

### Special Technology / Add-ons

- Instant Image Sharing
- Selfie Booth
- 360-Degree Camera
- Live TV Coverage
- Event Live Streaming

### Commercial Photography

| Service | Starting Price |
|---------|---------------|
| Product Photography | from Rs.4,999 |
| Fashion Photography | from Rs.6,999 |
| Advertising Photography | from Rs.8,999 |

---

## Packages & Pricing (Pricing Page)

| Package | Starting Price | Highlights |
|---------|---------------|------------|
| Wedding Package | Rs.29,999 | Full photo + video, editing, delivery |
| Mini Event Package | Rs.19,999 | Engagements, birthdays, small gatherings |
| Newborn & Baby Photoshoot | Rs.4,999 | Studio setup, themed props |
| On-Location Photoshoot | Rs.7,999 | Outdoor, custom location |
| Basic Studio Package | Rs.500 | Per session, call for customization |
| Mini Package | Rs.4,000 | Digital images + instant sharing + frame & calendar |

### Package Inclusions

- ALL packages: Free Indoor Photoshoot
- Premium packages: Pre OR Post Outdoor Session included
- Luxury packages: BOTH Pre AND Post Outdoor Sessions included

---

## Website Pages

### Public Pages

| Page | Route | Description |
|------|-------|-------------|
| Home | `/` | Hero, stats, services overview, testimonials, CTA |
| About | `/about` | Studio story, team, equipment showcase |
| Services | `/services` | All service cards with pricing |
| Studio Tour | `/studio` | 900 sqft facility, amenities, virtual walkthrough images |
| Portfolio | `/portfolio` | Masonry gallery grid with category filters |
| Gallery Detail | `/portfolio/[slug]` | Lightbox viewer, SEO metadata, "Book Similar Session" CTA |
| Packages | `/packages` | Pricing table with inclusions |
| Book a Session | `/book` | Multi-step appointment booking form |
| Client Portal | `/client-gallery/[token]` | Password-protected client photo delivery |
| Contact | `/contact` | Form + WhatsApp + Google Map + address |

### Admin Pages

| Page | Route | Description |
|------|-------|-------------|
| Dashboard | `/admin` | Stats, recent bookings, quick actions |
| Gallery Management | `/admin/galleries` | List, create, edit, delete albums |
| Upload Images | `/admin/galleries/[id]/images` | Drag & drop upload → auto thumbnail + SEO |
| Booking Management | `/admin/bookings` | View, confirm, update booking status |
| Client Gallery Delivery | `/admin/client-galleries` | Create client delivery links with password |
| Settings | `/admin/settings` | Site info, social links, email config |

---

## Appointment Booking System

### Booking Form Steps

#### Step 1 — Service Selection

- Wedding Photography
- Wedding Videography
- Wedding Photo + Video (combo)
- Mini Event
- Newborn / Baby
- On-Location / Outdoor
- Commercial / Product
- Studio Session

#### Step 2 — Date & Time

- Calendar date picker (block unavailable dates from admin)
- Time slots: 9AM | 11AM | 1PM | 3PM | 5PM | 7PM
- Admin can enable/disable specific slots

#### Step 3 — Contact Details

- Client Name
- Phone Number
- Email
- Event Location (if outdoor/wedding)
- Expected Guest Count (for events)
- Special Requests / Notes

#### Step 4 — Confirmation

- Summary of all selections
- Estimated price range shown
- Submit → email to client + admin notification

### Booking Status Flow

`Pending` → `Confirmed` → `Shooting Done` → `Editing` → `Delivered` | `Cancelled`

---

## Gallery / Album Management (Admin)

### When Admin Uploads Images

1. Drag & drop multi-image upload (react-dropzone)
2. Auto-generate WebP thumbnail (Sharp — 800px wide)
3. Upload original + thumbnail to S3/Cloudflare R2
4. Auto-populate SEO fields:
   - Alt Text: `{Album Name} {Category} Photography by Studio S2 {index}`
   - SEO Title: `{Album Name} | Studio S2 Tiruchengode`
   - Keywords: extracted from album name + category
5. Admin can edit alt text, caption, order per image
6. Toggle album Published / Draft

### Album Fields

- Album Name
- Slug (auto from name)
- Category: `Wedding | Event | Baby | Outdoor | Commercial | Product | Fashion`
- Description
- Cover Image
- SEO Title
- SEO Description
- SEO Keywords
- OG Image (for social sharing)
- Published toggle
- Password-protect toggle (for client delivery albums)

---

## Client Gallery Delivery Portal

- Admin creates a client album → marks it "Client Delivery"
- System generates unique link: `/client-gallery/[unique-token]`
- Optional 4-digit PIN protection
- Client opens link → enters PIN → views their photos
- Download options: Single image | All as ZIP
- Admin can set expiry date on the link
- Watermark option: toggle watermark on preview images

---

## SEO Requirements

- Dynamic `<title>` and `<meta description>` per album/gallery page
- OG image auto-pulled from album cover
- JSON-LD: `LocalBusiness` on homepage, `ImageGallery` on album pages
- Sitemap: `/sitemap.xml` — auto-generated from published albums
- All images: meaningful alt text (never empty)
- ISR revalidation: every 1 hour on portfolio pages
- Schema: Address, Phone, Opening Hours in LocalBusiness JSON-LD
- Canonical URLs on all pages

---

## Email Notifications

| Trigger | Recipient | Template |
|---------|-----------|----------|
| New booking submitted | Client + Admin | Booking confirmation with details |
| Booking confirmed by admin | Client | "Your session is confirmed" |
| Status update | Client | Status change notification |
| Client gallery ready | Client | Gallery delivery link + PIN |

- Email Provider: Resend (React Email templates)
- From: bookings@studios2.in

---

## Database Schema (Key Models)

```prisma
model Album {
  id               String    @id @default(cuid())
  name             String
  slug             String    @unique
  category         String
  description      String?
  coverImage       String?
  published        Boolean   @default(false)
  isClientDelivery Boolean   @default(false)
  clientPin        String?
  linkToken        String?   @unique
  linkExpiry       DateTime?
  watermark        Boolean   @default(false)
  seoTitle         String?
  seoDesc          String?
  seoKeywords      String?
  ogImage          String?
  images           Image[]
  createdAt        DateTime  @default(now())
  updatedAt        DateTime  @updatedAt
}

model Image {
  id        String   @id @default(cuid())
  albumId   String
  album     Album    @relation(fields: [albumId], references: [id], onDelete: Cascade)
  url       String
  thumbUrl  String?
  altText   String?
  caption   String?
  keywords  String?
  order     Int      @default(0)
  createdAt DateTime @default(now())
}

model Booking {
  id             String   @id @default(cuid())
  clientName     String
  email          String
  phone          String
  service        String
  eventDate      DateTime
  timeSlot       String
  eventLocation  String?
  guestCount     Int?
  notes          String?
  estimatedPrice String?
  status         String   @default("pending")
  adminNotes     String?
  createdAt      DateTime @default(now())
  updatedAt      DateTime @updatedAt
}

model BlockedDate {
  id     String   @id @default(cuid())
  date   DateTime @unique
  reason String?
}

model SiteSetting {
  id          String @id @default("singleton")
  siteName    String @default("Studio S2")
  tagline     String?
  phone1      String?
  phone2      String?
  whatsapp    String?
  email       String?
  address     String?
  instagram   String?
  youtube     String?
  facebook    String?
  adminEmails String?
}
```

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Next.js 14 (App Router) + TypeScript |
| Styling | Tailwind CSS + Framer Motion |
| Auth | NextAuth.js (Google OAuth) |
| Database | PostgreSQL + Prisma ORM |
| File Storage | AWS S3 or Cloudflare R2 |
| Image Processing | Sharp (WebP thumbnail generation) |
| Email | Resend + React Email |
| Validation | Zod |
| Deployment | Vercel |

---

## Mobile Requirements

- Fully responsive (mobile-first)
- Sticky WhatsApp chat button on all pages
- Touch-friendly lightbox with swipe navigation
- Bottom nav bar on mobile for: Home | Portfolio | Book | Contact

---

## Build Order

1. Setup: Next.js 14 + Prisma + Tailwind + NextAuth + S3
2. DB schema + seed (default site settings)
3. Admin: Gallery CRUD + image upload pipeline
4. Public: Home + Portfolio pages (SSG/ISR)
5. Booking form + admin booking management
6. Client gallery delivery portal
7. SEO layer: metadata + sitemap + JSON-LD
8. Email notifications
9. Mobile polish + WhatsApp button
10. Performance audit + deploy

---

## ENV Variables

```bash
DATABASE_URL=
NEXTAUTH_SECRET=
NEXTAUTH_URL=https://studios2.in
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
ADMIN_EMAILS=support@studios2.in
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_BUCKET_NAME=studio-s2
AWS_REGION=ap-south-1
RESEND_API_KEY=
NEXT_PUBLIC_SITE_URL=https://studios2.in
NEXT_PUBLIC_SITE_NAME=Studio S2
NEXT_PUBLIC_WHATSAPP_NUMBER=919865932233
```

---

Studio S2 | Tiruchengode, Salem District, Tamil Nadu
Built by SmartWorkz Technologies India Pvt. Ltd.
