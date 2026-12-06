# Room Listing Page V2 — AI design spec (offline)

Use this file **together with** the PNG reference and the Jira story (**STAY-4**). It replaces Figma MCP for participants who cannot connect to Figma.

| Asset | Path or URL |
|-------|-------------|
| **Figma source** | https://www.figma.com/design/QEND7IKaT9pOi9xg4oqPcv/StayView-%E2%80%93-Workshop — frame **Room Listing Page V2** |
| **Figma node** | `1:2` (page canvas child frame; width **1440** × height **1200** px) |
| **PNG (bundled)** | `docs/workshop-assets/Room-Listing-Page-V2-figma.png` |
| **Requirements** | Jira **STAY-4** (acceptance criteria override this doc if they conflict) |
| **Workshop flag** | `room-listing-v2` / `NEXT_PUBLIC_FF_ROOM_LISTING_V2` |

**Provenance:** Layer names and dimensions extracted from Figma MCP `get_metadata` on node `1:2` (StayView – Workshop file). Generated for AI-assisted implementation without live Figma access.

---

## How to prompt an AI assistant

1. Attach **`Room-Listing-Page-V2-figma.png`** (or your own export of frame `1:2`).
2. Attach **this markdown file** and the **Jira story** (PDF or pasted ACs).
3. Say: *“Implement `/rooms` V2 per Jira ACs. Use the PNG for layout and this spec for element types, sizes, and states. StayView repo: extend existing components; gate behind `room-listing-v2`.”*

---

## Element type legend

| Type | Meaning for implementation |
|------|---------------------------|
| **link** | `<Link>` or `<a>` — navigates to another route |
| **button** | `<button type="button">` — action on current page (toggle, waitlist) |
| **select** | `<select>` or custom combobox — single choice filter |
| **chip** | Toggle **button** with `aria-pressed` — multi-select amenity filter |
| **image** | Hero / illustrative media (in app: `room.images` or placeholder) |
| **text** | Static copy; not clickable |
| **badge** | Non-interactive label overlay on hero |
| **decorative** | Icons in card row; no separate click in design |

---

## Page regions (top → bottom)

### 1. Global header — `Header` (1440 × 88)

| Figma layer | Role | Impl. type | Notes |
|-------------|------|------------|--------|
| StayView wordmark | Brand home | **link** → `/` | Workshop may keep existing app `Header` |
| Nav Stays, Experiences, Offers, Help | Primary nav | **link** | Figma chrome; **out of scope** unless story says otherwise |
| Account avatar + “My account” | User menu | **link** or button | Decorative in demo |

**Workshop default:** Do **not** redesign global header unless Jira expands scope.

---

### 2. Page hero copy

| Figma layer | Approx. role | Impl. type | Example copy (from design) |
|-------------|--------------|------------|---------------------------|
| Eyebrow | Kicker | **text** | e.g. “STAY A LITTLE LONGER” (small caps, accent) |
| Page title | H1 | **text** | “Our Rooms & Suites” |
| Page subtitle | Lead | **text** | e.g. “Find your perfect room for a memorable stay.” |
| Intro note | Right-aligned tagline | **text** | e.g. “Thoughtfully designed spaces, made for unwinding.” |

---

### 3. Filter row — four fields (each **276 × 62** px)

| Field | Label (Figma) | Impl. type | Behavior |
|-------|---------------|------------|----------|
| Filter Category | Category | **select** | Filters listing by room category |
| Filter Bed Type | Bed Type | **select** | Filters by bed type |
| Filter Price | Price | **select** | Price bucket |
| Filter Guests | Guests | **select** | Min guests |

Each field shows a **label** (small), **current value** (e.g. “All categories”), and **chevron** (dropdown affordance).

**Figma layout:** Four separate boxes in one row (not one large bordered card). App may wrap in a card; visual parity is secondary to AC-3 chip behavior.

---

### 4. Amenities filter — chips (height **38** px, rounded pills)

