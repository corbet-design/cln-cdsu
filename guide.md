# How to describe interface styles

## What ui decides

`cdsu` describes interactive UI structure and behaviour across desktop, web, and terminal: essence, frame, controls, interaction, feedback, and adaptiveness.

Neighbours: `cdsb` (brand marks, core colours, typefaces); `cdsl` (semantic colour, type, spacing, corners, elevation); `cdsm` (timing, easing, choreography — `cdsu` points to it and owns `reduced-motion`); `cdsp` (pages); `cdsw` (live web designs); `cdsj` (journeys); `cdst` (tone); `cdsg` (icons, charts). Toolkit choice is the generator's.

## Recognising and starting

At first glance a person reads `navigation`, `grouping`, `density`, `look`, and `signifiers`. Identical grids feel opposite when one pairs `explicit` controls with `confirm-dialog` while another pairs `subtle` controls with `keyboard-first` shortcuts and `undo-toast`. Put that trait in `essence.signature`.

Fill `essence` (`character`, `signature`, `never`) first, then five `frame` fields: `look`, `navigation`, `density`, `signifiers`, and `input-mode`.

Across four prompting guides (Anthropic, OpenAI, v0, Lovable): state direction and density early, name real states and copy (no placeholders), list explicit `never` bounds, plan tokens before code, and inspect rendered views for overlap and jump.

Use `words.md` for keybindings (`j`/`k`, `Esc`), breakpoints, or copy limits. Use `examples/` for visual questions; list fields in `shows`, set `like`, and note what to inspect and ignore.

## Craft rules (with reasons and exceptions)

- **Avoid nested filled cards (`grouping`, `signifiers`):** Keep containers flat unless `grouping` is `cards` or `panes`, or a control sits inside a sheet; stacked boxes add clutter (`fleet`, `wip`).
- **Row honesty (`control-labels`, `signifiers`):** Match trailing row marks to their action (navigation vs toggle vs inline value) so users know before pressing.
- **Adaptive choice prompts (`fleet` starting point):** For up to 8 options, pick shape by content: 2-column image cards (16:10) with inset ring and corner check (clear on pale photos), full-width rows for descriptions or labels over 26 chars, or wrapping chips for short equal labels, plus an optional note. Break for portrait (`9:16`) or square (`1:1`) media, or closed enums without a note.
- **States beyond colour (`status-cues`):** Pair hues with a fixed icon or word (`wcag-use-of-color`, `wegoplace`). Monochrome or terminal UIs use borders or text emphasis (`shape-and-text`).
- **Recolour disabled and muted controls (`wegoplace`, `fleet`):** Avoid `opacity < 1` on readable secondary text or disabled primary buttons, which shifts on tinted grounds and leaves solid buttons loud; `wegoplace` recolours all disabled controls, `fleet` recolours solid primary buttons.
- **Touch density, reach, and fields (`target-size`, `density`, `input-mode`):** Hybrid `pointer-and-keyboard` UIs can pair compact desktop controls (`32 px` / `14 px` in `fleet`) with thumb targets on touch (`44 x 44 px` starting point in `fleet`, `wegoplace`). On compact touch buttons (`28–36 px` in `wegoplace`), expand vertical invisible padding above and below — never sideways into neighbours, and upward only when a row underneath would steal downward taps; leave `44 px` minus control height between wrapped rows (`lexicommons` idea). Break `44 px` for dense pointer tools (`24 px` WCAG minimum) or keyboard-only grids (`0`). Keep touch form fields at least `16 px` (`wegoplace`, `fleet` starting point) to stop WebKit auto-zoom, and turn off autocorrect/autocapitalize on search or domain fields.
- **Safe areas and DOM order (`narrow-layout`):** Test narrow (`320 px`) and landscape notch screens (`844 x 390`, `47 px` side and `21 px` bottom insets in `wegoplace`) so text clears notches, bars, and floating action buttons. Never reorder controls with flex reverse or CSS `order` (`wegoplace`).
- **No jumping and non-blocking motion (`loading-feedback`, `motion`, `reduced-motion`):** Draw local data on frame 1; use `skeleton` only for network waits, matching final bounds. Keep busy buttons fixed-width with a centred spinner over the hidden label (`fleet`, `wegoplace`), and use equal-width digits on live counters. Animate `transform` and `opacity` only, routing taps to the target immediately and letting presses finish running moves. Keep `[hidden]` stronger than `display` rules (`de-kat-windmill`, `wegoplace`, `fleet`), and freeze background scroll when a `bottom-sheet` input opens a mobile keyboard (`wegoplace`). Under `reduced-motion = "none"`, start no animations and use `0 s` transition duration and delay — never `0.01 ms`, which queues transitions so layout measurements right after a state change read old bounds (`wegoplace`).
- **Quiet updates and toast control (`notifications`):** Default to silent updates rather than `"update ready"` banners or raw codes unless opted in; `fleet` saves drafts and reloads when hidden or idle (`4 s` typing, `2 s` pointer). Clear prior hide timers in one toast controller, group bursts, give action/`Undo` toasts longer timeouts (`8 s` vs `5 s` in `wegoplace`), and hold only one-time notices until dismissed.
- **Safe initial focus (`destructive-guard`):** Land initial focus inside confirmation sheets on a safe control or container, never `Delete`, so a stray `Enter` cannot destroy data (`wegoplace`).

