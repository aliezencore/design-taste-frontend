# PostHog — Style Reference

*Style reference only — not affiliated with, endorsed by, or sponsored by the brand. Extracted from public web pages for design study. See [README](../README.md).*
> A developer tool disguised as a playful desktop operating system.

**Theme:** light

PostHog turns the marketing page into a simulated computer desktop. A photographic grass-and-carpet wallpaper sits behind a top taskbar, vertical application icons, and a large draggable-looking window; the actual landing page unfolds inside that window rather than on a conventional full-width canvas. The interface is tactile but restrained: warm gray-green chrome, paper-white content, hairline borders, compact 4–8px radii, and shallow hard window elevation. RoundHog gives the typography its soft, friendly geometry, while orange-yellow buttons and electric purple product tabs provide the few loud moments. Product UI, terminal commands, familiar application icons, and deliberately silly copy make the technical product feel approachable without turning it into a generic illustrated SaaS page.

## Tokens — Colors

| Name | Value | Token | Role |
|------|-------|-------|------|
| Paper | `#fdfdf8` | `--color-paper` | Reader window, signup card, dialogs, and primary content surfaces |
| Desktop Mist | `#eeefe9` | `--color-desktop-mist` | Base neutral canvas and fallback behind desktop wallpaper |
| Window Chrome | `#e5e7e0` | `--color-window-chrome` | Window title bars, taskbar, inactive tabs, docks, and recessed UI |
| Ink | `#111111` | `--color-ink` | Primary interface and body text |
| Heading Ink | `#111827` | `--color-heading-ink` | Large reader headings and product-section titles |
| Muted | `#4d4f46` | `--color-muted` | Secondary copy, desktop labels, metadata, and inactive controls |
| Brand Yellow | `#ffa81c` | `--color-brand-yellow` | Primary action fill and warm highlight moments |
| Brand Purple | `#a737d2` | `--color-brand-purple` | Selected product tabs and product-context accents; not a general CTA color |
| Brand Cobalt | `#0457ff` | `--color-brand-cobalt` | Links, active data states, and the highlighted hero phrase |
| OS Button | `#eb9d2a` | `--color-os-button` | Raised orange button face used for high-emphasis desktop actions |
| OS Button Border | `#b17816` | `--color-os-button-border` | Orange button outline and lower hard edge |
| Border | `#bfc1b7` | `--color-border` | Paper-window and input hairlines |
| Window Border | `#9ea096` | `--color-window-border` | Desktop-window outline and hard lower elevation |
| Tangerine | `#ff5c1c` | `--color-tangerine` | Brand accent and energetic decorative moments; use sparingly in controls |
| Success | `#35b14e` | `--color-success` | Passed and ready product states |
| Danger | `#f00008` | `--color-danger` | Failed states and error emphasis |
| Data Mint | `#43dab3` | `--color-data-mint` | Supporting data-series color inside product visualizations |
| White | `#ffffff` | `--color-white` | Reversed text on purple tabs and small icon highlights |

## Tokens — Typography

### RoundHog — Universal interface face
Used for navigation, desktop labels, body copy, buttons, cards, and headlines. Its rounded grotesque geometry is essential to the friendly operating-system illusion. The current homepage renders body copy at 16px/400 with 1.5 line-height, the hero at 36px/800 with tight -0.025em tracking, section headings at 24–30px/700, and UI labels at 12–14px. · `--font-roundhog`
- **Substitute:** 'Arial Rounded MT Bold', 'Nunito', ui-rounded, system-ui, sans-serif
- **Weights:** 400, 500, 600, 700, 800
- **Sizes:** 12, 14, 16, 18, 24, 30, 36
- **Line height:** 1.11, 1.33, 1.5
- **Letter spacing:** normal for UI; -0.025em for display and large headings
- **Role:** One rounded family carries the entire site; hierarchy comes from size and weight, not a second editorial face

### Source Code Pro — Terminal and code face
Used only for install commands, MCP snippets, code, and terminal-like product artifacts. It provides technical credibility as a deliberate contrast to RoundHog rather than becoming the page's dominant voice. · `--font-source-code-pro`
- **Substitute:** ui-monospace, SFMono-Regular, Consolas, monospace
- **Weights:** 400, 500
- **Sizes:** 12, 14, 16
- **Line height:** 1.5

