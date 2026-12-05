# Design

- **Status:** Foundations approved (2026-11-18); components approved (2026-11-19).
- **Related:** [ADR-0003](../03-architecture/decisions/0003-tech-stack.md) (plain CSS with custom properties generated from these tokens)

The SproutPal look should feel like a well-made garden book: warm, calm, trustworthy and easy to read for a long time. Natural without being rustic, and never like a shop.

The design tokens are in [`tokens.json`](tokens.json). The website generates CSS custom properties from them (for example `--leaf-700`, `--space-6`, `--radius-md`).

## Principles

1. **Reading comes first.** Most pages are long texts: large body text (18/30 px), lines of 60–75 characters, a warm paper background instead of white.
2. **Connected, not scattered.** References to other entries are always recognizable (green, underlined). A reference whose target is missing is shown as plain text, never as a broken link.
3. **Calm surfaces.** Depth comes from hairlines and soft tints, rarely from shadows.
4. **Nature as colour, not decoration.** Leaf green, ochre, blossom and sky carry meaning (tip, note, warning, info), not ornament.
5. **Data is scannable.** Encyclopedia facts use short labels, values and chips.

## Colours

Two themes, light and dark. Every text colour has at least 4.5:1 contrast on its background in both themes.

| Role | Tokens | Use |
| --- | --- | --- |
| Surfaces | `paper`, `paper-alt`, `card` | Page background, secondary surfaces, cards. |
| Text and lines | `ink`, `ink-muted`, `line`, `line-strong` | Body text, secondary text, hairlines, control borders. |
| Brand: leaf green | `leaf-800`, `leaf-700`, `leaf-500`, `leaf-100`, `on-leaf` | Hover states; links, primary buttons, references; large shapes; tints; text on green. |
| Note | `sun-800`, `sun-100` | Notes, seasonal highlights. |
| Warning | `blossom-700`, `blossom-100` | Warnings, harmful practices, susceptibility. |
| Info | `sky-700`, `sky-100` | Information, external videos. |
| Focus | `focus` | Focus ring around interactive elements. |

![Colours and typography in light and dark theme](images/colors-and-typography.png)

## Typography

| Family | Use |
| --- | --- |
| **Fraunces** (serif) | Headings: `display` 52 px, `h1` 38 px, `h2` 28 px, `h3` 21 px. |
| **Source Sans 3** (sans) | Text and UI: `body` 18/30 px, `body-sm` 16 px, `caption` 14 px, `label` 13 px uppercase. Component styles (semibold): `button` 16 px, `reference` 18 px, `chip` 14 px. |

Both are free Google Fonts with full Hungarian accents (ő, ű).

## Spacing and radius

- **Spacing:** an 8 px rhythm: `space-1` (4 px), `space-2` (8), `space-3` (12), `space-4` (16), `space-6` (24), `space-8` (32), `space-12` (48), `space-16` (64).
- **Radius:** `radius-sm` 6 px (inputs, small elements), `radius-md` 12 px (buttons, cards, admonitions), `radius-lg` 24 px (images), `radius-pill` (chips).
- **Shadow:** `shadow-card` only, and only where a card must lift off the page; by default cards use a `line` hairline instead.

![Spacing and radius](images/spacing-and-radius.png)

## Sample page

A course topic page using these foundations. The texts and the tree sketches are placeholders.

![Sample course topic page, light theme](images/sample-course-topic-light.png)

![Sample course topic page, dark theme](images/sample-course-topic-dark.png)

## Components

The building blocks of the website. All of them work in both themes and have a visible focus ring for keyboard users.

| Component | Purpose |
| --- | --- |
| [Button](#button) | Primary, secondary and quiet actions. |
| [Admonition](#admonition) | The AsciiDoc tip, note, warning and info blocks in course topics. |
| [Reference](#reference) | A link to an encyclopedia entry or a course topic. |
| [Chip](#chip) | Short enum values. |
| [Fact panel](#fact-panel) | The label–value pairs of an encyclopedia entry. |
| [Entry card](#entry-card) | An encyclopedia entry in lists and search results. |

### Button

- **Primary:** green fill; one per view, for the main next step (for example „Következő témakör”).
- **Secondary:** outlined; alternative actions.
- **Quiet:** green text without border or background; low-emphasis actions inside content.
- States: hover (primary: `leaf-800` fill; secondary: `leaf-100` fill, `leaf-700` border; quiet: `leaf-100` fill), focus, disabled. Radius `radius-md`, semibold label, short Hungarian verb phrases.
- **Focus ring (all interactive components):** 3 px `focus` ring outside the element with a 2 px gap (`outline: 3px solid var(--focus); outline-offset: 2px`), so it stays visible on green fills.

### Admonition

- Four types: **tip** (leaf), **note** (sun), **warning** (blossom), **info** (sky), with the default titles „Tipp”, „Megjegyzés”, „Figyelem”, „Tudtad?”.
- Every admonition has a title and a round icon, so colour is never the only signal.
- Tinted background, `radius-md`, no side stripe.

![Admonition](images/components/admonition.png)

### Reference

- A link to an encyclopedia entry or a course topic, stored as an `{id, name}` pair.
- Green (`leaf-700`), underlined and semibold, so it stands out from ordinary text. On hover it turns `leaf-800` and the underline gets thicker (2 px); on focus it gets the focus ring.
- **Missing target:** the stored name is shown as plain text, never as a broken link.
- Lists of references (for example rootstocks or pollinators) are references separated by commas.

### Chip

- Short enum values: **neutral**, **good** (leaf), **warn** (blossom), **season** (sun).
- The text always carries the meaning; colour only supports it.
- **Chips are never links.** References always use the Reference component.

![Chip](images/components/chip.png)

### Fact panel

- The label–value pairs of an encyclopedia entry, in a fixed order per entry type.
- Labels in the `label` style, values in `body-sm`; enum values as chips, references as Reference links.
- Two columns on desktop, one on mobile.

![Fact panel](images/components/fact-panel.png)

### Entry card

- One encyclopedia entry in lists and search results: kind label, name in the display face, one line of metadata, a few chips.
- The whole card is the link: green border on hover, focus ring on focus.

![Entry card](images/components/entry-card.png)

## Next

Page designs (home, course topic, encyclopedia entry) built from these components.
