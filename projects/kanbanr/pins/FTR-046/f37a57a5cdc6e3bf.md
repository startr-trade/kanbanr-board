# The monitor's shared components and design tokens

Tabs with counts, accordion rows, a sortable and filterable table, stat tiles, progress bars, severity pills, a matrix, a timeline and a stage stepper, all on one set of colour, type and spacing tokens. Today there are none: Review has 17 one-off components and Releases has 6. FTR-038, FTR-041, FTR-042 and FTR-043 and the Overview are all built from these.

From [the monitor recommendation (16 Nov 2026)](/p/kanbanr/docs/file/notes/monitor-recommendation-2026-11-16.md), accepted by the person the same day: "I would like to use these pages to make decisions and plan items. ... I need to be convinced before recommending to others." Size: about 2 agent-days.

[FTR-042](/p/kanbanr/feature/FTR-042) has since moved to v0.9.0. It still builds from these components.

Requirements are in the definition; the design follows. The components' API is fixed in A1's shared API §7. This item builds the kit and a gallery. It migrates no existing page: each page item adopts the kit as it rebuilds its page.

## Design

**Decisions (16 Nov 2026).** The person took the recommended look for every style row and accepted every other recommendation:
- Decided (16 Nov 2026, the person): **type scale 13 / 14 / 16 / 18 / 22 px** (`--fs-1` … `--fs-5` = `0.8125 / 0.875 / 1 / 1.125 / 1.375rem`). Chips, hints and table meta use 13, body and cells 14, section titles 16, page sections 18, the page h1 22. Why: it is closest to today's look and to Linear's and GitHub's density, and 13 px is the person's minimum (decisions.md A-L1, option A). Recorded as R-9.
- Decided (16 Nov 2026, the person): **the computed severity palette.** Error `#b3262f` light / `#ff7b72` dark; warn `#875f00` / `#d29922`; ok `#177233` / `#3fb950`; info is `--accent`. A pill's background is its fg colour at 12% opacity over the surface. Why: every pair is at 4.5:1 or more on `--surface`, `--surface-2` and `--bg`, it keeps the third grey step, and it needs no outside palette (A-L2, option A). The greys and the filled accent are [DEF-082](/p/kanbanr/feature/DEF-082)'s rows of the same decision. Recorded as R-10.
- Decided (16 Nov 2026, the person): **no page-width cap** (`--page-max: none`), 24 px side padding, prose (markdown) held to `--prose-max: 80ch`; and **single-line rows at 36 px with properties as pills**. Why: the audit counts the 1,200 px cap's lost width against it, and it measured Review at 17,200 px tall; single-line rows are what cut that (A-L3, A + a). Recorded as R-11.
- Decided (16 Nov 2026, the person): **in-page tabs are underlined**: the text in `--text`, the selected tab marked by a 2 px `--accent` bar under it, never a filled pill. Why: it does not depend on white on accent, so DEF-082's 3.2:1 failure cannot recur on tabs; it is the Linear and GitHub pattern (A-L4). The shell's own navigation style is [FTR-047](/p/kanbanr/feature/FTR-047)'s. Recorded as R-12.
- Decided (16 Nov 2026, the person): **the gallery is at `/ui`, unlinked, in every build** (about 3 KB), so the person can judge the kit on an installed monitor and a walkthrough can screenshot it (B-7).
- Where other items' choices land in the kit (decisions.md A-L5, A-L6): FTR-041's stepper is `StageStepper` as dots joined by a line with the date under each reached stage; FTR-043's bands are tall with progress shown as a filled part (`Band.progress?: number`, 0..1), releases are diamonds on their own lane, and today is a solid `--accent` line. These are props of the components below; the pages choose them.