### Type Scale

| Role | Size | Line Height | Weight | Letter Spacing | Token |
|------|------|-------------|--------|----------------|-------|
| caption | 12px | 1.33 | 500 | normal | `--text-caption` |
| body-sm | 14px | 1.5 | 400 | normal | `--text-body-sm` |
| body | 16px | 1.5 | 400 | normal | `--text-body` |
| subheading | 18px | 1.5 | 600 | normal | `--text-subheading` |
| heading-sm | 24px | 1.33 | 700 | -0.025em | `--text-heading-sm` |
| heading | 30px | 1.33 | 700 | -0.025em | `--text-heading` |
| display | 36px | 1.11 | 800 | -0.025em | `--text-display` |

## Tokens — Spacing & Shapes

**Base unit:** 4px

**Density:** comfortable

### Spacing Scale

| Name | Value | Token |
|------|-------|-------|
| 4 | 4px | `--spacing-4` |
| 8 | 8px | `--spacing-8` |
| 12 | 12px | `--spacing-12` |
| 16 | 16px | `--spacing-16` |
| 24 | 24px | `--spacing-24` |
| 32 | 32px | `--spacing-32` |
| 48 | 48px | `--spacing-48` |
| 64 | 64px | `--spacing-64` |
| 80 | 80px | `--spacing-80` |
| 96 | 96px | `--spacing-96` |

### Border Radius

| Element | Value |
|---------|-------|
| small controls | 4px |
| windows, cards, inputs | 6px |
| raised OS buttons | 8px |
| floating dock | 16px |

### Shadows

| Name | Value | Token |
|------|-------|-------|
| window | `0 3px 0 #9ea096` | `--shadow-window` |
| window-float | `0 16px 16px -16px rgba(0, 0, 0, 0.35)` | `--shadow-window-float` |
| dialog | `0 25px 50px -12px rgba(0, 0, 0, 0.25)` | `--shadow-dialog` |
| button | `0 3px 0 #b17816` | `--shadow-button` |
| dock | `0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -4px rgba(0, 0, 0, 0.1)` | `--shadow-dock` |

### Layout

- **Page max-width:** 1200px for reader content; desktop chrome may use the full viewport
- **Section gap:** 64px
- **Card padding:** 24–32px
- **Element gap:** 8px
- **Desktop gutter:** 16px

## Components

### Desktop Canvas
**Role:** Immersive site frame and primary brand signature

