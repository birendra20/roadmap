# System Design: Real-Time Analytics Dashboard

> **Your third strongest problem** — you've worked on dashboards. Tests widget architecture, real-time data strategies, and performance at scale. Asked at Datadog, Mixpanel, Amplitude, Looker, and product companies with analytics UIs.

---

## R — Requirements (5 min)

### Questions to Ask the Interviewer

1. "What kind of metrics — business KPIs, infrastructure, or user analytics?"
2. "What's the real-time requirement — seconds, minutes, or near-live (ms)?"
3. "How many widgets on a dashboard? How many dashboards per user?"
4. "Can users create custom dashboards, or are they predefined?"
5. "What data volume — events/sec, historical depth (hours, days, months)?"
6. "Are exports (CSV, PDF) needed?"
7. "Multi-tenant? (Different users see different data)"

### Stated Assumptions

> "I'll design a business analytics dashboard with ~20 widget types (line charts, bar charts, KPIs, tables, heatmaps). Users can create custom dashboards by adding/arranging widgets. Updates are near-real-time (every 1-5 seconds). Scale: ~50K users, up to 50 widgets per dashboard, historical data up to 90 days. Exports and CSV download are in scope."

### Functional Requirements (MVP)

- Dashboard grid with draggable/resizable widgets
- Widget types: line chart, bar chart, KPI card, table, heatmap, pie
- Date range filtering (global + per-widget)
- Real-time data updates (polling or push)
- Create/edit/delete dashboards
- Save layouts per user
- Export (CSV, PNG, PDF)

### Non-Functional Requirements

- **Performance:** Dashboard loads in < 2s even with 20 widgets
- **Real-time:** Updates within 5 seconds of data change
- **Scale:** 50 widgets per dashboard without jank
- **Reliability:** Handle backend degradation gracefully (show stale data)
- **Responsive:** Works on laptop and tablet (mobile view simplified)

---

## A — Architecture (8 min)

### High-Level Layout

```
┌──────────────────────────────────────────────────────────────┐
│ Top Bar (Dashboard name, Date range picker, Save, Share)     │
├──────┬───────────────────────────────────────────────────────┤
│      │                                                         │
│ Side │  Dashboard Grid (CSS Grid + react-grid-layout)          │
│ Bar  │                                                         │
│      │  ┌──────────┐  ┌──────────┐  ┌──────────┐              │
│ -    │  │          │  │          │  │  KPI    │              │
│ Dash │  │  Line    │  │   Bar    │  │  Card    │              │
│ List │  │  Chart   │  │  Chart   │  │          │              │
│      │  │          │  │          │  └──────────┘              │
│ -    │  └──────────┘  └──────────┘  ┌──────────┐              │
│ Add  │                              │          │              │
│ Widg │  ┌──────────────────┐        │  Table   │              │
│      │  │    Heatmap       │        │          │              │
│      │  │                  │        │          │              │
│      │  └──────────────────┘        └──────────┘              │
└──────┴───────────────────────────────────────────────────────┘
```

### Component Tree

```
<DashboardApp>
├── <TopBar>
│   ├── <DashboardTitle />
│   ├── <DateRangePicker />           (global filter)
│   ├── <RefreshControl />            (manual + auto-refresh toggle)
│   └── <ActionButtons />             (save, share, export, edit mode)
├── <Sidebar>
│   ├── <DashboardList />
│   └── <WidgetLibrary />             (drag source in edit mode)
├── <DashboardGrid>                    (react-grid-layout)
│   └── <WidgetContainer>              (wrapper — handles loading, error, resize)
│       ├── <WidgetHeader />           (title, refresh, menu)
│       ├── <WidgetRenderer>           (switches on widget.type)
│       │   ├── <LineChart />
│       │   ├── <BarChart />
│       │   ├── <KPICard />
│       │   ├── <Table />
│       │   └── <Heatmap />
│       └── <WidgetFooter />           (last updated timestamp)
└── <ExportModal />                    (lazy loaded)
```

### Key Architectural Decisions

**1. Each Widget Is Self-Contained**

```typescript
// Widget owns its own data fetching
function Widget({ config }: { config: WidgetConfig }) {
  const { data, loading, error } = useWidgetData(config);
  
  if (loading) return <Skeleton />;
  if (error) return <ErrorState onRetry={...} />;
  
  return <WidgetRenderer type={config.type} data={data} config={config} />;
}
```

**Why:** One widget's failure doesn't break others. Independent loading/refresh.

**2. Data Fetching Strategy — Hybrid**

