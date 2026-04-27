# Cards Against Humanity Frontend

## Context
Building a frontend for Cards Against Humanity using the dataset at `public/cards.json` (71 packs, ~1275 white cards, 282+ black cards). The game features black cards with fill-in blanks (pick count 1-2) and white response cards.

**Mode**: Card Draw & Browse (no Card Czar/gameplay, just random drawing and pack browsing)

## Aesthetic Direction: "Risograph Brutalism"
Dark, raw, deliberately imperfect aesthetic matching the game's underground zine energy. Heavy contrasts with CAH signature yellow accents. Cards look like physical objects.

## Implementation Plan

### 1. Setup & Base Styles
- **globals.css**: CSS variables for dark brutalist palette, typography system with Archivo Black (display) and Space Mono (body)
- **layout.tsx**: Update with Google Fonts (Archivo Black, Space Mono, Bitter)
- Add grain texture overlay, custom scrollbar styling

### 2. Core Card Components
Create `components/cards/`:
- **BlackCard.tsx**: Dark charcoal bg (#141414), off-white text, yellow border, displays blanks as `[1]` `[2]` slots for pick=2 cards
- **WhiteCard.tsx**: Bone/cream bg (#f2ead8), dark text, slight rotation, worn edge effect
- **CardBack.tsx**: Yellow geometric pattern with repeating "FUCK" type, CAH branding
- **CardDeck.tsx**: Stacked card visualization, draw animation

### 3. Pages
- **`/`**: Game menu with animated card backs floating, aggressive title, options: Draw Random Card, Browse Packs
- **`/draw`**: Interactive deck, click to draw single white card with satisfying animation, option to draw black card too
- **`/packs`**: Grid of 71 packs, filter by official/unofficial, click to preview cards inside

### 4. Utilities
Create `lib/cards-data.ts`:
- `loadCards()` - Load and parse cards.json
- `getRandomWhiteCard(packs?)` - Random white card from selected packs
- `getRandomBlackCard(packs?)` - Random black card from selected packs
- `getPackStats()` - Get card counts per pack

## Files to Create/Modify
- `app/globals.css` - Add CSS variables, typography, grain overlay
- `app/layout.tsx` - Add Google Fonts (Archivo Black, Space Mono, Bitter)
- `app/page.tsx` - Replace with game menu
- `app/draw/page.tsx` - NEW - Random card draw page
- `app/packs/page.tsx` - NEW - Pack browser page
- `components/cards/BlackCard.tsx` - NEW
- `components/cards/WhiteCard.tsx` - NEW
- `components/cards/CardBack.tsx` - NEW
- `components/cards/CardDeck.tsx` - NEW
- `components/ui/Button.tsx` - NEW
- `lib/cards-data.ts` - NEW - Data loading utilities

## Verification
1. Run `npm run dev` to start development server at localhost:3000
2. Home page: verify grain overlay, fonts loading, animated card backs
3. Draw page: click deck to draw white card, see flip animation
4. Draw black card: click to reveal black card with blanks displayed
5. Packs page: browse packs, filter official/unofficial, click pack to preview
6. Test responsive at 375px mobile width