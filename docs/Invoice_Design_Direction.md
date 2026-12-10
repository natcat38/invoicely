# Invoicely — Design Direction (Phase 2 UI)

The product has two visual layers with different jobs:

1. **The app** — a modern SaaS workspace where the business builds and manages
   invoices. Sidebar navigation, panels, stat cards. Familiar, efficient.
2. **The document** — the invoice as the client sees it: a paper-and-ink
   artifact rendered inside the app as a live preview, and later exportable.
   All "invoice personality" (serif number, ledger rules, status stamp) lives
   here, never in the app chrome.

The contrast is the signature: quiet SaaS chrome framing a crafted paper
document. The document looks the same wherever it appears.

Colour and type tokens for both layers live in `web/src/index.css`.

## App layer

- Layout: fixed dark sidebar (Dashboard, Invoices, Clients, Team, Settings),
  content area with breadcrumb + page header + actions right-aligned.
  Below `md` (phones) the sidebar becomes a 56px sticky top bar (wordmark,
  current section, menu button); the menu opens the same brand, nav, user and
  Sign out in a sheet.
- Components lean on shadcn/ui patterns (cards, badges, tables, dialogs).

## Document layer

- Ruled ledger table: horizontal rules only; text left, numbers right.
  On a narrow paper (under 32rem wide: a phone, or the builder's half-width
  preview on a laptop) each line stacks instead: description, then
  `qty × unit price` and the amount on one row. Same rules, same figures.
- Totals block: subtotal → GST 9% → total SGD → payments → balance due.
- **The stamp**: rotated −3°, letterspaced mono, red OVERDUE / green PAID on
  the document only; DRAFT and SENT are quiet outline badges in the app chrome.

## States & motion

- Empty states invite action ("No invoices yet. Create your first one.").
- Errors surface Problem Details text where user-appropriate.
- One motion moment: the stamp presses onto the document when an invoice
  becomes PAID (scale 1.15→1, ease-out); `prefers-reduced-motion` disables it.
  No scroll animations. Loading is a plain "Loading…" line, except tables:
  invoice list, dashboard, clients and team show skeleton rows (a still bar,
  pulsing only without `prefers-reduced-motion`, no shimmer). After a second
  the wait says "Still loading…".

## Quality floor

Visible keyboard focus, labelled forms, contrast ≥ 4.5:1, responsive to 375px
(the page never scrolls horizontally). Every list (invoices, the dashboard
queue, clients, team) is cards below `lg` and a table from `lg`, where the
table scrolls inside its container (below `lg` the sidebar would hide table
columns, row actions included). Invoice cards show number and status, client,
total and due date; client cards show name, contact, email and phone, and the
row actions; team cards show name and status, email, role, invoice count and
last active, and the row action. Touch targets are 44px on phones (inputs,
buttons, tabs, selects) and unchanged from `md`; the first tab stop on every
page is a "Skip to content" link.
