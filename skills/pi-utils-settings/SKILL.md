---
name: pi-utils-settings
description: Guide for using @aliou/pi-utils-settings to add persistent settings to pi extensions. Use when implementing config loading, settings UI, migrations, scopes, or TUI components (ArrayEditor, PathArrayEditor, SectionedSettings) for a pi extension.
---

# pi-utils-settings

Shared settings infrastructure for pi extensions. Provides JSON config with scoped persistence, draft-based settings UI, and reusable TUI components.

## Quick Start

### 1. Define config types

Two types: a partial user-facing schema and a fully-resolved internal schema.

```typescript
// config.ts
import { bindProjectConfig, ConfigLoader } from "@aliou/pi-utils-settings";

// User-facing: all fields optional (stored on disk)
interface MyConfig {
  features?: { darkMode?: boolean };
  tags?: string[];
}

// Internal: all fields required (defaults applied)
interface ResolvedConfig {
  features: { darkMode: boolean };
  tags: string[];
}

const defaults: ResolvedConfig = {
  features: { darkMode: false },
  tags: [],
};

export const configLoader = new ConfigLoader<MyConfig, ResolvedConfig>(
  "my-extension", // file name: ~/.pi/agent/extensions/my-extension.json (global)
  defaults,       //            .pi/extensions/my-extension.json (local)
);

// In extension activate():
await configLoader.load();
bindProjectConfig(pi, configLoader);
const config = configLoader.getConfig();
```

Bind immediately after loading, before other `session_start` handlers. Trust follows Pi: `ctx.isProjectTrusted()` for settings in `ctx.cwd`, Pi's saved trust decisions for settings in a parent folder. Untrusted files are ignored without reading or writing them; Local settings cannot be edited or saved. Use `/trust` in the folder with the settings and restart Pi to apply them. Without binding, project state stays `"pending"`.

### 2. Register settings command

```typescript
import { registerSettingsCommand } from "@aliou/pi-utils-settings";

registerSettingsCommand<MyConfig, ResolvedConfig>(pi, {
  commandName: "my-ext:settings",
  title: "My Extension Settings",
  configStore: configLoader,
  buildSections: (tabConfig, resolved) => [
    {
      label: "General",
      items: [
        {
          id: "features.darkMode",
          label: "Dark mode",
          description: "Enable dark theme",
          currentValue: (tabConfig?.features?.darkMode ?? resolved.features.darkMode) ? "on" : "off",
          values: ["on", "off"],
        },
      ],
    },
  ],
  // Required for non-string config values. The default handler stores
  // raw strings ("on"/"off"), but booleans need explicit conversion.
  // Return null for unhandled IDs.
  onSettingChange: (id, newValue, config) => {
    const updated = structuredClone(config);
    if (id === "features.darkMode") {
      updated.features ??= {};
      updated.features.darkMode = newValue === "on";
      return updated;
    }
    return null;
  },
});
```

The `buildSections` callback receives a third `ctx` argument:

```typescript
buildSections: (tabConfig, resolved, ctx) => { ... }
// ctx.setDraft(config)          — store a draft for the active scope
// ctx.scope                     — current scope ("global" | "local" | "memory")
// ctx.isInherited(path)         — true if the dotted path has no value in the current scope
// ctx.theme                     — SettingsTheme (works as both SettingsListTheme and full Theme)
```

### Extra top-level tabs (non-scope)

Use `extraTabs` when you need tabs like `Examples`, `Help`, or `Presets` that are not tied to a specific scope.

