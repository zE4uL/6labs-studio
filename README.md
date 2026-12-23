# 6labs Studio

The product UI for [6labs.ai](https://6labs.ai), a tool that helps game studios understand their players: ask questions of gameplay footage, and test a build with human players and AI players.

This repo is the design, in code. I'm a product designer, and I built it with an AI workflow instead of handing static Figma screens to engineering. Every screen here runs, every state can be opened, and the component library documents itself.

<img src="docs/screenshots/home.png" width="100%" />

## What's inside

### Two product areas

| Area | Screens |
|------|---------|
| **Intelligence** | New Query, Ask Twins, Oracle (ask your game data), Radiologist (search gameplay sessions), Documents, Connectors (BigQuery, Snowflake) |
| **Testing** | Overview, Gameplay Library, User test, Functional test, AI behavioural test, AI functional test |

Screens carry their real states: empty, loading, error, locked and in-progress where they apply. A small "State machine" dock in the corner switches between them, so a reviewer can open any state without setting it up by hand.

<img src="docs/screenshots/testing.png" width="100%" />

### Component library

Atomic structure, no external UI kit.

| Layer | Components | Examples |
|-------|-----------:|----------|
| Atoms | 41 | Button, Input, Toggle, Tag, Spinner, Skeleton, LockBadge |
| Molecules | 108 | ConnectorCard, PersonaPicker, VideoCard, SidebarNavItem |
| Organisms | 61 | Sidebar, OracleAgentView, RadiologistAgentView, BigQueryDetailView |
| Icons | 114 | Drawn in the design system, exported as components |

159 Storybook stories cover them. Storybook is the single source of truth: if a component has no story, it isn't part of the system yet.

<img src="docs/screenshots/design-system.png" width="100%" />

### Tokens

Colour, type, spacing, radius and shadow come from the Apparatus design system in Figma. `npm run sync-tokens` pulls them into `src/styles/tokens.css`, so the code and the Figma library can't drift apart quietly.

## How it was built

I design in Figma and in code at the same time, with Claude Code doing the typing.

1. **Brief to screen.** A PM brief becomes a running screen built from existing components.
2. **Storybook first.** New components get a story the moment they exist, so the next screen can reuse them.
3. **Parity checks.** Each screen is compared against its Figma source, child by child, using rendered screenshots.
4. **Traceability.** Components carry a pointer to their Figma counterpart, in both directions.

The result is that PMs and engineers review a working product, not a picture of one. More on the workflow: [ziaulislam.me/ai-native-workflow](https://www.ziaulislam.me/ai-native-workflow).

## Screens

**Radiologist: search gameplay sessions**

<img src="docs/screenshots/radiologist.png" width="100%" />

**Gameplay Library**

<img src="docs/screenshots/library.png" width="100%" />

**AI behavioural test: set up a run**

<img src="docs/screenshots/ai-behavioural.png" width="100%" />

## Tech stack

- **Build:** Vite, React 18, TypeScript
- **Styling:** Tailwind CSS with a custom token config
- **Docs and tests:** Storybook 10, Vitest, Playwright
- **Data:** mocked. This is a design prototype; nothing here talks to a real backend.

## Run it

```bash
git clone https://github.com/zE4uL/6labs-studio.git
cd 6labs-studio
npm install
npm run dev          # the app, http://localhost:5173
npm run storybook    # the component library, http://localhost:6006
```

The design-system reference is also inside the app at `#/design-system`.

## Project structure

```
src/
├── components/
│   ├── atoms/        # smallest building blocks
│   ├── molecules/    # composed from atoms
│   ├── organisms/    # full regions and views
│   └── icons/
├── design-system/    # in-app component reference
├── pages/            # HomePage (hash-routed views)
├── lib/              # mock data, demo state, stores
└── styles/           # tokens.css, globals.css
```

---

Designed and built by [Ziaul Islam](https://www.ziaulislam.me).