Fill the viewport with the grass/carpet desktop wallpaper, using Desktop Mist (#eeefe9) as the fallback. Keep a compact taskbar across the top and application shortcuts down both sides. Place the main reader window in the center with enough wallpaper visible to preserve the desktop illusion. On small screens, collapse the decorative desktop and prioritize the reader content rather than shrinking icons until they are illegible.

### Top Taskbar
**Role:** Global navigation and persistent conversion action

A warm Window Chrome (#e5e7e0) strip, roughly 48–56px high, with a subtle lower border. Product and company menus sit left; a compact Brand Yellow or OS Button 'Get started' action sits right. Use 14px RoundHog labels and 6px control radii. It should read as an operating-system menu bar, not a floating glass navbar.

### Application Icon Dock
**Role:** Secondary navigation and playful desktop atmosphere

Use small pictogram icons above short 12px labels, arranged vertically along the left and right edges. Icons may resemble home, documents, pricing, shop, and trash utilities. Keep hit areas at least 40px even when the visible glyph is smaller. A floating dock variant uses Window Chrome, a 1px Border, 16px radius, and the dock shadow.

### OS Reader Window
**Role:** Primary page container

Paper (#fdfdf8) content inside a 1px Window Border, 6px radius, and `0 3px 0 #9ea096` hard lower edge. Add a Window Chrome title bar with small minimize/maximize/close glyphs and a restrained separator. Long content scrolls inside or extends as a centered window; do not replace this with a generic rounded marketing-card stack. Floating child windows may add the dialog shadow.

### Raised OS Button
**Role:** Primary signup, install, and desktop action

OS Button (#eb9d2a) or Brand Yellow (#ffa81c) fill, 1–1.5px OS Button Border (#b17816), Ink text, RoundHog 500, 8px radius, and `0 3px 0 #b17816`. On hover, slightly deepen the fill; on active, translate down 2–3px and reduce the lower edge so the button feels physically pressed. Keep the label on one line.

### Secondary OS Button
**Role:** Companion action such as 'Install with AI'

Paper fill, the same orange border and hard lower edge as the primary button, 8px radius, and Ink text. Do not introduce a gray ghost-button system beside it; the matched physical construction is what makes the pair feel like desktop controls.

### Product Tabs
**Role:** Switch between major product narratives

Use a row of compact 14px/600 tabs with 6px top radii and square bottom corners. The selected tab is Brand Purple (#a737d2) with white text; inactive tabs use transparent or Window Chrome with Muted text. The selected tab must connect visually to a matching purple frame around the product panel below.

### Signup Card
**Role:** High-emphasis conversion panel inside the hero

Paper surface, 1px Border, 6px radius, 24px padding, and optional dialog shadow when floating. Start with an 18px/700 title and a short checklist, then stack one primary and one secondary OS button at full width. Keep it compact and practical, like a setup dialog rather than a pricing card.

### Install Command
**Role:** Terminal alternative to browser signup

Use Source Code Pro at 14px inside a Paper or Window Chrome field with a 1px Border and 4–6px radius. Include a discreet copy control and preserve the full command on desktop; allow horizontal scrolling on narrow screens. Do not syntax-highlight it with a rainbow palette.

### Product Artifact Window
**Role:** Demonstrate analytics, agents, inbox, or error tracking

Build real interface artifacts: sidebar, query row, event table, line chart, report list, or pull-request review. Frame each in the same Paper/Window Chrome language with 6px corners and hairlines. Product colors such as Cobalt, Mint, Success, and Danger belong inside these artifacts, not as decorative washes across the page.

### Shameless CTA
**Role:** Closing conversion section with self-aware humor

Use an intentionally kitschy retail or physical-media prop, direct sales language, and one orange action. The humor should be specific to the product and medium; avoid random memes or generic quirky copy. Keep the underlying signup controls clear and accessible despite the joke.

## Do's and Don'ts

### Do
- Preserve the desktop metaphor: taskbar, application icons, and a central reader window are structural, not optional decorations.
- Use RoundHog everywhere except code and terminal content, where Source Code Pro is the explicit contrast.
- Build hierarchy from Paper and Window Chrome surfaces, hairline borders, and compact 4–8px radii.
- Reserve Brand Yellow and OS Button orange for primary actions; reserve Brand Purple for selected product context.
- Use detailed product UI and functional-looking desktop controls to carry the technical story.
- Let copy be direct, dry, and occasionally absurd while keeping setup instructions genuinely useful.
- Provide a simplified mobile reader layout and respect reduced-motion preferences for dock and window movement.

### Don't
- Don't reduce the style to cream backgrounds plus a hedgehog mascot; the operating-system composition is the signature.
- Don't use a glassmorphic floating navbar, neon gradients, or oversized soft shadows on ordinary cards.
- Don't make every button purple, blue, or tangerine; chromatic actions stay predominantly orange-yellow.
- Don't mix in editorial serif headlines or a second decorative display family.
- Don't scatter generic feature cards over a blank canvas; product demonstrations should look like usable software.
- Don't keep desktop side docks visible at the expense of mobile readability or accessible touch targets.
- Don't imitate PostHog trademarks, mascot artwork, or brand copy in unrelated commercial products; reuse the design language, not the identity.

## Surfaces

| Level | Name | Value | Purpose |
|-------|------|-------|---------|
| 0 | Desktop Mist | `#eeefe9` | Neutral fallback and outer desktop field |
| 1 | Window Chrome | `#e5e7e0` | Taskbar, title bars, inactive tabs, and docks |
| 2 | Paper | `#fdfdf8` | Main reader, cards, dialogs, and input surfaces |
| 3 | Brand Purple | `#a737d2` | Selected product tab and its connected frame |
| 4 | Brand Yellow | `#ffa81c` | High-emphasis action surface |

## Elevation

- **Desktop window:** `0 3px 0 #9ea096`, plus a restrained `0 16px 16px -16px rgba(0,0,0,.35)` when floating
- **Raised action:** `0 3px 0 #b17816`
- **Modal/dialog:** `0 25px 50px -12px rgba(0,0,0,.25)`
- **Floating dock:** `0 10px 15px -3px rgba(0,0,0,.1), 0 4px 6px -4px rgba(0,0,0,.1)`

## Imagery

The homepage environment is photographic or richly textured: a green grass/carpet wallpaper gives the desktop its unmistakable physical setting. Application glyphs and window controls are compact, utilitarian pictograms with slightly playful proportions. Product screenshots should be rebuilt as crisp UI artifacts whenever possible, not blurred decorative images. Mascots and joke photography can appear at specific narrative moments, but they never replace the core desktop composition or product evidence. No generic stock photography, abstract gradient blobs, or full-page illustration galleries.

## Layout

The desktop shell occupies the full viewport, with a fixed-looking top taskbar and side shortcuts framing a central reader window. Within the reader, use a max-width content column around 1200px and 48–80px horizontal padding at large sizes. The hero is a two-column text-plus-signup-dialog composition, followed by a wide product demo with connected purple tabs. Subsequent sections alternate detailed product windows, compact feature lists, data sources, and a humorous closing CTA. Section spacing is comfortable at 48–64px rather than cavernous. Desktop chrome can be sticky; the reader itself remains the dominant scroll container. Below 768px, hide or simplify the side docks, collapse the hero to one column, and let the reader window approach full width.

## Agent Prompt Guide

**Quick Color Reference**
- text: #111111 (Ink)
- heading: #111827 (Heading Ink)
- background: #eeefe9 (Desktop Mist) plus textured desktop wallpaper
- window chrome: #e5e7e0
- content surface: #fdfdf8 (Paper)
- border: #bfc1b7; outer window: #9ea096
- primary action: #eb9d2a / #ffa81c
- selected product tab: #a737d2

**Example Component Prompts**
1. **Desktop hero**: Full-viewport textured green desktop with a 52px Window Chrome taskbar and vertical app shortcuts on both edges. Center a Paper reader window with a 6px radius, Window Border, and 3px hard lower edge. Inside, use a two-column hero: 36px/800 RoundHog headline and 16px body on the left, compact signup dialog with stacked orange actions on the right.
2. **Product tabs and demo**: Three 14px/600 RoundHog tabs with 6px top radii. Selected tab uses #a737d2 and white text; inactive tabs use #e5e7e0 and #4d4f46. Connect the selected tab to a purple-outlined Paper product window containing a realistic agent conversation, analytics table, or report inbox.
3. **OS button pair**: Primary button #eb9d2a with #b17816 border and `0 3px 0 #b17816`; secondary button #fdfdf8 with the same border and shadow. Both use 8px radius, 18px/500 RoundHog, full-width in a signup dialog, and a 2px downward active press.
4. **Desktop dock**: Vertical utility icons with 12px labels and generous transparent hit areas. A floating horizontal variant uses #e5e7e0, 1px #bfc1b7, 16px radius, 10px padding, and the dock shadow; animate only transform and disable movement under reduced motion.
5. **Terminal install row**: #fdfdf8 field, 1px #bfc1b7 border, 6px radius, Source Code Pro 14px, horizontal overflow on mobile, and a small Window Chrome copy button. Pair it with one plain text link rather than another large CTA.

## Source Notes

- Source: [https://posthog.com/](https://posthog.com/), public homepage inspected 2026-12-11.
- Values were taken from rendered computed styles and public CSS custom properties, including `--ph-brand-yellow`, `--ph-brand-purple`, `--ph-neutral-background`, `--ph-window-background`, and `--ph-window-elevation`.
- The source homepage changes over time. This template captures the desktop-OS iteration observed on the inspection date; it is a reusable style reference, not an official PostHog theme or a claim of affiliation.