```typescript
import { registerSettingsCommand, type ExtraSettingsTab } from "@aliou/pi-utils-settings";

const extraTabs: ExtraSettingsTab<MyConfig, ResolvedConfig>[] = [
  {
    id: "examples",
    label: "Examples",
    // buildSections context: { resolved, setDraftForScope, getDraftForScope,
    //   getRawForScope, enabledScopes, theme }
    buildSections: ({ resolved, enabledScopes, getRawForScope }) => [
      {
        label: "Info",
        items: [
          {
            id: "examples.scopes",
            label: "Enabled scopes",
            currentValue: enabledScopes.join(", "),
          },
          {
            id: "examples.theme",
            label: "Dark mode",
            currentValue: resolved.features.darkMode ? "on" : "off",
          },
          {
            id: "examples.global",
            label: "Global config",
            currentValue: getRawForScope("global") ? "present" : "missing",
          },
        ],
      },
    ],
  },
];

registerSettingsCommand<MyConfig, ResolvedConfig>(pi, {
  commandName: "my-ext:settings",
  title: "My Extension Settings",
  configStore: configLoader,
  extraTabs,
  buildSections: (tabConfig, resolved, ctx) => {
    // scope-tab builder (unchanged)
    return [];
  },
});
```

`Ctrl+S` semantics stay the same: only dirty scope drafts are saved. Extra tabs can mutate scope drafts via `setDraftForScope(...)` (typically from submenu callbacks).

For value-cycling items (`values`) in an extra tab, add `onSettingChange` to the extra tab and choose the target scope explicitly. `applySettingChangeToScope(...)` reuses the command-level `onSettingChange` handler, falling back to default dotted-path string storage when that handler returns `null`.

```typescript
const extraTabs: ExtraSettingsTab<MyConfig, ResolvedConfig>[] = [
  {
    id: "presets",
    label: "Presets",
    buildSections: ({ getDraftForScope, getRawForScope }) => {
      const config = getDraftForScope("global") ?? getRawForScope("global");
      return [
        {
          label: "Presets",
          items: [
            {
              id: "features.darkMode",
              label: "Dark mode",
              currentValue: config?.features?.darkMode ? "on" : "off",
              values: ["on", "off"],
            },
          ],
        },
      ];
    },
    onSettingChange: (id, newValue, ctx) => {
      ctx.applySettingChangeToScope("global", id, newValue);
    },
  },
];
```

## Scopes

ConfigLoader supports three scopes, merged lowest-to-highest priority:

| Scope    | Path                                         | Persisted |
|----------|----------------------------------------------|-----------|
| `global` | `~/.pi/agent/extensions/{name}.json`         | Yes       |
| `local`  | `{project}/.pi/extensions/{name}.json`       | Yes       |
| `memory` | In-memory only                               | No        |

Default: `["global", "local"]`. Configure via `scopes` option:

```typescript
new ConfigLoader("my-ext", defaults, {
  scopes: ["global", "memory"], // no local scope
});
```

The settings UI shows one tab per enabled scope. You can also add non-scope top-level tabs with `extraTabs`. Tab/Shift+Tab switches across all tabs.

## Adding Settings Items

Each item needs `id`, `label`, and `currentValue`. For interaction, provide either:

- `values`: Array of allowed string values (cycles on Enter/Space) — for toggles and enums
- `submenu`: Factory `(currentValue, done) => Component` — for complex editors (arrays, objects, fuzzy selectors)

`description` is optional and shown below the list when the item is selected.

The default change handler stores all values as raw strings (e.g., `"on"/"off"`, `"pnpm"`). Use `onSettingChange` to convert display values to the correct storage types (booleans, numbers, etc.). Return the updated config, or `null` for unhandled IDs:

```typescript
onSettingChange: (id, newValue, config) => {
  const updated = structuredClone(config);
  if (id === "refreshInterval") {
    updated.refreshInterval = parseInt(newValue, 10);
    return updated;
  }
  return null;
},
```

### Submenu Items

For arrays or complex values, use `submenu` instead of `values`. Inside `buildSections`, use `ctx.theme` (a `SettingsTheme` that works as both `SettingsListTheme` and full `Theme`). The submenu factory also receives a `{ requestRender, hideHint }` context so async submenus can request a redraw once data is ready. `done(value)` commits and closes the submenu, `done(undefined)` cancels. To chain into another item, call `done(value, { navigateTo: otherItemId })` (`SubmenuDoneOptions`): `SectionedSettings` closes the submenu, selects the target, and auto-activates it exactly like pi-tui's `SettingsList` — a submenu target opens, a `values` target cycles (firing `onChange`), a plain target is just selected, and unknown ids re-activate the current item. `SectionedSettings.selectItem(id)` moves the cursor programmatically (no-op for unknown ids). `hideHint` is true when the host panel renders its own controls line; submenus with a built-in hint footer (like `SettingsDetailEditor`) should forward it (`hideHint: submenuCtx.hideHint`) and implement `getShortcuts()` so the panel shows exactly one shortcut line, accurate for the active submenu:

