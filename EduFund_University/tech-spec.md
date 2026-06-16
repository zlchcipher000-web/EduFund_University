# EduFund University Portal — Technical Specification

## Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| react | ^19.0.0 | UI framework |
| react-dom | ^19.0.0 | DOM renderer |
| react-router-dom | ^7.0.0 | Client-side routing with 16 routes |
| recharts | ^2.15.0 | Charts (line, bar, area, pie, composed) |
| lucide-react | ^0.460.0 | Icons (40+ icons across sidebar, tables, cards) |
| date-fns | ^4.0.0 | Date formatting and manipulation |
| tailwindcss | ^4.0.0 | Utility-first CSS |
| @tailwindcss/vite | ^4.0.0 | Tailwind Vite integration |
| typescript | ^5.7.0 | Type safety |
| @types/react | ^19.0.0 | React type definitions |
| @types/react-dom | ^19.0.0 | ReactDOM type definitions |
| vite | ^6.0.0 | Build tool |
| @vitejs/plugin-react | ^4.0.0 | React Vite plugin |

**No shadcn/ui or Radix — all components are custom-built.** The design is a data-dense admin dashboard with a highly specific visual language (custom sidebar, stat cards, data tables, badges, form inputs). Using shadcn would require overriding nearly every default style. Custom components are simpler and yield tighter control over the dense, Philippine-peso-centric interface.

**No external state management library.** This is a read-heavy admin dashboard where all data is local/mock. React hooks (useState, useContext) are sufficient for the limited interactive state (tab selection, filter values, modal open/close, form inputs).

---

## Component Inventory

### Layout (shared across all routes)

| Component | Source | Notes |
|-----------|--------|-------|
| Sidebar | Custom | Fixed 260px, two-zone layout (white top + navy bottom), 11 nav items with active/hover states, collapsible on tablet/mobile |
| TopHeader | Custom | 64px fixed bar with page title, breadcrumb, date, notification/settings icons |
| AppLayout | Custom | Wraps Sidebar + TopHeader + main content area with page transition wrapper |
| PageTransition | Custom | Fade transition (exit 100ms, enter 200ms) on route change |

### Reusable Components (used across multiple pages)

| Component | Source | Used By |
|-----------|--------|---------|
| StatCard | Custom | Dashboard, TuitionMonitoring, Earnings, Sessions, Analytics — 4 color variants |
| DataTable | Custom | StudentManagement, TutorManagement, TuitionMonitoring, PayoutRequests, PaymentHistory, Sessions, AuditLogs — sortable columns, pagination |
| StatusBadge | Custom | All table pages — 13 variants (Active, Paid, Verified, Pending, Partial, Overdue, etc.) |
| TabNav | Custom | StudentManagement, TuitionMonitoring, Settings, Requests, Sessions — horizontal tabs with active indicator |
| FilterBar | Custom | All table pages — search input + dropdown filters + filter button |
| Pagination | Custom | All DataTable instances — page numbers + prev/next + record count |
| Modal | Custom | RecordPayment, AdjustBalance, ReviewPayout, ApproveRequest, MessageParent, EditStudent, EditProfile — overlay + dialog + actions |
| Toast | Custom | All action confirmations — slides from top-right, auto-dismiss 4s |
| Breadcrumb | Custom | All detail pages — trail with separators |
| EmptyState | Custom | All tables when no data — icon + message + action button |
| Avatar | Custom | Sidebar user, table rows, profile cards, request cards — 4 sizes (sm/md/lg/xl) with initials fallback |
| Skeleton | Custom | Loading states for stat cards, table rows, chart placeholders — shimmer animation via CSS |
| FormInput | Custom | AddStudent, RecordPayment, AdjustBalance, Settings forms — text, email, password, select, textarea, number |
| ActionButton | Custom | All pages — Primary, Secondary, Danger, Text, Icon variants |

### Page Sections (page-specific, composed from reusable components)

