# UI Design Principles — binding UI rulebook

Source: *UI Design Principles* (Michael Filipiuk, 2021 eBook), condensed into checkable
rules. Added 2026-11-10 at Max's request. Book uses pt; on the web read **pt = CSS px**.

Who uses it:
- **ux-designer** — designs to it and runs §17 before returning.
- **Product Lead** — builds to it (quick tools with UI too) and checks §17 before QA.
- **qa-reviewer** — tests against it; cite the rule ID (e.g. `UI-BTN-3`) in findings.

Precedence: build-rulebook wins on conflict; a brand in the packet (Think Tank, a
company brand) overrides colour/font picks here, but never the spacing, size, contrast,
state, or copy rules. Severity guide for QA is in §18.

The one-line mindset: **usable first, delightful second, "invisible" always** — the UI
should push attention to the job, not to itself. Pretty but unusable = fail.

---

## 1. Hierarchy & perception (UI-HIER)

1. One clear focal point per screen. If everything stands out, nothing does — max one
   bold/saturated accent area competing for attention.
2. Build importance with, in this order of preference: **size, weight, colour,
   position** (top-left read first in LTR), not with decoration.
3. Proximity = grouping: related items close, unrelated items clearly further apart.
   Spacing *between* groups > spacing *inside* groups.
4. Alignment = relation: everything snaps to shared edges. Break alignment/symmetry only
   on purpose to highlight one thing.
5. Common region: a card/box groups its contents — use it for things that belong together.
6. Figure–ground: backgrounds are soft and light (or quiet dark in dark mode). Never a
   loud colour or raw photo as a background behind content without an overlay.

## 2. Grid & layout (UI-GRID)

1. **Spacing scale, soft grid**: every margin, padding and gap comes from the scale.
   Mobile base **4px** (4, 8, 12, 16, 20, 24, 28, 32, 40, 48…); desktop base **8px**
   (8, 16, 24, 32, 40, 48, 64…). Define it as tokens; no ad-hoc values like 13px or 18px.
   If you keep needing an in-between value, change the base, don't freestyle.
2. **Mobile margins 20 or 24px** — the safe area; nothing but full-bleed bars/images
   enters it. Mobile layouts use 2 (sometimes 4) columns, usually none.
3. **Desktop**: 12-column grid by default (8 if simpler). Never 5, 7, 11 columns.
   Gutters 12–20px. Fluid grid for general content; **fixed/max-width container for
   forms and articles** (forms must not stretch across a wide monitor — cap ~400–560px).
4. Align text blocks on their **baseline**, not the box centre, when placing text next
   to text of a different size.
5. Text never touches screen or card edges (only nav bars/footers may go edge to edge).

## 3. Typography (UI-TYPE)

1. **One typeface** by default (sans serif, simple, highly legible, ≥4–5 weights,
   readable at 12px and at 48px). A second face only if it clearly contrasts (e.g. sans
   + serif), never two look-alikes. No script/handwritten/fancy faces for UI text.
   Serif as primary only when the brand personality is formal (§13).
2. **Body / input text ≥ 16px** (mobile and web). Never shrink type to fit more content.
   Smallest UI text 12px; anything <12px is a fail.
3. **Type scale, hand-built**: 12, 14, 16, 18, 20, 24, 28, 32, then +8 (40, 48…). Pick
   the sizes up front as tokens; don't use ratio scales with big gaps.
4. **Line height**: body ≈ 1.5–1.6 × size (round to an even number for even sizes, e.g.
   16/24, 14/22, 12/20); headings 1.2–1.3; 32px+ display 1.0–1.15.
5. **Line length**: body text 50–75 characters per line (`max-width: ~65ch`).
6. **Letter spacing** 0 by default; headings may go −1% to −3%; ALL-CAPS labels +5%.
   Never tight or wide body text.
7. **Alignment**: left by default. Centre only for short text (≤2–3 lines: headings,
   empty states, dialogs). Right/justified only for numbers in tables (right-align
   numbers) or RTL languages.
8. **Weights carry hierarchy**: a smaller bold heading beats a huge regular one. Pair
   with a gap — body Regular ↔ heading Bold (skip Medium/SemiBold); body Medium ↔
   heading ExtraBold. No Light weight for text under ~20px. Body never below Regular.
9. Define sizes + weights as tokens before building (e.g. `--fs-body:16px; --fw-head:700`).

## 4. Colour (UI-COLOR)

1. **Design in greyscale first** (wireframe), then add colour with a purpose.
2. Colour is chosen from **brand + psychology**, not taste: blue = trust/calm (finance,
   B2B, social); green = health/growth/success; red = energy/danger; orange =
   creativity/energy; yellow = warmth/food (hard on eyes when bright); purple =
   luxury/rarity.