| Figma layer | Label | Impl. type | Behavior |
|-------------|-------|------------|----------|
| Amenities heading | Section title | **text** | e.g. “Refine by amenities” / “Amenities” |
| Amenities helper | Hint | **text** | e.g. “Select all that apply” |
| Amenity chip * | See list below | **chip** (toggle **button**) | Multi-select; **AND** filter semantics in StayView |

**Chip labels (in order on frame):**

WiFi · Pool · Spa · Gym · Ocean View · Balcony · Pet Friendly · Restaurant · Room Service · Kitchen

**States:**

| State | Visual (design intent) |
|-------|-------------------------|
| **Inactive** | White fill, neutral border, dark text |
| **Active** | Light accent fill, accent border (design uses teal/blue; StayView uses **brand** tokens) |

**Analytics (STAY-4 AC-7):** `room_listing_amenity_filter_click` on toggle.

---

### 5. Results section

| Figma layer | Impl. type | Example copy |
|-------------|------------|--------------|
| Section divider | decorative | 1px rule |
| Results title | **text** (H2) | e.g. “Rooms that feel like yours” |
| Room count | **text** | e.g. “12 stays” (right-aligned) |

---

### 6. Room card grid

| Property | Figma value |
|----------|-------------|
| Columns (desktop) | **3** |
| Card size | **384 × 460** px |
| Horizontal gap | **~26** px (118 → 528 → 938) |
| Content width | **1204** px (inner) |

**Card instances on frame:**

1. **Room Card – Ocean View Deluxe** — available  
2. **Room Card – Garden Suite** — **sold out**  
3. **Room Card – Private Pool Villa** — available  

---

## Room card component spec

### Shared structure (all cards)

```
┌─────────────────────────────────────┐  384px wide
│ HERO (image/artwork)        216px   │  ← 16:9 (384:216)
│  [category badge]    [loyalty?]     │
│  ─── title band: name + price ───   │
├─────────────────────────────────────┤
│ ★★★★★  rating  (review count)      │
│ [icon][icon][icon][icon][icon]      │  max 5 amenity tiles 34×30
│ ─────────────────────────────────── │
│ sq ft · bed type · guest count      │
│ Card action link                    │
└─────────────────────────────────────┘
```

| Zone | Figma layers | Impl. type | Size / notes |
|------|--------------|------------|--------------|
| Hero artwork | `Editable hero artwork – *` | **image** (16:9) | 384 × **216** |
| Category badge | Category badge + label | **badge** | Top-left **16,16**; uppercase category |
| Loyalty badge | Loyalty badge + label | **badge** | Top-right; e.g. “Earn ~2,890 pts” — **available only** |
| Title band | Hero title band | overlay | Height **62**; name left, **price/night** right |
| Star rating | Star rating, Rating, Review count | **text** + stars | Show stars + numeric rating + count |
| Amenity tiles 0–4 | Amenity tile + icon | **decorative** | **34 × 30** each; **max 5** (AC-2) |
| Detail divider | Card detail divider | decorative | Full width inside padding |
| Spec row | Room size, Bed type, Guest count | **text** | Three columns |
| Footer CTA | Card action | **link** | “View room details →” |

---

### Variant A — Available room (e.g. Ocean View Deluxe, Private Pool Villa)

| Element | Interaction | Copy pattern |
|---------|-------------|--------------|
| Hero | **image** | Illustration or photo |
| Loyalty badge | Hover → analytics | `Earn ~{points} pts` where points = price × 10 (AC-4) |
| Title band | **text** on image | Room name + `$…/night` |
| Card action | **link** | `View room details →` → room detail route |

**Analytics:** `room_listing_room_card_click`, `room_listing_loyalty_badge_hover`.

---

### Variant B — Sold out (e.g. Garden Suite)