## Sublevels and shared entries

Sublevels capture screen shifts inside one UI: `settings` (`field-labels`, `validation-timing`), `inspector` (`secondary-views`, `action-reveal`), or `empty` (`empty-state`).

Shared entries hold portable modes: `+ keyboard-only` (`input-mode`, `shortcuts`, `shortcut-hints`, `target-size = 0`), `+ touch-kiosk` (`input-mode = "touch-only"`, `target-size = 44`), `+ reduced-motion` (`reduced-motion = "none"`), or `+ review-desk` (`navigation = "none"`, `secondary-views = "side-sheet"`, single-key shortcuts, contextual chrome over media, 2-up comparison layout).

## Typical mistakes and how to spot them

| Mistake | How to spot it |
|---|---|
| Colour-only state or faded text | Check greyscale / colour-blindness simulation; flag `opacity < 1` on readable secondary text or loud disabled primary buttons. |
| Stale jump or `[hidden]` leak | Test `prefers-reduced-motion: reduce` for old post-change bounds, toggle `[hidden]` on flex/grid controls, check offline frame 1 for `"null"`/`"undefined"`. |
| Update noise or destructive `Enter` | Press `Enter` right after opening each confirm sheet; grep copy for raw codes or unasked update banners. |
| Touch zoom, notch clip, swapped order | Walk `320 px` and `844 x 390` (`47`/`21 px` insets) for `< 16 px` touch fields, floating-button overlap, wrapped-row tap theft, flex-reversed controls. |

## Mixing

- **Can lie in between:** `target-size`, `density` (one tier), `reduced-motion`, compatible `choices` lists. Blend `look` and `motion` in `cdsl` and `cdsm`, then reference them.
- **Take whole from one:** `navigation`, `secondary-views`, `grouping`, `input-mode`, `signifiers`, `focus-indicator`, `control-labels`, `field-labels`, `action-reveal`, `validation-timing`, `destructive-guard`, `status-cues`, `empty-state`, `appearance`, `narrow-layout`.
- **Traps & shifts:** stacking `top-bar`, `sidebar`, and `persistent-bar` starves content; pairing `touch-first` with `on-hover-or-focus` hides actions. **"Warmer"** softens `look`, loosens `density`, prefers `icon-and-text` and `undo-toast`; **"denser"** sets `compact`, lowers `target-size` toward `24` (`0` terminal), prefers `split-pane` and `status-line`. Rewrite `essence` fresh.