3. **Palette = system, not a 4-colour generator swatch**:
   - 1 primary (buttons, links, focused inputs, checkboxes, selected states); a
     secondary only if truly needed.
   - Notification colours: success (green), warning (orange/amber), error (red). If the
     primary is itself green/red/orange, shift the notification hue so they stay distinct.
   - Tints (+10% lightness steps) for backgrounds/surfaces; shades (−10%) for text-on-tint.
   - A **greyscale tinted from the primary** (darkest ≈ primary hue, S≈20%, L≈10%,
     stepping +10% L to white) — cold greys for blue, warm for orange; S=0 for neutral.
4. **Never pure black #000** for text or shadows — use the darkest grey (e.g. #14191F /
   #1F1F1F). Pure white background is fine.
5. Assign roles explicitly in tokens (`--color-text`, `--color-bg`, `--color-surface`,
   `--color-primary`, `--color-success`…). Don't apply colours ad hoc; don't rely on
   60-30-10 maths.
6. **Contrast WCAG AA**: text ≥ 4.5:1 (large text ≥ 18.66px bold/24px ≥ 3:1); UI
   boundaries/icons ≥ 3:1. Check every text-on-colour pair in light and dark.
7. Never use colour as the *only* signal (≈4.5% are colour-blind) — pair with icon,
   text or shape (e.g. error = red + icon + message).

## 5. Gradients (UI-GRAD)

1. Optional. If used: similar hues only (start with one colour, shift hue ~20–25°) — no
   muddy grey middle, no harsh rainbow transitions.
