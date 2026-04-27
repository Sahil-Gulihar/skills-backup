# Plan: Driver.js Onboarding Walkthroughs

## Context

New users have no guidance on how to use the platform. The platform has two major functional areas that need distinct walkthroughs:
1. **Emails** — covers campaigns, broadcasts, templates, lists, leads, and messages
2. **Leads** — covers lead management, lists, and CSV import

This uses **Driver.js** (lightweight, MIT licensed, no dependencies) as it's the most lightweight option with great UX capabilities. No onboarding library exists in the project.

## Implementation Overview

1. Install `driver.js` in `apps/web`
2. Create a tour system with a `useTour` hook and tour definitions
3. Add `data-tour` attributes to key UI elements for targeting
4. Create two tours: `email-tour` and `leads-tour`
5. Add "Take Tour" buttons on relevant pages
6. Persist tour completion state so tours don't re-appear

---

## Step 1: Install Driver.js

```bash
cd apps/web && bun add driver.js
```

---

## Step 2: Add `data-tour` attributes to targetable elements

Add `data-tour="section-name"` attributes to key elements across pages so driver.js can target them reliably.

**Files to modify:**

### `apps/web/components/dashboard/app-shell.tsx`
- Sidebar wrapper: `data-tour="sidebar"`
- "Emails" nav parent button: `data-tour="nav-emails"`
- "Leads" child nav link: `data-tour="nav-leads"`
- "Prospects" nav link: `data-tour="nav-prospects"`
- "Campaigns" child nav link: `data-tour="nav-campaigns"`
- "Broadcasts" child nav link: `data-tour="nav-broadcasts"`
- "Templates" child nav link: `data-tour="nav-templates"`
- "Lists" child nav link: `data-tour="nav-lists"`

### `apps/web/app/dashboard/page.tsx`
- "New Campaign" button: `data-tour="new-campaign-btn"`
- "New Broadcast" button: `data-tour="new-broadcast-btn"`
- Metric tiles wrapper: `data-tour="metrics-tiles"`
- Charts section: `data-tour="charts-section"`

### `apps/web/app/dashboard/campaigns/page.tsx`
- Page container: `data-tour="campaigns-page"`
- New campaign button: `data-tour="new-campaign-btn"`
- Campaign list: `data-tour="campaign-list"`
- Steps section: `data-tour="steps-section"`
- Enrollments section: `data-tour="enrollments-section"`

### `apps/web/app/dashboard/campaigns/new/page.tsx`
- Step builder: `data-tour="step-builder"`
- Subject input: `data-tour="email-subject"`
- Body editor: `data-tour="email-body"`
- "Add Step" button: `data-tour="add-step-btn"`
- "Save Campaign" button: `data-tour="save-campaign-btn"`

### `apps/web/app/dashboard/broadcasts/page.tsx`
- Page: `data-tour="broadcasts-page"`
- "New Broadcast" button: `data-tour="new-broadcast-btn"`

### `apps/web/app/dashboard/templates/page.tsx`
- "New Template" button: `data-tour="new-template-btn"`
- Template cards grid: `data-tour="templates-grid"`

### `apps/web/app/dashboard/lists/page.tsx`
- "New List" button: `data-tour="new-list-btn"`
- "Import File" button: `data-tour="import-file-btn"`
- List cards grid: `data-tour="lists-grid"`

### `apps/web/app/dashboard/leads/page.tsx`
- Search input: `data-tour="leads-search"`
- DataTable: `data-tour="leads-table"`
- Pagination: `data-tour="leads-pagination"`

### `apps/web/app/dashboard/emails/page.tsx`
- Page: `data-tour="emails-page"`
- Status filter pills: `data-tour="email-filters"`
- Search input: `data-tour="email-search"`

### `apps/web/app/dashboard/agent/page.tsx`
- Chat interface: `data-tour="agent-chat"`

---

## Step 3: Create tour types and state management

**File: `apps/web/lib/tours/types.ts`**

```ts
export type TourId = 'email-tour' | 'leads-tour';

export interface TourStep {
  element: string;          // data-tour attribute value
  title: string;
  description: string;
  position?: 'top' | 'bottom' | 'left' | 'right' | 'center';
  prevBtn?: boolean;
  nextBtn?: boolean;
}
```

**File: `apps/web/lib/tours/store.ts`**

- Uses `localStorage` to persist which tours have been completed
- `completedTours: Set<TourId>` stored as JSON in localStorage
- Provides `isTourCompleted(id)`, `markTourCompleted(id)`, `resetTour(id)`

---

## Step 4: Create tour definitions

**File: `apps/web/lib/tours/email-tour.ts`**

12 steps:
1. `sidebar` — "Welcome to Nimu!" — overview of the sidebar navigation
2. `nav-emails` — "Your Email Command Center" — expand Emails section
3. `metrics-tiles` — "Track Everything" — Sent, Opened, Bounced metrics
4. `charts-section` — "Visualize Performance" — volume and open rate charts
5. `new-campaign-btn` — "Create Your First Campaign" — sequential email sequences
6. `campaigns-page` — "Campaign Structure" — steps and enrollments
7. `new-broadcast-btn` — "One-Time Broadcasts" — send to lists immediately
8. `nav-templates` — "Email Templates" — reusable templates with versioning
9. `nav-lists` — "Organize Leads into Lists" — list management
10. `nav-leads` — "Lead Management" — all your contacts
11. `emails-page` — "Message Log" — every sent email with status
12. `nav-prospects` — "AI-Powered Prospecting" — Exa search → save prospects

