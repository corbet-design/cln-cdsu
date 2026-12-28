# How to describe interface styles

## What ui decides, and its border

`cdsu` describes how an interactive interface is structured and how it behaves on desktop, web, and terminal: its essence, navigation shell, density, clickability signifiers, input model, controls, feedback, and adaptiveness.

Neighbours hold the rest:
- `cdsb` (brand) holds core marks, colours, and typefaces; `cdsl` (looks) assigns semantic roles (`ground`, `surface`, `ink`, `contrast-min`, spacing, corners, and how `elevation` lifts surfaces) and refers to `brand`. `ui` decides structural `grouping` (cards, bands, dividers, panes, whitespace) and points to a look with `look`.
- `cdsm` (motion) holds timing, easing, and choreography; `ui` points to it with `motion` and owns the `reduced-motion` accessibility fallback.
- `cdsp` (pages) holds document, book, and mail layout.
- `cdsw` (web) holds the existing web designs currently in use (unchanged); new web UI descriptions belong in `cdsu` and its visual neighbours.
- `cdsj` (journeys) holds multi-step paths across screens; `ui` holds how one screen or workspace operates.
- `cdst` (tone) holds copy and wording; `cdsg` (graphics) holds icons and diagrams.
- Which toolkit or framework builds it (GTK, React, Ratatui, Textual) is the generator's choice and never a field.

## What people recognise at once

Before reading a label, a person reads an interface's spatial shell (`navigation`), content `grouping` (cards vs bands vs panes), packing (`density`), look (`look`), and signifier strength (`signifiers`). Two interfaces with identical grids, colours, and density still feel unmistakably different when one relies on `explicit` framed controls and cautious `confirm-dialog` guards while the other uses `subtle` borderless controls, `keyboard-first` shortcuts, and immediate `undo-toast` recovery. Name that defining combination in `essence.signature`.

## The five fields to start with

Fill `essence` (`character`, `signature`, `never`) first; that alone gives a usable entry. When adding the `frame` group, these five fix the interface's identity:
1. `look` — which `cdsl` look supplies colours, type, spacing, corners, and elevation.
2. `navigation` — `none`, `top-bar`, `bottom-tabs`, `sidebar`, `split-panes`, `breadcrumbs`, or `command-first`.
3. `density` — `compact`, `comfortable`, or `spacious`.
4. `signifiers` — `explicit`, `subtle`, or `contextual`.
5. `input-mode` — `pointer-and-keyboard`, `keyboard-first`, `keyboard-only`, `touch-first`, or `touch-only`.

## How to describe one well

Use `form.toml` fields for structural and behavioural rules that hold across screens. Across the four cited guides (Anthropic, OpenAI, Vercel v0, and Lovable), three rules agree:
1. **State visual direction and constraints up front:** leaving palette, density, or container expectations blank pushes models toward generic defaults.
2. **Name concrete components, states, and real copy:** specify empty, loading, and error behaviour and realistic wording instead of vague genres or placeholder text.
3. **Give explicit boundaries (`never`):** name specific default tropes or regions not to touch so models do not invent unwanted chrome or alter surrounding layout.

Anthropic and OpenAI additionally advise **two-pass planning and visual checks**: draft core tokens and layout structure before writing code, then inspect rendered screenshots for overlap and shifting element bounds.

Use `words.md` for what fields cannot hold: exact keybinding grammar (`j`/`k` navigation, `Esc` dismissal), when a dense table turns into cards, or hard rules ("never truncate primary actions").

Use `examples/` for what neither fields nor words capture alone: the exact visual balance of a busy pane, how focus stands out against an active selection, or how a toast and banner stack. Pick one real screenshot or short clip that settles a question. In `example.toml`, list only what it demonstrates in `shows`, set `like = true` or `false`, and write a `note` saying what to inspect and what to ignore (for example: "Look at the active pane border and bottom keybind bar; ignore the sample log lines.").

## Sublevels and shared entries

Sublevels capture screen-type shifts inside one interface while keeping its identity (`essence`, `look`, `navigation`, `grouping`, `density`, `signifiers`, `input-mode`) intact: for example `settings` (`field-labels`, `validation-timing`), `inspector` (`secondary-views`, `action-reveal`), or `empty` (`empty-state`).

Shared entries capture portable modes that combine with any UI (`+ keyboard-only`, `+ touch-kiosk`), overriding fields such as `input-mode`, `shortcuts`, `shortcut-hints`, `target-size`, or `reduced-motion`.

## Mixing