| Widget Type | Strategy | Why |
|-------------|---------|-----|
| Real-time KPIs (active users, revenue today) | WebSocket or polling | Changes frequently, single value |
| Time-series charts (last 7 days) | Polling every 30s | Data is append-only, moderate freshness |
| Historical tables | Fetch on load, manual refresh | Doesn't change often |
| Aggregated charts (hourly/daily) | Polling every 5 min | Heavy queries, tolerable delay |

**3. Layout System — CSS Grid + react-grid-layout**

```typescript
// Grid-based layout with draggable/resizable widgets
<GridLayout
  layout={widgets.map(w => ({ i: w.id, x: w.x, y: w.y, w: w.width, h: w.height }))}
  cols={12}
  rowHeight={60}
  onLayoutChange={handleLayoutChange}
  isDraggable={isEditMode}
  isResizable={isEditMode}
>
  {widgets.map(w => (
    <div key={w.id}>
      <Widget config={w} />
    </div>
  ))}
</GridLayout>
```

### Data Flow

```
┌──────────────┐    ┌───────────────────┐    ┌──────────────┐
│  Dashboard   │───→│ Widget Data Layer │───→│  Backend API │
│  Component   │    │ (React Query +    │    │              │
│              │    │  per-widget hook) │    └──────────────┘
└──────────────┘    └───────────────────┘            │
       ↑                     ↑                        │
       │                     │                        ↓
       │             ┌───────────────┐      ┌──────────────┐
       │             │ Shared State  │      │  WebSocket   │
       └─────────────│ (date range,  │←─────│  (real-time  │
                     │  global filter│       │  updates)    │
                     │  edit mode)   │      └──────────────┘
                     └───────────────┘
```

---

## D — Data Model (7 min)

### Core Types

```typescript
interface Dashboard {
  id: string;
  name: string;
  description?: string;
  ownerId: string;
  widgets: WidgetConfig[];
  globalFilters: {
    dateRange: { start: number; end: number };
    // Could add: segment, region, product, etc.
  };
  autoRefreshInterval: number | null;   // null = manual refresh only
  createdAt: number;
  updatedAt: number;
}

interface WidgetConfig {
  id: string;
  type: 'line' | 'bar' | 'kpi' | 'table' | 'heatmap' | 'pie';
  title: string;
  
  // Layout
  x: number;        // grid column position
  y: number;        // grid row position
  width: number;    // columns wide
  height: number;   // rows tall
  
  // Data source
  metric: string;              // 'page_views', 'revenue', 'active_users'
  aggregation: 'sum' | 'avg' | 'count' | 'max' | 'min';
  groupBy?: string;            // 'day', 'hour', 'country', 'browser'
  
  // Display options
  dateRange?: { start: number; end: number };  // overrides global
  refreshInterval?: number;                    // overrides global
  displayOptions: {
    colors?: string[];
    showLegend?: boolean;
    showGrid?: boolean;
    // widget-specific options
  };
}

// Data returned from API
interface WidgetData {
  widgetId: string;
  series: TimeSeries[];        // for charts
  rows?: Row[];                 // for tables
  value?: number;               // for KPIs
  meta: {
    fetchedAt: number;
    stale: boolean;             // true if showing cached data
    nextRefresh?: number;
  };
}

interface TimeSeries {
  label: string;                // 'Revenue' or group name like 'USA'
  data: Array<{ x: number; y: number }>;
}
```

### Application State

```typescript
interface DashboardState {
  // Current dashboard
  activeDashboard: Dashboard | null;
  
  // UI state
  isEditMode: boolean;
  selectedWidgetId: string | null;
  draggingWidget: string | null;
  
  // Filters (global)
  globalDateRange: { start: number; end: number };
  
  // Modal state
  showAddWidgetModal: boolean;
  showExportModal: boolean;
}

// Per-widget data lives in React Query cache (not global state)
// queryKey: ['widget', widgetId, config, globalFilters]
```

### State Ownership Decision

| State | Where | Why |
|-------|-------|-----|
| Dashboard list | React Query | Server state, cacheable |
| Active dashboard definition | React Query | Server state, versioned |
| Widget DATA (charts, tables) | React Query per widget | Independent cache per widget, auto-refresh |
| Global date range | Zustand / URL | Shared across widgets, shareable link |
| Edit mode | Zustand | UI-only, transient |
| Real-time updates | WebSocket → React Query cache update | Push-based invalidation |

---

## I — Interface / API Design (10 min)

### REST API