| Component | Page | Notes |
|-----------|------|-------|
| DashboardStatsRow | Dashboard | 4 StatCards in grid |
| PendingRequestsList | Dashboard | 4 request cards with avatars and status |
| MonthlyOverviewChart | Dashboard | ComposedChart (bars + 2 lines) |
| TopTutorsList | Dashboard | Ranked list with avatars and earnings |
| MostRequestedSubjects | Dashboard | Horizontal bar chart |
| RecentActivityTimeline | Dashboard | Vertical timeline with colored dots |
| StudentTable | StudentManagement | DataTable with 8 columns, action dropdowns |
| AddStudentForm | AddStudent | Two-column form with validation |
| AboutStudentAccounts | AddStudent | Info panel with feature list |
| StudentProfileCard | StudentProfile | Avatar, status, contact details |
| EarningsSummaryCards | StudentProfile | 3 stat cards + pending alert banner |
| EarningsTrendChart | StudentProfile | Line chart |
| PayoutInfoCard | StudentProfile | Bank details display |
| TuitionOverviewCards | StudentTuitionDetail | 2x2 mini stat grid |
| PaymentProgressDonut | StudentTuitionDetail | PieChart with percentage center |
| TuitionBreakdownTable | StudentTuitionDetail | Fee component table with totals |
| QuickActionsPanel | StudentTuitionDetail | 4 action buttons opening modals |
| RecordPaymentModal | StudentTuitionDetail | Form: fee type, amount, method, OR#, date, notes |
| AdjustBalanceModal | StudentTuitionDetail | Form: adjustment type, amount, reason, notes |
| TuitionOverviewTab | TuitionMonitoring | 5 stat cards + collection trend + balance by year + top programs + payment status donut + overdue list |
| StudentBalancesTab | TuitionMonitoring | FilterBar + DataTable with 7 columns |
| PaymentHistoryTab | TuitionMonitoring | FilterBar + DataTable with 8 columns |
| ReportsTab | TuitionMonitoring | Reuses all overview visualizations |
| RequestCards | Requests | Card layout (70/30 split) with approve/decline/message actions |
| RequestDetailView | RequestDetail | Two-column: details grid + sticky actions panel |
| SessionTable | Sessions | DataTable with ongoing/completed status + SessionOverview donut card |
| EarningsChart | Earnings | AreaChart (weekly) + TopEarners table |
| AnalyticsChartGrid | Analytics | 5 summary stats + 4 charts (requests vs sessions, tutor performance, subject demand, earnings trend) |
| NotificationList | Notifications | Timeline cards with colored indicators, read/unread toggle |
| UniversityProfileCard | UniversityProfile | Two-column: seal/identity + detail fields |
| SettingsNav | Settings | Left sub-navigation (7 items) |
| AccountSettingsForm | Settings | Two-column profile form |
| NotificationToggles | Settings | Toggle switch list (7 items) |
| SecuritySettings | Settings | Password change + 2FA + active sessions |
| AuditLogTable | Settings | DataTable with timestamp, user, action, details, IP |
| ReviewPayoutModal | PayoutRequests | Modal with student info, payout details, approve/decline |
| ReceiptModal | PayoutRequests | Printable payment receipt view |

### Hooks

| Hook | Purpose |
|------|---------|
| usePageTransition | Coordinates fade enter/exit on route changes |
| useCountUp | Animates stat values from 0 to target on mount |
| useDebounce | 300ms debounce for search inputs across all filter bars |
| useLocalStorage | Persists settings (theme preferences not in scope, but notification toggles) |

---

## Animation Implementation

| Animation | Library | Implementation Approach | Complexity |
|-----------|---------|------------------------|------------|
| Page transition fade | CSS + React Router | Framer Motion not needed. CSS keyframes: exit opacity 1→0 (100ms), enter opacity 0→1 (200ms, 50ms delay). Wrap outlet content in a div with animation classes toggled on route change. | Low |
| Stat card count-up | Custom hook (useCountUp) | requestAnimationFrame loop, easeOutQuart easing, 800ms duration. Triggered on intersection or mount. | Low |
| Skeleton shimmer | CSS | Linear gradient sweep (left to right) via `background-position` animation on placeholder blocks. Pure CSS, no library. | Low |
| Toast slide-in | CSS | `translateX(100%) → translateX(0)` with opacity fade, 300ms ease-out. Auto-dismiss triggers reverse animation before removal. | Low |
| Modal open/close | CSS | Opacity fade + subtle scale (`scale(0.95) → scale(1)`), 200ms. Backdrop opacity 0→0.5. | Low |
| Dropdown menus | CSS | Opacity + `translateY(-4px) → translateY(0)`, 150ms. | Low |
| Toggle switch | CSS | Track background color transition 200ms, circle `translateX` transition 200ms. | Low |
| Notification slide-in | CSS | New items at top: `translateY(-20px) → translateY(0)` + opacity, 250ms. | Low |
| Chart hover tooltips | Recharts | Built-in Recharts Tooltip component with custom styling (white bg, shadow-lg, rounded). | Low |
| Sidebar nav hover/active | CSS | Background color transition 150ms, optional left border slide via `transform` or width transition. | Low |

