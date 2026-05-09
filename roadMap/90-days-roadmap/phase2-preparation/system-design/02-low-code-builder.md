# System Design: Low-Code / No-Code Builder

> **Your second strongest problem** — you've worked on low-code builders. This problem tests architectural thinking, plugin systems, and state management with undo/redo. Asked at Webflow, Retool, Notion, Bubble, Airtable.

---

## R — Requirements (5 min)

### Questions to Ask the Interviewer

1. "What type of builder — websites, forms, dashboards, or apps?"
2. "Who are the users — developers, designers, or non-technical users?"
3. "Is the output code (export React/HTML) or runtime interpretation?"
4. "What's the component library — fixed set or plugin-based?"
5. "Do we need collaborative editing (like Figma)?"
6. "What devices does the preview need to support?"
7. "Is versioning/history required?"

### Stated Assumptions

> "I'll design a drag-and-drop website builder targeting non-technical users. Output is runtime-interpreted (stored as JSON config), with the ability to publish. Core features: drag-drop from component library, configure properties, responsive preview, undo/redo, save/load. I'll assume no real-time collaboration for MVP but call out where that would change the design."

### Functional Requirements (MVP)

- Component library (left panel) — drag components onto canvas
- Canvas (center) — visual editing, select/move/delete components
- Properties panel (right) — configure selected component
- Responsive preview (desktop/tablet/mobile)
- Undo/redo
- Save/load configurations (JSON)
- Publish (generate URL or embed)

### Non-Functional Requirements

- **Performance:** Preview updates < 100ms (instant feel)
- **Extensibility:** Add new components without core code changes (plugin system)
- **Reliability:** No data loss (auto-save every 10s)
- **UX:** Unlimited undo/redo within session

---

## A — Architecture (8 min)

### High-Level Layout

```
┌─────────────────────────────────────────────────────────────┐
│ Toolbar (Save, Publish, Undo/Redo, Device switcher)          │
├──────────────┬──────────────────────────────┬───────────────┤
│              │                              │               │
│ Component    │  Canvas (iframe or         │ Properties    │
│ Library      │  isolated React tree)        │ Panel         │
│              │                              │               │
│ - Layout     │  ┌────────────────────┐    │ - Selected    │
│ - Forms      │  │                    │    │   component   │
│ - Media      │  │  Rendered Preview  │    │ - Props form  │
│ - Typography │  │                    │    │ - Styles      │
│              │  │                    │    │ - Actions     │
│ (Drag from   │  └────────────────────┘    │               │
│  here)       │                              │ (Changes     │
│              │                              │  reflect     │
│              │                              │  instantly)  │
└──────────────┴──────────────────────────────┴───────────────┘
```

### Component Tree

```
<BuilderApp>
├── <Toolbar>
│   ├── <SaveButton />
│   ├── <PublishButton />
│   ├── <UndoRedoButtons />
│   └── <DeviceSwitcher />            (desktop/tablet/mobile)
├── <ComponentLibrary>                 (draggable source)
│   ├── <CategoryTabs />
│   └── <ComponentCard />              (× N — draggable)
├── <Canvas>                           (drop target)
│   ├── <SelectionOverlay />           (highlights selected)
│   ├── <DropIndicator />              (shows drop position)
│   └── <ComponentRenderer>            (recursive)
│       └── <RegisteredComponent />    (from registry)
├── <PropertiesPanel>
│   ├── <PropsEditor />                (dynamic form from schema)
│   ├── <StyleEditor />                (padding, margin, colors)
│   └── <ActionsEditor />              (on-click, on-submit)
└── <PreviewModal />                   (full-screen preview)
```

### Key Architectural Decisions

**1. Plugin-Based Component Registry**

```typescript
// Core builder doesn't know about specific components
// Components are registered at runtime
ComponentRegistry.register({
  type: 'button',
  category: 'form',
  name: 'Button',
  icon: ButtonIcon,
  component: ButtonComponent,
  schema: {
    label: { type: 'string', default: 'Click me' },
    variant: { type: 'select', options: ['primary', 'secondary'], default: 'primary' },
    onClick: { type: 'action' },
  },
  defaultProps: { label: 'Click me', variant: 'primary' },
});
```

**Why:** New components added without touching core. Third-party plugins possible.

**2. Config → Render Pattern**