```typescript
// Dashboards
GET    /api/dashboards                     → Dashboard[]
GET    /api/dashboards/:id                 → Dashboard
POST   /api/dashboards                     → Dashboard (created)
PUT    /api/dashboards/:id                 → Dashboard (updated)
DELETE /api/dashboards/:id                 → void

// Widget data (the heavy API)
POST   /api/query                          → WidgetData
       Body: {
         metric: string,
         aggregation: string,
         groupBy?: string,
         dateRange: { start, end },
         filters?: Filter[],
       }

// Batch query (for multiple widgets at once)
POST   /api/query/batch                    → WidgetData[]
       Body: { queries: QueryRequest[] }

// Export
POST   /api/dashboards/:id/export          → { downloadUrl: string }
       Body: { format: 'csv' | 'pdf' | 'png' }
```

### WebSocket Protocol (for real-time widgets)

```typescript
// Client subscribes to specific widgets
{ type: 'subscribe', payload: { widgetIds: ['w1', 'w2'] } }
{ type: 'unsubscribe', payload: { widgetIds: ['w1'] } }

// Server pushes updates
{ type: 'widget:update', payload: { widgetId: 'w1', data: WidgetData } }
```

### Core Hook APIs

```typescript
// Per-widget data hook
function useWidgetData(config: WidgetConfig) {
  const globalFilters = useGlobalFilters();
  const mergedConfig = mergeConfigs(config, globalFilters);
  
  const { data, isLoading, error, refetch } = useQuery({
    queryKey: ['widget', config.id, mergedConfig],
    queryFn: () => api.query(mergedConfig),
    refetchInterval: config.refreshInterval,
    staleTime: 10_000,
    keepPreviousData: true,  // show stale while refetching
  });
  
  // Subscribe to real-time updates
  useRealtimeWidget(config.id, (newData) => {
    queryClient.setQueryData(['widget', config.id, mergedConfig], newData);
  });
  
  return { data, isLoading, error, refetch };
}

// Dashboard orchestration
function useDashboard(dashboardId: string) {
  return {
    dashboard: Dashboard | null;
    widgets: WidgetConfig[];
    
    // Widget operations
    addWidget: (config: Partial<WidgetConfig>) => void;
    updateWidget: (id: string, updates: Partial<WidgetConfig>) => void;
    removeWidget: (id: string) => void;
    updateLayout: (layout: LayoutItem[]) => void;
    
    // Persistence
    save: () => Promise<void>;
    saveStatus: 'idle' | 'saving' | 'error';
  };
}
```

### Query Batching Strategy

**Problem:** 20 widgets = 20 API requests on dashboard load. Slow.

**Solution:** Batch queries that fire within a short window.

```typescript
// Collect queries for 50ms, then batch
const queryBatcher = new RequestBatcher({
  windowMs: 50,
  batchFn: async (queries) => {
    const results = await api.queryBatch({ queries });
    return results;
  },
});

// useWidgetData uses batcher internally
async function fetchWidgetData(config) {
  return queryBatcher.add(config);
  // Under the hood: collects this + other calls in 50ms, sends as one request
}
```

### Widget Registry (Plugin Pattern)

```typescript
// Register widget types
WidgetRegistry.register({
  type: 'line',
  name: 'Line Chart',
  icon: LineChartIcon,
  component: LineChartWidget,
  configSchema: {
    metric: { type: 'metric-picker', required: true },
    aggregation: { type: 'select', options: ['sum', 'avg', 'count'], default: 'sum' },
    groupBy: { type: 'select', options: ['hour', 'day', 'week'], default: 'day' },
    showLegend: { type: 'boolean', default: true },
  },
  minWidth: 4,   // minimum grid columns
  minHeight: 3,
});
```

**Why registry pattern:** Add new widget types without modifying core. Custom widgets can be loaded as plugins.

---

## O — Optimizations (5 min)

### 1. Widget-Level Memoization

```typescript
// Each widget renders independently — only re-render when ITS data changes
const Widget = React.memo(function Widget({ config }: { config: WidgetConfig }) {
  const { data, loading, error } = useWidgetData(config);
  // ...
}, (prev, next) => {
  // Deep compare config, not just reference
  return JSON.stringify(prev.config) === JSON.stringify(next.config);
});
```

### 2. Virtualized Long Lists/Tables

```typescript
// Tables with 1000+ rows — virtualize
<TableWidget
  data={rows}
  renderRow={(row, style) => <div style={style}>{/* row content */}</div>}
  rowHeight={40}
  useVirtualization={rows.length > 100}
/>
```

### 3. Canvas-Based Charts for Large Datasets

