---
name: "PalmView Custom Homes"
description: "A GTA design-build company that designs, prices and builds custom homes, additions and full-home renovations, with a fixed price before construction starts."
version: "1.0"
colors:
  light:
    bg: "#FFFFFF"
    surface: "#F6F4F0"
    raised: "#FFFFFF"
    line: "#E3DED5"
    ink: "#0F0E0C"
    muted: "#615C53"
    gold: "#A08457"
    gold-ink: "#7A6239"
    gold-tint: "#F3EDE3"
    on-gold: "#0F0E0C"
    success: "#2F6B4F"
    warning: "#94600F"
    danger: "#A23B2C"
    info: "#3B5970"
  dark:
    bg: "#0F0E0C"
    surface: "#191816"
    raised: "#22201D"
    line: "#34312C"
    ink: "#F4F1EB"
    muted: "#A8A297"
    gold: "#B89A68"
    gold-ink: "#CBB083"
    gold-tint: "#2A241B"
    on-gold: "#0F0E0C"
    success: "#78B795"
    warning: "#E0AA55"
    danger: "#E68A7A"
    info: "#93B3CC"
  sidebar:
    bg: "#0F0E0C"
    ink: "#F4F1EB"
    muted: "#A8A297"
    line: "#2A2825"
    active: "#B89A68"
typography:
  fonts:
    display: "'League Spartan', 'Helvetica Neue', Arial, sans-serif"
    body: "'Jost', 'Helvetica Neue', Arial, sans-serif"
    mono: "'JetBrains Mono', ui-monospace, Menlo, Consolas, monospace"
  scale:
    display: { font: display, size: 56px, lineHeight: 1.05, weight: 700, letterSpacing: -0.01em }
    h1: { font: display, size: 44px, lineHeight: 1.05, weight: 700, letterSpacing: -0.01em }
    h2: { font: display, size: 32px, lineHeight: 1.1, weight: 600, letterSpacing: 0em }
    h3: { font: display, size: 24px, lineHeight: 1.2, weight: 600, letterSpacing: 0em }
    h4: { font: display, size: 20px, lineHeight: 1.25, weight: 600, letterSpacing: 0em }
    lead: { font: body, size: 20px, lineHeight: 1.5, weight: 400, letterSpacing: 0em }
    body: { font: body, size: 17px, lineHeight: 1.6, weight: 400, letterSpacing: 0em }
    small: { font: body, size: 15px, lineHeight: 1.5, weight: 400, letterSpacing: 0em }
    caption: { font: body, size: 13px, lineHeight: 1.45, weight: 500, letterSpacing: 0.01em }
    wordmark: { font: display, size: 28px, lineHeight: 1, weight: 700, letterSpacing: 0.32em }
rounded:
  none: 0px
  sm: 2px
  md: 4px
  lg: 8px
  full: 999px
spacing:
  "0": 0px
  "1": 4px
  "2": 8px
  "3": 12px
  "4": 16px
  "5": 24px
  "6": 32px
  "7": 48px
  "8": 64px
  "9": 96px
  "10": 128px
components:
  button-primary:
    background: "ink"
    text: "bg"
    height: 44px
    padding-x: 20px
    radius: "sm"
    font: "body 500 15px"
    use: "Main action on a screen. One per view."
  button-accent:
    background: "gold"
    text: "on-gold"
    height: 44px
    padding-x: 20px
    radius: "sm"
    font: "body 500 15px"
    use: "Website call to action only: Book your discovery call."
  button-secondary:
    background: "transparent"
    text: "ink"
    border: "1px ink"
    height: 44px
    padding-x: 20px
    radius: "sm"
    font: "body 500 15px"
    use: "Second choice next to a primary."
  button-ghost:
    background: "transparent"
    text: "gold-ink"
    height: 44px
    padding-x: 12px
    radius: "sm"
    font: "body 500 15px"
    use: "Low-weight actions, links in toolbars."
  button-danger:
    background: "danger"
    text: "bg"
    height: 44px
    padding-x: 20px
    radius: "sm"
    font: "body 500 15px"
    use: "Destructive actions, always confirmed."
  tag:
    background: "status color at 12% on surface"
    text: "status color"
    height: 24px
    padding-x: 8px
    radius: "sm"
    font: "body 500 13px"
    use: "Selection and job status."
  input:
    background: "raised"
    text: "ink"
    border: "1px line"
    height: 44px
    padding-x: 12px
    radius: "sm"
    font: "body 400 16px"
    focus: "2px gold ring, 2px offset"
    use: "All form fields. 16px text so phones do not zoom."
  card:
    background: "raised"
    border: "1px line"
    padding: 24px
    radius: "md"
    shadow: "none, md on hover when clickable"
    use: "Projects, steps, summaries."
  table:
    header: "surface"
    row-height: 48px
    border: "1px line between rows"
    font: "body 400 15px"
    numbers: "right aligned, tabular figures"
    use: "Material lists, budgets, schedules."
  nav-item:
    height: 40px
    padding-x: 12px
    radius: "sm"
    active: "gold-tint fill, gold-ink text"
    use: "Sidebars and tabs."