**What exists.**
- **Stylesheet.** `web/src/styles.css` (650 lines) declares colour tokens in `:root` and `:root[data-theme="light"]`:
  - `--bg --panel --panel-2 --border --text --muted --accent --accent-2 --good --warn --todo --wip --done --on-accent --control --control-hover --radius --brand-ink --brand-done`.

  It has no type, spacing or severity scale. It uses 12 different `font-size` values in px and rem, no red, and media queries at 720 px.
- **Shared components.** `web/src/components/bits.tsx` has `Loading`, `ErrorBox`, `LiveDot`, `ThemeToggle`, `TaskBadge`, `FeatureBadges` and `FeatureCard`. `PreparedPanel.tsx` and `Burndown.tsx` are shared by two pages.
- **Web checks.** They are node scripts that import pure `.ts` modules directly (Node 24 strips types), for example `check-live-settle.mjs`, or that read `.tsx` sources as text, for example `check-affordance.mjs`. None renders a component.
- `vite` 5 and `jsdom` are already dev dependencies. `react-dom/server` ships with `react-dom`.

**Where.**
- **Kit** (all new), in `web/src/ui/`:
  - `tokens.css`;
  - the components `Tabs.tsx`, `AccordionRow.tsx`, `DataTable.tsx`, `StatTile.tsx`, `ProgressBar.tsx`, `SeverityPill.tsx`, `Matrix.tsx`, `Timeline.tsx`, `StageStepper.tsx`, `States.tsx` (`Empty`, `LoadingState`, `ErrorState`), `Section.tsx` and `CopyText.tsx`;
  - the pure models `urlState.ts` (`useUrlState`, `useOpenRows` and their pure parsers), `tabs.ts`, `table.ts`, `progress.ts`, `timeline.ts`, `stepper.ts` and `tone.ts`;
  - `ui.css` (component rules, tokens only), `fixtures.ts` and `index.ts`.
- **Gallery.** `web/src/pages/UiGalleryPage.tsx` (new) and its route in `web/src/main.tsx`.
- **Stylesheet.** `web/src/styles.css` imports `./ui/tokens.css` and `./ui/ui.css` first. The `:root` blocks move to `tokens.css`, and the current names stay as aliases.
- **Checks.**
  - `web/scripts/lib/render.mjs` (new): render any `.tsx` to markup through Vite's SSR loader;
  - `web/scripts/check-ui-tokens.mjs`, `check-ui-tabs.mjs`, `check-ui-accordion.mjs`, `check-ui-table.mjs`, `check-ui-figures.mjs` (tiles, progress, pills, states), `check-ui-charts.mjs` (matrix, timeline, stepper) and `check-ui-gallery.mjs`, all new;
  - `web/package.json` scripts and `.github/workflows/ci.yml` steps.

**Schema.** None. This item touches no board data and no API.

**Public signatures.** As fixed in A1 shared API §7. In addition:
```ts
// tone.ts
export type Tone = "ok" | "info" | "warn" | "error" | "neutral";
export const TONE_WORD: Record<Tone, string>;   // the word a screen reader hears when a pill's own text does not say it: "", "note", "warning", "error", ""
// tabs.ts
export function pickTab(tabs: TabDef[], requested: string | null, preferred?: string): string;
export function visibleTabs(tabs: TabDef[]): TabDef[];               // drops hidden; keeps disabled
// urlState.ts
export function parseState<T extends Record<string,string>>(search: string, defaults: T, prefix?: string): T; // unknown keys ignored
export function writeState<T extends Record<string,string>>(search: string, next: Partial<T>, defaults: T, prefix?: string): string; // a value equal to its default is removed
export function parseOpen(hash: string): Set<string>;                // "#open=v0.8.0,v0.7.0" or "#DEF-066" (one id)
export function writeOpen(hash: string, open: Set<string>): string;
// table.ts
export function sortRows<R>(rows: R[], col: Column<R>, dir: "asc" | "desc"): R[];
export function filterRows<R>(rows: R[], cols: Column<R>[], text: string): R[];
export function toCsv<R>(rows: R[], cols: Column<R>[]): string;
// progress.ts
export interface Segment { key: string; label: string; value: number; tone: Tone }
export function percentages(segments: Segment[], total: number): number[]; // largest-remainder rounding to 100; total 0 → all 0
// timeline.ts
export function clampWindow(from: string, to: string, today: string, minDays: number): { from: string; to: string }; // widens to minDays centred on today when today is inside
export function scale(from: string, to: string, at: string): number; // 0..1, clamped; ISO dates (UTC)
// stepper.ts
export interface StageInput { key: string; label: string }
export interface History { stage: string; at: string; by: string }
export function stepsFromStages(stages: StageInput[], current: string | null, history: History[], shipped: boolean): Step[];
```