```typescript
// SVG works for ~5000 points. Beyond that, switch to Canvas.
function LineChart({ data }) {
  const pointCount = data.reduce((sum, s) => sum + s.data.length, 0);
  
  if (pointCount > 5000) {
    return <CanvasLineChart data={data} />;  // 10x faster
  }
  return <SVGLineChart data={data} />;       // interactive, accessible
}
```

### 4. Smart Refresh Strategy

```typescript
// Only refresh visible widgets (IntersectionObserver)
function useWidgetData(config) {
  const [isVisible, ref] = useInView();
  
  return useQuery({
    queryKey: ['widget', config.id, ...],
    queryFn: fetchWidgetData,
    enabled: isVisible,  // don't fetch off-screen widgets
    refetchInterval: isVisible ? config.refreshInterval : false,
  });
}

// Pause refreshing when tab is inactive
useEffect(() => {
  const handleVisibility = () => {
    if (document.hidden) queryClient.pauseQueries();
    else queryClient.resumeQueries();
  };
  document.addEventListener('visibilitychange', handleVisibility);
  return () => document.removeEventListener('visibilitychange', handleVisibility);
}, []);
```

### 5. Progressive Rendering

```typescript
// Render widgets in priority order (visible first)
function Dashboard({ widgets }) {
  const sortedWidgets = widgets.sort((a, b) => a.y - b.y);  // top-to-bottom
  
  return (
    <GridLayout>
      {sortedWidgets.map((w, i) => (
        <Suspense fallback={<Skeleton />} key={w.id}>
          <LazyWidget config={w} priority={i < 4 ? 'high' : 'low'} />
        </Suspense>
      ))}
    </GridLayout>
  );
}
```

### 6. Lazy Load Heavy Widget Types

```typescript
// Chart libraries are HEAVY (50-200KB each)
const LineChart = React.lazy(() => import('./widgets/LineChart'));
const Heatmap = React.lazy(() => import('./widgets/Heatmap'));  // uses D3, heavy
const Table = React.lazy(() => import('./widgets/Table'));

// Only loaded when a widget of that type is actually used
```

---

## + Deep Dive (10 min)

### Handling Backend Slowness Gracefully

```typescript
function useWidgetData(config: WidgetConfig) {
  return useQuery({
    queryKey: ['widget', config.id, ...],
    queryFn: fetchWidgetData,
    
    // Show stale data while refetching — don't make user wait
    keepPreviousData: true,
    
    // Retry with exponential backoff
    retry: 3,
    retryDelay: attempt => Math.min(1000 * 2 ** attempt, 30000),
    
    // If stuck loading > 10s, show "slow network" warning
    queryFn: withTimeout(fetchWidgetData, 10000),
  });
}

// UI shows: "Last updated 2 minutes ago (refreshing...)"
// Better than: blank spinner for 30 seconds
```

### Error Handling Per Widget

```typescript
// Error boundary PER widget — one failure doesn't crash dashboard
<ErrorBoundary
  fallback={<WidgetErrorFallback />}
  onError={(error, info) => {
    logErrorToService(error, { widgetId, config });
  }}
>
  <Widget config={config} />
</ErrorBoundary>

function WidgetErrorFallback({ error, resetError }) {
  return (
    <div role="alert" className="widget-error">
      <p>This widget failed to load.</p>
      <button onClick={resetError}>Retry</button>
      <button onClick={() => removeWidget()}>Remove</button>
    </div>
  );
}
```

### Export Implementation

**CSV Export:**

```typescript
function exportToCSV(widget: WidgetConfig, data: WidgetData) {
  const rows = transformToRows(data);
  const csv = rows.map(row => row.map(escapeCSV).join(',')).join('\n');
  const blob = new Blob([csv], { type: 'text/csv' });
  downloadBlob(blob, `${widget.title}.csv`);
}
```

**PNG Export (chart image):**

```typescript
function exportToPNG(widgetId: string) {
  const widgetElement = document.getElementById(`widget-${widgetId}`);
  return html2canvas(widgetElement).then(canvas => {
    canvas.toBlob(blob => downloadBlob(blob, `widget.png`));
  });
}
```

**PDF Export (entire dashboard):**

```typescript
// Server-side for best quality
POST /api/dashboards/:id/export { format: 'pdf' }
// Server uses Puppeteer to render dashboard and generate PDF
// Returns { downloadUrl } when ready
```

### Date Range Performance

