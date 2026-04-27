# Admin Inventory Management System

## Context
The admin panel needs an inventory management feature for tracking traffic-related equipment (vests, barricades, traffic lights, etc.). Admins can check items in/out with quantity tracking and view daily logs. User requested placeholder images with URLs stored in DB.

## Requirements
- **Checkout flow**: Simple — select item → enter quantity → confirm
- **Tracking**: Quantity count only (no individual serial numbers)
- **Images**: URL field in database, placeholder shown if empty

---

## Implementation Plan

### 1. Database Schema (`db/schema.ts`)

**New `inventory` table:**
```typescript
export const inventory = pgTable("inventory", {
  id: serial("id").primaryKey(),
  name: text("name").notNull(),
  description: text("description"),
  category: text("category").notNull(), // "vests", "barricades", "lights", "other"
  imageUrl: text("image_url"), // URL to image, null = placeholder
  quantity: integer("quantity").notNull().default(0),
  createdAt: timestamp("created_at").defaultNow().notNull(),
});
```

**New `inventory_log` table:**
```typescript
export const inventoryLog = pgTable("inventory_log", {
  id: serial("id").primaryKey(),
  inventoryId: integer("inventory_id").notNull().references(() => inventory.id, { onDelete: "cascade" }),
  action: text("action").notNull(), // "check_in" | "check_out"
  quantity: integer("quantity").notNull(),
  adminId: integer("admin_id").references(() => user.id, { onDelete: "set null" }),
  notes: text("notes"),
  date: text("date").notNull(), // YYYY-MM-DD
  createdAt: timestamp("created_at").defaultNow().notNull(),
});
```

### 2. API Routes

| Route | Methods | Purpose |
|-------|---------|---------|
| `/api/inventory` | GET, POST | List all items / Create new item |
| `/api/inventory/[id]` | GET, PUT, DELETE | Get item, Update item, Delete item |
| `/api/inventory/log` | GET, POST | Get logs (with date filter) / Create log entry (check in/out) |

**Key patterns from existing codebase:**
- Auth check via `getCurrentUser()` on every route
- Role check: `if (currentUser.role !== "admin")` restricts to admin only
- Use `eq()`, `desc()`, `and()` from drizzle-orm
- Return `NextResponse.json()` with appropriate status codes

### 3. Admin UI (`app/admin/page.tsx`)

**New "inventory" tab** alongside existing tabs (dashboard, attendance, users)

**Inventory Tab Layout:**
1. **Header row**: "Inventory" title + "Add Item" button (top right)
2. **Stats row**: 4 cards — Total Items, Total Stock, Low Stock Alerts, Today's Transactions
3. **Category filter tabs**: All | Vests | Barricades | Lights | Other
4. **Items grid**: Card per item showing:
   - Placeholder image or actual image
   - Item name, category badge, quantity
   - "Check Out" / "Check In" buttons
5. **Recent Activity table**: Date | Item | Action | Qty | Admin

**Modals:**
1. **Add/Edit Item Modal**: Name, Description, Category (Select), Image URL, Initial Quantity
2. **Check In/Out Modal**: Item name (readonly), Action (check_in/check_out radio), Quantity (number input), Date (defaults today), Notes (optional)

### 4. Seed Data (`seed.ts`)

Add sample inventory items:
- Traffic Vest (Quantity: 50)
- Barricade (Quantity: 30)
- Traffic Light (Quantity: 10)
- Safety Cone (Quantity: 100)
- Others with placeholder images

---

## Critical Files

| File | Action |
|------|--------|
| `db/schema.ts` | Add `inventory` and `inventoryLog` tables |
| `app/api/inventory/route.ts` | Create new API route |
| `app/api/inventory/[id]/route.ts` | Create new API route |
| `app/api/inventory/log/route.ts` | Create new API route |
| `app/admin/page.tsx` | Add inventory tab and UI |
| `seed.ts` | Add sample inventory items |
| `drizzle.config.ts` | May need migration |

---

## Verification

1. Run `bun run db:generate` to generate migration
2. Run `bun run db:migrate` to apply migration
3. Run `bun run seed` to seed sample inventory
4. Start dev server `bun dev`
5. Login as admin, navigate to Inventory tab
6. Test: Add item, Check Out item, Check In item, view logs
7. Verify build passes: `bun run build`
