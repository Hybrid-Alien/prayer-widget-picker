# Prayer widget picker — ٢٠٠ شكل لويدجت الصلاة

A single static page, right-to-left Arabic, no login, no app: 200 tappable options for the
prayer widget design. Each option is a live preview of the same widget (next prayer +
remaining time, the five prayer times, Ramadan countdown) in a different Arabic font and
colour/spacing variant.

- `index.html` — the picker (all fonts are self-hosted under `fonts/`, so every card renders
  its own typeface on any device)
- `options.md` — the option id → font · variant map (001–200)

Options are numbered by font, ten per font: `001–010` Amiri, `011–020` Cairo, … `191–200` Alexandria.
Open `index.html#selftest` for the built-in self-check (option count, font load status, picks text).