---

# PalmView Custom Homes Design System

## Overview

A GTA design-build company that designs, prices and builds custom homes, additions and full-home renovations, with a fixed price before construction starts.

Purpose: A better way to build. Feel: Premium, Assured, Warm. It should not feel like a flashy luxury developer, or a typical contractor who is hard to reach and vague on price.

Principles:

1. **The process is the product.** Every screen and document should make the next step obvious. If a client has to ask what happens now, the design failed. Show stages, dates and owners.
2. **Code is the minimum.** Our standard is higher than it needs to be, and the design should feel the same: aligned edges, honest numbers, nothing left half-finished. If it carries the PalmView name, it meets the PalmView standard.
3. **Calm, not loud.** Black, white and stone do the work. Palm Gold is used sparingly, like a brass detail on a door. No gradients, no busy patterns, no stock-photo smiles.
4. **Show the whole picture.** Clients trust what they can see. Prices show as one clear total with what is and is not included. Decisions show a deadline. Status is always visible, never hidden in a menu.
5. **Hospitality in the details.** Warm, plain words. Generous spacing. Large, readable type for people reading on a phone on a job site or at the kitchen table.

Core values that shape the system: Take the Lead, Care Like It's Yours, Do What You Say, Always Get Better, Protect the PalmView Standard.

Logo: always use the supplied logo files (stacked, horizontal, mark). Never retype the wordmark. Clear space around the logo equals the height of the P in PALMVIEW. Minimum width: 120px stacked, 160px horizontal, 24px mark. The logo appears in Palm Black, white, or Palm Gold on Palm Black only.

## Colors

| Token | Name | Light | Dark | Role |
|---|---|---|---|---|
| `bg` | Background | `#FFFFFF` | `#0F0E0C` | Page background |
| `surface` | Limestone | `#F6F4F0` | `#191816` | Cards, panels, table headers |
| `raised` | Raised | `#FFFFFF` | `#22201D` | Inputs, menus, raised cards |
| `line` | Line | `#E3DED5` | `#34312C` | Borders and dividers |
| `ink` | Palm Black | `#0F0E0C` | `#F4F1EB` | Headings and body text |
| `muted` | Stone | `#615C53` | `#A8A297` | Secondary text, captions |
| `gold` | Palm Gold | `#A08457` | `#B89A68` | Brand accent: mark, rules, focus |
| `gold-ink` | Gold Text | `#7A6239` | `#CBB083` | Gold used as text or links |
| `gold-tint` | Gold Tint | `#F3EDE3` | `#2A241B` | Selected rows, highlights |
| `on-gold` | On Gold | `#0F0E0C` | `#0F0E0C` | Text on Palm Gold fills |
| `success` | Approved | `#2F6B4F` | `#78B795` | Approved, complete, included |
| `warning` | Pending | `#94600F` | `#E0AA55` | Price to come, waiting on you |
| `danger` | Issue | `#A23B2C` | `#E68A7A` | Errors, overdue, deficiencies |
| `info` | Note | `#3B5970` | `#93B3CC` | Notes, scheduled, informational |

Rules:

- Black, white and Limestone carry about 90% of any screen. Palm Gold is an accent: the mark, a thin rule, focus rings, one call to action.
- Palm Gold `#A08457` on white is 3.5:1. Use it for large text (24px+), icons and fills only. For gold text at body size use Gold Text `#7A6239` (5.8:1).
- Status colors only ever mean status. Never use green or red for decoration.
- Dark mode is the same system at night: warm near-black, never pure #000, and lighter gold so contrast stays above 4.5:1.
- No gradients anywhere.
- Navigation sidebars are always dark: `#0F0E0C` with `#F4F1EB` text and `#B89A68` for the active item.