2. Linear or radial only. No conic/mesh in product UI.
3. Max one gradient accent per screen (hero or primary CTA). Gradient-everything =
   cognitive overload. (Also the build-rulebook's "no purple-gradient AI look".)

## 6. Shadows & elevation (UI-SHADOW)

1. Shadows mean **"you can interact with this / it is above"** — buttons, cards,
   menus, dialogs. No shadows on text, disabled controls, or static content.
2. Soft shadows: large blur, low opacity **5–10%**, positive Y (e.g. `0 8px 24px
   rgb(20 25 31 / 0.08)`), coloured from the dark grey, never #000 at 25%.
3. A coloured element may get a same-hue soft shadow.
4. Dark mode: no white shadows — elevate with a lighter surface shade instead.
5. Inner shadows: don't (they read as holes and confuse).
6. 2–3 elevation levels max, as tokens (`--shadow-1/2/3`).

## 7. Buttons (UI-BTN)

1. **Hierarchy by importance**: CTA/primary = filled primary colour (one per screen
   area); secondary = outline or tinted ("transparent"); tertiary = text link or small
   icon button. More important = more visible; never two filled primaries side by side.
2. **Height 40–60px** (44–48 typical); never below 40px. **Touch target ≥ 44×44px** for
   every tappable thing, including icon buttons, text links, checkboxes — pad the hit
   area if the visual is smaller.
3. Width: web = text + **32px horizontal padding** each side (or match the form/grid
   column width for alignment); mobile = full width inside margins for primary actions.
4. Label text 16px (15–17 ok), never <13px or >20px; Medium/SemiBold weight.
5. **Label = exact outcome**, verb-first: "Save changes", "Add to cart", "Next step"
   — not "OK", "Submit", "Yes". Specific but short (≤3–4 words).
6. **Very Important Buttons** (charges money, deletes, sends, publishes, irreversible):
   say it on the button ("Complete purchase", "Delete 3 files") and add a one-line
   consequence note near it when something is taken from the user.
7. **All states designed and built**: default, hover, active/pressed, focus-visible,
   disabled, loading (spinner + disabled while pending → prevents double submit).
8. Pairs: primary on the **right**, secondary (Back/Cancel) on the left. No Back on the
   first step.
9. One consistent corner radius across all buttons (and the system — see §13).
10. Icons in buttons only if instantly recognisable; icon-only buttons need an
    `aria-label` and should be universal icons (search, close, menu, heart, share).

## 8. Forms (UI-FORM)

Goal = completion (conversion). Every rule serves that.
1. **Ask less**: remove every field that isn't needed for the job. Login = email +
   password, not name + username + email.
2. **Visible labels always** — placeholders are examples, never the only label (they
   vanish on typing). Floating labels are fine.
3. **Single column**, top-to-bottom, in a fixed max-width container.
4. **Semantic groups** (contact / address / payment) separated by a larger gap or a
   small heading.
5. Field width hints the answer length (postcode, CVC, date narrower than name/email).
6. Inputs look like inputs: plain rectangle with a visible border (≥3:1), not a
   shadowed white card that reads as a button.
7. **Right control for the data**: ≤4 options → radio buttons (visible, one tap);
   5+ → select/dropdown; long lists (countries, customers) → searchable dropdown/
   combobox with a visible scrollbar; multi-select → checkboxes; instant on/off settings
   with no Save → switches; fuzzy numeric ranges → slider **plus** number inputs.
8. Checkbox/radio visuals ~20–24px, whole label clickable, hit area ≥44px.
9. **Mark optional fields "(optional)"**; don't rely on asterisks alone.
10. Explain sensitive asks (phone, address, ID) with a short hint or info icon when the
    reason isn't obvious.
11. Remind the value above the form when completion is voluntary ("Get the weekly
    sales digest").
12. **Every field state designed**: default, focus, filled, error (red border + icon +
    message under the field saying what to fix), success (when useful), disabled.
13. **Inline validation on blur** — not only on submit. On submit errors: keep every
    entered value, scroll/focus to the first error, summarise if many. Never wipe the form.
14. Long forms (5+ required fields that can't be cut) → steps with a progress indicator
    ("Step 2 of 3").
15. Correct input types (`type=email/tel/number/date`, `inputmode`, `autocomplete`) so
    mobile shows the right keyboard and autofill works.

## 9. Icons (UI-ICON)

1. **One icon set** for the whole product (e.g. Lucide/Feather, Phosphor, Heroicons —
   inline SVG), one style (line *or* filled), one stroke width, one corner style. Only
   exception: filled = selected tab, line = unselected.
2. Simple, common metaphors; must read at 16px. No emoji as icons.
3. Same bounding box everywhere (24px default; 16/20 for dense UI) so sizes and
   alignment stay consistent.
4. **Label unless universal** (home, search, close, menu, settings, profile). If a
   label is needed anywhere in a group, label the whole group.
5. Icon stroke weight should feel like the adjacent text weight.
6. Interactive icons: ≥44px hit area, hover/focus states, `aria-label`.

## 10. Photos & illustrations (UI-MEDIA)

1. Photos must fit the purpose and have a single focal point; real people, natural
   expressions, not cheesy stock. High resolution, served compressed/responsive.
2. Text on a photo always gets an overlay (dark, or primary-tinted gradient) that
   passes contrast, while the photo stays visible.
3. Keep imagery consistent (similar tone/temperature, or a subtle shared overlay —
   but never alter product photos that must look real).
4. Check crops at 1:1, 4:3, 16:9 and 4:5 if the image is responsive.
5. Licence must allow the use (Unsplash/Pexels OK); never hot-link random Google images.
6. Illustrations: one style/pack only; use for onboarding, empty states, 404, achievements;
   never in place of a real product; never shrunk until details vanish; skip them for
   serious/luxury/finance personalities.

## 11. Cards (UI-CARD)

1. A card = a short version of a detail page. List all attributes, then show only those
   that help the user **decide whether to open it** (e.g. title, image, 2–3 key facts,
   one action). Everything else lives on the detail page.
2. Clickable cards look clickable: subtle shadow or border + hover lift/shadow change +
   pointer cursor + focus ring; the whole card is the target.
3. **Stress-test content**: very long titles (clamp to 1–2 lines with ellipsis +
   `title`/tooltip), missing image (placeholder icon), missing values ("—"), Vietnamese
   diacritics, 0 and 9,999+ numbers.
4. Define card variants (list row / grid card / compact) for each breakpoint before
   building.
5. One card style per product (shadow *or* border *or* tinted surface — don't mix).

## 12. White space (UI-SPACE)

1. Generous by default: **start with too much space, then tighten** — never the reverse.
2. Don't fill empty space "because it looks plain"; space creates focus. Add only
   elements that do a job.
3. Tighter spacing inside a component than between components (§1.3).
4. Dense data tools (trackers, dashboards) still get consistent padding from the scale;
   density comes from smaller type steps and tighter rows, not from removing margins.

## 13. Personality & consistency (UI-PERS)

1. Pick the personality **before** choosing assets, from the audience/brand, not from
   taste: **Playful** (saturated colours, rounded sans, big radius, illustrations,
   friendly copy) · **Serious/formal** (muted colours, sharper corners 0–4px, serif or
   strict sans, real photos, formal copy) · **Neutral** (default for internal tools:
   clean sans, 6–8px radius, one calm primary, plain copy).
2. Every choice — colour saturation, font, corner radius, icon roundness, imagery, copy
   tone — must point at the same personality. Mixed signals (serif + cartoon
   illustrations + neon) = fail.
3. Record the personality in the design return so the builder applies it consistently.

## 14. Language & microcopy (UI-COPY)

1. Designer owns microcopy: buttons, labels, dialogs, empty states, errors, toasts.
   Real copy only — **no Lorem ipsum** anywhere (use realistic, obviously fake data).
2. Buttons: exact action, short (§7.5).
3. Dialogs: title asks the specific question including the object ("Delete
   'Q3-report.xlsx'?"); buttons state outcomes ("Keep file" / "Delete file"). **No
   double negatives** ("Cancel subscription?" → "Cancel" / "Yes" is banned).
4. Errors: plain words, what happened + what to do ("No internet connection. Check
   Wi-Fi and try again."), never codes alone, never blame the user.
5. Human tone, contractions OK (less so for formal personality). Match the users'
   language — Vietnamese for VN teams, keep common English tech terms.
6. Empty states: what this area is + why it's empty + one action to fill it (optionally
   a small icon/illustration).

## 15. Navigation (UI-NAV)

1. ≤5 top destinations → **visible nav**: mobile **bottom tab bar** (full width, 60–84px
   tall incl. safe-area inset, equal-width tabs, icon + label, selected = primary
   colour/filled icon, unselected de-emphasised but ≥3:1 contrast); desktop **top text
   tabs** or a fixed left sidebar for apps.
2. 6–7 destinations → visible nav for the top ones + hidden menu (sidebar/drawer) for
   the rest. **Never more than 7** items in one nav level — group the rest into a
   dropdown/mega-menu.
3. Labels on tab bars: all or none; use labels unless every icon is universal.
4. Drawer (mobile): 70–80% width, dimmed backdrop (dark grey at 60–70%), closes on
   backdrop tap and Esc, items spaced on the spacing scale (not stretched to fill height).
5. Current location always highlighted. Contextual links must look clickable (colour +
   weight, or chip style) — not just plain text.
6. Desktop nav buttons (e.g. "Log in") go **last**, same font size as tabs, spaced from
   the button edge, not its text.
7. Respect mobile system areas (iOS home indicator → `env(safe-area-inset-bottom)`).

## 16. Microinteractions & motion (UI-MOTION)

1. Every user action gets **feedback**: button press, toggle, save ("Saved" toast),
   send, delete (with Undo where possible), loading (skeleton for content, spinner for
   actions >300ms).
2. Short: 100–300ms for UI state changes; **never >1000ms**; never slow an animation
   down for beauty.
3. Easing: ease-out for entering/appearing, ease-in for exiting, never linear for
   movement.
4. Animate opacity/transform only (no layout thrash); honour
   `prefers-reduced-motion: reduce`.
5. No decorative motion that blocks or delays the task; no heavy 3D/Lottie on the main
   flow.

---

## 17. Pre-delivery checklist (ux-designer and PL run it; QA verifies it)

- [ ] One focal point + one primary action per screen (§1, §7.1)
- [ ] All spacing on the 4/8 scale; mobile margins 20–24px; forms/articles capped width (§2)
- [ ] One typeface; body/input ≥16px; nothing <12px; type scale + line heights as tokens; body ≤75ch (§3)
- [ ] Palette = primary + success/warning/error + tints/shades + tinted greys; no #000; roles as tokens (§4)
- [ ] All text pairs ≥4.5:1, UI borders/icons ≥3:1, light **and** dark; no colour-only signals (§4.6–7)
- [ ] Shadows soft (≤10% opacity), only on interactive/raised items; none in text; no white shadows in dark (§6)
- [ ] Buttons 40–60px tall, every hit target ≥44px, labels state the outcome, VIBs explicit (§7)
- [ ] Every button and field has default/hover/active/focus/disabled/loading/error states (§7.7, §8.12)
- [ ] Forms: visible labels, single column, groups, "(optional)", inline validation, values kept on error (§8)
- [ ] One icon set/style/stroke; non-universal icons labelled; aria-labels on icon buttons (§9)
- [ ] Cards tested with long text, missing image, empty values, diacritics (§11)
- [ ] Personality named and every asset matches it (§13)
- [ ] No Lorem ipsum; dialogs without double negatives; errors = what happened + what to do; empty states with action (§14)
- [ ] Nav ≤5 visible (≤7 max per level), current location highlighted, mobile bottom tab bar or drawer per §15
- [ ] Feedback on every action; motion ≤300ms typical, never >1s; reduced-motion respected (§16)

## 18. Severity mapping for QA (with build-rulebook §3)

| Breach | Severity |
|---|---|
| Contrast fail, missing label, <44px target, or missing focus state **on Job #1 flow**; form wipes input on error; colour-only error; ambiguous VIB ("Continue" that charges/deletes) | **Major** |
| Same breaches off the main flow; missing state (hover/disabled/loading/empty/error) on a Must screen; body text <16px; off-scale spacing that breaks alignment; double-negative dialog; >7 nav items | **Minor** |
| Shadow/gradient/radius inconsistency, letter-spacing, baseline misalignment, mixed icon styles, Lorem ipsum in a wireframe, personality mismatch | **Polish** (Minor if it hurts readability) |