Mixing makes a new entry from two or three existing UIs (`from` records what came from whom). Unlike visual tokens, interaction models cannot be averaged:
- **Can lie in between:** `target-size` (a number in `px` between the parents), `density` (stepping one tier, e.g. `compact` + `spacious` -> `comfortable`), `reduced-motion` (stepping between `none` and `opacity-only` or `essential-only`), and `choices` lists (`shortcuts`, `shortcut-hints`, `loading-feedback`, `notifications`, `error-recovery`) where compatible mechanisms combine without crowding the same edge. Blend `look` and `motion` inside `cdsl` and `cdsm`, then reference the resulting entries.
- **Must be taken whole from one:** `navigation`, `secondary-views`, `grouping`, `input-mode`, `signifiers`, `focus-indicator`, `control-labels`, `field-labels`, `action-reveal`, `validation-timing`, `destructive-guard`, `empty-state`, `appearance`, and `narrow-layout`. Averaging a `sidebar` with `split-panes`, or splitting sibling screens between `cards` and `bands`, `explicit` and `contextual` signifiers, `above` and `floating` labels, or `toast` and `confirm-dialog` idioms breaks users' mental models.
- **What usually goes wrong:** stacking one parent's `top-bar` onto another's `sidebar` and `persistent-bar` until content starves; pairing `touch-first` `input-mode` with `on-hover-or-focus` `action-reveal`; or mixing `confirm-dialog` and `undo-toast` arbitrarily on sibling actions.
- **How a single adjective moves fields:** asking for **"warmer"** shifts `look` toward a softer `cdsl` look, steps `density` looser (`compact` -> `comfortable`), moves `control-labels` toward `icon-and-text`, moves `empty-state` toward `symbolic-action` or `illustrated-guide`, and prefers `undo-toast` over abrupt guards. Asking for **"denser"** tightens `density` (`compact`), lowers `target-size` toward `24` (or `0` in TUI), favours `split-pane` secondary views, and replaces floating `toast` notices with `inline` or `status-line` feedback.
- **Rewriting `essence`:** never stitch parent `character` or `signature` lines together. Write a fresh `character` list ordered by what dominates the mix, a single new `signature` naming the trait that unifies it, and a `never` list guarding against the blend's weak spots.

## Together with others

| Category | Must agree | May contrast on purpose |
|---|---|---|
| `cdsl` (looks) | `appearance` (`system`/`user-toggle` needs light and dark look sublevels); `signifiers = "explicit"` needs visible border or fill contrast; `compact` needs tight `space-base` steps | airy `look` typography inside a terse `command-first` shell |
| `cdsm` (motion) | brisk `move-duration` (<400 ms) for `keyboard-first` or `compact` UIs; `reduced-motion` matches the UI's interaction model | calm layout paired with crisp `cut` or `ease-out` feedback |
| `cdst` (tone) | short copy for `compact`, `text-only`, or `status-line` UIs; matching recovery style in `error-recovery` | austere workbench UI with slightly warmer empty-state copy |
| `cdsj` (journeys) | `navigation` (`breadcrumbs`, `top-bar`) and `secondary-views` must support `progress-cue` and `backtracking` | strict `locked` step flow presented inside a spacious, calm UI |
| `cdsg` (graphics), `cdsb` (brand) | icons stay legible at `target-size` and `density`; `icon-only` needs unmistakable `cdsg` icons | subdued chrome paired with vivid `cdsb` accent on the single primary action |
| `cdsz` (zound) | short `duration` and `immediate` `attack` support UI responsiveness (`cdsu` carries no `sound` `ref` itself; paired by style or caller) | organic `wood`/`paper` tactile clicks inside a minimal digital shell |

## Sample (invented)

Invented entry named `sample` to illustrate `entry.toml` only. Never create folders under `entries/` or `shared/`.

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
destructive-guard = "undo-toast"
appearance = "user-toggle"
narrow-layout = "drawer-and-stack"
target-size = 28
reduced-motion = "opacity-only"
```

## This form follows ...

This form adopts its vocabulary from open accessibility standards, desktop/web/terminal design systems, and UI prompting practice, departing only to respect category borders:

- **Adopted:** W3C WCAG 2.2 (`target-size`, `focus-indicator`, `action-reveal`, `narrow-layout`, `reduced-motion`), W3C CSS Color Adjustment (`appearance`), WAI-ARIA APG (`shortcuts`, `input-mode`), GNOME HIG (`navigation`, `secondary-views`, `control-labels`, `notifications`, `loading-feedback`, `empty-state`, `destructive-guard`), GitHub Primer (`density`, `field-labels`, `validation-timing`, `error-recovery`, `empty-state`), Fluent 2 (`density`, `narrow-layout`), shadcn/ui Components and Registry Schema (`toast`, `sheet`, `popover`, `empty`, `skeleton`, `spinner`, `progress`, `field`, `kbd` naming; `look` token separation via `cssVars`/`font`), Ratatui and Textual (`split-panes`, `command-palette`, `persistent-bar`), NN/g & Laws of UX (`signifiers`, `grouping`, `loading-feedback`), and UI prompting guides from Anthropic, OpenAI, Vercel v0, and Lovable (`essence` character, signature, `never` guardrails, and `grouping`).
- **Departures and omissions:** Raw visual and timing tokens from W3C DTCG 2025.10 and shadcn/ui `cssVars`/`font` stay in `cdsl` and `cdsm`, referenced via `look` and `motion`. Declarative screen payloads (Google A2UI v1.0, Thesys OpenUI, Microsoft Adaptive Cards) and screen-topic datasets (Enrico, Design2Code) are not adopted as fields because they classify or serialize *one screen's content tree*, whereas `cdsu` specifies *reusable UI style and behaviour* across screens. Model-specific syntax and length rules belong in model profiles, and toolkit names belong to the generator.