```
User drags Button → CanvasState updates (JSON config) → Preview re-renders
      ↓
  State Tree: { type: 'button', props: {...}, children: [] }
      ↓
  ComponentRenderer reads state → looks up in registry → renders React component
```

**3. Iframe Isolation for Preview (Optional)**

- Pros: CSS isolation, can test embed behavior, multiple device frames simultaneously
- Cons: Complex state sync, performance overhead
- Decision: Start without iframe, add if needed

### Data Flow

```
┌──────────────┐      ┌──────────────┐      ┌──────────────┐
│ User Action  │ ───→ │ Command      │ ───→ │ State Store  │
│ (drag, edit) │      │ (with undo)  │      │ (Zustand)    │
└──────────────┘      └──────────────┘      └──────────────┘
                                                    │
                                                    ↓
                                            ┌──────────────┐
                                            │ Canvas       │
                                            │ Re-renders   │
                                            └──────────────┘
```

---

## D — Data Model (7 min)

### Core Types

```typescript
// The entire design is a tree of ComponentNodes
interface ComponentNode {
  id: string;                        // unique within document
  type: string;                      // 'button', 'text', 'container'
  props: Record<string, any>;        // component-specific props
  styles: StyleObject;               // padding, margin, colors
  children: ComponentNode[];         // nested components
  parentId: string | null;
}

interface StyleObject {
  // Responsive styles per breakpoint
  desktop?: CSSProperties;
  tablet?: CSSProperties;
  mobile?: CSSProperties;
}

interface Document {
  id: string;
  name: string;
  version: number;
  root: ComponentNode;               // root of the tree
  globalStyles: GlobalStyles;
  assets: Asset[];                   // uploaded images, fonts
  createdAt: number;
  updatedAt: number;
}

// Component schema (for plugin registration)
interface ComponentSchema {
  type: string;
  category: 'layout' | 'form' | 'media' | 'typography';
  name: string;
  icon: React.ComponentType;
  component: React.ComponentType;
  schema: PropSchema;                // drives the properties panel
  defaultProps: Record<string, any>;
  canHaveChildren: boolean;
  allowedChildren?: string[];        // e.g., Form only accepts FormField
}

interface PropSchema {
  [propName: string]: {
    type: 'string' | 'number' | 'boolean' | 'select' | 'color' | 'action' | 'image';
    label?: string;
    default?: any;
    options?: Array<{ label: string; value: any }>;
    validation?: { required?: boolean; min?: number; max?: number };
  };
}
```

### Application State

```typescript
interface BuilderState {
  // Document (the design)
  document: Document;
  
  // UI State
  selectedNodeId: string | null;
  hoveredNodeId: string | null;
  activeDevice: 'desktop' | 'tablet' | 'mobile';
  
  // History (undo/redo)
  history: {
    past: Document[];      // previous states
    future: Document[];    // undone states (for redo)
  };
  
  // Drag state
  draggingComponent: ComponentSchema | null;   // from library
  draggingNodeId: string | null;               // moving existing node
  dropTarget: { nodeId: string; position: 'before' | 'after' | 'inside' } | null;
  
  // Persistence
  isDirty: boolean;                            // unsaved changes
  lastSavedAt: number;
  saveStatus: 'idle' | 'saving' | 'error';
}
```

### Why Tree Structure?

UIs are naturally hierarchical — a page contains sections, which contain rows, which contain components. A tree maps perfectly:

```typescript
// Example document JSON
{
  id: 'root',
  type: 'container',
  children: [
    {
      id: 'header',
      type: 'navbar',
      children: [
        { id: 'logo', type: 'image', props: { src: '...' } },
        { id: 'nav', type: 'menu', children: [...] }
      ]
    },
    {
      id: 'hero',
      type: 'section',
      children: [
        { id: 'title', type: 'heading', props: { text: 'Welcome' } },
        { id: 'cta', type: 'button', props: { label: 'Get Started' } }
      ]
    }
  ]
}
```

---

## I — Interface / API Design (10 min)

### REST API

```typescript
// Documents
GET    /api/documents                  → Document[]
GET    /api/documents/:id              → Document
POST   /api/documents                  → Document (created)
PUT    /api/documents/:id              → Document (updated)
DELETE /api/documents/:id              → void

// Autosave (debounced from client)
PATCH  /api/documents/:id/autosave     → { version: number, savedAt: number }

// Publish
POST   /api/documents/:id/publish      → { url: string, publishedAt: number }

// Assets (images, fonts)
POST   /api/assets/upload              → { url: string, id: string }

// Plugin registry (for 3rd-party components)
GET    /api/components                 → ComponentSchema[]
```

