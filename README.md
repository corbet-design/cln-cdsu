# cdsu: design, ui

**How interfaces look and behave.**

| | |
|---|---|
| Family | design (`cds`, content design system): what is made to last and what generators draw from |
| Letter | `u`, ui |
| Belongs here | interface designs for apps on desktop, web and terminal: essence, frame, controls, interaction, feedback and adaptiveness |
| Serves | product interfaces and every generator that makes an interface or demo |
| Border | visual tokens (`cdsl`, looks); brand marks (`cdsb`, brand); document layout (`cdsp`, pages); web design layouts (`cdsw`, web); multi-step flows (`cdsj`, journeys); timing and easing (`cdsm`, motion); icons and charts (`cdsg`, graphics); copy (`cdst`, tone) |

## Layout

| Path | Holds |
|---|---|
| [form.toml](form.toml) | what can be decided |
| [guide.md](guide.md) | how to describe one well |
| [entries/](entries/README.md) | one description per folder (`entry.toml`, `words.md`, `examples/`); sub-folders are sublevels |
| [shared/](shared/README.md) | descriptions that combine with any entry |

The layout and feedback loop are defined in `cds/docs/CONCEPT.md`, `cds/docs/LAYOUT.md` and `cds/docs/LOOP.md`.

`cds check .` checks this repository; `cds` comes from <https://git.corbet.ch/corbet-design/cln-cds>.