## Typography

- **League Spartan** (`display`): Headings, numbers, logo wordmark. Stack: `'League Spartan', 'Helvetica Neue', Arial, sans-serif`
- **Jost** (`body`): Body copy, UI, labels. Stack: `'Jost', 'Helvetica Neue', Arial, sans-serif`
- **JetBrains Mono** (`mono`): Tokens and code only. Stack: `'JetBrains Mono', ui-monospace, Menlo, Consolas, monospace`

Load from Google Fonts: League Spartan 500, 600, 700; Jost 400, 500, 600; JetBrains Mono 400.

| Style | Font | Size | Line height | Weight | Tracking | Use |
|---|---|---|---|---|---|---|
| `display` | display | 56px | 1.05 | 700 | -0.01em | Website hero headline |
| `h1` | display | 44px | 1.05 | 700 | -0.01em | Page titles |
| `h2` | display | 32px | 1.1 | 600 | 0em | Section titles |
| `h3` | display | 24px | 1.2 | 600 | 0em | Card and panel titles |
| `h4` | display | 20px | 1.25 | 600 | 0em | Sub-sections, table titles |
| `lead` | body | 20px | 1.5 | 400 | 0em | Intro paragraphs |
| `body` | body | 17px | 1.6 | 400 | 0em | Default text |
| `small` | body | 15px | 1.5 | 400 | 0em | UI text, table cells |
| `caption` | body | 13px | 1.45 | 500 | 0.01em | Captions, helper text, meta |
| `wordmark` | display | 28px | 1 | 700 | 0.32em | PALMVIEW wordmark only |

- Headings are sentence case. Only the logo wordmark is set in tracked capitals.
- Body text stays at 17px with lines under 70 characters. Nothing below 13px.
- Numbers in tables use tabular figures and sit right aligned. Prices are written `$48,500 + HST`.

## Layout

Spacing uses a 4px base. Use only these steps:

| Token | Value |
|---|---|
| `space-0` | 0px |
| `space-1` | 4px |
| `space-2` | 8px |
| `space-3` | 12px |
| `space-4` | 16px |
| `space-5` | 24px |
| `space-6` | 32px |
| `space-7` | 48px |
| `space-8` | 64px |
| `space-9` | 96px |
| `space-10` | 128px |

- Content max width 1200px on a 12 column grid, 24px gutters (16px on phones).
- App layout: 264px dark sidebar, 64px top bar.
- Sections are separated by 64px to 96px on the website and 32px to 48px inside the app.
- Shape: corners are crisp and architectural.

| Radius | Value | Use |
|---|---|---|
| `none` | 0px | Images, full-bleed bands |
| `sm` | 2px | Buttons, inputs, tags |
| `md` | 4px | Cards, panels, menus |
| `lg` | 8px | Modals, large media frames |
| `full` | 999px | Avatars and status dots only |

## Elevation

A 1px Line border does most of the work. Shadows are soft, warm and rare.

| Token | Value | Use |
|---|---|---|
| `none` | `none` | Default. Prefer a 1px line over a shadow. |
| `sm` | `0 1px 2px rgba(15,14,12,0.06)` | Inputs, resting cards |
| `md` | `0 6px 20px rgba(15,14,12,0.08)` | Menus, hovered cards |
| `lg` | `0 18px 48px rgba(15,14,12,0.14)` | Modals and drawers |

In dark mode, shadows are replaced by the Raised surface color and a Line border.

Motion:

- `fast` 120ms: Hover, press, focus ring
- `base` 200ms: Menus, tabs, toggles
- `slow` 320ms: Drawers, modals, page sections
- `standard` easing `cubic-bezier(0.2, 0, 0, 1)`: Most movement
- `exit` easing `cubic-bezier(0.4, 0, 1, 1)`: Things leaving the screen
- Movement is short and quiet: fades and 4px to 8px slides. Nothing bounces. All motion turns off under reduced motion.

## Components

