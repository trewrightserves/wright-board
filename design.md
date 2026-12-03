# MotherBoard design system

The recipe every build and review works from. Source of record: Ketera's concept sheets (Dec 1-2, 2026) and the live Founders Edition build. If code and this file disagree, this file wins and the code gets fixed.

## Palette (pinned)

- Warm White #FDFBF7 (page background, light)
- Sky Blue #DCECF5 (card header band, quiet surfaces)
- Butter Yellow #FBE8A8 (warm highlights, trial pill)
- Soft Peach #F5D8C7 (soft accents)
- Champagne Gold #C5A46D (logo nodes, verse, fine lines)
- Muted Sage #98B08C (detail accent: icons, traces, small labels)
- Deep Forest #46583F (headings, wordmark, action accent)
- Gold label text uses the darker gold #A8842F or forest, never pale gold on pale ground.

Accent rule: sage is the detail accent, forest is the action accent. Primary buttons use the deep forest fill in light mode so white text clears contrast. Nothing else gets a new color without a design note.

### Dark palette (pinned)

The app follows the system dark preference. These existing dark tokens are pinned:

- `--bg`: `#12242e`
- `--bg2`: `#1a303d`
- `--card`: `#1e3542`
- `--card2`: `#24404f`
- `--ink`: `#f4efdc`
- `--ink2`: `#bccbb2`
- `--line`: `#33505c`
- `--accent`: `#a9c98d`
- `--accent-deep`: `#c4e0aa`
- `--accent2`: `#e3c878`
- `--good`: `#9ccb85`
- `--bad`: `#ffa183`
- `--gold`: `#e3c878`
- `--trace`: `#c5a46d`
- `--sage`: `#2b4530`
- `--sky`: `#27455c`
- `--butter`: `#4d421f`
- `--peach`: `#51351f`
- `--rose`: `#4e2f26`
- `--tagink`: `#c4e0aa`
- `--shadow`: `0 2px 8px rgba(0,0,0,.18)`

Dark action text: #1D2B16; trial pill text: #241A02. Dark warning surfaces (tags, paused states, sample and trial banners): #4A3A10, text #FFD970, border #8A6D1F where present. Sabbath banner: #4D421F to #463A1A, text #F3DF9E. The active tab badge uses `--ink`. Shared logo, vision washes, chart colors, and other fixed component accents retain their existing values in both modes.

## Type

- Display and headings: Georgia, serif. Body: system sans.
- Body text 16px. Useful supporting copy about 14px; tiny uppercase labels are for nonessential labels only.
- Card titles are real h2 headings, one size across all eight Board cards.
- No em dashes in user-facing copy.

## Layout

- Board grid: 3 columns at 1100px and up, 2 at 760px, single column below. Tracks are minmax(0,1fr); cards size to their content (align-items:start), never stretch to the tallest neighbor.
- Cards: 16px padding, 18px radius, one subtle shared shadow. Card previews are bounded (about 3 routines or people, 4 events) with a "View all (N)" action.
- Phone header: compact brand row, Show viewer row, one Device menu for trial, sync, PIN, Privacy, and Display. The header scrolls away on phones. Tabs are 44px minimum, five predictable columns.
- Every interactive target is at least 44 by 44px. No sideways scrolling at any width: long words and URLs wrap (overflow-wrap:anywhere), flexible text slots carry min-width:0.

## Brand marks

- Logo is concept B, Integrated Home: sage house outline, thin circuit traces with gold nodes inside, converging on a soft gold heart. Header and lock screen.
- Proverbs 31:27 appears in the header (wide screens), the Faith card, the lock screen, and the Board foot. It is part of the design, not decoration to be pruned.
- The eight Board cards, in order: Family Vision, Daily Routines, Responsibilities, Meals, Calendar, Faith, Family Sync, Family Pulse. Family Sync is the card's name.
- Gold circuit-trace divider under the header and above the footer.

## Motion (DesignCode rules, adopted Dec 3, 2026)

- Entrances stagger 40 to 90 ms apart, blur plus a small rise, about half a second per piece. Never bounce.
- One big moment only: the celebration overlay. Everything else stays quiet (Pulse rings easing to their value is the model).
- Every view gets at most one moving element, and it moves for a reason.
- prefers-reduced-motion is respected: motion off means everything simply appears.

## States

- Empty states distinguish three cases: not set up yet (offer the setup action), a filtered person's empty day, and a genuinely clear configured day (reassuring copy).
- Family Pulse rings with no basis that day show a neutral dash and "No data today," never a false 0% or 100%. Goals with nothing recorded say "No goals recorded."
- Cards filtered by the Show selector say so; household cards label themselves "Whole family."