```typescript
// Large date ranges = expensive queries
// Enforce automatic aggregation based on range
function getOptimalGranularity(range: DateRange): 'minute' | 'hour' | 'day' {
  const days = (range.end - range.start) / (24 * 60 * 60 * 1000);
  
  if (days < 1)     return 'minute';   // under 1 day: minute-level
  if (days < 30)    return 'hour';     // under 30 days: hourly
  return 'day';                         // 30+ days: daily
}

// Client sends granularity with query, server aggregates accordingly
```

### Real-Time Update Strategy

**Problem:** 20 widgets × 5s polling = 240 requests/min per user. At 50K users = 12M req/min.

**Solution:** Push-based updates with smart batching.

```typescript
// Server-side: tracks which metrics each widget subscribes to
// When new data arrives, pushes to subscribed widgets only

// Client-side: one WS connection, receives targeted updates
ws.on('widget:update', ({ widgetId, data }) => {
  queryClient.setQueryData(['widget', widgetId, ...], data);
});
```

**Alternative for simpler cases:** SSE (Server-Sent Events) — one-way, simpler than WebSocket.

### Scalability — "What at 10x?"

| At 50K users | At 500K users | Change needed |
|-------------|---------------|---------------|
| Per-widget API queries | Aggregated materialized views | Pre-compute common queries at write time |
| 20 widgets × 5s polling | Push updates via WS | Reduces query load by 10-100x |
| Server-rendered exports | Queue-based export service | Async job with notification when ready |
| Single region | Multi-region | Replicate dashboards per region, route by user location |
| Raw event queries | Pre-aggregated cubes | Use OLAP cube (Druid, Pinot) for instant responses |

### Handling Edit Mode

```typescript
// When user enters edit mode:
// 1. Show grid overlay (visible drop zones)
// 2. Enable drag handles on each widget
// 3. Show delete buttons
// 4. Mark dashboard as "dirty" if any change
// 5. Autosave every 30s

function useEditMode() {
  const [isDirty, setIsDirty] = useState(false);
  
  // Warn before leaving with unsaved changes
  useBeforeUnload(isDirty, 'You have unsaved changes');
  
  // Autosave
  useDebouncedEffect(() => {
    if (isDirty) saveChanges();
  }, [dashboard], 2000);
}
```

### Accessibility

- Charts: alternative text descriptions, data table view toggle
- KPI cards: `role="region"` with labeled metrics
- Keyboard navigation for widget selection (Tab through, Enter to focus)
- Color: never rely on color alone (patterns, labels, tooltips)
- Announcing updates: `aria-live="polite"` for auto-refreshing KPIs

### Security

- **Row-level access:** User can only see data they're authorized for (backend enforces)
- **Dashboard sharing:** URL-based sharing with expiration + scope validation
- **XSS in widget titles:** Sanitize user-provided strings
- **Data leakage via export:** Server validates access before generating export

### Trade-offs Made

| Decision | Chose | Over | Because |
|----------|-------|------|---------|
| Data freshness | Near-real-time (5s) | Instant push | Simpler, sufficient for business metrics |
| Layout | react-grid-layout | Custom drag system | Battle-tested, handles edge cases |
| Charts | Recharts + canvas fallback | Custom SVG | Faster dev, canvas handles large data |
| Update mechanism | Polling + WS hybrid | Pure WS | Simpler for most widgets, WS for critical ones |
| Per-widget queries | Separate + batched | Single mega-query | Independent error handling, per-widget refresh |
| Widget types | Plugin registry | Hardcoded | Extensibility for custom widgets |

---

## Summary — Interview Presentation

**Opening:** "I'll design a real-time analytics dashboard for business users..."

**Key insights to hit:**
1. **Each widget is self-contained** — independent data fetching, error isolation
2. **Hybrid real-time strategy** — polling for most, WebSocket for critical KPIs
3. **Query batching** — 50ms window, one batch request instead of 20 parallel
4. **Smart refresh** — only visible widgets refresh, pause when tab inactive
5. **Canvas for large datasets** — SVG for < 5000 points, Canvas beyond that
6. **Per-widget error boundaries** — one widget's crash doesn't break the dashboard

**Your experience hook:**
> "In my dashboard work, I learned that [specific insight]. For example, we solved [real problem] by [specific approach]..."

**Closing:** "Main trade-offs: polling is simpler than push but adds load at scale — so for critical real-time KPIs I'd use WebSocket. Plugin widget system adds complexity but enables custom widgets without core changes. At 500K users, I'd pre-aggregate common queries into materialized views and move to pure push-based updates."

---

*Previous: [02 — Low-Code Builder](./02-low-code-builder.md)*
*Next: [04 — Autocomplete](./04-autocomplete.md)*
