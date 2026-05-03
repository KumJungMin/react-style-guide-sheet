# React Styleguide Sheet

A `pnpm` monorepo for documenting design tokens and interactive component specs in one place.

This repository currently targets a single runtime: React. Because of that, the package names and document model do not include a `framework` field or framework-specific suffixes.

## What is included

- `apps/styleguide-demo`
  - Demo application built with Vite + React
  - Includes a color token page and a component spec page
- `packages/styleguide-viewer`
  - Reusable style guide UI package
  - Exports the document types, normalization helpers, iframe preview runtime, and default React renderer
- `docs/styleguide-study-guide.md`
  - Short internal reading guide for understanding the current architecture

## Key features

- Interactive component documentation with a left-side component navigator
- Props editing based on simple control metadata
- Event reference and runtime event log collection
- Editable children/composition content
- Isolated iframe preview with mobile, tablet, desktop, and custom widths
- Helpers for defining component docs and exporting a normalized project manifest

## Repository layout

```text
.
|-- apps/
|   `-- styleguide-demo/
|       `-- src/
|           |-- App.tsx
|           |-- main.tsx
|           |-- components/
|           |-- component-docs/
|           |-- data/
|           `-- docs/
|-- docs/
|   `-- styleguide-study-guide.md
|-- packages/
|   `-- styleguide-viewer/
|       `-- src/
|           |-- components/
|           |-- core/
|           |-- hooks/
|           |-- styles/
|           `-- types/
|-- package.json
`-- pnpm-workspace.yaml
```

## Getting started

### Requirements

- Node.js `>=18.20.8`
- npm `>=9.8.1`
- pnpm `>=9.0.0 <10`

### Install dependencies

```bash
pnpm install
```

### Start the demo app

```bash
pnpm dev
```

### Build everything

```bash
pnpm build
```

### Type-check everything

```bash
pnpm type-check
```

## Demo flow

The demo app switches between two views:

- `Color tokens`: a token browser backed by `apps/styleguide-demo/src/data/colorTokens.ts`
- `Component spec`: an interactive viewer powered by `StyleguideContainer`

At runtime the flow is:

1. The demo app passes `componentDocs` into `StyleguideContainer`.
2. `styleguide-viewer` normalizes the docs and builds a renderer registry.
3. The selected component is rendered by `WidgetComponentDoc`.
4. The preview is mounted inside an isolated iframe through the default React renderer adapter.
5. Prop changes, children edits, and event logs stay in sync inside the same screen.

## Writing component docs

Use `defineComponentDoc` to describe a component once and let the viewer derive the playground UI from that document.

```ts
import { defineComponentDoc } from 'styleguide-viewer'
import Button from '../components/Button'

export default defineComponentDoc({
  title: 'Button',
  description: 'Primary action button.',
  component: Button,
  props: [
    {
      name: 'variant',
      type: "'primary' | 'secondary'",
      default: 'primary',
      control: 'select',
      options: ['primary', 'secondary'],
    },
    {
      name: 'disabled',
      type: 'boolean',
      default: false,
    },
  ],
  events: [
    {
      name: 'onClick',
      payload: 'void',
      description: 'Fires when the button is pressed.',
    },
  ],
  composition: {
    entries: [
      {
        name: 'default',
        description: 'Button label',
      },
    ],
  },
  compositionExamples: {
    default: 'Save changes',
  },
})
```

Then render the docs:

```tsx
import { StyleguideContainer } from 'styleguide-viewer'
import { componentDocs } from './docs'

export function ComponentSpecPage() {
  return <StyleguideContainer docs={componentDocs} />
}
```

## Public package exports

`packages/styleguide-viewer` currently exports:

- `StyleguideContainer`
- `WidgetComponentDoc`
- `createDefaultRendererAdapter`
- `defineComponentDoc`
- `collectStyleguideDocs`
- `buildProjectManifest`
- all public types from `src/types`

## Adding a new demo example

1. Add the component to `apps/styleguide-demo/src/components`.
2. Create a doc file in `apps/styleguide-demo/src/component-docs`.
3. Export the doc from `apps/styleguide-demo/src/component-docs/index.ts`.
4. Aggregate the docs in `apps/styleguide-demo/src/docs/index.ts`.

The most useful files to read first are:

- `apps/styleguide-demo/src/main.tsx`
- `apps/styleguide-demo/src/App.tsx`
- `apps/styleguide-demo/src/component-docs/button.doc.ts`
- `packages/styleguide-viewer/src/components/StyleguideContainer.tsx`
- `packages/styleguide-viewer/src/components/WidgetComponentDoc.tsx`

## Using this outside the repo

`styleguide-viewer` is currently private and consumed from the workspace by the demo app.

If you want to use it from another repository, the practical options are:

- publish prerelease builds to your private registry
- publish a shared internal dist-tag such as `develop`
- use `link:` or `pnpm link` for local-only testing

## Notes

- The default renderer is React 18-based.
- Preview rendering happens in an iframe to keep the playground isolated from the host page.
- `buildProjectManifest(projectId, docsSource, previewBaseUrl?)` can be used when you need a normalized machine-readable manifest for downstream tooling.