| Element | Interaction | Notes |
|---------|-------------|--------|
| Hero | **image** + **Sold out veil** | Full hero **384 × 216** veil |
| Loyalty badge | **absent** | No earn badge when unavailable |
| Center overlay | **text** | “Sold Out” (bold, centered) |
| Waitlist | **button** | “Join Waitlist” ~**120 × 36** pill/ghost |
| Card | Reduced emphasis | Whole card muted (~50–60% opacity in design) |
| Card action | **link** | “Get notified when available” (not “View room details”) |

**Analytics:** `room_listing_waitlist_click`.

**Hero title band:** Available cards show name + price on dark band; sold-out card emphasizes veil + waitlist **on hero** (body may still show rating/icons in Figma—match AC-5 in Jira).

---

## Help panel (bottom)

| Figma layer | Impl. type | Content |
|-------------|------------|---------|
| Help panel | container | Full-width bar ~**1204 × 66** |
| Help icon | decorative | “i” in circle |
| Help message | **text** | “Need a hand choosing? Our stay specialists are here to help.” |
| Help link | **link** | “Talk to our team →” |

**Workshop note:** Optional on `/rooms`; not always implemented in StayView repo.

---

## Interaction summary table

| UI control | HTML role | User action | Listing effect |
|------------|-----------|-------------|----------------|
| Category / Bed / Price / Guests | select | Change option | Filter rooms |
| Amenity chip | button `aria-pressed` | Click toggle | Add/remove amenity filter (AND) |
| Room card body link | link | Click | Go to `/rooms/[slug]` |
| Join Waitlist | button | Click | Waitlist intent (no navigation) |
| Loyalty badge | span (hover) | Hover | Analytics only |
| Nav / Help links | link | Click | Out of listing scope |

---

## Typography & color (design intent)

Figma workshop frame uses **navy headings**, **gray body**, **teal/cyan accents** on chips and links, **gold/orange loyalty** badges. StayView code uses **Georgia** headings and **brand** (copper) Tailwind tokens—**match structure and behavior first**; exact hex is secondary unless visual AC requires pixel parity.

| Token role | Figma (approx.) | StayView (reference) |
|------------|-----------------|----------------------|
| Primary accent | Teal links/chips active | `brand-500` / `brand-700` |
| Hero title band | Dark navy bar / gradient | `neutral-900` gradient |
| Loyalty | Orange pill | `amber-500` or brand gold |
| Page background | White / light gray | `bg-white`, `neutral-*` |

---

## Responsive behavior (inferred)

| Breakpoint | Layout |
|------------|--------|
| Desktop **1440** | 3-column card grid; 4 filter fields in one row |
| Tablet | 2 columns typical; chips wrap |
| Mobile | 1 column; filters stack |

Figma frame is **desktop-first**; implement with `md:` / `lg:` grid patterns in Tailwind.

---

## Mapping to StayView codebase (hint for AI)

| Design area | Likely files |
|-------------|--------------|
| Page + flag | `app/rooms/page.tsx`, `lib/feature-flags.ts` |
| V2 card | `components/RoomCardV2.tsx`, `components/AmenityIcon.tsx` |
| Filters | `components/FilterBar.tsx` (`showAmenityFilter`) |
| Loyalty math | `lib/loyalty.ts` |
| V1 fallback | `components/RoomCard.tsx` (unchanged) |

---

## Checklist for visual validation (PNG vs build)

- [ ] Hero aspect ~**16:9** (384:216)  
- [ ] Category + loyalty badges on available heroes only  
- [ ] Title + price on bottom hero band  
- [ ] ≤ **5** amenity icons on card  
- [ ] Amenity **chips** on filter bar when V2 enabled  
- [ ] Sold-out: veil, **Join Waitlist**, muted card, alternate footer link  
- [ ] No loyalty badge on sold-out hero  

---

## Files to distribute (no-MCP kit)

1. `figma-room-listing-v2-ai-spec.md` (this file)  
2. `workshop-assets/Room-Listing-Page-V2-figma.png`  
3. Jira STAY-4 export (PDF or text)  
4. `workshop-config.json` (issue key + flag key only)

*Last updated from Figma file `QEND7IKaT9pOi9xg4oqPcv`, node `1:2`.*