```typescript
import { ArrayEditor, PathArrayEditor } from "@aliou/pi-utils-settings";

// Inside buildSections(tabConfig, resolved, ctx):
const current = tabConfig ?? ({} as MyConfig);
const tags = current.tags ?? resolved.tags;

// ... in items array:
{
  id: "tags",
  label: "Tags",
  currentValue: `${tags.length} items`,
  submenu: (_val, done, submenuCtx) =>
    new ArrayEditor({
      label: "Tags",
      items: [...tags],
      theme: ctx.theme,
      // Forward the host's flag: the panel renders the single controls
      // line, so the editor hides its own footer and exposes shortcuts
      // through getShortcuts().
      hideHint: submenuCtx.hideHint,
      onSave: (items) => {
        ctx.setDraft({ ...current, tags: items });
        done(`${items.length} items`);
      },
      onDone: () => done(undefined), // undefined = no change
    }),
}
```

`PathArrayEditor` is identical but adds Tab completion for filesystem paths. Accepts optional `validatePath` hook.

These submenu components (`ArrayEditor`, `PathArrayEditor`, `FuzzySelector`, `FuzzyMultiSelector`, `SettingsDetailEditor`) render unframed — a plain title line followed by the body, no border — so they sit cleanly inside the host panel's own border. Each implements `getShortcuts()` per internal mode (list vs add/edit input, search vs no-matches) and accepts a `hideHint` option that suppresses its own shortcut footer. `FuzzyMultiSelector` keeps its existing `showHints` option (default true); `hideHint` wins over it when both are set.

For submenus that need to fetch remote data before showing the real editor, return a small wrapper that loads in the background and calls `requestRender()` when ready:

```typescript
import type { Component } from "@earendil-works/pi-tui";
import { Key, matchesKey } from "@earendil-works/pi-tui";
import { FuzzySelector } from "@aliou/pi-utils-settings";

function sleep(ms: number): Promise<void> {
  return new Promise((resolve) => setTimeout(resolve, ms));
}

async function loadRemoteThemes(): Promise<string[]> {
  // Replace with a real fetch or subprocess call.
  await sleep(2000);
  return ["dark", "light", "solarized-dark", "nord"];
}

// ... in items array:
{
  id: "appearance.remoteTheme",
  label: "Remote theme",
  currentValue: theme,
  submenu: (_val, done, { requestRender, hideHint }) => {
    class AsyncThemePicker implements Component {
      private editor: FuzzySelector | null = null;

      constructor() {
        void loadRemoteThemes().then((themes) => {
          this.editor = new FuzzySelector({
            label: "Remote Theme",
            items: themes,
            currentValue: theme,
            theme: ctx.theme,
            hideHint,
            onSelect: (selected) => {
              const updated: MyConfig = {
                ...current,
                appearance: { ...current.appearance, theme: selected },
              };
              ctx.setDraft(updated);
              done(selected);
            },
            onDone: () => done(undefined),
          });
          requestRender();
        });
      }

      render(width: number): string[] {
        return this.editor?.render(width) ?? [ctx.theme.hint("  (loading remote themes...)")];
      }

      // Forward shortcuts so the panel's controls line stays
      // accurate once the editor is ready.
      getShortcuts(): string | undefined {
        return this.editor?.getShortcuts();
      }

      handleInput(data: string): void {
        if (this.editor === null && matchesKey(data, Key.escape)) {
          done(undefined);
          return;
        }
        this.editor?.handleInput?.(data);
      }

      invalidate(): void {
        this.editor?.invalidate?.();
      }
    }

    return new AsyncThemePicker();
  },
}
```