**File: `apps/web/lib/tours/leads-tour.ts`**

8 steps:
1. `sidebar` — "Leads & Lists Tour" — introduction
2. `leads-search` — "Search & Filter" — real-time search across all leads
3. `leads-table` — "Lead Table" — email, name, company, title, bounce status
4. `leads-pagination` — "Pagination" — navigate large lead databases
5. `nav-lists` — "Lists" — groups of leads for campaigns
6. `new-list-btn` — "Create a List" — name + description
7. `import-file-btn` — "Import CSV" — bulk import with column mapping
8. `lists-grid` — "All Your Lists" — view and manage lists

---

## Step 5: Create the TourDriver component

**File: `apps/web/components/tour/tour-driver.tsx`**

A client component that:
- Receives a tour definition array
- Instantiates `driver.js` with proper configuration
- Has a floating "Take Tour" button (positioned bottom-right)
- Handles popover styling to match the app's design (dark mode support, rounded corners, Tailwind-styled)
- Emits `nextBtn` / `prevBtn` events to drive step progression
- Calls `markTourCompleted(id)` when the tour finishes (on completion or skip)
- Exposes a `startTour()` method

**Styling:** The driver.js popover should use the app's design tokens:
- Background: `bg-card`, border: `border-border`
- Title: `text-foreground font-semibold`
- Description: `text-muted-foreground text-sm`
- Buttons styled with Tailwind to match the app's button styles
- `data-tour` attribute selectors

---

## Step 6: Create the TourGate component

**File: `apps/web/components/tour/tour-gate.tsx`**

A wrapper component that:
- Shows "Take Tour" button on relevant pages for tours not yet completed
- Lives in the page layout or as a floating button
- On mount, checks if the relevant tour is completed — if not, shows the "Take Tour" FAB

---

## Step 7: Integrate into pages

### Dashboard page (`app/dashboard/page.tsx`)
- Import `TourGate` with `email-tour`
- Show the gate below the main content with an inline "Not sure where to start? [Take the Tour]" link

### Campaigns, Leads, Lists pages
- Add `TourGate` with appropriate tour ID
- "Take the Email Tour" on campaigns/broadcasts/templates/lists/emails pages
- "Take the Leads Tour" on leads/lists pages

### Tour trigger button component
- A small floating button on pages that haven't completed the tour
- Position: bottom-right, above any chat agent button
- Text: "Take Tour" with a graduation cap icon

---

## Step 8: Tour Driver Configuration

```ts
const driver = new Driver({
  animate: true,
  opacity: 0.75,
  padding: 8,
  allowClose: true,
  overlayClickNext: false,
  progressBar: true,
  nextBtnText: 'Next →',
  prevBtnText: '← Back',
  doneBtnText: 'Finish',
  keyboardControls: true,
  // Custom class for theming
  className: 'nimu-tour',
});
```

The CSS will be added to the global stylesheet to style `.nimu-tour` elements (popover box, buttons, progress bar).

---

## Step 9: LocalStorage key for tour state

```ts
const STORAGE_KEY = 'nimu-tours-completed';
// Value: JSON array of completed tour IDs: ['email-tour', 'leads-tour']
```

---

## Critical Files to Modify

| File | Change |
|------|--------|
| `apps/web/package.json` | Add `driver.js` dependency |
| `apps/web/app/dashboard/page.tsx` | Add data-tour attrs + TourGate |
| `apps/web/app/dashboard/campaigns/page.tsx` | Add data-tour attrs |
| `apps/web/app/dashboard/campaigns/new/page.tsx` | Add data-tour attrs |
| `apps/web/app/dashboard/broadcasts/page.tsx` | Add data-tour attrs |
| `apps/web/app/dashboard/templates/page.tsx` | Add data-tour attrs |
| `apps/web/app/dashboard/lists/page.tsx` | Add data-tour attrs |
| `apps/web/app/dashboard/leads/page.tsx` | Add data-tour attrs |
| `apps/web/app/dashboard/emails/page.tsx` | Add data-tour attrs |
| `apps/web/app/dashboard/agent/page.tsx` | Add data-tour attr |
| `apps/web/components/dashboard/app-shell.tsx` | Add data-tour attrs on nav items |
| `apps/web/lib/tours/types.ts` | New — tour types |
| `apps/web/lib/tours/store.ts` | New — localStorage state |
| `apps/web/lib/tours/email-tour.ts` | New — 12-step email tour |
| `apps/web/lib/tours/leads-tour.ts` | New — 8-step leads tour |
| `apps/web/components/tour/tour-driver.tsx` | New — driver.js wrapper |
| `apps/web/components/tour/tour-gate.tsx` | New — "Take Tour" trigger |

---

## Verification

1. Run `bun run dev:web` and navigate to the dashboard
2. Click "Take Tour" on the dashboard — verify the driver.js overlay appears
3. Navigate through all steps — verify each element is correctly highlighted
4. Complete the tour — verify localStorage is updated
5. Reload the page — verify the "Take Tour" button is gone
6. Test the Leads tour on the leads page
7. Verify the floating button doesn't overlap with the agent chat button
8. Test keyboard navigation (arrow keys, Escape to close)
9. Verify mobile responsiveness — tour should work on tablet+