**Behaviour.**
- **Tabs.**
  - The markup is `div role=tablist aria-label=<label>`, and each tab is `button role=tab aria-selected aria-controls`. The panel is `div role=tabpanel aria-labelledby`.
  - The look is an underline (R-12): `.ui-tab` has a transparent background and `--text` text; `.ui-tab[aria-selected="true"]` has `box-shadow: inset 0 -2px 0 var(--accent)` and `font-weight: 600`. No tab rule sets `background` to an accent token.
  - The label text is `"<label> <count>"`, with the count in `<span class="ui-count">`. A count of `undefined` shows none.
  - The arrow keys move between tabs; Home and End go to the first and last.
  - The selected key is the URL parameter `param` (default `tab`), written with `history.replaceState` through react-router's `setSearchParams(…, { replace: true })`.
  - `pickTab` decides the opening tab. A requested tab that is hidden or absent falls through.
  - A disabled tab gets `aria-disabled` and its `disabled` text as the title.
- **Accordion row.**
  - It is one line (R-11): the header row has `min-height: 36px`, `white-space: nowrap` on the title with `text-overflow: ellipsis`, and properties in `meta` drawn as `SeverityPill`s or `.ui-pill` chips on the same line.
  - The markup is `<section class="ui-row" id=<id>><h{level}><button aria-expanded aria-controls>title</button></h{level}> meta actions <div id=…-body hidden?>body</div></section>`.
  - `children` is a function and is called only when open, so a page fetches the body inside it.
  - `select` renders a checkbox before the heading. Its label is the title text. A disabled one carries `disabled` and shows the reason text next to it, not only in a tooltip.
  - `useOpenRows` keeps the open ids in the hash as `#open=a,b`. A plain `#ID` is read as one open id, so `?group=docs-folded#DEF-066` opens that row, as FTR-038 asks.
- **DataTable.**
  - The markup is a `<table>` with `<caption>`. Each sortable header is a `<button>` inside `th`, and the `th` carries `aria-sort`.
  - Above the table: a filter `<input type=search>` with a visible `<label>`; a row count ("12 of 48"); and "Export CSV", which downloads a `Blob` named `<csvName>.csv` built from the filtered and sorted rows.
  - The URL keys are `<stateKey>sort`, `<stateKey>dir` and `<stateKey>q`.
  - Below `720px`, columns with `narrow: "hide"` are not rendered. Their values move into an expandable row detail (`<details>`) in the first cell.
  - With no rows after filtering, the table shows `empty`. With no rows at all, it shows `empty` without the filter.
- **Sorting and filtering.**
  - `sortRows` is stable: decorate with the index, compare, then the index. Numbers compare numerically and strings with `localeCompare(undefined, {numeric: true})`, so `FTR-9 < FTR-10`. `null` is always last, in both directions.
  - `filterRows` splits the text on whitespace and keeps a row when every token is found, case-insensitively, in the joined `value()` of the columns.