## Together with others

| Category | Must agree | May contrast on purpose |
|---|---|---|
| `cdsl` | `appearance` (`system`/`user-toggle`) needs light/dark sublevels; `explicit` needs contrast; `compact` needs tight `space-base`; `ink-muted` meets `cdsl` `contrast-min` on selection washes; touch fields stay `>= 16 px` | airy typography in a `command-first` shell |
| `cdsm` | `move-duration` `< 400 ms` for `keyboard-first` or `compact`; `reduced-motion` fits input; overshoot only on small controls, none on sheets (`fleet`) | calm layout with `cut` or `ease-out` feedback |
| `cdst` | short copy for `compact`, `text-only`, `status-line`; plain recovery copy | austere workbench with warmer empty copy |
| `cdsj` | `navigation` (`breadcrumbs`, `top-bar`) and `secondary-views` support `progress-cue` and `backtracking` | `locked` flow in a spacious UI |
| `cdsg` / `cdsb` | icons legible at `target-size` and `density`; `icon-only` needs clear icons | subdued chrome with vivid `cdsb` accent |
| `cdsz` | short `duration` and `immediate` `attack` keep UIs snappy | tactile clicks in a minimal shell |

## Sample (invented)

Invented `sample` for `entry.toml` only. Never create folders under `entries/` or `shared/`.

```toml
# entries/sample/entry.toml (invented)
contract = 1
about = "Keyboard-first workspace for reviewing queues and editing records."
state = "draft"

[fields]
character = ["dense", "crisp", "keyboard-driven", "uncluttered"]
signature = "Split inspector opens beside the queue with inline keycap hints on every row action."
never = ["Never hide primary actions behind hover-only menus", "Never block routine saves with modal alerts"]
look = "sample-slate"
navigation = "sidebar"
density = "compact"
signifiers = "subtle"
input-mode = "keyboard-first"
shortcuts = ["modifier", "single-key", "command-palette"]
shortcut-hints = ["inline"]
focus-indicator = "outline-ring"
secondary-views = "split-pane"
grouping = "panes"
loading-feedback = ["skeleton", "progress-bar"]
notifications = ["toast", "banner"]
status-cues = "glyph-and-word"
destructive-guard = "undo-toast"
appearance = "user-toggle"
narrow-layout = "drawer-and-stack"
target-size = 28
reduced-motion = "opacity-only"
```

## This form follows ...

- **Adopted:** WCAG 2.2 (`status-cues` SC 1.4.1, `target-size`, `focus-indicator`, `action-reveal`, `narrow-layout`, `reduced-motion`), CSS Color Adjustment (`appearance`), WAI-ARIA APG (`shortcuts`, `input-mode`), GNOME HIG (`navigation`, `secondary-views`, `control-labels`, `notifications`, `loading-feedback`, `empty-state`, `destructive-guard`), Primer (`density`, `field-labels`, `validation-timing`, `error-recovery`, `empty-state`), Fluent 2 (`density`, `narrow-layout`), shadcn/ui (`toast`, `sheet`, `popover`, `empty`, `skeleton`, `spinner`, `progress`, `field`, `kbd`; `look` token split), Ratatui and Textual (`split-panes`, `command-palette`, `persistent-bar`), NN/g & Laws of UX (`signifiers`, `grouping`, `loading-feedback`), Anthropic/OpenAI/v0/Lovable prompting guides, and UI craft from Imaginative Prompting (`fleet`, `wip`, `de-kat-windmill`) and NeedWright LLC (`wegoplace`).
- **Departures:** Visual and timing tokens live in `cdsl` and `cdsm`; screen payloads (A2UI, OpenUI, Adaptive Cards) and datasets (Enrico, Design2Code) are omitted (`cdsu` describes reusable UI behaviour). Model syntax belongs in model profiles; toolkits in the generator.