### Core Hook APIs

```typescript
// Main builder hook — orchestrates everything
function useBuilder() {
  return {
    // Document access
    document: Document;
    selectedNode: ComponentNode | null;
    
    // Node operations (all dispatched through command system)
    addNode: (parentId: string, node: ComponentNode, position?: number) => void;
    updateNode: (id: string, updates: Partial<ComponentNode>) => void;
    deleteNode: (id: string) => void;
    moveNode: (id: string, newParentId: string, position: number) => void;
    duplicateNode: (id: string) => void;
    
    // Selection
    selectNode: (id: string | null) => void;
    
    // History
    undo: () => void;
    redo: () => void;
    canUndo: boolean;
    canRedo: boolean;
    
    // Persistence
    save: () => Promise<void>;
    publish: () => Promise<string>;  // returns URL
    saveStatus: 'idle' | 'saving' | 'error';
  };
}

// Drag and drop
function useDragAndDrop() {
  return {
    startDrag: (source: 'library' | 'canvas', data: ComponentSchema | string) => void;
    updateDropTarget: (target: DropTarget | null) => void;
    endDrag: () => void;
    isDragging: boolean;
    dropTarget: DropTarget | null;
  };
}

// Registry
function useComponentRegistry() {
  return {
    getAll: () => ComponentSchema[];
    getByType: (type: string) => ComponentSchema | undefined;
    register: (schema: ComponentSchema) => void;
    unregister: (type: string) => void;
  };
}
```

### Command Pattern (for Undo/Redo)

```typescript
// Every mutation is a Command — can be executed and reverted
interface Command {
  type: string;
  execute: (state: BuilderState) => BuilderState;
  undo: (state: BuilderState) => BuilderState;
}

class AddNodeCommand implements Command {
  constructor(
    private parentId: string,
    private node: ComponentNode,
    private position: number
  ) {}
  
  execute(state: BuilderState) {
    return insertNode(state, this.parentId, this.node, this.position);
  }
  
  undo(state: BuilderState) {
    return removeNode(state, this.node.id);
  }
}

class UpdatePropsCommand implements Command {
  private previousProps: Record<string, any>;
  
  constructor(
    private nodeId: string,
    private newProps: Record<string, any>
  ) {}
  
  execute(state: BuilderState) {
    this.previousProps = findNode(state, this.nodeId).props;
    return updateNodeProps(state, this.nodeId, this.newProps);
  }
  
  undo(state: BuilderState) {
    return updateNodeProps(state, this.nodeId, this.previousProps);
  }
}

// History manager
class HistoryManager {
  private past: Command[] = [];
  private future: Command[] = [];
  
  execute(command: Command, state: BuilderState) {
    const newState = command.execute(state);
    this.past.push(command);
    this.future = [];  // clear redo stack on new action
    return newState;
  }
  
  undo(state: BuilderState) {
    const command = this.past.pop();
    if (!command) return state;
    this.future.push(command);
    return command.undo(state);
  }
  
  redo(state: BuilderState) {
    const command = this.future.pop();
    if (!command) return state;
    this.past.push(command);
    return command.execute(state);
  }
}
```

### Why Command Pattern Over State Snapshots?

| Approach | Memory | Granularity | Complex operations |
|----------|--------|-------------|-------------------|
| State snapshots (save full doc) | Heavy (copies whole tree) | Coarse (undo whole action) | Easy |
| Command pattern | Lightweight (just changes) | Fine (undo specific op) | Requires thought |

**For complex documents:** Command pattern wins. For simple state: snapshots are fine.

### Dynamic Properties Panel

The properties panel is generated from each component's schema:

```typescript
function PropertiesPanel({ node }: { node: ComponentNode }) {
  const schema = registry.getByType(node.type);
  if (!schema) return null;
  
  return (
    <div>
      {Object.entries(schema.schema).map(([propName, propSchema]) => {
        // Render correct input based on type
        switch (propSchema.type) {
          case 'string':
            return <TextInput key={propName} label={propSchema.label} ... />;
          case 'color':
            return <ColorPicker key={propName} ... />;
          case 'select':
            return <Select key={propName} options={propSchema.options} ... />;
          case 'action':
            return <ActionEditor key={propName} ... />;
          // etc.
        }
      })}
    </div>
  );
}
```

