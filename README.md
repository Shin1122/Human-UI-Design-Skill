# Human UI Design Skill

`human-ui-design` is a portable UI design skill for AI coding agents.

It helps agents generate, redesign, and review interfaces that feel specific, intentional, product-aware, and human-made instead of generic, emoji-heavy, card-heavy, or template-like.

The skill is written as plain Markdown. It can be used anywhere an agent or IDE can read project instructions.

## Installation

Copy the skill into your project:

```text
your-project/
└── human-ui-design/
    ├── SKILL.md
    └── references/
        ├── anti-ai-ui-rubric.md
        └── app-mobile-ui.md
```

Then tell your agent or IDE to follow:

```text
./human-ui-design/SKILL.md
```

For UI critique, redesign, visual polish, or reducing generic AI taste, also include:

```text
./human-ui-design/references/anti-ai-ui-rubric.md
```

For app UI, mobile apps, mobile web, PWAs, responsive mobile views, touch targets, safe areas, keyboard behavior, or native-like interaction, also include:

```text
./human-ui-design/references/app-mobile-ui.md
```

## Optional Adapters

The [adapters](./adapters) folder contains ready-to-copy snippets for common agent instruction formats:

```text
adapters/
├── AGENTS.md
├── CLAUDE.md
└── ide-rule.md
```

Use them as starting points for repo-level instructions, IDE rules panels, or project-specific agent guidance.

## What It Covers

- Web UI
- Mobile web
- PWAs
- Native-style app screens
- Dashboards and internal tools
- Landing pages and editorial pages
- Component and design-system polish
- UI redesign and design critique
- Emoji-free icon replacement guidance
- Touch targets, safe areas, keyboard behavior, and mobile QA

## Core Rules

This skill treats the following as hard constraints:

- No emoji in generated UI chrome
- No emoji as icons, bullets, labels, status, empty-state personality, or decoration
- Prefer the project's existing icon system
- Font Awesome is allowed as an icon replacement when no better project icon set exists
- No abstract blobs, glowing orbs, glass panels, or generic gradients as the main visual idea
- No nested cards or decorative bento grids when a task-specific structure would be clearer
- No placeholder content that hides missing hierarchy, state, density, or edge cases
- Mobile and app UI must account for touch targets, safe areas, keyboard behavior, state handling, and responsive QA

## Why This Exists

AI-generated UI often repeats the same visual habits:

- Purple-blue gradients and soft glow effects
- Centered hero sections with vague copy and two CTA buttons
- Repeated rounded cards with identical shadows
- Untouched component-library defaults
- Generic SaaS phrases such as `Unlock your potential`
- Decorative icons that do not improve recognition or scanning
- Perfectly symmetrical layouts with no product-specific tension
- Desktop-first layouts that collapse into long mobile card stacks
- Clean surfaces that look polished but do not reveal real workflow

This skill pushes the agent to make product decisions before it reaches for visual polish.

## Files

[human-ui-design/SKILL.md](./human-ui-design/SKILL.md) contains the main agent instructions:

- Trigger description
- Priority order for design conflicts
- Non-negotiable UI rules
- Output behavior
- Workflow
- AI-default patterns to avoid
- Frontend, app, and mobile web rules
- Redesign and visual QA requirements

[human-ui-design/references/anti-ai-ui-rubric.md](./human-ui-design/references/anti-ai-ui-rubric.md) contains the deeper review rubric:

- Hard Gate Audit
- Product Specificity
- Compositional Intent
- Material Honesty
- Typography And Voice
- Color Discipline
- Interaction Believability
- Iconography Discipline
- Responsive Craft
- Controlled Human Irregularity
- Direction Picker
- Caution Rules

[human-ui-design/references/app-mobile-ui.md](./human-ui-design/references/app-mobile-ui.md) contains app and mobile-specific rules:

- Native app UI principles
- Mobile web and PWA rules
- Touch target and safe-area guidance
- Keyboard, offline, permission, loading, empty, and error states
- Mobile visual anti-patterns
- App QA checklist

## Example Prompts

New web UI:

```text
Use the human-ui-design rules to build a web app dashboard. Make it product-specific, emoji-free, and avoid generic SaaS card layouts.
```

Mobile web:

```text
Use human-ui-design and app-mobile-ui rules to create a mobile-first booking flow. Account for touch targets, safe areas, keyboard-open state, loading, empty, and error states.
```

Native-style app screen:

```text
Use human-ui-design to design this React Native screen. It should feel like a real app, not a stacked landing page. No emoji; use the existing icon library or Font Awesome.
```

Critique:

```text
Review this UI using the anti-ai-ui rubric. Identify the top causes of generic AI taste and revise the implementation.
```

Icon cleanup:

```text
Remove emoji from this UI and replace them with a coherent icon system. Use Font Awesome only if the project has no established icon library.
```

## Design Philosophy

The skill does not try to make every interface expressive. It tries to make every interface appropriate.

For operational software, that may mean quiet density, precise controls, and strong scan paths. For editorial pages, it may mean bolder type and image-led composition. For mobile apps, it may mean stable navigation, reachable actions, strong state handling, and careful keyboard behavior.

The central rule is simple: make the UI feel designed for this product, this workflow, this device, and this audience.

## Roadmap

- Forward-test the rules on real UI generation and redesign tasks.
- Add domain-specific strategy references for dashboards, creative tools, content sites, commerce flows, games, app screens, and mobile web flows.
- Add a stronger browser and device screenshot review workflow.
- Add optional scan/check procedures for high-confidence AI-template markers.
- Add more adapter formats as agent rule systems mature.

## Contributing

Contributions are welcome if they make the skill more useful in practice.

Good contributions include:

- Concrete anti-patterns with realistic examples
- Product-specific design strategies
- App and mobile web interaction rules
- Better visual QA procedures
- Accessibility-preserving icon and typography guidance
- Forward-test results from real UI tasks
- Agent integration examples

Please avoid adding broad aesthetic advice that cannot change an implementation decision.