- **button-primary**: Main action on a screen. One per view. background ink; text bg; height 44px; padding-x 20px; radius sm; font body 500 15px.
- **button-accent**: Website call to action only: Book your discovery call. background gold; text on-gold; height 44px; padding-x 20px; radius sm; font body 500 15px.
- **button-secondary**: Second choice next to a primary. background transparent; text ink; border 1px ink; height 44px; padding-x 20px; radius sm; font body 500 15px.
- **button-ghost**: Low-weight actions, links in toolbars. background transparent; text gold-ink; height 44px; padding-x 12px; radius sm; font body 500 15px.
- **button-danger**: Destructive actions, always confirmed. background danger; text bg; height 44px; padding-x 20px; radius sm; font body 500 15px.
- **tag**: Selection and job status. background status color at 12% on surface; text status color; height 24px; padding-x 8px; radius sm; font body 500 13px.
- **input**: All form fields. 16px text so phones do not zoom. background raised; text ink; border 1px line; height 44px; padding-x 12px; radius sm; font body 400 16px; focus 2px gold ring, 2px offset.
- **card**: Projects, steps, summaries. background raised; border 1px line; padding 24px; radius md; shadow none, md on hover when clickable.
- **table**: Material lists, budgets, schedules. header surface; row-height 48px; border 1px line between rows; font body 400 15px; numbers right aligned, tabular figures.
- **nav-item**: Sidebars and tabs. height 40px; padding-x 12px; radius sm; active gold-tint fill, gold-ink text.

States: hover darkens fills by 8% (or adds a Limestone fill on outlined items), focus shows a 2px Palm Gold ring with 2px offset, disabled drops to 40% opacity with no pointer. Every target is at least 44px tall.

Status tags used across PalmView documents: Included, Selected, Price to come, Your decision, Approved, Overdue.

## Imagery

Placeholder. No reference images were supplied with this version, so no locked image styles exist yet. Until they do: real PalmView project photography only, natural daylight, straight verticals, finished rooms shot at eye level, no people posing, no stock photos, no filters. Add example images to create Style 01, Style 02 and so on, each with a rules table and a fixed prompt block.

## Responsive Behavior

- `sm`: 480px and up
- `md`: 768px and up
- `lg`: 1024px and up
- `xl`: 1280px and up

- Design for phones first. Most clients read updates and material lists on a phone.
- Below 1024px the sidebar becomes a slide-in menu opened from the top bar.
- Below 768px multi-column layouts stack to one column. Tables either scroll sideways inside their own container or stack each row into label and value pairs.
- Hero headline steps from 56px to 36px on phones; all other styles keep their size.
- Inputs stay 16px so phones do not zoom. Buttons go full width below 480px when they are the only action.

## Voice

- **Plain and warm.** Casual, warm, short, plain-spoken. Plain language for clients, not trade jargon. No marketer copy and no clever hooks.
- **Firm answers.** Answer straight, or commit to a time: "Let me check and confirm. I'll get back to you by 2 pm today." Never "I think" or "should be fine."
- **Specific dates.** "By Friday, October 30th", not "next week". Decisions always carry a deadline.
- **One clear price.** Prices show as one lump sum with what is included and not included. Never show markup, margin or a cost breakdown by trade.
- **No dashes.** Never use em or en dashes. Use a period, a comma or a colon.

Phrases that sound like us: "Let me know if this makes sense." "Happy to jump on a call." "Totally fair. Here's a clearer breakdown." "Heads up: the inspector is booked for Tuesday at 9 am." "There's no rush. You can take your time." "We'd rather do it right than rush it." "How does that sound?"

| Avoid | Use instead |
|---|---|
| quote | estimate, proposal or price |
| attached is | here is |
| I think / should be fine | a firm answer, or a time you will confirm by |
| permits shouldn't take long | the real permit timeline for that city |
| this will be easy | what the work involves and how we handle it |
| we'll see how it goes | the plan and the date we will check in |
| this might be tricky | the risk, and what we are doing about it |

Sign-off: Best, Raff  |  Formal: Raff Di Palma, PalmView Custom Homes, 647-696-4515

## Known Gaps

- The logo files are raster (JPG/PNG exports from Canva). A clean vector master (SVG or PDF) of the stacked, horizontal and mark lockups is still needed.
- The original wordmark fonts were not found. League Spartan and Jost are the closest Google Fonts matches and are used for all type outside the logo.
- Palm Gold `#A08457` was sampled from the gold logo file. Confirm against any printed material (signage, cards, truck wraps) before ordering print.
- Imagery styles are not defined yet. Supply 3 to 5 example photos to lock them.
- No icon set has been chosen. Use a single 1.5px stroke line set (for example Lucide) until one is.
- Data visualization colors beyond the status set are not defined.
- The live website could not be checked while building this version, so it may still use older colors or fonts.