When building components outside `registerSettingsCommand` (e.g., inside `ctx.ui.custom`), use `getSettingsTheme(theme)` to create a combined theme:

```typescript
import { getSettingsTheme } from "@aliou/pi-utils-settings";

// Inside ctx.ui.custom((_tui, uiTheme, _kb, done) => { ... })
const settingsTheme = getSettingsTheme(uiTheme);
```

## Migrations

Transform config on load. Applied in order; if any run, the result is saved back to disk.

```typescript
import { type Migration } from "@aliou/pi-utils-settings";

const migrations: Migration<MyConfig>[] = [
  {
    name: "rename-field",
    shouldRun: (config) => "oldField" in config,
    run: (config, _filePath) => {
      const { oldField, ...rest } = config as any;
      return { ...rest, newField: oldField };
    },
  },
];

new ConfigLoader("my-ext", defaults, { migrations });
```

### Versioned migrations

Declare a monotonic `version` on each migration: a non-negative integer or a semver string (e.g. the extension's package version, `"1.2.0"`; minor/patch may be omitted, no prerelease tags). All versioned migrations in one loader must use the same scheme — mixing integers and semver strings throws at construction. `shouldRun` then defaults to "config version < migration version", and the loader stamps the config file with the highest applied version. `shouldRun`, `run`, and the message factory receive a `MigrationContext` (`filePath`, `fromVersion`, `toVersion`, `appliedMigrations`).

Semver is for new extensions or a fresh baseline: a config already stamped with integer `3` reads as `3.0.0` under a semver loader, which is above `"1.2.0"`, so existing integer-stamped extensions should keep integers (or gate the first semver migration with an explicit `shouldRun`).

```typescript
const migrations: Migration<MyConfig>[] = [
  {
    name: "v1-features",
    version: 1,
    run: (c) => ({ ...c, features: {} }),
  },
  {
    name: "v2-rename-field",
    version: 2,
    run: (c, _filePath, ctx) => {
      // ctx.appliedMigrations === ["v1-features"] when chained
      const { oldField, ...rest } = c as any;
      return { ...rest, newField: oldField };
    },
  },
];

configLoader.getVersion(); // highest stamped version across scopes
```

A migration with neither `version` nor `shouldRun` throws at construction. Provide both to gate on content while still stamping.

### Migration messages

Migrations can declare an optional `message` that is queued when the migration runs successfully. Extensions drain these messages and display them to the user (e.g. via `ctx.ui.notify` in `session_start`).

```typescript
// Static message — always shown when the migration runs
{
  name: "remove-legacy-field",
  shouldRun: (c) => "legacyField" in c,
  message: "[my-ext] legacyField has been removed from config.",
  run: (c) => { const { legacyField, ...rest } = c as any; return rest; },
}

// Dynamic message — function receives before and after config
{
  name: "rename-toolchain",
  shouldRun: (c) => c.packageManager !== undefined,
  message: (before, after) =>
    `packageManager renamed to toolchain (was ${before.packageManager}, now ${after.toolchain})`,
  run: (c) => { const { packageManager, ...rest } = c as any; return { ...rest, toolchain: packageManager }; },
}

// Conditional message — return undefined to skip
{
  name: "strip-deprecated",
  shouldRun: (c) => "deprecatedField" in c,
  message: (before) =>
    (before as any).deprecatedField !== undefined
      ? "deprecatedField has been removed."
      : undefined,
  run: (c) => { const { deprecatedField, ...rest } = c as any; return rest; },
}
```

Display pending messages in your extension's `session_start` hook:

```typescript
pi.on("session_start", (_event, ctx) => {
  for (const message of configLoader.drainMessages()) {
    ctx.ui.notify(message, "warning");
  }
});
```

Messages are only queued when the migration succeeds. Failed migrations do not produce messages, and message factory errors are caught gracefully (logged to console, not queued).

## afterMerge Hook

For post-merge logic that cannot be expressed as a simple deep merge:

```typescript
new ConfigLoader("my-ext", defaults, {
  afterMerge: (resolved, global, local, memory) => {
    if (local?.overrideAll) {
      resolved.features = local.overrideAll;
    }
    return resolved;
  },
});
```

## registerSettingsCommand Options

```typescript
registerSettingsCommand(pi, {
  commandName,             // e.g. "my-ext:settings"
  commandDescription,     // optional: command palette text
  title,                  // header shown in the settings UI
  configStore,            // ConfigLoader or custom ConfigStore
  buildSections,          // (tabConfig, resolved, ctx) => SettingsSection[]
  extraTabs,              // optional: non-scope tabs (e.g. Examples, Help)
  aliases,                // optional: extra commands opening the UI on a preselected tab
  onSettingChange,        // convert display strings to typed config values
  onBeforeClose,          // (isDirty) => boolean; return false to prevent closing
  onSave,                 // (ctx) => void; called after Ctrl+S saves; use to reload runtime
  contentHeight,          // optional: fixed settings-body height in lines (default 20);
                          // the list window shrinks for the fully wrapped, bottom-anchored description
});
```

- `onSave(ctx)` is called after a successful save. Use it to reload runtime state.
- `onBeforeClose(isDirty)` lets you prevent closing with unsaved drafts (return `false` to keep open).
- `aliases` (`SettingsCommandAlias[]`) registers shortcut commands (e.g. `/my-ext:proxy`) that open the same UI on a preselected scope or extra tab; the main command also takes a tab argument with completions (`/my-ext:settings proxy`).

## ConfigStore Interface

Extensions with custom storage can implement `ConfigStore` directly instead of using `ConfigLoader`. `Scope` is exported as `"global" | "local" | "memory"`.

```typescript
import type { Scope, ConfigStore } from "@aliou/pi-utils-settings";

interface ConfigStore<TConfig, TResolved> {
  getConfig(): TResolved;
  getRawConfig(scope: Scope): TConfig | null;
  hasScope(scope: Scope): boolean;
  hasConfig(scope: Scope): boolean;
  getEnabledScopes(): Scope[];
  save(scope: Scope, config: TConfig): Promise<void>;
}
```

## Helpers

```typescript
import { setNestedValue, getNestedValue } from "@aliou/pi-utils-settings";

setNestedValue(obj, "a.b.c", true);    // obj.a.b.c = true (creates intermediates)
getNestedValue(obj, "a.b.c");          // returns obj.a.b.c or undefined
```

## Setup Commands (Wizard Component)

For first-time configuration or multi-step onboarding, use the `Wizard` component. It renders all steps as tabs inside a bordered frame with navigation, progress indicators, and a shared state model.

```typescript
import { Wizard, type WizardStepContext } from "@aliou/pi-utils-settings";

pi.registerCommand("my-ext:setup", {
  description: "First-time setup wizard",
  handler: async (_args, ctx) => {
    // Shared mutable state that each step writes into
    const state = { url: "", name: "" };

    const saved = await ctx.ui.custom<boolean>((_tui, uiTheme, _kb, done) => {
      return new Wizard({
        title: "My Extension Setup",
        theme: uiTheme,
        onComplete: () => done(true),
        onCancel: () => done(false),
        steps: [
          {
            label: "URL",
            build: (wizardCtx) => new UrlStep(state, wizardCtx),
          },
          {
            label: "Name",
            build: (wizardCtx) => new NameStep(state, wizardCtx),
          },
        ],
      });
    });

    if (!saved) return;
    await configLoader.save("global", state);
    ctx.ui.notify("Setup complete", "info");
  },
});
```

Each step is a `Component` that receives a `WizardStepContext`:
- `markComplete()` / `markIncomplete()` — fill or clear the step's progress dot (●/○)
- `goNext()` — advance to the next step
- `goPrev()` — go back to the previous step

The Wizard handles borders, tab rendering, and global navigation (Tab/Shift+Tab between steps, Ctrl+S to submit, Esc to cancel). Step components should NOT handle Esc or Tab. Steps should call `goNext()` after the user completes them (e.g. after Enter selects a value).

Steps write into shared mutable state. After `onComplete` fires, read the state and save.

Wizard options: `title`, `steps`, `theme`, `onComplete`, `onCancel`, `minContentHeight` (minimum lines for the step area), `hintSuffix` (extra hint text).

## Components

This package includes TUI components for use in settings UIs and setup wizards. All are exported from `@aliou/pi-utils-settings`.

| Component            | Use case                                       |
|----------------------|------------------------------------------------|
| `Wizard`             | Multi-step setup with tabbed navigation + borders |
| `SectionedSettings`  | Grouped settings list with search and submenus |
| `SettingsDetailEditor` | Focused second-level editor for one selected item |
| `ArrayEditor`        | Edit a `string[]` (add/edit/delete)            |
| `PathArrayEditor`    | Same as ArrayEditor + Tab path completion      |
| `FuzzySelector`      | Fuzzy-searchable single-select list            |
| `FuzzyMultiSelector` | Fuzzy-searchable multi-select checklist with locked/recommended items and sub-options |

These components implement the pi-tui `Component` interface (`render`, `handleInput`, `invalidate`). They are designed for use inside `registerSettingsCommand` submenus or `ctx.ui.custom` calls.

Note: `packages/ui/` is a separate package with different primitives (panels, tool renderers). There is no overlap.

## Save Model

All changes are held as in-memory drafts until Ctrl+S. Ctrl+S saves from any depth, including inside open submenus — submenus commit edits to the draft on every mutation. Esc exits without saving. Dirty tabs show a `*` marker. After save, `onSave` callback fires (use to reload runtime state).

`Wizard` is the exception: it uses Ctrl+S for its own submit and is designed as a standalone command UI (onboarding/auth), not as a `registerSettingsCommand` submenu.

## JSON Schema for Settings Files

Extensions can ship a JSON Schema so editors provide autocomplete and validation for settings files. The schema is generated from the `TConfig` interface with the bundled `pi-settings-schema` CLI (wraps `ts-json-schema-generator`, injects the reserved `$schema`/`version` properties), and `ConfigLoader` injects a `$schema` field into saved files.

See `references/json-schema.md` (relative to this skill directory) for the full setup guide: JSDoc conventions, `gen:schema`/`check:schema` scripts, `buildSchemaUrl` wiring, CI integration, and testing commands.

## Pi Extension Wiring

`pi` is the `ExtensionAPI` passed to your extension's `activate` function:

```typescript
import type { ExtensionAPI } from "@earendil-works/pi-coding-agent";
import { bindProjectConfig } from "@aliou/pi-utils-settings";

export default async function activate(pi: ExtensionAPI) {
  await configLoader.load();
  bindProjectConfig(pi, configLoader);
  registerSettingsCommand(pi, { /* ... */ });
}
```

For Wizard commands, the handler receives a `ctx` with `ctx.ui.custom` for custom UI rendering. Check `ctx.hasUI` before using it:

```typescript
pi.registerCommand("my-ext:setup", {
  description: "First-time setup wizard",
  handler: async (_args, ctx) => {
    if (!ctx.hasUI) return;
    const result = await ctx.ui.custom((_tui, uiTheme, _kb, done) => {
      return new Wizard({ /* ... */ });
    });
  },
});
```

## Full Pattern

Typical extension file structure:

```
my-extension/
  index.ts       # activate() calls configLoader.load(), registers commands
  config.ts      # ConfigLoader + types + migrations + buildSchemaUrl
  schema.json    # auto-generated JSON Schema (committed, hosted publicly)
  commands/
    settings.ts  # registerSettingsCommand (edit existing config)
    setup.ts     # optional: multi-step wizard for first-time config
```

A complete reference extension is bundled at `references/example-extension/` (relative to this skill directory). It demonstrates every feature: config types, migrations, afterMerge, settings command with scope tabs plus an extra non-scope tab, all item types (toggles, enums, submenus with ArrayEditor/PathArrayEditor/FuzzySelector), setup wizard using the Wizard component with tabbed steps, and the activation pattern.
