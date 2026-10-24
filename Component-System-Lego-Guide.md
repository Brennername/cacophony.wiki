# UI Component System ("Lego Instructions")

This guide provides architectural instructions for building user interfaces in Cacophony. All components are implemented as standalone Angular components following mobile-first design and WCAG 2.1 AA accessibility guidelines.

Contributors and models assembling new views must snap these pre-built components together rather than declaring ad-hoc CSS styles.

## Reusable Components Overview

| Component Selector | Purpose | Mobile Behavior |
| :--- | :--- | :--- |
| `app-scrollable-tabs` | Horizontal tab strip with touch scroll and pinned action controls | Momentum touch scroll, hidden scrollbars |
| `app-collapsible-sidebar` | Navigation sidebar with compact mode and shortcuts | Off-canvas drawer with backdrop overlay |
| `app-metric-card` | Telemetry indicator with status coloring and trend metrics | Fluid responsive width (100% on mobile) |
| `app-terminal-panel` | High-throughput ANSI log viewer with copy and scroll lock | Pinned touch controls, auto-scroll lock |

---

## 1. `app-scrollable-tabs`

Horizontal tab strip supporting dynamic additions, close buttons, count badges, and touch-scrolling.

### Interface
```typescript
export interface TabItem {
  id: string;
  label: string;
  icon?: string;
  badge?: string | number;
  closable?: boolean;
}
```

### Usage
```html
<app-scrollable-tabs
  [tabs]="tabList"
  [(activeTabId)]="selectedTabId"
  [allowAdd]="true"
  (tabSelected)="onTabSelected($event)"
  (tabClosed)="onTabClosed($event)"
  (tabAdded)="onTabAdded()">
</app-scrollable-tabs>
```

---

## 2. `app-collapsible-sidebar`

Navigation sidebar supporting an expanded state, a collapsed 64px icon state on desktop, and an off-canvas drawer on mobile.

### Interface
```typescript
export interface MenuItem {
  id: string;
  label: string;
  icon: string;
  route?: string;
  badge?: string | number;
  adminOnly?: boolean;
}

export interface MenuGroup {
  title?: string;
  items: readonly MenuItem[];
}
```

### Usage
```html
<app-collapsible-sidebar
  [menuGroups]="navigationGroups"
  [(collapsed)]="isSidebarCollapsed"
  [userProfile]="currentUser"
  (itemSelected)="navigateTo($event)"
  (logout)="onLogout()">
</app-collapsible-sidebar>
```

---

## 3. `app-metric-card`

Status telemetry card using standardized HSL color tokens for nominal, warning, and critical states.

### Usage
```html
<app-metric-card
  title="Active Workers"
  [value]="4"
  unit="nodes"
  status="nominal"
  subtitle="All local Ollama models responding">
</app-metric-card>

<app-metric-card
  title="Memory Saturation"
  [value]="87.4"
  unit="%"
  status="warning"
  subtitle="Approaching GC threshold">
</app-metric-card>
```

---

## 4. `app-terminal-panel`

Terminal output streaming panel with ANSI color rendering, scroll lock, and clipboard copy.

### Usage
```html
<app-terminal-panel
  title="Compilation Output"
  [rawOutput]="buildLogOutput"
  [maxLines]="1000"
  [tokenRate]="28.4"
  (cleared)="onClearTerminal()">
</app-terminal-panel>
```

---

## Standard Composition Recipe: Inspector View

```html
<div class="inspector-layout">
  <header class="inspector-header">
    <app-scrollable-tabs
      [tabs]="editorTabs"
      [(activeTabId)]="activeFileId">
    </app-scrollable-tabs>
  </header>

  <main class="inspector-body">
    <section class="telemetry-bar">
      <app-metric-card
        title="Diagnostic Errors"
        [value]="errorCount"
        [status]="errorCount === 0 ? 'nominal' : 'critical'">
      </app-metric-card>
    </section>

    <section class="console-output">
      <app-terminal-panel
        title="Test Runner Log"
        [rawOutput]="testLog">
      </app-terminal-panel>
    </section>
  </main>
</div>
```

---