**No animation library required.** All animations are simple CSS transitions and keyframes. The dashboard is data-dense and functional — animations are subtle and decorative (fade, slide, shimmer) rather than theatrical. Framer Motion or GSAP would add unnecessary bundle weight for transitions that CSS handles natively.

---

## State & Logic Plan

### Mock Data Architecture

All data is local mock data stored in a single `data.ts` file. No API calls. The data structure:

- `students[]` — 42 student records (7 displayed per page) with nested earnings, payouts, sessions, tuition arrays
- `tutors[]` — 42 tutor records with subject specializations and hourly rates
- `requests[]` — 20+ request records with full details
- `sessions[]` — 116 session records with status
- `payments[]` — 342 payment history records
- `notifications[]` — 5+ notification records with read state
- `university` — single university profile object
- `adminUser` — current user settings object

Each student object contains normalized references or embedded arrays for their tuition, earnings, payouts, and sessions. This avoids complex cross-entity lookups in a mock-data context.

### Route-Tab Synchronization

Student Management and Tuition Monitoring use tabs that correspond to sub-routes or query parameters. The active tab must sync with the URL:

- **StudentManagement**: `/student-management` (list) vs `/student-management/new` (add form) vs `/student-management/payouts` (payouts). TabNav reads current route to set active tab. Clicking a tab navigates to its route.
- **TuitionMonitoring**: Uses query param `?tab=overview|balances|history|reports`. TabNav reads `location.search` on mount. Clicking a tab updates the query param via `navigate()`.

### Form Validation Strategy

All forms use controlled inputs with inline validation on submit (not real-time, to match the design's clean aesthetic):

- **AddStudent**: Required fields, email regex, phone format, password match, minimum 8 chars
- **RecordPayment**: Required amount > 0, OR number format
- **AdjustBalance**: Required amount > 0 (unless "Waive" selected), reason selection
- **Settings forms**: Required fields, email validation

Validation errors render as red-bordered inputs with Caption error text below. Form state is local useState — no form library needed for ~6 simple forms.

### Notification State

Notifications have a `read: boolean` flag. The sidebar notification badge count derives from unread notifications. "Mark All as Read" sets all flags to true. Dismiss removes from the array. This state lives in a React context (NotificationContext) so the sidebar badge updates reactively.

### Filter/Search Logic

All table pages share the same filter pattern:
- Search input: 300ms debounce via `useDebounce`, filters across name/ID/course fields
- Dropdown filters: exact match on enum fields (course, year, status)
- Combined filters are AND-based (search AND course AND year AND status)
- Filter state is local to each page component
- "Filter" button applies current selections (redundant for dropdowns but consistent with search)

---

## Other Key Decisions

### Routing Strategy

React Router v7 with `BrowserRouter`. Route definitions are declarative in `App.tsx`. The sidebar uses `<NavLink>` for active state detection. All routes render inside `AppLayout` which provides the persistent sidebar and header. Detail pages (`/student-management/:id`, `/tuition-monitoring/:id`, `/requests/:id`) are separate route definitions that render full-page views (not modals).

### Chart Strategy

Recharts handles all 8+ chart instances across the dashboard. Charts are wrapped in `ResponsiveContainer` for automatic resizing. Custom tooltip components match the design's white-card style. No additional charting library needed — Recharts covers all required types (LineChart, BarChart, AreaChart, PieChart, ComposedChart).

### Currency Handling

All monetary values use Philippine Peso (₱). A utility function `formatPeso(amount: number)` formats with comma separators and ₱ prefix. This is used consistently across stat cards, tables, charts, and modals.

### Responsive Breakpoints

- Desktop (1280px+): Full sidebar 260px, all columns visible
- Tablet (768px-1279px): Icon-only sidebar 64px, horizontal table scroll
- Mobile (<768px): Hidden sidebar (hamburger drawer), single column, tables become horizontally scrollable cards

Breakpoints use Tailwind's default: `md:` (768px), `lg:` (1024px), `xl:` (1280px).