**Key insight:** The properties panel is DATA-DRIVEN. Add a new component with a new schema → properties panel automatically knows how to edit it.

---

## O — Optimizations (5 min)

### 1. Canvas Re-render Optimization

```typescript
// ❌ Bad: any change re-renders entire canvas
<Canvas>
  {renderTree(document.root)}
</Canvas>

// ✅ Good: only changed subtree re-renders
const ComponentNode = React.memo(function ComponentNode({ nodeId }) {
  const node = useNode(nodeId);  // subscribes only to this node
  const children = useNodeChildren(nodeId);
  
  return renderNode(node, children);
}, (prev, next) => prev.nodeId === next.nodeId);
```

Use Zustand selectors to subscribe to specific node changes:

```typescript
const node = useBuilderStore(state => state.nodes[nodeId]);
// Only re-renders when THIS node changes
```

### 2. Debounced Property Updates

```typescript
// User typing in text input — don't dispatch command on every keystroke
function TextPropEditor({ nodeId, propName }) {
  const value = useNode(nodeId).props[propName];
  const [localValue, setLocalValue] = useState(value);
  
  const debouncedUpdate = useMemo(
    () => debounce((newValue) => {
      dispatchCommand(new UpdatePropsCommand(nodeId, { [propName]: newValue }));
    }, 300),
    [nodeId, propName]
  );
  
  return (
    <input
      value={localValue}
      onChange={e => {
        setLocalValue(e.target.value);
        debouncedUpdate(e.target.value);  // only fires after user stops typing
      }}
    />
  );
}
```

### 3. Code Splitting Components

```typescript
// Load component implementations on demand
const LazyChart = React.lazy(() => import('./components/Chart'));
const LazyForm = React.lazy(() => import('./components/Form'));

// Registry uses lazy imports
registry.register({
  type: 'chart',
  component: LazyChart,  // Not loaded until used
  // ...
});
```

### 4. Canvas Virtualization (for huge documents)

If documents have 1000+ nodes, only render visible ones:
- Use IntersectionObserver to detect off-screen components
- Render placeholder for off-screen, real component when visible

### 5. Auto-Save with Debouncing

```typescript
// Save 2 seconds after last change, but cap at 10s max delay
const { autoSave } = useAutoSave({
  onSave: (doc) => api.saveDocument(doc),
  debounce: 2000,
  maxDelay: 10000,
});
```

---

## + Deep Dive (10 min)

### Handling Collaborative Editing (if required)

For Figma-style real-time collaboration:

**Approach 1: CRDT (Conflict-free Replicated Data Types)**
- Libraries: Yjs, Automerge
- Every change is a CRDT operation that merges deterministically
- No central conflict resolution needed
- Pros: Truly offline-first, peer-to-peer possible
- Cons: Complex, larger payload sizes

**Approach 2: Operational Transformation (OT)**
- What Google Docs uses
- Server transforms operations based on order received
- Pros: Smaller payloads
- Cons: Requires central server, complex transformation logic

**For our builder, I'd use Yjs + WebSocket:**

```typescript
import * as Y from 'yjs';
import { WebsocketProvider } from 'y-websocket';

const ydoc = new Y.Doc();
const provider = new WebsocketProvider('wss://api.example.com', docId, ydoc);

// Shared tree structure
const yRoot = ydoc.getMap('root');

// All users see same state, merged automatically
yRoot.set('children', Y.Array.from([...]));
```

### Generating Production Code (Export)

```typescript
function generateReactCode(node: ComponentNode): string {
  const schema = registry.getByType(node.type);
  const componentName = schema.name;
  
  const props = Object.entries(node.props)
    .map(([key, value]) => `${key}={${JSON.stringify(value)}}`)
    .join(' ');
  
  if (node.children?.length) {
    const childrenCode = node.children.map(generateReactCode).join('\n');
    return `<${componentName} ${props}>\n${childrenCode}\n</${componentName}>`;
  }
  
  return `<${componentName} ${props} />`;
}
```

