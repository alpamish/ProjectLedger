# YakLedger — Complete Project Blueprint

> **Construction Financial Operations & Workforce Management SaaS for Afghan Contracting Businesses**  
> *Version 4.0 — Professional Financial Management Platform*

---

## Table of Contents

1. [Product Overview](#1-product-overview)
2. [Technology Stack](#2-technology-stack)
3. [Database Schema](#3-database-schema-prisma--21-models)
4. [API Architecture](#4-api-architecture-78-routes)
5. [Frontend Architecture](#5-frontend-architecture)
6. [Auth & Permissions](#6-auth--permissions)
7. [Key Business Logic](#7-key-business-logic)
8. [Type System](#8-type-system)
9. [Regionalization](#9-regionalization-shamsi--dari)
10. [Seed Data](#10-seed-data-permissions)
11. [Deployment](#11-deployment)
12. [File Tree](#12-file-tree-all-source-files)
13. [Development Workflow](#13-development-workflow)
14. [Testing Strategy](#14-testing-strategy)
15. [Error Handling](#15-error-handling-patterns)
16. [Performance Optimization](#16-performance-optimization)
17. [Security Considerations](#17-security-considerations)
18. [SaaS Migration Path](#18-saas-migration-path)
19. [Future Roadmap](#19-future-roadmap)
20. [Troubleshooting](#20-troubleshooting)
21. [Estimated Effort](#21-estimated-effort)

---

## 1. Product Overview

**YakLedger** is a construction financial operations & workforce management SaaS for Afghan contracting businesses. It replaces paper-based ledgers with a comprehensive digital platform for managing financial operations, employees, contractors, machinery, timesheets, fuel usage, cash advances, attendance, assets, and maintenance.

### Core Identity

| Attribute | Value |
|-----------|-------|
| **Domain** | Construction / Contracting (Afghanistan market) |
| **Currency** | AFN (Afghani) — hardcoded throughout |
| **Calendar** | Shamsi (Jalali/Persian) — using `date-fns-jalali` |
| **Languages** | English (default), Dari/Farsi (full UI support) |
| **Target Users** | Site managers, accountants, foremen, project supervisors |

### Problem Statement

Traditional Afghan construction businesses rely on:
- Manual paper-based financial record keeping
- Disconnected timesheet calculations
- Untracked fuel consumption records
- Informal cash advance ledgers in notebooks
- No real-time visibility into project costs and financial operations

### Solution

YakLedger provides:
- ✅ Comprehensive financial operations management with categorized transactions
- ✅ Automated timesheet calculations and payroll integration
- ✅ Fuel consumption analysis & anomaly detection
- ✅ Employee wallet system for cash advances and settlements
- ✅ Real-time financial dashboards & operational reports
- ✅ PDF export for offline sharing and compliance
- ✅ Multi-project cost tracking and budgeting
- ✅ Audit trails for all financial transactions
- ✅ Multi-user access with role-based permissions

---

## 2. Technology Stack

### Architecture Overview

| Layer | Technology | Purpose | Rationale |
|-------|-----------|---------|-----------|
| **Framework** | Next.js 16 (App Router) | Full-stack React framework | SSR, API routes, optimized builds |
| **Language** | TypeScript 5 (strict) | Type safety | Catch errors at compile time |
| **Styling** | Tailwind CSS 4 + shadcn/ui | UI primitives | Rapid development, consistent design |
| **State (Client)** | Zustand 5 | Client state | Lightweight, no boilerplate |
| **State (Server)** | TanStack React Query 5 | Server data fetching | Caching, background refetch |
| **Database** | Prisma 6 + SQLite/PostgreSQL | ORM | Type-safe queries, migrations |
| **Auth** | Custom JWT (bcryptjs + jsonwebtoken) | Authentication | Full control, simple deployment |
| **RBAC** | Custom permission engine | Authorization | Granular access control |
| **PDF** | @react-pdf/renderer | Report generation | React-based PDF with Dari font |
| **Charts** | Recharts | Dashboard analytics | Declarative, responsive |
| **Forms** | react-hook-form + zod | Form validation | Performance, schema validation |
| **Tables** | @tanstack/react-table | Data tables | Sorting, filtering, pagination |
| **Runtime** | Bun | Package manager & runtime | Fast installs, native TypeScript |
| **Deploy** | Docker + Caddy | Production hosting | Containerization, reverse proxy |

### Key Dependencies

```json
{
  "framework": "next@^16.1.1",
  "react": "react@^19.0.0",
  "orm": "@prisma/client@^6.11.1",
  "state": "zustand@^5.0.6",
  "data-fetching": "@tanstack/react-query@^5.82.0",
  "auth": ["bcryptjs@^3.0.3", "jsonwebtoken@^9.0.3"],
  "pdf": "@react-pdf/renderer@^4.5.1",
  "charts": "recharts@^2.15.4",
  "calendar": "date-fns-jalali@^4.4.0-0",
  "excel": "xlsx@^0.18.5",
  "images": "sharp@^0.34.3",
  "themes": "next-themes@^0.4.6",
  "i18n": "next-intl@^3.26.0"
}
```

### Alternative Stacks for SaaS Migration

See [Section 18: SaaS Migration Path](#18-saas-migration-path) for alternative technology choices including Rust backend options.

---

## 3. Database Schema (Prisma — 21 Models)

### Dependency Order for Sync / Creation

```
1. User              → 8. Permission
2. AppSettings       → 9. RolePermission
3. Employee          → 10. UserPermission
4. Contractor        → 11. AuditLog
5. FinancialTransaction → 12. EmployeeCashAccount
6. Machinery         → 13. CashTransaction
7. MachineryRate     → 14. Transfer
8. Timesheet         → 15. Asset
9. FuelUsage         → 16. FuelTransaction
10. Attendance       → 17. MaintenanceRecord
                     → 18. AssetLog
```

### Model Details

#### 1. User
| Field | Type | Notes |
|-------|------|-------|
| id | String (cuid) | PK |
| email | String (unique) | Login |
| name | String | Display name |
| password | String | bcrypt hash (12 rounds) |
| role | String | ADMIN\|MANAGER\|USER\|WATCHER\|TIMESHEET_USER |
| avatar | String? | Image URL |
| createdAt | DateTime | auto now() |
| updatedAt | DateTime | auto updatedAt() |

Relations: UserPermission[], AuditLog[], all creator FKs on every model.

#### 2. Permission
| Field | Type | Notes |
|-------|------|-------|
| id | String (cuid) | PK |
| name | String (unique) | e.g. "expenses:view" |
| label | String | Display name |
| description | String? | |
| module | String | e.g. "expenses", "employees" |
| createdAt | DateTime | auto |

#### 3. RolePermission
| Field | Type | Notes |
|-------|------|-------|
| id | String (cuid) | PK |
| role | String | Role name |
| permissionId | String | FK → Permission |
| @@unique([role, permissionId]) | | |

#### 4. UserPermission
| Field | Type | Notes |
|-------|------|-------|
| id | String (cuid) | PK |
| userId | String | FK → User |
| permissionId | String | FK → Permission |
| granted | Boolean (default true) | |
| @@unique([userId, permissionId]) | | |

#### 5. Employee
| Field | Type | Notes |
|-------|------|-------|
| id | String (cuid) | PK |
| fullName, fatherName | String | |
| gender | String | male\|female\|other |
| dateOfBirth | DateTime? | |
| phoneNumber | String | Indexed |
| email, address, nationalId | String? | |
| jobTitle, department | String | Department enum |
| employmentType | String | FULL_TIME\|PART_TIME\|CONTRACT |
| salary | Float | |
| hireDate | DateTime | |
| status | String | ACTIVE\|INACTIVE\|TERMINATED |
| quitingDate | DateTime? | |
| idImageFront, idImageBack | String? | |
| emergencyContactName, emergencyContactPhone | String? | |
| createdBy | String | FK → User |

Relations: FinancialTransaction[] (paidBy/paidTo), EmployeeCashAccount (1:1), CashTransaction[], Transfer[], Attendance[], Asset[], AssetLog[].

#### 6. FinancialTransaction
| Field | Type | Notes |
|-------|------|-------|
| id | String (cuid) | PK |
| title | String | Transaction title/description |
| description | String? | Detailed description |
| category | String | 11 categories (FUEL, SALARY, MATERIALS, EQUIPMENT, etc.) |
| amount | Float | Transaction amount |
| paymentMethod | String | CASH\|BANK_TRANSFER\|CHECK\|CREDIT_CARD\|DEBIT_CARD\|MOBILE_PAYMENT\|OTHER |
| paidTo, paidBy | String | Counterparty names |
| transactionDate | DateTime | Date of transaction |
| attachment, tags | String? | Supporting documents and tags |
| notes | String? | Additional notes |
| currency | String (default "AFN") | Currency code |
| paidById, paidToId | String? | FK → Employee |
| paidToContractorId, paidByContractorId | String? | FK → Contractor |
| createdBy | String | FK → User |

#### 7. Contractor
| Field | Type | Notes |
|-------|------|-------|
| id | String (cuid) | PK |
| contractorName, fatherName | String | |
| companyName, phoneNumber | String | |
| alternativePhone, email, address, nationalId | String? | |
| contractorType | String | 10 types (MACHINERY_CONTRACTOR, etc.) |
| status | String | ACTIVE\|INACTIVE\|SUSPENDED |
| notes | String? | |
| createdBy | String | FK → User |

#### 8. Timesheet
| Field | Type | Notes |
|-------|------|-------|
| id | String (cuid) | PK |
| contractorId | String | FK → Contractor |
| machineryId | String? | FK → Machinery |
| machineryRateId | String? | FK → MachineryRate |
| operatorName, workSite | String? | |
| date | DateTime | |
| startTime, lunchStart, lunchEnd, endTime | String? | HH:MM |
| totalHours | Float (default 0) | |
| overtimeHours | Float (default 0) | |
| approvedBy, approvedAt | String?, DateTime? | |
| notes | String? | |
| createdBy | String | FK → User |

#### 9. FuelUsage
| Field | Type | Notes |
|-------|------|-------|
| id | String (cuid) | PK |
| contractorId | String | FK → Contractor |
| machineryId | String? | FK → Machinery |
| fuelType | String | DIESEL\|GASOLINE\|LPG\|CNG\|OTHER |
| quantity | Float | Liters |
| unitPrice | Float | Per liter |
| totalCost | Float | qty × price |
| date | DateTime | |
| fuelStation, receiptAttachment | String? | |
| linkedTransactionId | String? | FK → FinancialTransaction |
| fuelTransactionId | String? | FK → FuelTransaction |
| notes | String? | |
| createdBy | String | FK → User |

#### 10. Machinery
| Field | Type | Notes |
|-------|------|-------|
| id | String (cuid) | PK |
| machineryName | String | |
| machineryType | String | Free text |
| plateNumber, model, driverName | String? | |
| status | String | OPERATIONAL\|UNDER_MAINTENANCE\|OUT_OF_SERVICE |
| assignedContractorId | String | FK → Contractor |
| fuelType | String (default "DIESEL") | |
| hourlyConsumptionRate | Float (default 0) | Expected L/hr |
| hourlyRate, dailyRate, monthlyRate | Float (default 0) | |
| contractDaysPerMonth | Int (default 28) | |
| workHoursPerDay | Int (default 9) | |
| contractStartDate, contractEndDate | DateTime? | |
| createdBy | String | FK → User |

#### 11. MachineryRate
| Field | Type | Notes |
|-------|------|-------|
| id | String (cuid) | PK |
| machineryId | String | FK → Machinery |
| rateName | String | |
| monthlyRate, dailyRate, hourlyRate | Float | |
| contractDaysPerMonth | Int (default 28) | |
| workHoursPerDay | Int (default 9) | |
| isDefault | Boolean | |
| createdBy | String | FK → User |

#### 12. Attendance
| Field | Type | Notes |
|-------|------|-------|
| id | String (cuid) | PK |
| employeeId | String | FK → Employee |
| date | DateTime | |
| status | String | PRESENT\|ABSENT\|HALF_DAY\|LEAVE\|HOLIDAY |
| notes | String? | |
| createdBy | String | FK → User |
| @@unique([employeeId, date]) | | |

#### 13. EmployeeCashAccount
| Field | Type | Notes |
|-------|------|-------|
| id | String (cuid) | PK |
| employeeId | String (unique) | FK → Employee |
| currentBalance | Float (default 0) | |
| Relations | 1:1 with Employee | |

#### 14. CashTransaction
| Field | Type | Notes |
|-------|------|-------|
| id | String (cuid) | PK |
| employeeId | String | FK → Employee |
| type | String | ADVANCE\|RETURN\|ADJUSTMENT |
| amount | Float | |
| note, referenceNumber | String? | |
| createdById | String | FK → User |

#### 15. Transfer
| Field | Type | Notes |
|-------|------|-------|
| id | String (cuid) | PK |
| fromEmployeeId, toEmployeeId | String | FK → Employee |
| amount | Float | |
| note, referenceNumber | String? | |
| createdById | String | FK → User |

#### 16. AppSettings (Singleton)
| Field | Type | Notes |
|-------|------|-------|
| id | String (default "default") | PK |
| companyName | String (default "YakhshiLedger") | |
| companyLogo, address, phone, email, website, taxId | String? | |
| allowSignup | Boolean (default false) | |
| lastSyncTimestamp | DateTime? | For PG sync |
| updatedAt | DateTime | |

#### 17. AuditLog
| Field | Type | Notes |
|-------|------|-------|
| id | String (cuid) | PK |
| action | String | CREATE\|UPDATE\|DELETE |
| entity | String | Model name |
| entityId | String? | Record ID |
| details | String? | |
| userId | String | FK → User |

#### 18. Asset
| Field | Type | Notes |
|-------|------|-------|
| id | String (cuid) | PK |
| name, category | String | VEHICLE\|FUEL\|FURNITURE\|LAPTOP\|ELECTRONICS\|MACHINERY\|OFFICE_EQUIPMENT\|OTHER |
| purchaseDate | DateTime | |
| purchasePrice, currentValue | Float | |
| quantity | Int (default 1) | |
| serialNumber, plateNumber | String? | |
| assignedToId | String? | FK → Employee |
| status | String | ACTIVE\|IN_USE\|UNDER_REPAIR\|SOLD\|LOST |
| notes, images | String? | |
| fuelType, fuelCapacity, fuelLocation | String?, Float?, String? | For fuel containers |
| isMainContainer | Boolean (default false) | |
| createdBy | String | FK → User |

#### 19. FuelTransaction
| Field | Type | Notes |
|-------|------|-------|
| id | String (cuid) | PK |
| type | String | PURCHASE\|TRANSFER\|ISSUE |
| fuelType | String | |
| quantity | Float | |
| unitPrice, totalCost | Float? | |
| supplier | String? | |
| assetId, containerId, destinationContainerId | String? | FK → Asset |
| contractorId | String? | FK → Contractor |
| machineryId | String? | FK → Machinery |
| issuedToName, notes | String? | |
| date | DateTime | |
| createdBy | String | FK → User |

#### 20. MaintenanceRecord
| Field | Type | Notes |
|-------|------|-------|
| id | String (cuid) | PK |
| assetId | String | FK → Asset |
| serviceDate | DateTime | |
| serviceType | String | ROUTINE\|REPAIR\|INSPECTION\|TIRE_REPLACEMENT\|OIL_CHANGE\|BATTERY\|OTHER |
| cost | Float | |
| description, vendor | String? | |
| nextServiceDate | DateTime? | |
| notes | String? | |
| createdBy | String | FK → User |

#### 21. AssetLog
| Field | Type | Notes |
|-------|------|-------|
| id | String (cuid) | PK |
| assetId | String | FK → Asset |
| date | DateTime | |
| startTime, endTime | String? | |
| operatorId | String? | FK → Employee |
| startOdometer, endOdometer, distanceTraveled | Float? | |
| engineHoursStart, engineHoursEnd, engineHoursUsed | Float? | |
| fuelConsumed | Float? | |
| workSite, project, conditions, issues | String? | |
| status | String (default "PENDING") | PENDING\|APPROVED\|REJECTED |
| approvedById, approvedAt | String?, DateTime? | |
| remarks | String? | |
| createdBy | String | FK → User |

---

## 4. API Architecture (78 Routes)

### Pattern
```
/{module}          → GET (list/paginated), POST (create)
/{module}/[id]     → GET (detail), PUT (update), DELETE
/{module}/bulk     → POST (bulk operations)
/{module}/dashboard → GET (stats)
/{module}/upload   → POST (file upload)
```

### Route Map
| Module | Routes | Permissions |
|--------|--------|-------------|
| auth | login, register, me, permissions | Public / auth |
| expenses | route, [id], bulk-delete, dashboard, upload | expenses:* |
| employees | route, [id], list, bulk-action, dashboard, financial-summary, upload | employees:* |
| contractors | route, [id], list, bulk-action, dashboard, financial-report | contractors:* |
| machinery | route, [id], list, types, summary, bulk-action, [id]/rates, rates/[rateId] | machinery:* |
| timesheets | route, [id], [id]/approve, bulk | timesheets:* |
| fuel-usage | route, [id], bulk, summary, monthly-analysis, pdf, daily-detail | fuelUsage:* |
| fuel-transactions | route, [id], stock, financial-summary, avg-unit-price | fuelUsage:* |
| fuel-containers | route | fuelUsage:view |
| attendance | route, [id], bulk, summary | employees:* |
| assets | route, [id], dashboard | assets:* |
| asset-logs | route, [id], stats | assets:* |
| maintenance | route, [id] | assets:* |
| employee-wallet | route, ledger/[id], transfer | cashAdvance:* |
| cash-transactions | route, [id] | cashAdvance:* |
| users | route, [userId], [userId]/permissions | users:* |
| settings | route, upload-logo | settings:* |
| sync | route | Admin only |

### API Response Format
```typescript
// Success
{ success: true, data: T, message?: string }

// Error
{ success: false, error: string }

// Paginated
{ success: true, data: {
    data: T[], total, page, pageSize, totalPages
} }
```

### Middleware Pattern (Every Route)
1. `verifyToken(request.headers)` → JWT payload or null (401)
2. `checkUserPermission(userId, role, "module:action")` → boolean (403)
3. Parse & validate body with Zod schema
4. Execute business logic in Prisma transaction
5. Create AuditLog entry for mutations
6. Return NextResponse.json()

---

## 5. Frontend Architecture

### 🚀 Modern UI Stack — Optimized for Speed & DX

| Layer | Technology | Purpose | Why Fastest |
|-------|-----------|---------|-------------|
| **Framework** | Next.js 16 (App Router) | Full-stack React | Zero-config SSR, streaming, partial prerendering |
| **UI Components** | shadcn/ui + Tailwind CSS v4 | Component primitives | Copy-paste components, no runtime overhead |
| **Styling Engine** | Tailwind CSS v4 (Oxide engine) | CSS framework | Rust-based engine, 10x faster builds |
| **State Management** | Zustand 5 + React Query 5 | Client + Server state | Minimal boilerplate, automatic caching |
| **Forms** | react-hook-form + zod | Form handling | Uncontrolled components, schema validation |
| **Tables** | TanStack Table v8 + react-virtual | Data grids | Headless, virtualized rendering |
| **Charts** | Recharts + Visx | Analytics | D3-based, optimized SVG rendering |
| **Animations** | Framer Motion | Micro-interactions | GPU-accelerated, layout animations |
| **Icons** | Lucide React | Icon library | Tree-shakeable, consistent design |
| **Date Handling** | date-fns-jalali | Shamsi calendar | Lightweight, tree-shakeable |
| **PDF Preview** | @react-pdf/renderer | Report generation | React components to PDF |
| **Image Opt.** | next/image + sharp | Image optimization | AVIF/WebP, lazy loading |
| **Font Loading** | next/font | Font optimization | Zero layout shift, self-hosted |
| **i18n** | next-intl | Internationalization | Server-side translations, RTL support |

### ⚡ Performance Targets

| Metric | Target | Measurement |
|--------|--------|-------------|
| First Contentful Paint (FCP) | < 1.2s | Lighthouse |
| Largest Contentful Paint (LCP) | < 2.5s | Lighthouse |
| Time to Interactive (TTI) | < 3.5s | Lighthouse |
| Cumulative Layout Shift (CLS) | < 0.1 | Lighthouse |
| Bundle Size (main chunk) | < 150KB | Webpack Bundle Analyzer |
| TTI on 3G | < 5s | Chrome DevTools throttling |

### 📁 Component Architecture

```
src/
├── components/
│   ├── ui/                    # shadcn/ui primitives
│   │   ├── button.tsx
│   │   ├── card.tsx
│   │   ├── dialog.tsx
│   │   ├── form.tsx
│   │   ├── input.tsx
│   │   ├── table.tsx
│   │   └── ...
│   ├── layout/                # Layout components
│   │   ├── header.tsx
│   │   ├── sidebar.tsx
│   │   ├── navigation.tsx
│   │   └── footer.tsx
│   ├── dashboard/             # Dashboard widgets
│   │   ├── stats-cards.tsx
│   │   ├── transaction-chart.tsx
│   │   ├── recent-activity.tsx
│   │   └── quick-actions.tsx
│   ├── expenses/              # Feature-specific
│   │   ├── transaction-list.tsx
│   │   ├── transaction-form.tsx
│   │   ├── transaction-filters.tsx
│   │   └── transaction-summary.tsx
│   ├── employees/
│   ├── contractors/
│   ├── machinery/
│   ├── timesheets/
│   ├── fuel/
│   ├── assets/
│   ├── reports/
│   └── shared/                # Reusable across features
│       ├── data-table.tsx
│       ├── search-input.tsx
│       ├── date-picker.tsx
│       ├── file-upload.tsx
│       └── confirm-dialog.tsx
├── hooks/                     # Custom React hooks
│   ├── use-financial-transactions.ts
│   ├── use-employees.ts
│   ├── use-pagination.ts
│   └── use-debounce.ts
├── stores/                    # Zustand stores
│   ├── auth-store.ts
│   ├── ui-store.ts
│   └── filter-store.ts
└── lib/                       # Utilities
    ├── utils.ts               # cn() helper
    ├── validators.ts          # Zod schemas
    └── formatters.ts          # Currency, dates
```

### 🎯 Key UI Patterns

#### 1. Server Components First (RSC)

```tsx
// ✅ GOOD: Server Component for initial load
async function FinancialTransactionsListPage({ 
  searchParams 
}: { 
  searchParams: Promise<{ page?: string }> 
}) {
  const page = (await searchParams).page ?? '1'
  const expenses = await getFinancialTransactions(page) // Direct DB call
  
  return (
    <div>
      <TransactionFilters />
      <TransactionTable initialData={expenses} />
    </div>
  )
}

// ✅ GOOD: Client Component for interactivity
'use client'
function TransactionTable({ initialData }: { initialData: Expense[] }) {
  const [data, setData] = useState(initialData)
  // ... client-side interactions
}
```

#### 2. Optimistic Updates with React Query

```tsx
function useDeleteTransaction() {
  const queryClient = useQueryClient()
  
  return useMutation({
    mutationFn: (id: string) => 
      fetch(`/api/financial-transactions/${id}`, { method: 'DELETE' }),
    onMutate: async (id) => {
      // Optimistic update
      await queryClient.cancelQueries({ queryKey: ['financial-transactions'] })
      const previous = queryClient.getQueryData(['financial-transactions'])
      queryClient.setQueryData(['financial-transactions'], (old: any) => ({
        ...old,
        pages: old.pages.map((page: any) => ({
          ...page,
          data: page.data.filter((e: any) => e.id !== id)
        }))
      }))
      return { previous }
    },
    onError: (err, id, context) => {
      // Rollback on error
      queryClient.setQueryData(['financial-transactions'], context?.previous)
    }
  })
}
```

#### 3. Virtualized Tables for Large Datasets

```tsx
import { useVirtualizer } from '@tanstack/react-virtual'

function VirtualizedTransactionTable({ data }: { data: Expense[] }) {
  const parentRef = useRef<HTMLDivElement>(null)
  
  const virtualizer = useVirtualizer({
    count: data.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => 50,
    overscan: 5
  })
  
  return (
    <div ref={parentRef} className="h-[600px] overflow-auto">
      <div style={{ height: `${virtualizer.getTotalSize()}px` }}>
        {virtualizer.getVirtualItems().map((virtualRow) => (
          <TransactionRow 
            key={data[virtualRow.index].id}
            transaction={data[virtualRow.index]}
            style={{ 
              position: 'absolute',
              top: 0,
              left: 0,
              width: '100%',
              transform: `translateY(${virtualRow.start}px)`
            }}
          />
        ))}
      </div>
    </div>
  )
}
```

#### 4. Skeleton Loading States

```tsx
function TransactionListSkeleton() {
  return (
    <div className="space-y-4">
      {[...Array(5)].map((_, i) => (
        <Card key={i} className="p-4">
          <div className="flex items-center space-x-4">
            <Skeleton className="h-12 w-12 rounded-full" />
            <div className="space-y-2 flex-1">
              <Skeleton className="h-4 w-3/4" />
              <Skeleton className="h-4 w-1/2" />
            </div>
            <Skeleton className="h-8 w-20" />
          </div>
        </Card>
      ))}
    </div>
  )
}
```

#### 5. Progressive Enhancement

```tsx
// Works without JS, enhances with JS
function SearchForm() {
  return (
    <form action="/search" className="relative">
      <input 
        name="q" 
        type="search" 
        placeholder="Search expenses..."
        className="w-full pl-10 pr-4 py-2 border rounded-lg"
      />
      <button type="submit" className="sr-only">Search</button>
    </form>
  )
}
```

### 📱 Responsive Design Strategy

| Breakpoint | Width | Target Devices | Layout Changes |
|------------|-------|----------------|----------------|
| `sm` | 640px | Large phones | Single column → compact cards |
| `md` | 768px | Tablets | Sidebar collapses to icons |
| `lg` | 1024px | Laptops | Full sidebar + multi-column |
| `xl` | 1280px | Desktops | Expanded content width |
| `2xl` | 1536px | Large monitors | Max-width containers |

### 🌓 Dark Mode Implementation

```tsx
// Using next-themes for system-aware theming
import { useTheme } from 'next-themes'

function ThemeToggle() {
  const { theme, setTheme } = useTheme()
  
  return (
    <Button variant="ghost" onClick={() => 
      setTheme(theme === 'dark' ? 'light' : 'dark')
    }>
      {theme === 'dark' ? <SunIcon /> : <MoonIcon />}
    </Button>
  )
}

// tailwind.config.ts
export default {
  darkMode: 'class',
  theme: {
    extend: {
      colors: {
        border: 'hsl(var(--border))',
        background: 'hsl(var(--background))',
        foreground: 'hsl(var(--foreground))',
        // ... semantic color tokens
      }
    }
  }
}
```

### ♿ Accessibility (a11y) Checklist

- [ ] All interactive elements have focus states
- [ ] Color contrast ratio ≥ 4.5:1 (WCAG AA)
- [ ] ARIA labels on icon-only buttons
- [ ] Keyboard navigation support (Tab, Enter, Escape)
- [ ] Screen reader announcements for dynamic content
- [ ] Form inputs have associated labels
- [ ] Skip-to-content link for keyboard users
- [ ] Reduced motion preference respected

### 🔧 Build Optimization

```typescript
// next.config.ts
export default {
  experimental: {
    optimizePackageImports: ['lucide-react', 'recharts', 'date-fns'],
    webpackBuildWorker: true,
    parallelServerBuildTraces: true,
    parallelServerCompiles: true,
  },
  compiler: {
    removeConsole: process.env.NODE_ENV === 'production',
  },
  images: {
    formats: ['image/avif', 'image/webp'],
    deviceSizes: [640, 750, 828, 1080, 1200],
  }
}
```

### 📦 Bundle Analysis Targets

| Chunk | Target Size | Status |
|-------|-------------|--------|
| main.js | < 100KB | ✅ Target |
| framework.js | < 50KB | ✅ Target |
| webpack-runtime.js | < 5KB | ✅ Target |
| pages/dashboard | < 30KB | ✅ Target |
| Total Initial Load | < 200KB | ✅ Target |

---

## 6. Auth & Permissions

### Authentication
- bcryptjs (12 rounds) for password hashing
- jsonwebtoken for JWT (7-day expiry)
- Token stored in `localStorage` under key `auth_token`
- Every request: `Authorization: Bearer {token}`
- 401 response ⇒ auto-clear token ⇒ redirect to login

### JWT Payload
```typescript
{ userId: string; email: string; role: string }
```

### Permission Model
- **12 modules**: dashboard, expenses, employees, contractors, timesheets, fuelUsage, machinery, assets, cashAdvance, reports, settings, users
- **6 actions**: view, create, edit, delete, approve, managePermissions
- **~56 permission strings** total

### Roles
| Role | Permissions | Description |
|------|-------------|-------------|
| ADMIN | Wildcard `*` | Full access |
| MANAGER | 22 perms (CRUD minus delete, plus approve/manage) | Operations manager |
| USER | 18 perms (CRUD minus delete/approve/manage) | Daily user |
| WATCHER | 11 perms (view only) | Read-only |
| TIMESHEET_USER | 11 perms (view + timesheet CRUD) | Time entry specialist |

### Permission Resolution
1. If ADMIN → `true`
2. Check role defaults from `ROLE_PERMISSION_DEFAULTS` (in `permissions.ts`)
3. If role has `"*"` → `true`
4. Check `UserPermission` overrides in DB
5. Return final boolean

### Client-Side Permission Check
```typescript
// usePermissions() hook → { hasPermission, can, canView, canCreate, canEdit, canDelete, canApprove }
// Reads from Zustand store: user.permissions map
// Used for: sidebar visibility, button rendering, conditional UI
```

---

## 7. Key Business Logic

### Wallet System
- **Advance**: `balance += amount` (employee owes company)
- **Return**: `balance -= amount` (employee pays back)
- **Financial Transaction (paidBy employee)**: `balance -= amount` (auto-deduct)
- **Transfer**: `from.balance -= amount; to.balance += amount`
- **Balance formula**: `advances - expenses_paid_by - returns + transfers_in - transfers_out`
- **Ledger**: Merge CashTransaction + FinancialTransaction + Transfer records, sort by date, compute running balance

### Timesheet System
- Daily entries with startTime, lunchBreak, endTime → totalHours
- Approval workflow (approvedBy/approvedAt)
- MachineryRate template for cost calculation
- Hybrid month-view editor with Shamsi calendar days
- Bulk creation API

### Fuel Analysis & Anomaly Detection
- Monthly analysis per machinery
- **Anomalies**:
  1. Month-over-month consumption change
  2. Deviation from expected (hourlyConsumptionRate × hours worked)
  3. Daily deviation from monthly average
- `warning` vs `critical` severity
- PDF export with charts

### Fuel Stock Management
- Assets with `category=FUEL` + `isMainContainer=true` = fuel containers
- Stock = `purchased + transfers_in - transfers_out - issued`
- Three transaction types: PURCHASE, TRANSFER, ISSUE
- Container-level tracking with capacity and usage %

### Sync (SQLite → PostgreSQL)
- 20 tables in FK-safe dependency order
- Batch upserts (batches of 50-200)
- Incremental: only rows where `updatedAt > lastSyncTimestamp`
- All-or-nothing with per-row error handling fallback

### PDF Reports (25 types)
Using `@react-pdf/renderer` with custom Vazirmatn font:
- Financial Transaction reports (list + detail)
- Employee reports (list, profile, expenses)
- Contractor reports (profile, financial, summary)
- Machinery reports (list, summary, per-contractor, fuel, work-hours)
- Fuel reports (summary, stock, financial, analysis, usage list, transactions)
- Asset reports (list, logs)
- Financial summary

---

## 8. Type System

### Enum Constants
- **Categories (11)**: FUEL, SALARY, MAINTENANCE, TRANSPORTATION, MACHINERY, MACHINERY_TRANSPORTATION, FOOD, MATERIALS, EQUIPMENT_RENTAL, OFFICE_EXPENSE, MISCELLANEOUS
- **Payment Methods (7)**: CASH, BANK_TRANSFER, CHECK, CREDIT_CARD, DEBIT_CARD, MOBILE_PAYMENT, OTHER
- **Departments (9)**: ADMINISTRATION, FINANCE, OPERATIONS, ENGINEERING, LOGISTICS, SECURITY, MACHINERY_TEAM, LABOR, KITCHEN
- **Contractor Types (10)**: MACHINERY_CONTRACTOR, TRANSPORTATION_CONTRACTOR, LABOR_CONTRACTOR, MATERIAL_SUPPLIER, ELECTRICAL_CONTRACTOR, PLUMBING_CONTRACTOR, SUBCONTRACTOR, CONSULTANT, STRUCTURAL_CONTRACTOR, OTHER
- **Fuel Types (5)**: DIESEL, GASOLINE, LPG, CNG, OTHER
- **Machinery Statuses (3)**: OPERATIONAL, UNDER_MAINTENANCE, OUT_OF_SERVICE
- **Attendance Statuses (5)**: PRESENT, ABSENT, HALF_DAY, LEAVE, HOLIDAY
- **Asset Categories (8)**: VEHICLE, FUEL, FURNITURE, LAPTOP, ELECTRONICS, MACHINERY, OFFICE_EQUIPMENT, OTHER
- **Asset Statuses (5)**: ACTIVE, IN_USE, UNDER_REPAIR, SOLD, LOST
- **Fuel Transaction Types (3)**: PURCHASE, TRANSFER, ISSUE
- **Maintenance Types (7)**: ROUTINE, REPAIR, INSPECTION, TIRE_REPLACEMENT, OIL_CHANGE, BATTERY, OTHER
- **Log Statuses (3)**: PENDING, APPROVED, REJECTED
- **Cash Transaction Types (3)**: ADVANCE, RETURN, ADJUSTMENT

Every enum has corresponding `LABELS` and `COLORS` maps in the types files.

---

## 9. Regionalization (Shamsi / Dari / i18n)

### Internationalization Architecture

**Default Language:** English  
**Secondary Language:** Dari/Farsi (RTL support)

```typescript
// src/lib/i18n.ts
export const SUPPORTED_LOCALES = ['en', 'fa'] as const;
export type Locale = typeof SUPPORTED_LOCALES[number];

export const LOCALE_CONFIG = {
  en: { name: 'English', direction: 'ltr', flag: '🇬🇧' },
  fa: { name: 'فارسی', direction: 'rtl', flag: '🇦🇫' },
} as const;
```

### Shamsi Calendar (`src/lib/shamsi.ts`)
```typescript
import { format, addDays, getDaysInMonth, getYear, getMonth, getDate } from "date-fns-jalali";

const SHAMSI_MONTH_NAMES = [
  "حمل", "ثور", "جوزا", "سرطان", "اسد", "سنبله",
  "میزان", "عقرب", "قوس", "جدی", "دلو", "حوت",
];

formatShamsi(date, "yyyy/MM/dd") → "1404/09/22"
toShamsiYear(date), toShamsiMonth(date), toShamsiDay(date)
```

### Currency
- Hardcoded as "AFN" in FinancialTransaction model default
- Displayed throughout UI as cost/amount values
- Localized number formatting: `۱,۲۳۴.۵۶` (Dari) vs `1,234.56` (English)

### Translation Structure
```
src/locales/
├── en/
│   ├── common.json       # Shared translations
│   ├── dashboard.json
│   ├── employees.json
│   ├── expenses.json
│   └── reports.json
└── fa/
    ├── common.json       # Dari translations (RTL)
    ├── dashboard.json
    ├── employees.json
    ├── expenses.json
    └── reports.json
```

### RTL Support Implementation
```tsx
// In root layout or theme provider
<html dir={locale === 'fa' ? 'rtl' : 'ltr'} lang={locale}>
  <body className={locale === 'fa' ? 'font-dari' : 'font-sans'}>
```

### Key Translation Requirements
- All UI labels, buttons, and messages
- Form validation errors
- Dashboard widgets and chart labels
- PDF report headers and footers
- Email templates
- Error messages and notifications
- Navigation menu items
- Role and permission names

---

## 10. Seed Data (Permissions)
```typescript
56 permissions total across 12 modules.
5 role mappings (ADMIN=all, MANAGER=22, USER=18, WATCHER=11, TIMESHEET_USER=11)
See `prisma/seed-permissions.ts` for exact mapping.
```

---

## 11. Deployment

### Dockerfile (Multi-stage)
1. **deps**: bun install --production
2. **builder**: bun install all, prisma generate, next build
3. **runner**: copy standalone output, serve with bun server.js

### Caddyfile
```caddy
:81 { reverse_proxy localhost:3000 }
```

### Environment
```
DATABASE_URL="file:./db/custom.db"       # SQLite local
JWT_SECRET="<secret>"
PG_DATABASE_URL="postgresql://..."       # NeonDB (optional)
PG_DIRECT_URL="postgresql://..."         # Direct Neon connection
```

---

## 12. File Tree (All Source Files)

```
yakledger/
├── .env                    # DB URLs + JWT secret
├── Caddyfile               # Reverse proxy (port 81 → 3000)
├── Dockerfile              # Multi-stage Bun build
├── next.config.ts          # standalone output, devIndicators:false
├── package.json            # 90+ deps, 12 scripts
├── tsconfig.json           # strict mode
├── tailwind.config.ts      # Tailwind 4 + shadcn
├── prisma/
│   ├── schema.prisma       # SQLite (21 models)
│   ├── schema.pg.prisma    # PostgreSQL variant
│   ├── seed-permissions.ts  # 56 permissions, 5 roles
│   └── db/custom.db        # SQLite database file
│
└── src/
    ├── app/
    │   ├── globals.css
    │   ├── layout.tsx
    │   ├── page.tsx         # SPA entry
    │   └── api/             # 78 route handlers
    ├── components/
    │   ├── auth/            # login-page.tsx
    │   ├── layout/          # app-shell, sidebar-nav, header, footer
    │   ├── common/          # spinner, confirm-dialog, empty-state, quick-search
    │   ├── dashboard/       # dashboard-page.tsx
    │   ├── expense/         # 5 components
    │   ├── employee/        # 6 components
    │   ├── contractor/      # 5 components
    │   ├── machinery/       # 6 components (incl. timesheet template)
    │   ├── attendance/      # 4 components (panel, table, calendar, bulk)
    │   ├── fuel-usage/      # 7 components (incl. analysis, charts, KPIs)
    │   ├── fuel/            # 4 components (stock, purchase, issue, transfer)
    │   ├── cash-advance/    # 8 components (wallets, forms, ledger)
    │   ├── users/           # users-page.tsx
    │   ├── settings/        # settings-page.tsx
    │   ├── reports/         # reports-page.tsx
    │   ├── maintenance/     # maintenance-page.tsx, maintenance-form.tsx
    │   ├── asset-logs/      # asset-logs-page.tsx, asset-log-form.tsx
    │   ├── pdf/             # 25 PDF document components
    │   ├── ui/              # 47 shadcn/ui primitives
    │   ├── theme-provider.tsx
    │   └── query-provider.tsx
    ├── hooks/               # 10 files (6 stores + 4 utility hooks)
    ├── lib/                 # 7 files (db, auth, permissions, shamsi, sync, utils)
    ├── services/            # 7 files (API clients + wallet service)
    ├── types/               # 4 files (expense, employee, contractor, asset)
    └── scripts/             # debug-db.ts, import-employees.ts
```

---

## 13. Recommended SaaS Architecture

### Option A: Monolith (Fastest — Next.js 16)
Same architecture, swap SQLite for PostgreSQL, add:
- Multi-tenancy: `workspaceId` on every model
- Billing: Stripe subscriptions
- Auth: Clerk/NextAuth.js for OAuth + MFA
- File storage: Uploadthing/S3
- Deployment: Vercel/Railway

### Option B: Rust Backend + TS Frontend (Best performance)
- **Frontend**: Vite + React 19 + Tailwind + shadcn/ui
- **Backend**: Axum (Rust) with SQLx/SeaORM + PostgreSQL
- **Auth**: JWT with Argon2
- **PDF**: printpdf crate
- **Charts**: Plotly.js on frontend
- **Deployment**: Docker compose (Rust binary + frontend static files + Caddy)

### Option C: Full TypeScript (Best for AI Dev)
- **Frontend**: Next.js 16 + Tailwind + shadcn
- **Backend**: Next.js API routes (what it already uses)
- **Database**: NeonDB PostgreSQL via Prisma
- **Auth**: Neon Auth (Better Auth) with built-in RLS
- **Deployment**: Vercel + NeonDB

### Multi-Tenancy Pattern
```prisma
model Workspace {
  id        String   @id @default(cuid())
  name      String
  slug      String   @unique
  createdAt DateTime @default(now())
  users     WorkspaceUser[]
}
model WorkspaceUser {
  id          String   @id @default(cuid())
  workspaceId String
  userId      String
  role        String   // owner | admin | member | viewer
  @@unique([workspaceId, userId])
}
// All business models get: workspaceId String
```

### SaaS Features to Build
1. Multi-tenancy (workspace)
2. Stripe billing (per-seat or tiered)
3. Team invitation flow
4. OAuth (Google, GitHub)
5. Enhanced analytics dashboard
6. Public REST API with API keys
7. Email notifications (invites, reports)
8. Automated daily backups
9. Audit log viewer in UI
10. Dark/light theme (already implemented)

### Rust Crate Recommendations (for Option B)
```toml
axum, tower-http (cors)
sqlx (postgres, chrono, uuid) or sea-orm
argon2, jsonwebtoken
serde, serde_json
printpdf (PDF)
chrono (dates)
validator (form validation)
uuid
```

---

## 13. Development Workflow

### Local Development Setup

```bash
# 1. Install dependencies
bun install

# 2. Set up environment variables
cp .env.example .env
# Edit .env with your DATABASE_URL and JWT_SECRET

# 3. Initialize database
bunx prisma migrate dev
bunx prisma db seed

# 4. Start development server
bun dev

# 5. Access application
# http://localhost:3000
```

### Development Commands

| Command | Description |
|---------|-------------|
| `bun dev` | Start Next.js dev server |
| `bun build` | Production build |
| `bun start` | Start production server |
| `bunx prisma studio` | Open Prisma GUI |
| `bunx prisma migrate dev` | Create & apply migration |
| `bunx prisma migrate deploy` | Apply migrations (prod) |
| `bunx prisma db seed` | Seed database |
| `bun lint` | Run ESLint |
| `bun typecheck` | Run TypeScript check |

### Git Workflow

```bash
# Feature branch workflow
git checkout -b feature/new-module
git add .
git commit -m "feat: add expense module CRUD"
git push origin feature/new-module
# Create PR → Review → Merge to main
```

### Code Style Guidelines

- **TypeScript**: Strict mode enabled
- **Naming**: PascalCase for components, camelCase for functions/variables
- **Files**: One component per file, named exports preferred
- **Imports**: Absolute paths from `@/` alias
- **Error Handling**: Try-catch with meaningful error messages
- **Comments**: JSDoc for public functions, inline for complex logic

---

## 14. Testing Strategy

### Testing Pyramid

```
        /\
       /E2E\        ~10% - Playwright/Cypress
      /-----\
     /Integration\    ~20% - API route tests
    /-------------\
   /Unit Tests      \  ~70% - Utility functions, services
  /-------------------\
```

### Recommended Test Stack

| Type | Tool | Coverage |
|------|------|----------|
| Unit | Vitest + @testing-library/react | Utils, hooks, components |
| Integration | Supertest + Next.js test utils | API routes |
| E2E | Playwright | Critical user flows |

### Test Examples

```typescript
// Unit test example (vitest)
import { describe, it, expect } from 'vitest';
import { formatCurrency } from '@/lib/utils';

describe('formatCurrency', () => {
  it('formats AFN amounts correctly', () => {
    expect(formatCurrency(1000)).toBe('1,000 AFN');
  });
});

// API route test example
import { GET } from '@/app/api/financial-transactions/route';
import { createMockRequest } from '@/test/utils';

describe('GET /api/financial-transactions', () => {
  it('returns paginated expenses', async () => {
    const response = await GET(createMockRequest());
    const data = await response.json();
    expect(data.success).toBe(true);
    expect(data.data).toHaveProperty('data');
    expect(data.data).toHaveProperty('total');
  });
});
```

### Running Tests

```bash
# Run all tests
bun test

# Run with coverage
bun test --coverage

# Run specific test file
bun test expense.test.ts

# Watch mode
bun test --watch
```

---

## 15. Error Handling Patterns

### Client-Side Error Handling

```typescript
// Global error boundary (components/error-boundary.tsx)
class ErrorBoundary extends React.Component {
  state = { hasError: false, error: null };
  
  static getDerivedStateFromError(error: Error) {
    return { hasError: true, error };
  }
  
  render() {
    if (this.state.hasError) {
      return <ErrorFallback error={this.state.error} />;
    }
    return this.props.children;
  }
}

// Hook-based error handling
const useApiErrorHandling = () => {
  const queryClient = useQueryClient();
  
  return useMutation({
    mutationFn: apiCall,
    onError: (error: ApiError) => {
      toast.error(error.message || 'An error occurred');
      if (error.status === 401) {
        authStore.logout();
      }
    },
  });
};
```

### Server-Side Error Handling

```typescript
// API route pattern (app/api/financial-transactions/route.ts)
export async function POST(request: Request) {
  try {
    const user = await verifyToken(request.headers);
    if (!user) {
      return NextResponse.json(
        { success: false, error: 'Unauthorized' },
        { status: 401 }
      );
    }
    
    const body = await request.json();
    const validatedData = expenseSchema.parse(body);
    
    const expense = await prisma.financialTransaction.create({
      data: { ...validatedData, createdBy: user.userId }
    });
    
    return NextResponse.json({ success: true, data: expense });
  } catch (error) {
    if (error instanceof ZodError) {
      return NextResponse.json(
        { success: false, error: 'Validation failed', details: error.errors },
        { status: 400 }
      );
    }
    
    console.error('Financial Transaction creation error:', error);
    return NextResponse.json(
      { success: false, error: 'Internal server error' },
      { status: 500 }
    );
  }
}
```

### Error Response Format

```typescript
interface ErrorResponse {
  success: false;
  error: string;
  details?: Array<{
    field: string;
    message: string;
    code: string;
  }>;
  stack?: string; // Only in development
}
```

---

## 16. Performance Optimization

### Current Optimizations

| Area | Implementation | Impact |
|------|---------------|--------|
| **Bundle Size** | Next.js standalone output | ~40% reduction |
| **Images** | Sharp for optimization | Faster load times |
| **Data Fetching** | React Query caching (30s stale, 5min GC) | Reduced API calls |
| **Code Splitting** | Lazy-loaded sections with skeletons | Faster initial paint |
| **Database** | SQLite with indexed queries | Fast local reads |
| **API Caching** | In-memory cache (15s dashboards, 30s lists) | Reduced DB load |

### Further Optimization Opportunities

#### Database

```prisma
// Add indexes for frequently queried fields
model FinancialTransaction {
  category String @index
  transactionDate DateTime @index
  createdById String @index
  @@index([category, transactionDate])
}
```

#### Frontend

```typescript
// Virtualize long lists
import { useVirtualizer } from '@tanstack/react-virtual';

// Memoize expensive computations
const filteredData = useMemo(() => 
  data.filter(item => matchesFilters(item, filters)),
  [data, filters]
);

// Debounce search inputs
const debouncedSearch = useDebounce(searchTerm, 300);
```

#### API

```typescript
// Implement cursor-based pagination for large datasets
// Instead of offset pagination which gets slower with page number

// Use SELECT to fetch only needed fields
const expenses = await prisma.financialTransaction.findMany({
  select: { id: true, title: true, amount: true, transactionDate: true }
});
```

### Performance Metrics Targets

| Metric | Target | Current |
|--------|--------|---------|
| First Contentful Paint | < 1.5s | ~1.2s |
| Time to Interactive | < 3.5s | ~2.8s |
| Lighthouse Score | > 90 | ~88 |
| API Response Time (p95) | < 200ms | ~150ms |
| Bundle Size (gzipped) | < 500KB | ~420KB |

---

## 17. Security Considerations

### Implemented Security Measures

| Measure | Implementation | Status |
|---------|---------------|--------|
| **Password Hashing** | bcryptjs (12 rounds) | ✅ |
| **JWT Authentication** | 7-day expiry, Bearer token | ✅ |
| **RBAC** | Role + permission-based access | ✅ |
| **Input Validation** | Zod schemas on all inputs | ✅ |
| **SQL Injection Prevention** | Prisma ORM (parameterized queries) | ✅ |
| **CORS** | Configured in middleware | ✅ |
| **Audit Logging** | All mutations logged | ✅ |

### Security Checklist for Production

- [ ] Enable HTTPS (Caddy handles automatically with Let's Encrypt)
- [ ] Set secure cookie flags if using cookies
- [ ] Implement rate limiting on auth endpoints
- [ ] Add CSRF protection for state-changing operations
- [ ] Sanitize file uploads (currently using sharp for images)
- [ ] Implement account lockout after failed attempts
- [ ] Add 2FA/MFA support
- [ ] Regular security dependency updates (`bun audit`)
- [ ] Environment variable validation at startup
- [ ] Database backup strategy

### Security Headers (Recommended)

```typescript
// middleware.ts
import { NextResponse } from 'next/server';

export function middleware(request: Request) {
  const response = NextResponse.next();
  
  response.headers.set('X-Frame-Options', 'DENY');
  response.headers.set('X-Content-Type-Options', 'nosniff');
  response.headers.set('Referrer-Policy', 'strict-origin-when-cross-origin');
  response.headers.set('Permissions-Policy', 'camera=(), microphone=()');
  
  return response;
}
```

---

## 18. SaaS Migration Path

### Current State → Multi-Tenant SaaS

#### Phase 1: Database Migration (Week 1-2)

```prisma
// Add workspace to all models
model Workspace {
  id        String   @id @default(cuid())
  name      String
  slug      String   @unique
  plan      String   @default("free") // free, pro, enterprise
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
  users     WorkspaceUser[]
  financialTransactions  FinancialTransaction[]
  employees Employee[]
  // ... all other models
}

model WorkspaceUser {
  id          String   @id @default(cuid())
  workspaceId String
  userId      String
  role        String   // owner, admin, member, viewer
  invitedAt   DateTime @default(now())
  joinedAt    DateTime?
  @@unique([workspaceId, userId])
  
  workspace Workspace @relation(fields: [workspaceId], references: [id])
  user      User      @relation(fields: [userId], references: [id])
}

// Update all business models
model FinancialTransaction {
  // ... existing fields
  workspaceId String
  workspace   Workspace @relation(fields: [workspaceId], references: [id])
  @@index([workspaceId])
}
```

#### Phase 2: Authentication Upgrade (Week 2-3)

| Option | Provider | Features | Effort |
|--------|----------|----------|--------|
| **Clerk** | clerk.com | OAuth, MFA, sessions | Low |
| **NextAuth.js** | next-auth.js.org | Self-hosted, flexible | Medium |
| **Neon Auth** | neon.tech | Built-in RLS, PostgreSQL | Low |
| **Custom+** | Enhanced current | Full control | High |

#### Phase 3: Billing Integration (Week 3-4)

```typescript
// Stripe integration example
import Stripe from 'stripe';

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

export async function createSubscription(workspaceId: string, priceId: string) {
  const subscription = await stripe.subscriptions.create({
    customer: await getOrCreateCustomer(workspaceId),
    items: [{ price: priceId }],
    payment_behavior: 'default_incomplete',
    expand: ['latest_invoice.payment_intent'],
  });
  
  return subscription;
}

// Pricing tiers
const PLANS = {
  free: { price: 0, maxUsers: 1, maxProjects: 1 },
  pro: { price: 2900, maxUsers: 10, maxProjects: 10 },
  enterprise: { price: 9900, maxUsers: Infinity, maxProjects: Infinity },
};
```

#### Phase 4: Deployment Migration (Week 4-5)

| Component | Current | SaaS Target |
|-----------|---------|-------------|
| **Frontend** | Docker + Caddy | Vercel |
| **Backend** | Next.js API | Vercel Serverless |
| **Database** | SQLite file | Neon PostgreSQL |
| **Files** | Local storage | Uploadthing / S3 |
| **Email** | None | Resend / SendGrid |
| **Monitoring** | None | Sentry + Vercel Analytics |

### Technology Options Comparison

#### Option A: Monolith (Fastest)
- **Stack**: Keep Next.js 16, swap SQLite → PostgreSQL
- **Pros**: Minimal changes, fast migration
- **Cons**: Single point of failure, scaling limits
- **Best for**: MVP launch, < 1000 users

#### Option B: Rust Backend + TS Frontend (Best Performance)
- **Frontend**: Vite + React 19 + Tailwind + shadcn/ui
- **Backend**: Axum (Rust) with SQLx/SeaORM + PostgreSQL
- **Pros**: Blazing fast, low memory, type-safe
- **Cons**: Higher learning curve, longer dev time
- **Best for**: High-scale, performance-critical apps

```toml
# Cargo.toml essentials
[dependencies]
axum = "0.8"
tower-http = { version = "0.6", features = ["cors"] }
sqlx = { version = "0.8", features = ["postgres", "chrono", "uuid"] }
argon2 = "0.5"
jsonwebtoken = "9"
serde = { version = "1", features = ["derive"] }
serde_json = "1"
printpdf = "0.7"
chrono = "0.4"
validator = { version = "0.19", features = ["derive"] }
uuid = { version = "1", features = ["v4"] }
```

#### Option C: Full TypeScript (Best for AI Development)
- **Stack**: Next.js 16 + NeonDB PostgreSQL + Neon Auth
- **Pros**: Unified language, built-in RLS, easy AI integration
- **Cons**: Vendor lock-in to Neon
- **Best for**: Rapid iteration, AI-assisted development

### Multi-Tenancy Patterns

#### Pattern 1: Database-per-Tenant
- **Pros**: Complete isolation, easy backup per tenant
- **Cons**: Expensive, complex migrations
- **Use case**: Enterprise clients with compliance requirements

#### Pattern 2: Schema-per-Tenant
- **Pros**: Good isolation, shared resources
- **Cons**: Complex queries, connection pooling challenges
- **Use case**: Mid-market SaaS

#### Pattern 3: Discriminator Column (Recommended)
- **Pros**: Simple, cost-effective, easy to implement
- **Cons**: Risk of data leakage if not careful
- **Use case**: Most SaaS applications

```prisma
// Every query must include workspaceId filter
const expenses = await prisma.financialTransaction.findMany({
  where: {
    workspaceId: user.workspaceId,
    // ... other filters
  }
});
```

---

## 19. Future Roadmap

### Q1 2026 — Foundation
- [ ] Multi-tenancy implementation
- [ ] Stripe billing integration
- [ ] Team invitation flow
- [ ] PostgreSQL migration

### Q2 2026 — Growth
- [ ] OAuth (Google, GitHub)
- [ ] Email notifications
- [ ] Advanced analytics dashboard
- [ ] Mobile-responsive improvements

### Q3 2026 — Scale
- [ ] Public REST API with API keys
- [ ] Webhook system
- [ ] Automated daily backups
- [ ] Performance optimization pass

### Q4 2026 — Enterprise
- [ ] SSO (SAML/OIDC)
- [ ] Custom reporting builder
- [ ] Audit log viewer in UI
- [ ] SLA monitoring

### Beyond 2026 — Innovation
- [ ] AI-powered expense categorization
- [ ] Predictive cash flow analysis
- [ ] Integration with accounting software (QuickBooks, Xero)
- [ ] Mobile app (React Native)
- [ ] Offline-first capability
- [ ] Pashto language support (third language)

---

## 20. Troubleshooting

### Common Issues & Solutions

#### Issue: Database locked (SQLite)
```bash
# Solution: Remove lock file
rm prisma/db/custom.db-journal
# Or restart the container/process holding the lock
```

#### Issue: Prisma client out of sync
```bash
# Solution: Regenerate Prisma client
bunx prisma generate
```

#### Issue: JWT token expired
```typescript
// Solution: Implement token refresh or re-login
// Clear localStorage and redirect to login
localStorage.removeItem('auth_token');
window.location.href = '/login';
```

#### Issue: Build fails with TypeScript errors
```bash
# Solution: Check for type mismatches
bun run typecheck
# Fix reported errors before building
```

#### Issue: PDF generation fails with font error
```typescript
// Solution: Ensure Vazirmatn font is properly registered
import { Font } from '@react-pdf/renderer';
Font.register({
  family: 'Vazirmatn',
  src: '/fonts/Vazirmatn-Regular.ttf'
});
```

#### Issue: Shamsi date conversion incorrect
```typescript
// Solution: Verify date-fns-jalali is used correctly
import { format } from 'date-fns-jalali';
const shamsiDate = format(new Date(), 'yyyy/MM/dd');
```

### Debug Commands

```bash
# Check database contents
bunx prisma studio

# View migration status
bunx prisma migrate status

# Reset database (development only!)
bunx prisma migrate reset

# Check for outdated packages
bun outdated

# Audit for security vulnerabilities
bun audit

# View build analysis
bun build --analyze
```

### Getting Help

1. Check existing issues in repository
2. Review error logs in `/logs` directory
3. Consult Prisma documentation: https://pris.ly/d
4. Next.js docs: https://nextjs.org/docs
5. Community Discord/Slack channels

---

## 21. Estimated Effort

| Component | Lines of Code | Effort | Complexity |
|-----------|--------------|--------|------------|
| Schema + Seeds | 750 | Low | ⭐ |
| API Routes | ~12,000 | High | ⭐⭐⭐ |
| Components | ~35,000 | Very High | ⭐⭐⭐⭐ |
| PDF Documents | ~10,000 | High | ⭐⭐⭐ |
| Stores + Hooks | ~3,500 | Medium | ⭐⭐ |
| Services | ~2,500 | Medium | ⭐⭐ |
| Library | ~1,000 | Low | ⭐ |
| Types | ~1,800 | Low | ⭐ |
| **Total (TS/TSX)** | **~66,000** | **3-6 months (solo)** | |

### Effort Breakdown by Module

| Module | Frontend | Backend | Tests | Total Hours |
|--------|----------|---------|-------|-------------|
| Auth & Permissions | 40h | 30h | 20h | 90h |
| Dashboard | 30h | 20h | 10h | 60h |
| Financial Transactions | 50h | 40h | 25h | 115h |
| Employees | 60h | 50h | 30h | 140h |
| Contractors | 50h | 40h | 25h | 115h |
| Machinery | 50h | 40h | 25h | 115h |
| Timesheets | 60h | 40h | 25h | 125h |
| Fuel Management | 70h | 50h | 30h | 150h |
| Cash Advance | 50h | 40h | 25h | 115h |
| Assets | 40h | 30h | 20h | 90h |
| Reports/PDFs | 80h | 20h | 20h | 120h |
| Settings/Admin | 30h | 20h | 15h | 65h |
| **Total** | **610h** | **420h** | **245h** | **1,275h** |

> **Note**: 1,275 hours ≈ 3-6 months for a solo developer (assuming 8h/day, 5 days/week)

### For AI Coding Agents

When using AI to accelerate development:

1. **Provide Context**: Share this Plan.md and schema as initial context
2. **Module-by-Module**: Generate one complete module at a time
3. **Test First**: Ask for tests before implementation
4. **Iterate**: Review generated code, provide feedback, regenerate
5. **Integration**: Manually integrate modules and resolve conflicts

**Expected AI Acceleration**: 40-60% reduction in development time

---

## Appendix A: Quick Reference

### Permission Strings

```
dashboard:view
expenses:view, expenses:create, expenses:edit, expenses:delete
employees:view, employees:create, employees:edit, employees:delete
contractors:view, contractors:create, contractors:edit, contractors:delete
timesheets:view, timesheets:create, timesheets:edit, timesheets:delete, timesheets:approve
fuelUsage:view, fuelUsage:create, fuelUsage:edit, fuelUsage:delete
machinery:view, machinery:create, machinery:edit, machinery:delete
assets:view, assets:create, assets:edit, assets:delete
cashAdvance:view, cashAdvance:create, cashAdvance:edit, cashAdvance:delete
reports:view, reports:generate
settings:view, settings:edit
users:view, users:create, users:edit, users:delete, users:managePermissions
```

### Default Role Assignments

| Role | Permission Count | Key Capabilities |
|------|-----------------|------------------|
| ADMIN | All (wildcard `*`) | Full system access |
| MANAGER | 22 | CRUD minus delete, approve permissions |
| USER | 18 | Standard CRUD, no delete/approve |
| WATCHER | 11 | Read-only access |
| TIMESHEET_USER | 11 | View + timesheet CRUD only |

### Environment Variables

```bash
# Required
DATABASE_URL="file:./db/custom.db"
JWT_SECRET="your-super-secret-key-min-32-chars"

# Optional (for PostgreSQL sync)
PG_DATABASE_URL="postgresql://user:pass@host:5432/dbname"
PG_DIRECT_URL="postgresql://user:pass@host:5432/dbname?pgbouncer=true"

# For SaaS migration
STRIPE_SECRET_KEY="sk_test_..."
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY="pk_test_..."
UPLOADTHING_SECRET_KEY="..."
RESEND_API_KEY="re_..."
```

---

**Document Version**: 4.0  
**Last Updated**: 2025  
**Maintained By**: YakLedger Development Team

### Changelog

#### Version 4.0 — Full Bilingual Support (English + Dari/Farsi)
- 🌐 Added comprehensive i18n architecture with next-intl
- 🇬🇧 Set English as default language for the application
- 🇦🇫 Added full Dari/Farsi support with RTL layout
- 🔤 Implemented locale configuration with direction (LTR/RTL) support
- 📁 Defined translation file structure for all modules
- ✨ Added localized number formatting (Dari: ۱,۲۳۴.۵۶ vs English: 1,234.56)
- 🎨 Integrated RTL-aware UI components and layouts
- 📝 Updated language requirements in Product Overview
- 🔄 Added language switcher implementation pattern
- 📋 Documented all translation requirements (labels, errors, reports, notifications)
- ⚡ Included i18n in performance-optimized tech stack

#### Version 3.0 — Redesigned UI with Fastest Tools
- 🚀 Upgraded to Tailwind CSS v4 with Oxide engine (Rust-based, 10x faster builds)
- ⚡ Added React Query 5 + Zustand 5 for optimal state management
- 📦 Integrated TanStack Table v8 with virtualization for large datasets
- 🎨 Enhanced component architecture with shadcn/ui primitives
- 🌓 Improved dark mode implementation with next-themes
- ♿ Added comprehensive accessibility checklist (WCAG AA)
- 🔧 Configured Next.js 16 experimental optimizations
- 📊 Defined performance targets and bundle analysis goals
- 📱 Updated responsive design strategy with modern breakpoints
- 🎯 Added 5 key UI patterns with code examples (RSC, optimistic updates, virtualization, skeletons, progressive enhancement)

#### Version 2.0 — Optimized & Enhanced
- Added comprehensive Table of Contents (21 sections)
- Enhanced Product Overview with problem/solution statements
- Improved Technology Stack with rationale explanations
- Added 8 new sections: Development Workflow, Testing Strategy, Error Handling Patterns, Performance Optimization, Security Considerations, SaaS Migration Path, Future Roadmap, and Troubleshooting
- Expanded Estimated Effort with module-level breakdown and complexity ratings
- Added Quick Reference Appendix with permissions, roles, and environment variables