- **CSV.** `toCsv` writes a header of labels, then rows. Each cell is quoted when it contains `,`, `"`, CR or LF, with `"` doubled. A cell starting with `=`, `+`, `-`, `@`, tab or CR gets a leading `'`, against CSV injection. Lines end in CRLF (RFC 4180).
- **StatTile.**
  - The markup is `<a class="ui-tile" href>`, or a `div` without `to`.
  - The value is in `<span class="ui-tile-value">` and the label in `<span class="ui-tile-label">`. The accessible name is "<value> <label>".
  - A `tone` of `warn` or `error` adds a visible word from `TONE_WORD` before the label.
  - `spark` draws an inline SVG polyline with `aria-hidden` and adds nothing to the name.
- **ProgressBar.**
  - The markup is `<div role="img" aria-label="<label>: <seg.label> <value>, …, of <total>">`, holding one `<span>` per segment with its width from `percentages`.
  - A visible legend below lists each non-zero segment as "label value". Optional `to` wraps it in a link.
- **SeverityPill.** `<span class="ui-pill ui-pill-<tone>">` with children. When the children do not contain the tone word, a visually hidden `TONE_WORD` prefix is added.
- **Matrix.** A `<table>` with `<caption>`, row headers `th scope=row` and column headers `th scope=col`. A cell with `to` is a link whose name is "<row>, <col>: <value>". A tone is drawn as a background and, for warn or error, a visible ⚠ with `aria-hidden` plus the hidden word.
- **Timeline.**
  - An SVG (`role="img"`, `aria-label=caption`) for drawing, plus a visually hidden `<ul>` listing each band and mark with its dates, so the data is not in the picture alone.
  - Lanes are rows. `scale` places bands and marks. The today line is a solid 2 px `--accent` line with the visible label "today".
  - A band is 24 px tall with its label beside it. `Band.progress` (0..1, optional) draws the done part filled and the rest at 12% of the band's tone, and the hidden list says "<label>: <n>% done". A `Mark` of kind `diamond` is drawn on its lane (FTR-043 puts releases on their own lane).
  - A pending band is drawn dashed and labelled "pending" (FTR-049's chips). A band with `to_url` is an SVG `<a>`.
  - `clampWindow(from, to, today, 14)` keeps at least two weeks around today.
- **StageStepper.**
  - An `<ol aria-label>` of steps, each `<li aria-current="step">` for the current one.
  - The state is shown as text ("done", "now", "next"), not by colour alone. A done step shows "<date> · <by>".
  - `stepsFromStages` marks stages before `current` done (from `history` when present), `current` as current, and the rest next. With `shipped` true, every stage is done.
- **States.**
  - `LoadingState` is `role=status`, "Loading…".
  - `ErrorState` is `role=alert`, with the error and an optional "Try again" button.
  - `Empty` is a `<div class="ui-empty">` with its title as a `<p class="ui-empty-title">`, children, and, when `ask` is given, the sentence in quotes with `CopyText` labelled "Copy".
  - These three never render together. The page decides which from `useQuery`'s `loading` and `error` (A1 shared API §3).
- **CopyText.** A button that calls `navigator.clipboard.writeText(text)` and announces "Copied" through an `aria-live` span. Where the clipboard is unavailable (a non-secure origin), it selects the text in a read-only input instead.
- **Section.** An `<section aria-labelledby>` with `<h{level}>` and actions on the right.
- **Gallery.**
  - Route `/ui`, outside any project and not in the navigation. It renders every export of `ui/index.ts` with `fixtures.ts`, in two columns: the current theme, and the other theme in a nested `data-theme` wrapper. `tokens.css` defines the theme on `[data-theme]`, not only on `:root`.
  - It also lists the type scale, the spacing scale and every colour token with its hex and its contrast against `--surface`, computed by DEF-082's function once that exists. Until then, hex only.
- **Tokens.**
  - `tokens.css` defines `:root, [data-theme="dark"]` and `[data-theme="light"]`.
  - It defines the new semantic names in A1 shared API §7, with values from the open questions FTR-046 Q1–Q4. It also keeps the old names as aliases of the new ones (`--panel: var(--surface)`, `--muted: var(--text-muted)`, `--todo: var(--text-subtle)`, …), so `styles.css` keeps working unchanged.
  - `--fs-1`…`--fs-5` are `0.8125rem`, `0.875rem`, `1rem`, `1.125rem` and `1.375rem` (R-9). `--sp-1`…`--sp-6` are `0.25 / 0.5 / 0.75 / 1 / 1.5 / 2rem`, `--r-1` 4 px and `--r-2` 8 px.
  - Layout: `--page-max: none`, `--page-pad: 24px`, `--prose-max: 80ch`, `--row-h: 36px` (R-11). `styles.css`'s `main { max-width: 1200px }` becomes `max-width: var(--page-max)`, and `.markdown` gains `max-width: var(--prose-max)`.
  - Colour values (R-10, and DEF-082 for the greys and the accent):

    | Token | Light | Dark |
    |---|---|---|
    | `--error` / `--error-fg` | `#b3262f` | `#ff7b72` |
    | `--warn` / `--warn-fg` | `#875f00` | `#d29922` |
    | `--ok` / `--ok-fg` | `#177233` | `#3fb950` |
    | `--info` / `--info-fg` | `var(--accent)` | `var(--accent)` |
    | `--<tone>-bg` | `color-mix(in srgb, var(--<tone>-fg) 12%, var(--surface))` | the same |
    | `--text-subtle`, `--on-accent`, `--accent-strong` | DEF-082's values | DEF-082's values |

    The old `--good` is an alias of `--ok`, and `--warn` keeps its name.

**Concurrency and failure handling.** All components are pure and synchronous. The URL hooks write with `replace`, so the back button does not step through every tab click. A malformed query value falls back to its default, and a malformed hash to no open rows. CSV export failing (no `Blob`) shows an error line under the button.

**Configuration.** None. The values are tokens. The 720 px breakpoint is the one `styles.css` already uses, so no new breakpoint is introduced.

**Dependencies, security, performance.**
- **No new dependency.** `render.mjs` uses Vite's `createServer({ server: { middlewareMode: true }, appType: "custom" })` and `ssrLoadModule`, `react-dom/server`'s `renderToStaticMarkup`, and `jsdom` (already a dev dependency) to query the markup. It also uses `MemoryRouter` from react-router for components that read the URL.
- **Security.** Components render text through React, never `dangerouslySetInnerHTML`, and `toCsv` neutralises formulas. `check-affordance.mjs` (FEAT-076) already guards control styling. The kit uses `.ui-btn` classes that extend `.btn`, so a control still looks like one.
- **Performance.**
  - The kit adds about 12 KB gzip of JS and 4 KB of CSS, measured on `npm run build` by comparing `dist/assets` before and after. The budget is 20 KB gzip in total.
  - DataTable sorts and filters in memory. At the 1,100-row scale the board has, a sort is under 5 ms. A table over 500 rows renders the first 200 and a "Show all N" button; this is not pagination, and the charter's no-query-engine line holds.

**Monitor / CLI / skill / docs.**
- **Monitor.** Nothing changes on existing pages. `/ui` is new and unlinked.
- **CLI and skill.** No change.
- **Docs.** The board's `design/components/monitor.md` (created by DEF-081) gains a "UI kit" section: each component, its props and the rules (tokens only, one h1, headings on rows, text not colour). The repository's `docs/src/using/the-monitor.md` is not changed, because the kit is not user-facing.

**Test plan.**

| Req | Tests | Proves |
|---|---|---|
| R-1 tabs | `web::check_tabs_pick_requested_then_preferred_then_largest` | `pickTab` cases: a requested visible tab; a requested hidden one (falls through); preferred; largest non-empty; all empty → first; no tabs → `""`. |
| | `web::check_tabs_markup_is_a_tablist_with_counts` | Rendered markup has `role=tablist` and one `role=tab` per visible tab with `aria-selected`; the count is in the label; a hidden tab is absent. |
| R-2 accordion | `web::check_accordion_body_renders_only_when_open` | The `children` spy is not called when closed and is called once when open. |
| | `web::check_accordion_header_is_a_heading_with_aria_expanded` | `h3 > button[aria-expanded]` exists; a disabled select shows its reason as text. `parseOpen` reads `#DEF-066` and `#open=a,b`. |
| R-3 table | `web::check_table_sorts_stably_with_nulls_last` | Equal keys keep input order; nulls are last in asc and desc; `FTR-9 < FTR-10`. |
| | `web::check_table_filter_matches_every_token` | `"ftr plan"` keeps rows holding both tokens, case-insensitively. |
| | `web::check_table_csv_quotes_and_neutralises_formulas` | Quotes, commas and newlines; `=SUM()` becomes `'=SUM()`; CRLF line ends. |
| | `web::check_table_markup_has_caption_and_sort_state` | `caption`, `th[aria-sort]` on the sorted column, and a labelled filter input. |
| R-4 figures | `web::check_progress_percentages_sum_to_100` | `[1,1,1]/3` gives `[34,33,33]`; total 0 gives zeros; segments over the total are clamped. |
| | `web::check_pills_and_tiles_carry_text_not_colour_alone` | An error pill without the word gets a hidden "error"; a warn tile shows "warning"; the progress bar's `aria-label` names each segment. |
| R-5 charts | `web::check_matrix_cells_link_to_their_lists` | A cell with `to` is an `<a>` named "row, col: value"; headers have `scope`. |
| | `web::check_timeline_scales_and_clamps_to_its_window` | `scale` gives 0, 0.5 and 1 and clamps; `clampWindow` widens to 14 days around today; the hidden list holds every band. |
| | `web::check_stepper_marks_done_current_and_next` | `stepsFromStages` for none, the middle stage, the last stage, and shipped; `aria-current` on the current step. |
| R-6 states | `web::check_states_are_distinct_and_empty_offers_a_sentence` | Roles: status, alert, none. `Empty` with `ask` renders the sentence and a Copy button. |
| R-7 tokens | `web::check_ui_uses_tokens_only` | No hex colour, `rgb(` or px `font-size` in `web/src/ui/*.css` except `tokens.css`. Every `var(--x)` used in `ui.css` is defined in `tokens.css`. |
| R-8 gallery | `web::check_gallery_shows_every_exported_component` | Each component exported from `ui/index.ts` appears in `UiGalleryPage.tsx`; `main.tsx` routes `/ui` with no build-mode condition. |
| | `manual: the gallery reads as one system in light and dark, and each component is clear at a glance` | The person's judgement on `/ui`. |
| R-9 type scale | `web::check_type_scale_is_the_chosen_five_steps` | `tokens.css` defines exactly `--fs-1`…`--fs-5` with the values `0.8125rem 0.875rem 1rem 1.125rem 1.375rem`. |
| R-10 palette | `web::check_severity_palette_is_the_chosen_values` | `parseTokens(tokens.css)` gives the error, warn and ok fg values in both themes as the table says, `--info-fg` resolves to `--accent`, and each `--<tone>-bg` is the 12% mix. |
| R-11 width and rows | `web::check_pages_are_uncapped_with_prose_at_80ch_and_rows_at_36px` | `--page-max` is `none`, `--prose-max` is `80ch`, `--row-h` is `36px`; `styles.css` has no `max-width: 1200px`; `ui.css`'s `.ui-row-head` uses `min-height: var(--row-h)` and `white-space: nowrap`. |
| R-12 tab style | `web::check_tabs_are_underlined_with_an_accent_bar` | `ui.css`'s selected-tab rule draws a 2 px `--accent` bar; no `.ui-tab` rule sets `background` to `--accent`, `--accent-strong` or `--on-accent`. |

The check scripts print each name with ` — ok` or its problems, as `check-live-settle.mjs` does.

**ADRs.** None needed. [ADR-0009](/p/kanbanr/docs/file/decisions/0009-the-monitor-ships-inside-the-binary-gzip.md) still holds, because the kit is part of the same bundle.

**Open questions.** None. The person answered Q1–Q5 on 16 Nov 2026 (see Decisions above).

### Implementation tasks
**Wave and order (waves.md).** Wave 2, merge 1, slot S1. Predecessors: [DEF-081](/p/kanbanr/feature/DEF-081) T5 merged (the kit shares no `web/src/data` file, so this only avoids a parallel `package.json`/`ci.yml` edit), and [MNT-002](/p/kanbanr/feature/MNT-002) M1–M4 (read `docs/src/…` as `docs/guide/…`, conflicts.md X7). Successors: DEF-082 (T1, T2, T4), FTR-047, FTR-038, FTR-041, FTR-043, FTR-048.

- **T1** `web/src/ui/tokens.css` (new), `web/src/ui/ui.css` (new, empty shell), `web/src/styles.css` (move both `:root` blocks into `tokens.css`; `@import "./ui/tokens.css"; @import "./ui/ui.css";` at the top), `web/src/ui/tone.ts` (new), `web/scripts/check-affordance.mjs` (its FEAT-096 "every token used is defined" check and its `.btn`/`.chip` background check read `styles.css` + `ui/tokens.css` + `ui/ui.css` concatenated, so moving the tokens does not break `check:ui`), `web/scripts/check-ui-tokens.mjs` (new), `web/package.json` (`check:ui-tokens`), `.github/workflows/ci.yml`.
  - Tokens: the semantic names in A1 shared API §7, with the values in Behaviour, Tokens (the person's choices, R-9 to R-11), and the old names as aliases. The theme is selected on `:root, [data-theme]`. `styles.css`'s `main` max-width becomes `var(--page-max)` and `.markdown` gets `max-width: var(--prose-max)`.
  - **Tests:** `web::check_ui_uses_tokens_only` (R-7), `web::check_type_scale_is_the_chosen_five_steps` (R-9), `web::check_severity_palette_is_the_chosen_values` (R-10), all printed by `check-ui-tokens.mjs`. The palette check reuses DEF-082's `parseTokens` when it exists; until then it has its own ten-line parser of `tokens.css` (custom properties per theme block, `var()` resolved), which DEF-082 T1 replaces with the import.
  - **Depends on:** DEF-081 T5. [haiku]
- **T2** `web/scripts/lib/render.mjs` (new).
  - **Signature:** `export async function render(modulePath, exportName, props, { url = "/" } = {}): Promise<{ html: string, document: Document }>`. It starts one Vite server per process, reused, and closes it on `process.exit`. It wraps the element in a `MemoryRouter initialEntries=[url]`, renders it with `renderToStaticMarkup`, and parses the markup with `jsdom`.
  - Also `export async function closeRender()`.
  - **Self-check:** `web/scripts/check-ui-render.mjs` renders `LoadingState` and asserts `role=status` (prints `web::check_states_are_distinct_and_empty_offers_a_sentence` partially; T6 completes it).
  - **Depends on:** T1. [sonnet]
- **T3** `web/src/ui/urlState.ts`, `tabs.ts`, `Tabs.tsx` (new), `web/scripts/check-ui-tabs.mjs` (new), `package.json` (`check:ui-tabs`), `ci.yml`.
  - **Signatures:** `useUrlState`, `parseState`, `writeState`, `pickTab`, `visibleTabs`, `Tabs`.
  - The tab rules go into `ui.css` now (underline, R-12).
  - **Tests:** `web::check_tabs_pick_requested_then_preferred_then_largest`, `web::check_tabs_markup_is_a_tablist_with_counts` (R-1), `web::check_tabs_are_underlined_with_an_accent_bar` (R-12).
  - **Depends on:** T2. [sonnet]
- **T4** `web/src/ui/AccordionRow.tsx` (new), `urlState.ts` (`useOpenRows`, `parseOpen`, `writeOpen`), `web/scripts/check-ui-accordion.mjs` (new), `package.json`, `ci.yml`.
  - **Tests:** `web::check_accordion_body_renders_only_when_open`, `web::check_accordion_header_is_a_heading_with_aria_expanded` (R-2).
  - **Depends on:** T3. [sonnet]
- **T5** `web/src/ui/table.ts`, `DataTable.tsx` (new), `web/scripts/check-ui-table.mjs` (new), `package.json`, `ci.yml`.
  - **Signatures:** `Column`, `sortRows`, `filterRows`, `toCsv`, `DataTable`, including `selectable?: { selected: Set<string>; onChange(next: Set<string>): void; disabled?(r: R): string | null }`, a checkbox column with select-all over the filtered, enabled rows.
  - **Tests:** `web::check_table_sorts_stably_with_nulls_last`, `web::check_table_filter_matches_every_token`, `web::check_table_csv_quotes_and_neutralises_formulas`, `web::check_table_markup_has_caption_and_sort_state` (R-3).
  - **Depends on:** T3. [sonnet]
- **T6** `web/src/ui/progress.ts`, `StatTile.tsx`, `ProgressBar.tsx`, `SeverityPill.tsx`, `States.tsx`, `Section.tsx`, `CopyText.tsx` (new), `web/scripts/check-ui-figures.mjs` (new), `package.json`, `ci.yml`.
  - **Tests:** `web::check_progress_percentages_sum_to_100`, `web::check_pills_and_tiles_carry_text_not_colour_alone` (R-4), `web::check_states_are_distinct_and_empty_offers_a_sentence` (R-6).
  - **Depends on:** T2. [haiku]
- **T7** `web/src/ui/timeline.ts`, `stepper.ts`, `Matrix.tsx`, `Timeline.tsx`, `StageStepper.tsx` (new), `web/scripts/check-ui-charts.mjs` (new), `package.json`, `ci.yml`.
  - `Band` gains `progress?: number` (0..1) as in Behaviour; `StageStepper` draws dots joined by a line, with the date and who under each done step.
  - **Tests:** `web::check_matrix_cells_link_to_their_lists`, `web::check_timeline_scales_and_clamps_to_its_window`, `web::check_stepper_marks_done_current_and_next` (R-5).
  - **Depends on:** T2. [sonnet]
- **T8** `web/src/ui/index.ts` (new; exports every component, hook and model), `web/src/ui/fixtures.ts` (new), `web/src/ui/ui.css` (all component rules, tokens only), `web/src/pages/UiGalleryPage.tsx` (new), `web/src/main.tsx` (route `{ path: "ui", element: <UiGalleryPage /> }`), `web/scripts/check-ui-gallery.mjs` (new), `package.json`, `ci.yml`.
  - The route is unconditional (no `import.meta.env.DEV`), and nothing links to it.
  - **Tests:** `web::check_gallery_shows_every_exported_component` (R-8), `web::check_pages_are_uncapped_with_prose_at_80ch_and_rows_at_36px` (R-11; printed by `check-ui-gallery.mjs`, since it reads the full `ui.css`). `web::check_ui_uses_tokens_only` rerun over the full `ui.css`.
  - **Depends on:** T3–T7. [haiku]
- **T9** Docs and changelog.
  - The board doc `design/components/monitor.md`: a "UI kit" section, as built, through `kanbanr doc`; add `FTR-046` to `items`.
  - `CHANGELOG.md` Added: "The monitor has one set of shared components (tabs with counts, accordion rows, a sortable table with CSV, stat tiles, progress bars, severity pills, a matrix, a timeline and a stage stepper) on one set of design tokens, shown together at /ui (FTR-046)."
  - Then `tools/docs/sync.sh`.
  - **Depends on:** T8. [haiku]

### Affects docs
- [design/components/monitor.md](/p/kanbanr/docs/file/design/components/monitor.md): the UI kit section
- `CHANGELOG.md`: Added