**Better approach:** Generate an AST, then use a code generator (Babel's `@babel/generator`) for proper formatting, imports, and type safety.

### Performance at Scale (Large Documents)

| Document Size | Challenges | Solutions |
|--------------|-----------|-----------|
| < 100 nodes | None | Normal rendering |
| 100-500 | Slow initial render | React.memo on node components |
| 500-1000 | Laggy interactions | Virtualize canvas, selective subscriptions |
| 1000+ | Unusable without optimization | Web Workers for parse/save, IndexedDB for autosave |

### Plugin System (Third-Party Components)

```typescript
// Plugins load dynamically from URL
async function loadPlugin(url: string) {
  const module = await import(/* @vite-ignore */ url);
  const pluginSchema = module.default as ComponentSchema;
  
  // Validate schema
  if (!isValidSchema(pluginSchema)) throw new Error('Invalid plugin');
  
  // Sandbox the component (iframe or Web Worker)
  const SandboxedComponent = createSandbox(pluginSchema.component);
  
  // Register
  registry.register({ ...pluginSchema, component: SandboxedComponent });
}
```

**Security considerations:**
- Sandbox plugins (iframe with CSP, or Web Worker)
- Validate schema before registration
- Limit API surface plugins can access
- Code review third-party plugins before allowing in marketplace

### Versioning & History

```typescript
// Every save creates a new version
interface DocumentVersion {
  id: string;
  documentId: string;
  version: number;
  snapshot: Document;
  message?: string;         // like git commit message
  createdBy: string;
  createdAt: number;
}

// API
GET    /api/documents/:id/versions        → DocumentVersion[]
GET    /api/documents/:id/versions/:v     → Document
POST   /api/documents/:id/restore/:v      → Document  // rollback
```

### Error Boundaries Around User Components

```typescript
// Wrap each user component in error boundary
<NodeErrorBoundary>
  <UserComponent {...props}>
    {children}
  </UserComponent>
</NodeErrorBoundary>

// If a custom component crashes:
// - Don't crash the entire builder
// - Show error placeholder in that node's slot
// - Log to Sentry
// - Offer to edit props or remove the node
```

### Accessibility

- Canvas components: full keyboard navigation (Tab through nodes, arrows to move)
- Properties panel: all inputs labeled, errors announced via ARIA
- Drag and drop: keyboard alternative (select + arrow keys to move)
- Screen reader: announce selected component name and position

### Security

- **XSS in user content:** Sanitize text content, validate color values, allowlist URL schemes
- **Stored XSS in saved docs:** Re-sanitize on render (not just on input)
- **Plugin sandboxing:** iframe with sandbox attribute, restricted CSP
- **Auth for published pages:** Optional password protection, domain restrictions

### Trade-offs Made

| Decision | Chose | Over | Because |
|----------|-------|------|---------|
| State representation | JSON tree | Raw HTML | Serializable, platform-independent, easier undo |
| Undo/redo | Command pattern | State snapshots | Memory efficient for large docs |
| Components | Plugin registry | Hardcoded list | Extensible, supports third-party |
| Preview | Same React tree | Iframe | Simpler state sync, faster updates |
| Collaboration | Out of scope (MVP) | Real-time | Complexity — would use Yjs if required |
| Code generation | Runtime interpret | Compile to code | Faster iteration, no build step |

---

## Summary — Interview Presentation

**Opening:** "I'll design a drag-and-drop website builder for non-technical users..."

**Key insights to hit:**
1. **JSON tree representation** — everything is a ComponentNode with children
2. **Plugin-based component registry** — extensible, third-party friendly
3. **Schema-driven properties panel** — data-driven UI, no hardcoded forms
4. **Command pattern for undo/redo** — memory efficient vs snapshots
5. **Data flow:** User action → Command → State → Re-render (unidirectional)

**Your experience hook:**
> "I've built low-code builders in production. One lesson: [specific insight from your work]. For example, we handled [problem] by [solution]..."

**Closing:** "The main trade-offs: command pattern adds complexity but saves memory for large docs. Plugin registry enables extensibility but requires sandboxing for security. If adding real-time collaboration, I'd integrate Yjs — it handles conflict resolution automatically via CRDTs. At 100+ concurrent editors, I'd move state sync to a dedicated server with Redis pub/sub."

---

*Previous: [01 — Real-Time Chat](./01-real-time-chat.md)*
*Next: [03 — Real-Time Dashboard](./03-realtime-dashboard.md)*
