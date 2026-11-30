# Omarchy Mobile: UI design reference

The complete UI of Omarchy Mobile as it runs on the OnePlus 7T Pro (`hotdog`), captured from the phone on 2026-11-29, with the visual tokens read from the theme and the QML that draws it. It is written so a designer can redraw every surface 1:1.

- **Builds captured:** omamobile-shell 0.2.161, omarchy 4.5.0-3, omamobile-omarchy 0.1.55, omamobile-device-hotdog 0.1.28, Hyprland 0.57.0.
- **Theme:** Tokyo Night (Omarchy's default dark theme), font JetBrainsMono Nerd Font, Hyprland rounding 0 (square corners everywhere).
- **Screenshots:** 130 PNGs in [`screenshots/`](screenshots/), native 1440 × 3120. Numbers give the reading order; 100–169 are the Settings (Omarchy menu) tree.
- **Privacy:** these are captures of a real phone. Screenshots that showed private information (Wi-Fi network names, the carrier, the user name, clipboard text, message contacts) were deleted; their numbers are skipped and their sections keep the description. The test notifications in the remaining screenshots are made up.

## Contents

1. [Navigation tree](#1-navigation-tree)
2. [Device, resolution and scale](#2-device-resolution-and-scale)
3. [Color palette](#3-color-palette)
4. [Typography](#4-typography)
5. [Spacing, grid, radii, borders, elevation](#5-spacing-grid-radii-borders-elevation)
6. [Icons](#6-icons)
7. [Component inventory](#7-component-inventory)
8. [Motion](#8-motion)
9. [Screen inventory](#9-screen-inventory)
10. [Not captured](#10-not-captured)

## 1. Navigation tree

Numbers are screenshot numbers. `→` is a tap or gesture, `⇢` an IPC route that reaches the same place.

```
Power key (short) ──────────────► Lock screen 001 / 002 (media)
  └ swipe up ───────────────────► PIN pad (not captured) ─ "Emergency call" → 059
  └ fingerprint / PIN ──────────► Home 003

Home 003 (status bar 005 · page dots · dock search pill)
├─ status bar: tap / pull down ─► Quick settings, collapsed 006
│   ├─ pull down / handle ──────► Expanded 007 · 008 · 009 (swipe pages)
│   │   └─ pencil ──────────────► Edit tiles 010
│   ├─ Wi-Fi tile ›  ───────────► Wi-Fi picker 011
│   │   ├─ secured network ─────► Password sheet 012 (+ keyboard)
│   │   └─ long-press saved ────► Disconnect / Forget 013
│   ├─ Bluetooth tile › ────────► Bluetooth panel 014
│   ├─ Mobile data tile › ──────► Mobile network 015
│   ├─ Dictation tile › ────────► Voice settings 051
│   ├─ Fingerprint tile ────────► Fingerprint setup 052
│   ├─ Clipboard tile ──────────► Clipboard history 048
│   ├─ Dark theme (hold) ───────► Theme picker 049
│   ├─ gear ────────────────────► Settings root 100 / 101 → submenus 102–169
│   └─ shade (under the sheet) ─► Notifications 017 · media card 018
├─ swipe up / tap dock pill ────► App drawer 019
│   ├─ A–Z rail ────────────────► Letter filter 020
│   ├─ type ────────────────────► Search 021 · sum 022 · settings 023 · ask agent 024
│   ├─ Android tab ─────────────► 025
│   └─ long-press app ──────────► App menu 026 → App info 027 · Uninstall? 028
├─ long-press ──────────────────► Edit mode 029 / 037
│   ├─ Widgets ─────────────────► Add a widget 030 → Create with AI 033
│   ├─ Apps ────────────────────► Add an app 031
│   ├─ Style ───────────────────► Settings › Appearance 103
│   ├─ Pages ───────────────────► Pages 032
│   └─ tap widget ──────────────► Widget settings 034
├─ tap folder ──────────────────► Folder 035
├─ swipe sideways ──────────────► Other pages (widgets 036)
└─ tap app ─────────────────────► App, full screen 060 / 062
    ├─ home pill: swipe up ─────► Home
    ├─ home pill: up and hold ──► App switcher 063
    ├─ home pill: double-tap ───► Keyboard 041 (terminal layout 061)
    └─ edge swipe ──────────────► Back 064

Keyboard 041 ── shift 042 · 123 043 · *⁄= 044 · Ää 045 · globe → Languages 046 · Emoji → 047
                Mic → Voice bar 050 · Paste · Hide
Power key (hold) ───────────────► Settings › System 169 (Screensaver 065 · Lock · Reboot · Shutdown · PIN)
Settings root › About ──────────► About 066
Volume keys / alert slider ─────► OSD 038 · 039 · 040
Incoming notification ──────────► Toast 016 → unread badge on the bar 004
An app asks for the camera ─────► Permission sheet 057
sudo / pkexec ──────────────────► Polkit prompt 058 (+ fingerprint target 053)
Update available ───────────────► Update sheet 055 / 056
Developer ⇢ omarchy.dev-gallery ► Component gallery 067–072
```

The shell is a set of Quickshell layer surfaces on Hyprland, stacked bottom to top: wallpaper (`omarchy-background`, background layer) → home pages (`omamobile-home`, bottom) and the dock (`omamobile-dock`, bottom, 72 px incl. padding) → apps (windows, one workspace each) → drawer, status bar (`omarchy-bar`, top, 44 px), quick settings, sheets (top) → notifications, OSD, back-gesture edge strips (64 px wide each side), lock (overlay).

## 2. Device, resolution and scale

| Property | Value |
| --- | --- |
| Device | OnePlus 7T Pro (`hotdog`), 6.67" AMOLED, pop-up front camera (no notch, no punch hole) |
| Panel | 1440 × 3120 px, 90 Hz, `XRGB8888` |
| Physical size | 71 × 154 mm (≈ 516 ppi) |
| Compositor scale | **3** → logical canvas **480 × 1040 pt** |
| Design unit | 1 logical px = 3 device px. Every size in this document is logical unless it says otherwise; screenshots are device px (divide by 3). |
| Status bar | 44 logical px, reserved (windows tile below it) |
| Bottom strip | 44 logical px home strip over apps; on the home screen the dock (search pill) instead |
| Safe areas | No cutout. The fingerprint sensor sits under the display at x 240, y ≈ 909 (r ≈ 37); the lock pad moves up to keep clear of it |
| Orientation | Portrait (rotation lock tile shows "No sensor" on this phone) |
| Touch target minimum | 44 logical px (TOUCH-PLAN) |

## 3. Color palette

Omarchy themes are a `colors.toml` (the palette) plus a generated `shell.toml` (surface roles and alphas). The shell resolves five base roles from them: `foreground`, `background`, `accent`, `urgent` (from `red`) and `muted`. Values below are the installed Tokyo Night theme (`~/.local/state/omarchy/current/theme/`). A redesign that should stay themeable should keep these as roles, not literals.

### 3.1 Palette (`colors.toml`)

| Token | Hex | Role in the shell |
| --- | --- | --- |
| `background` | `#1a1b26` | Every surface: bar, sheets, cards, menus, toasts, keyboard background |
| `dark_background` | `#13141c` | |
| `darker_background` | `#0e0e14` | |
| `lighter_background` | `#24283b` | Keyboard keys, raised rows |
| `selection` | `#292e42` | Text selection |
| `foreground` | `#a9b1d6` | Text, glyphs, borders (with alpha) |
| `dark_foreground` | `#565f89` | |
| `light_foreground` | `#b4bee6` | |
| `bright_foreground` | `#c0caf5` | |
| `muted` | `#414868` | Secondary text and inactive tracks (`Color.muted`) |
| `accent` | `#7aa2f7` | Selection, active tiles, links, sliders, badges, focus |
| `red` → `urgent` | `#f7768e` | Destructive actions, errors, recording, low battery |
| `yellow` | `#e0af68` | |
| `orange` | `#eb927b` | |
| `green` | `#9ece6a` | |
| `cyan` | `#449dab` | |
| `blue` | `#7aa2f7` | |
| `magenta` | `#ad8ee6` | |
| `brown` | `#75493d` | |
| `bright_red` | `#ff7a93` | |
| `bright_yellow` | `#ff9e64` | |
| `bright_green` | `#b9f27c` | |
| `bright_cyan` | `#0db9d7` | |
| `bright_blue` | `#7da6ff` | |
| `bright_magenta` | `#bb9af7` | |
| Hyprland active border | `#7aa2f7` | `hyprland.active-border` (popups, toasts, polkit borders) |
| Hyprland inactive border | `rgba(595959aa)` | |

### 3.2 Surface roles (`shell.toml`)

| Surface | Background | Text | Border | Other |
| --- | --- | --- | --- | --- |
| Bar | `#1a1b26` @ 1.0 | `#a9b1d6` | — | active (recording, alerts) `#f7768e` |
| Popups (cards, OSD, sheets) | `#1a1b26` @ 1.0 | `#a9b1d6` | `#7aa2f7` (active border) @ 1.0 | |
| Tooltip | `#1a1b26` @ 0.97 | `#a9b1d6` | `#a9b1d6` | |
| Notifications | `#1a1b26` @ 1.0 | `#a9b1d6` | `#7aa2f7` | countdown `#7aa2f7` |
| Menu (also clipboard, emojis) | `#1a1b26` @ 1.0 | `#a9b1d6` | `#a9b1d6` | scrim `#1a1b26` @ 0.5; selected row bg `#a9b1d6` @ 0.08, text `#7aa2f7`, border `#a9b1d6` @ 0.25 |
| Launcher overlay | `#1a1b26` @ 0.95 | `#a9b1d6` | `#a9b1d6` | as menu |
| Polkit | `#1a1b26` @ 1.0 | `#a9b1d6` | `#7aa2f7` (error `#f7768e`) | scrim @ 0.5, accent `#7aa2f7` |
| Lock | `#1a1b26` @ 0.8 | `#a9b1d6` | `#a9b1d6` (all states) | placeholder `#a9b1d6` @ 0.66, selection `#7aa2f7` @ 0.45 |
| Image picker | none | `#a9b1d6` | selected `#7aa2f7`, unselected `#a9b1d6` @ 0.28 | |

### 3.3 Control states (`[controls]`)

| State | Color | Fill alpha | Border | Border width / alpha | Flattened over `#1a1b26` |
| --- | --- | --- | --- | --- | --- |
| Normal | `#a9b1d6` | 0.04 | `#a9b1d6` | 1 px / 0.40 | fill `#20212d`, border `#53576c` |
| Hover / keyboard cursor | `#a9b1d6` | 0.08 | `#a9b1d6` | 1 px / 0.25 | fill `#252734`, border `#3e4052` |
| Focus | `#a9b1d6` | 0.08 | `#a9b1d6` | 1 px / 0.25 | fill `#252734` |
| Selected | `#a9b1d6` | 0.18 | `#a9b1d6` | 0 px / 1.0 | fill `#343646` |
| Pressed | — | 0.22 | | | fill `#393c4d` |
| Text selection | — | 0.35 | | | `#4c5064` |

### 3.4 Composite colors seen on screen

Read from the screenshots (device pixels) and matched to their formula:

| Where | Hex | Formula |
| --- | --- | --- |
| Quick-settings tile, on | `#2b334b` | accent @ 0.18 over background, 1 px accent border |
| Quick-settings tile, off | `#20212e` | foreground @ 0.04 over background |
| Slider, filled / track | `#7aa2f7` / `#333646` | accent / foreground @ ≈ 0.15 |
| Unread badge | `#7aa2f7` | accent fill, background-coloured digit |
| Keyboard key / modifier / enter | `#24283b` / `#31364a` / `#7aa2f7` | lighter_background / one step lighter / accent |
| Menu selected row | `#262734` | foreground @ 0.08 |
| Lock key pressed | `#455884` | accent @ 0.45 |
| Home pill | `#e8e8e9` | near-white pill on the bar-coloured strip |
| Scrim behind menus and sheets | background @ 0.5 | |

## 4. Typography

**One family everywhere:** `monospace`, which fontconfig resolves to **JetBrainsMono Nerd Font** (Omarchy's default; Settings › Appearance › Font switches it: Adwaita Mono, Liberation Mono, Nimbus Mono PS, iA Writer Mono S, Cascadia Mono, Meslo, Fira Code, Victor Code, Bitstream Vera Mono, Iosevka). Glyph icons are in the same font (Nerd Font private-use area). Exceptions: notification toast bodies and the third-party apps (Messages here) render in a proportional sans.

**Scale** (`Style.font.*`, base size 12, each token `round(12 × multiplier)`; a theme can pin any token in `shell.toml [font]`):

| Token | Multiplier | px | Used for |
| --- | --- | --- | --- |
| `caption` | 0.833 | 10 | Section headers (bold, foreground darkened × 1.4) |
| `bodySmall` | 0.917 | 11 | Secondary text, tooltips |
| `body` | 1.0 | 12 | Default labels and controls |
| `subtitle` | 1.083 | 13 | Row titles, hints |
| `title` | 1.167 | 14 | Card titles, bar clock |
| `heading` | 1.333 | 16 | Panel headings, menu rows |
| `display` | 2.0 | 24 | Large numbers |
| `displayLarge` | 2.333 | 28 | Quick-settings clock, sheet titles |
| `iconSmall` | = bodySmall | 11 | |
| `icon` | = title | 14 | |
| `iconLarge` | 1.5 | 18 | |

**Phone floor:** every phone plugin passes sizes through `Readable.js` (`px(s) = max(12, s)`), so nothing in the phone surfaces draws below **12 px**: a 10 px caption becomes 12.

**Weights:** Bold (titles, tile names, clock in the bar, values), DemiBold (home icon labels), Medium (menu rows), Regular (body), Light (big clocks: lock 104 px, home clock widget), Italic (lock error text).

**Big numbers:** lock clock `round(28 × 3.7)` = 104 px Light; home clock widget `max(24, min(h × 0.46, w × 0.26))` Light; call name 38 px bold; quick-settings clock 28 px bold.

**Colour of text:** primary = `foreground` `#a9b1d6`; secondary = foreground darkened × 1.4 (Qt `darker`) or `@ 0.68`; placeholder = darkened × 1.6 (lock: @ 0.66); disabled = opacity 0.4–0.45; selected/active = `accent` `#7aa2f7`; destructive = `urgent` `#f7768e`.

## 5. Spacing, grid, radii, borders, elevation

**Spacing tokens** (`Style.space`, scale 1.0, px):

| Token | px | Token | px |
| --- | --- | --- | --- |
| `hairline` | 1 | `controlGap` | 8 |
| `xxs` | 2 | `controlPaddingX` | 10 |
| `xs` | 3 | `controlPaddingY` | 6 |
| `sm` | 4 | `inputPaddingY` | 7 |
| `md` | 6 | `controlHeight` | 28 |
| `lg` | 8 | `popupRowHeight` | 28 |
| `xl` | 10 | `rowGap` | 8 |
| `xxl` | 12 | `rowPaddingX` | 12 |
| `xxxl` | 14 | `labelGap` | 4 |
| `huge` | 18 | `panelGap` | 14 |
| `panelPadding` | 18 | `popupPadding` | 14 |
| `dropdownWidth` | 240 | `searchableDropdownWidth` | 260 |
| `numberFieldWidth` | 120 | `searchablePopupMinHeight` | 220 |

**Phone layout grid:**

| Element | Value |
| --- | --- |
| Screen | 480 × 1040; sheets and cards run edge to edge (`Style.gapsOut` = 0 because the phone sets Hyprland `gaps_out = 0`) |
| Status bar | 44 tall, 18 side padding, glyphs 18 px, 10 apart |
| Sheet padding | 18 (quick settings, menus, polkit), 12 (home sheets), 24 (fingerprint) |
| Touch target | ≥ 44 (pill strip, buttons); 48 for glyph buttons and sheet buttons |
| Quick-settings grid | 2 columns, 8 gap, tiles 216 × 68; 8 per page |
| Drawer grid | 4 columns, cells 116 × 100, 8 side margins, icon 44 |
| Home grid | default 4 × 6 cells (3–6 × 4–8 in Pages; this phone uses 6 × 8), 6 gap, app icon `min(64, max(40, 0.62 × cell))` |
| Dock | 72 tall (48 pill + 2 × 12) |
| Home strip (over apps) | 44 tall, pill 120 × 6 |
| List rows | 64 (Wi-Fi, Bluetooth), 56 (search results, language sheet, access buttons), 50 (menus), 48 (app menu, voice bar), section headers 30–36 |

**Corner radius:** `Style.cornerRadius` follows Hyprland's `decoration:rounding`, which is **0** in this theme, so every card, tile, key, field, button, switch track and badge is **square**. Components that round when rounding > 0 (switch pill, slider ends) are square too. **Exceptions, always round:** slider tracks and knobs (circles), the home pill and its halo, the drawer handle, page dots in the quick settings, the unread badge (pill), the back-gesture badge (circle), the rail's letter bubble, and the call screens (answer slider radius 52, in-call toggles 42 → 26, reply sheet 28, heads-up 28, end button pill).

**Borders:** 
- Surface cards (quick settings, sheets, toasts, OSD, menus, polkit, voice bar, app menu): **2 px**; colour per surface (popups/notifications/polkit = accent `#7aa2f7`; menus, clipboard, emoji = foreground `#a9b1d6`).
- Controls: **1 px**, foreground @ 0.40 normal, @ 0.25 hover/focus, none when selected; quick-settings tile on = 1 px accent.
- Lock: field 3 px, keys 2 px.
- Separators: 1 px foreground @ 0.12 (`PanelSeparator`), 1 px @ 0.20 inside tiles.

**Elevation:** no drop shadows and no blur anywhere (Hyprland `shadow.enabled = false`, `blur.enabled = false`). Depth comes from scrims and borders:

| Layer | Scrim |
| --- | --- |
| Menus, quick settings, drawer, polkit | `background` @ 0.5 |
| Home sheets | black @ 0.35 |
| App menu in the drawer | `menu.background` @ 0.75 |
| App switcher | `menu.background` @ 0.94 |
| Fingerprint setup | `menu.background` @ 0.98 (near opaque) |
| Lock | wallpaper blurred (MultiEffect blur 1.0, blurMax 128, multiplier 1.25, contrast −0.08); fields and keys on background @ 0.8 |

**Opacity conventions:** unavailable / disabled 0.45; dimmed (missing app) icon 0.45 + label 0.6; home widget cards `menu.background` @ 0.8; folder tile @ 0.62 (0.85 pressed); tooltips 0.97; OSD 0.97.

## 6. Icons

- **UI glyphs:** Nerd Font glyphs (mostly Material Design Icons, `nf-md-*`, U+F0000+) drawn as text in the monospace family, tinted with the text colour (accent when active). Sizes: 18 (status bar, menu rows, notification rows, sheet buttons), 24 (tile glyphs, slider icons, back chevron), 14 (chevrons, small actions), 28 (OSD). Examples: 󰒓 settings, 󰍉 search, 󰂯 / 󰂱 Bluetooth, 󰂛 do-not-disturb, 󰁹 / 󰂄 battery / charging, 󰅖 close, 󰁃 resize, 󰈷 fingerprint, 󰅁 / 󰅂 back chevrons, 󰀻 apps, plus plain Unicode (⌫ ⏎ ● ‹ ›). The Omarchy menu defines each row's glyph in `omarchy-menu.jsonc` (`"icon"`), so the Settings screenshots show the full set in use.
- **Battery:** drawn, not a glyph (`BatteryIndicator.qml`): body 38 × 18 with a 2 px stroke, radius 5, a 3 × 8 nub, the percentage knocked out of the fill in 12 px bold; 26 × 13 without the number.
- **Signal / Wi-Fi:** glyph sets shared with Omarchy's network and power panels; crossed variants for no data / no network.
- **App icons:** the system icon theme (freedesktop `Icon=` from each `.desktop`), loaded at the device pixel ratio; Android apps use their Waydroid launcher icons. No masking or squircle: icons render as shipped.
- **Agent mark:** SVGs from `$OMARCHY_PATH/shell/plugins/agents/assets/<id>.svg` (the Claude asterisk in the launcher).
- **Folder tile:** a 2 × 2 mini-grid of the first apps (36 % of the box each, 6 % gap) on `menu.background` @ 0.62 with a 1 px foreground @ 18 % border.

## 7. Component inventory

All drawn from `qs.Ui` (Omarchy, `/usr/share/omarchy/shell/Ui/`) or the phone plugins. The dev gallery (067–072) renders every shared component live.

| Component | Geometry | States |
| --- | --- | --- |
| **Button** | padding 10 × 6, icon–label gap 8, label 12 (shrinks to 9 to fit), icon 14, square | normal: transparent or 1 px @ 0.40 when bordered · hover/focus: fill @ 0.08 + 1 px @ 0.25 · selected/active: fill @ 0.18, no border, bold label · pressed: fill @ 0.22, scale 0.97 (160 ms) · spinning icon 900 ms/turn · no disabled style (callers use opacity 0.45) |
| **Phone sheet button** (`SheetButton`) | 48 tall, label 13 bold | outlined (fill @ 0.04, 1 px @ 0.4) · primary: accent @ 0.18 fill + accent text · destructive: urgent text or urgent @ 0.18 fill · disabled opacity 0.45 |
| **Glyph button** | 48 × 48, glyph 18–24 | as Button |
| **Quick-settings tile** | 216 × 68, glyph 24, name 13 bold, status 12, chevron zone 48 | off · on (accent @ 0.18 + 1 px accent, accent glyph) · pressed @ 0.22 · unavailable (opacity 0.45) · with sub-page chevron |
| **Edit tile** | 60 tall, 3 columns, 20 px badge | removable (− badge) · addable (+ accent badge) · lifted (scale 1.06, accent @ 0.18) |
| **ToggleSwitch** | track 42 × 22, knob 16, inset 3, hit 54 × 34; square | off: track fg @ 0.04 + 1 px @ 0.4, knob fg darkened × 1.25 · on: track fg @ 0.18, knob fg (light square right) · hover ring 1 px @ 0.25 · busy (clicks ignored) · knob 120 ms OutCubic |
| **Toggle row** | ≥ 54 tall, padding 12, title 13 bold, description 10–12 muted | as control states, 100 ms |
| **Slider** (`PanelSlider`) | track 4 tall, fully round; knob 14 circle with a 2 px bar-background ring | track fg @ 0.18, fill fg; hover knob ×1.15 (110 ms) |
| **Phone slider row** (`SliderRow`) | 44 tall, icon 24 in 44 hit, track 6, knob 22, value 12 in 40 | fill accent, track fg @ 0.18, knob fg; tap icon to mute |
| **TextField** | padding 10 × 7, font 12 (phone fields 14, 48 tall) | normal @ 0.04 / 0.4 · focus @ 0.08 / 0.25 · placeholder fg darkened × 1.6 · selection @ 0.35 · password mask with a show/hide eye (Wi-Fi) |
| **Dropdown** | trigger 240 × 28, label 10 bold above; popup 2 below, rows 28, ≤ 8 rows | current row hover fill @ 0.08 |
| **NumberField / Stepper** | 120 wide; home Pages uses − value + | |
| **List row** (`CursorSurface`) | rows 28 (desktop) → 50–64 on the phone | cursor: fill @ 0.08 + 1 px @ 0.25 · current: fill @ 0.18 · bordered: 1 px @ 0.4 · 60 ms |
| **Section header** | 10–12 bold, foreground darkened × 1.4 (phone panels use accent: "Connected", "Available networks") | |
| **Separator** | 1 px, foreground @ 0.12 | |
| **Card / sheet** | 2 px border, padding 14–18, background; bottom sheets 40–82 % height | appear 180 ms (opacity 0 → 1, scale 0.97 → 1), hide 120 ms |
| **Menu row** | 50 (58 with detail), glyph 18 in 36, label 16 Medium, chevron › for submenus | selected: fg @ 0.08 + accent text · checked ✓ · installed (dim + ✓) · disabled 0.4 |
| **Toast** | 380 wide, 2 px accent border, icon slot 40, title 14 bold, body 14, time 11, close 44 | stacked (−10 px, scale −0.035, 3 deep, last @ 0.55) · swipe to dismiss · actions row 34 · inline reply |
| **Notification row (shade)** | ≥ 44, glyph 18, app·age 12, title 12 bold | swipe dismiss 140 ms, spring back 200 ms OutBack |
| **Media card** | art 72, controls 48 (play 67 wide), seek row 36 (track 4, knob 18) | playing / paused / can't (dimmed controls) |
| **OSD** | 64 tall, padding 16, glyph 28, bar 142 × 6, value 14 bold | progress · message only |
| **Badge** | unread pill 20 tall (accent); edit × 24 (urgent); resize 26 (accent); tile − / + 20 | |
| **Page dots** | home 9 / 7 px; quick settings 7 px, 6 gap | current / other |
| **Tabs** (drawer) | 44 tall, equal width | current: 1 px accent border, bold accent text · other: outlined, muted |
| **A–Z rail** | 28 wide, ≤ 20 per letter | idle · scrubbing (60 px accent bubble, 24 bold letter) · chosen (accent circle) |
| **Search pill / input** | 48 tall, glyph 18, placeholder 14 | idle · focused (caret) · agent mode (glyph → agent mark) |
| **Home app tile** | icon ≤ 64, label 13 DemiBold outlined | normal · pressed (white @ 0.2 square) · missing (0.45) · edit (outline + × badge) · drop target ("New folder" / "Add to folder") |
| **Home widget card** | `menu.background` @ 0.8, square, grid-sized | normal · edit (outline, × and resize badges) · off state (Weather) |
| **Keyboard key** | see 9.6 | normal · modifier · pressed · return/latched (accent) · locked |
| **Home pill strip** | 44 strip, 120 × 6 pill | over app · with keyboard (strip stays, keyboard above) |
| **Back badge** | 40 circle, chevron 24 | following · armed (accent) |
| **Switcher card** | 346 × 68 % height, 2 px border @ 0.25 | centred · neighbours · flung up (opacity → 0.2) |
| **Call controls** | answer slider 104 × 288 (handle 88), toggles 84 (radius 42 → 26), end 236 × 72 pill | green `#1e9e53` answer, red `#d9362b` end |

## 8. Motion

Animations are on (Hyprland `animations:enabled`); `Style.duration(ms)` returns 0 when the user turns them off (Settings › Appearance › Animations Off). The shared easing is `Style.easeOut` = cubic-bezier(0.23, 1, 0.32, 1) (Omarchy's easeOutQuint); most phone surfaces use Qt `Easing.OutCubic`.

| What | Duration | Easing |
| --- | --- | --- |
| App open / close (Hyprland windows) | speed 4.1 in / 1.49 out, style popin 87 % | easeOutQuint / linear |
| Home ↔ app, app ↔ app (workspace switch) | fade, speed 2 (≈ 200 ms) | cubic-bezier(0.23, 1, 0.32, 1) |
| Quick-settings sheet drop | 220 ms (follows the finger; 60 px up dismisses, 40 px down expands) | OutCubic |
| Sub-panels (Wi-Fi, Bluetooth, Mobile network, Update, Voice) | 200 ms, slide 60 px | OutCubic |
| Drawer open / close (follows the finger) | 120–260 ms (120 + 140 × remaining travel) | OutCubic |
| Home page settle | 120–250 ms; flick ≥ 300 px/s turns the page | OutCubic |
| App menu in the drawer | fade 120 ms, scale 0.94 → 1 140 ms | OutCubic |
| Drawer icon press | scale 0.9, 90 ms | OutCubic |
| Cards / popups (`Panel`) | appear 180 ms (opacity, scale 0.97 → 1), hide 120 ms | easeOut |
| Language / permission sheets | 180 ms | OutCubic |
| Toast | arrive 250 ms, leave 200 ms, content fade 150 ms; swipe dismiss at 35 % width or 900 px/s | easeOut |
| Shade row swipe | dismiss 140 ms InQuad, spring back 200 ms OutBack, collapse 160 ms OutCubic | |
| Lock glance ↔ PIN | cross-fade 220 ms | OutCubic |
| Switcher | snap 180 ms; fly-off 160 ms InCubic; spring back 160 ms OutCubic | |
| Quick-settings edit reorder | 140 ms | OutCubic |
| Toggle knob, control colours | 120 ms (colours 60–120 ms) | OutCubic |
| Slider value / OSD bar | 140 ms | OutCubic |
| Button press | scale 0.97, 160 ms | easeOut |
| Recording dot (voice) | opacity 1 ↔ 0.45, 600 ms each way | |
| Fingerprint glyph breathing | scale 1 → 1.12, 700 ms | InOutSine |
| Fingerprint progress ring | 350 ms | OutCubic |
| Incoming call pulse rings | scale 1 → 1.42, opacity 0.55 → 0, 1800 ms, two rings 900 ms apart | OutCubic |
| Answer handle wiggle | ±14°, 900 ms then 1400 ms pause; spring back 220 ms OutBack | |
| Polkit error shake | −8 / +8 / 0 px over 35 / 50 / 55 ms | |
| OSD show / hide | instant (no fade); visible 1200 ms | |
| Menu open / close | instant; back swipe settles 160 ms OutCubic | |
| Signal strength bar (cell card) | width 320 ms | OutCubic |


## 9. Screen inventory

Paths below are relative to `design/`. "Repo" paths are in this repository; "Omarchy" paths are the upstream Omarchy shell as installed on the phone (`/usr/share/omarchy/shell/…`), with the phone's patches in `packages/omamobile-omarchy/patches/`. IPC calls are run as the session user (`omarchy-shell …`).

### 9.1 Lock screen

#### 001 · Lock screen, glance view

![Lock screen](screenshots/001-lockscreen.png)

- **What:** full-screen blurred wallpaper (the theme's `unlock.png` / background, heavily blurred), battery glyph + percentage top right, huge clock (`HH:mm`, 104 px Light, lock text colour), long date (`dddd, MMMM d`), a notification summary line ("No new notifications" or the latest few), and the hint "Touch the fingerprint sensor or swipe up" at about 70 % height. No status bar, no dock.
- **Reached by:** power key short press, idle lock, `omarchy-system-lock`, System › Lock. This capture is the shell's lock *preview* (`omarchy-shell lock preview`), which renders the same `LockView` without locking.
- **Source:** Omarchy `plugins/lock/LockView.qml`, `LockGlance.qml`, `LockBattery.qml`, `Service.qml`; phone patches 0003 (number pad), 0014 (emergency call), 0022 (fingerprint only when enrolled), 0023 (glance view), 0026 (battery), 0027 (media), 0029 (double-tap to wake).

#### 002 · Lock screen with media playing

![Lock screen with media](screenshots/002-lockscreen-media.png)

- **What:** the glance view with a media card under the date: app icon tile (56 px, bordered), app name (muted) + title (bold), a thin progress bar (accent on muted track), and previous / play-pause / next; the play/pause key sits on a selected-fill square. The card has the popup border (accent, 2 px) and the popup background.
- **Source:** Omarchy `plugins/lock/LockMedia.qml`, `LockMediaSource.qml` (patch 0027).

#### Lock screen PIN pad (not captured)

- **Why missing:** the real lock cuts USB data on this phone (`omamobile-usb`: no USB data while locked), so the capture link dropped the moment the session locked. The preview (001) cannot show the pad (its input is disabled).
- **What it is (from source, patches 0003, 0011, 0014, 0023):** swipe up on the glance view; the glance cross-fades (220 ms OutCubic) to a small 24 px clock, the hint "Touch the fingerprint sensor or enter your PIN" (13 px), a PIN field 381 × 67 (3 px `lock.border-active` border, `lock.border-error` on error — both `#a9b1d6` in Tokyo Night's `[lock]` section, accent/urgent in themes that don't set them; "Enter PIN" placeholder 18 px at foreground @ 66 %; dots ● 21 px with 3 px letter spacing; an "ABC/123" switch 14 px bold; fingerprint glyph 󰈷 20 px) 40 px above a 3 × 4 pad: `1 2 3 / 4 5 6 / 7 8 9 / ⌫ 0 ⏎`. Keys 84 × 84, 25 px apart (pad 302 × 411), square, fill `lock.background` (background @ 80 %), 2 px `lock.border-active` border, pressed accent @ 45 %, digits 32 px. The pad's bottom sits 34 % of the screen height up when a fingerprint is enrolled (clear of the sensor), else 8 %. Below: "Emergency call" (13 px bold, 44 px tall, label + 40 px wide, opacity 0.9) → 059. Background: the wallpaper blurred (MultiEffect blur 1.0, blurMax 128) with no extra scrim.

### 9.2 Status bar

#### 003 · Home screen (with the status bar)

![Home](screenshots/003-home.png)

#### 004 · Home with an unread notification badge · 005 · Status bar crop

![Unread badge](screenshots/004-home-unread-badge.png)

![Status bar](screenshots/005-statusbar-crop.png)

- **What (bar):** 44 px tall, full width, opaque `bar.background` (`#1a1b26`), 18 px side padding, reserves its height. Left: clock `HH:mm` (14 px bold, bar text), then the unread count as an accent pill (20 px tall, 12 px bold background-coloured digit, 6 px padding). Centre left empty for the camera hole. Right, 18 px glyphs 10 px apart, in order: do-not-disturb (when on), Bluetooth (when on), cellular signal + technology ("LTE", crossed when data is off), Wi-Fi strength glyph, battery glyph (+ bolt while charging) and percentage (12 px bold). Low battery (≤ 10 %, not charging) uses the urgent colour.
- **Interaction:** pull down past ~14 px or tap anywhere → quick settings (006).
- **Source:** repo `packages/omamobile-shell/plugins/omamobile.bar/Bar.qml`, `BatteryIndicator.qml`, `StatusModel.js`, `Readable.js`; `CellularPanel.qml` and `TimePanel.qml` are cards shown only with `cardsOnTap` (off on this phone, so not captured).

### 9.3 Home screen

#### 003 · Home (page 1)

- **What:** wallpaper (Omarchy background layer) under a 6 × 8 grid (user-set; default 4 × 6). Page 1: a Clock widget spanning 6 × 2 (huge `HH:mm`, date `dddd d MMMM`, on a translucent dark card), app icons (Camera, Foot), and a bottom row of 6 apps incl. a folder ("Communication", a 2 × 2 mini-grid of its first apps on a translucent square). Under the icons: the label (13 px DemiBold, `menu.text`, outlined in background @ 85 % for legibility, elided with "…"). At the bottom: the **dock** — a 72 px bar-coloured strip with the 48 px search pill "Search apps or ask Claude Code…" (18 px magnifier, 14 px placeholder, fill foreground @ 4 %, 1 px border foreground @ 40 %, square corners, 12 px margin).
- **Interaction:** swipe up anywhere → drawer (019); swipe sideways → pages; long-press → edit mode (029); tap folder → 035.
- **Source:** repo `plugins/omamobile.home/Home.qml`, `HomePager.qml`, `AppTile.qml`, `FolderTile.qml`, `ClockWidget.qml`, `WidgetHost.qml`, `HomeModel.js`; dock in `plugins/omamobile.launcher/Launcher.qml`; wallpaper Omarchy `plugins/background/`.

#### 029 · Edit mode

![Edit mode](screenshots/029-home-edit-mode.png)

- Cell outlines (1 px, foreground @ 14 %) show the grid; a 24 px urgent "×" badge at an item's top-left removes it (Undo chip for 5 s); widgets get a 26 px accent resize badge (󰁃) at the bottom-right; the drop preview is accent @ 22 % with an accent border. Page dots above the toolbar. Toolbar of 5 equal buttons, 52 px tall (18 px glyph over 12 px label): **Widgets**, **Apps**, **Style**, **Pages**, **Done** (Done is the selected/accent one).
- **Reached by:** long-press on the home screen; `omarchy-shell shell call omamobile.home edit on`.
- **Source:** `HomeSheets.qml`, `LongPressEdit.qml`, `Home.qml`.

#### 030 · Add a widget sheet · 031 · Add an app sheet · 032 · Pages sheet · 033 · Create a widget · 034 · Widget settings (Clock)

![Add a widget](screenshots/030-home-sheet-add-widget.png)

![Add an app](screenshots/031-home-sheet-add-app.png)

![Pages](screenshots/032-home-sheet-pages.png)

![Create a widget](screenshots/033-home-sheet-create-widget.png)

![Clock settings](screenshots/034-home-widget-settings-clock.png)

- Bottom sheets (40–82 % of the screen height, `menu.background`, 2 px border) over a black @ 35 % scrim. Header row 52 px: 16 px bold title + "×". Padding 12. **Add a widget:** a full-width accent button "Create a widget with AI", section label "BUILT IN" (caption caps), rows of glyph + name + size/notes ("4×2", "uses the internet once you allow it"). **Add an app:** search field + rows (app icon 28 px, name, generic name in muted). **Pages:** a page row (name, item count, home marker, move/delete glyph buttons), "Add a page" button, Columns / Rows steppers (− value +). **Create a widget:** description field ("What should it show or do?"), Create (disabled) and Back. **Widget settings:** helper text, two text fields, Save (accent fill) and Remove (urgent).
- **Reached by:** edit mode toolbar; `omarchy-shell shell call omamobile.home showSheet widgets|apps|pages|create` / `settings <id>`.
- **Source:** `HomeSheets.qml`, `UserWidgets.js`.

#### 035 · Folder open

![Folder](screenshots/035-home-folder-open.png)

- Bottom sheet: folder name (title) + "×", a name text field, the apps in a grid (icon + label), footer hint "Hold an app to take it out. In edit mode, drop an app on the folder to add it."
- **Reached by:** tap a folder; `omarchy-shell shell call omamobile.home folder <id>`.

#### 036 · Widgets page · 037 · Widgets in edit mode

![Widgets page](screenshots/036-home-widgets-page.png)

![Widgets edit](screenshots/037-home-widgets-edit-mode.png)

- Built-in widgets on translucent cards (`menu.background` @ 80 % over the wallpaper, square corners, 6 px gaps between cells): **Battery** (glyph, big %, bolt, "Full in 52 h 0 min"), **Quick toggles** (Wi-Fi active = accent square, Bluetooth, DND, Settings gear), **Calendar** (month grid, today on an accent square, other-month days muted), **Note** (plain multi-line text), **Text or command** (title + output), **Weather** off state ("Weather is off · Tap to turn it on. Uses open-meteo.com."), **Clock** in 12 h. Page dots above the dock: current 9 px (foreground), others 7 px (foreground @ 68 %, opacity 0.6), square with this theme.
- These were placed on a temporary page for the capture; the user's `home.json` was restored afterwards byte for byte.
- **Source:** `BatteryWidget.qml`, `TogglesWidget.qml`, `AgendaWidget.qml`, `NotesWidget.qml`, `CommandWidget.qml`, `WeatherWidget.qml`, `ClockWidget.qml`, `MediaWidget.qml` (not shown), OWL widgets in `plugins/omamobile.home/owl/`.

### 9.4 Quick settings and notification shade

#### 006 · Quick settings, collapsed

*Screenshot `006-quicksettings-collapsed.png` deleted: it showed the Wi-Fi network name. The description below still applies.*

- Full-width sheet sliding down from the top over the bar (220 ms OutCubic), 18 px padding, 2 px popup border (accent). Header: time (28 px bold), date below (12 px, muted); battery glyph + % (14 px) and a 48 px Settings gear (18 px glyph) at the right. A hairline separator. The first four tiles in a 2-column grid (8 px gap), then the brightness row (44 px: 24 px sun glyph, 6 px track with accent fill and a 22 px round knob, "100%" in 12 px), and the handle (48 × 4 pill, foreground @ 35 %, 120 × 44 touch area) to expand. Under the sheet, a second card: the **notification shade** ("Notifications", "Clear all" outlined button, "No notifications"). The home behind is dimmed by `menu.scrim` (background @ 50 %).
- **Reached by:** pull down or tap the status bar; `omarchy-shell shell summon omamobile.quicksettings '{}'`.
- **Source:** repo `plugins/omamobile.quicksettings/QuickSettings.qml`, `Tile.qml`, `SliderRow.qml`, `GlyphButton.qml`, `SheetButton.qml`, `TilesModel.js`, `tile-state.sh`, `tile-action.sh`.

#### 007 / 008 / 009 · Quick settings, expanded (pages 1–3)

*Screenshot `007-quicksettings-expanded-page1.png` deleted: it showed the Wi-Fi network name. The description below still applies.*

![QS page 2](screenshots/008-quicksettings-expanded-page2.png)

![QS page 3](screenshots/009-quicksettings-expanded-page3.png)

- 8 tiles per page (2 × 4), sideways swipe between pages, 7 px page dots (current accent, others foreground @ 30 %), an edit pencil at the right of the dots, then brightness and volume sliders (volume knob at 0 %), handle.
- **Tile anatomy** (216 × 68 px): 24 px glyph at 12 px from the left, name (13 px bold) over status (12 px, muted). **On** = accent @ 18 % fill (`#2b334b`) with a 1 px accent border; **Off** = normal fill (foreground @ 4 %, `#20212e`) with a 1 px border (foreground @ 25–40 %); **Pressed** = fill @ 22 %. **Unavailable** (Rotation lock "No sensor", NFC "No NFC") = opacity 0.45, ignores taps. Tiles with a sub-page (Wi-Fi, Bluetooth, Mobile data, Dictation) have a 48 px chevron zone on the right: a 1 px divider at half height (foreground @ 20 %) and a 14 px "›".
- **Reached by:** pull the collapsed sheet down or tap its handle; `omarchy-shell shell call omamobile.quicksettings showPage <n>`.

#### 010 · Edit tiles

![Edit tiles](screenshots/010-quicksettings-edit-tiles.png)

- Header "Edit tiles", **Reset** (outlined) and **Done** (selected fill, accent text). Hint "Tap a tile to remove it. Hold and drag to move it." A 3-column grid of 60 px compact tiles (glyph over name), each with a 20 px round "−" badge at its top-right; a lifted tile scales to 1.06 on an accent @ 18 % fill. Section "Add tiles" with tiles carrying an accent "+" badge.
- **Reached by:** the pencil; `summon omamobile.quicksettings '{"page":"edit"}'`. **Source:** `EditTile.qml`, `TilesModel.js`.

#### 011 · Wi-Fi picker · 012 · Password sheet · 013 · Network actions

*Screenshot `011-wifi-picker.png` deleted: it showed nearby Wi-Fi network names. The description below still applies.*

*Screenshot `012-wifi-password-sheet.png` deleted: it showed nearby Wi-Fi network names. The description below still applies.*

*Screenshot `013-wifi-network-actions.png` deleted: it showed nearby Wi-Fi network names. The description below still applies.*

- Full-height card under the status bar (opens sliding 60 px down, 200 ms OutCubic): back arrow, title "Wi-Fi", refresh glyph, 48 px targets. "Use Wi-Fi" row (lighter fill) with a square switch (on = light knob right on a dark track). Section labels in accent ("Connected", "Available networks"). Rows (64 px): signal glyph (accent when connected, muted otherwise), SSID (body), status (caption, muted: "Connected", "Open", "Secured", "Saved"), lock glyph for secured networks. The connected row sits on a lighter fill.
- **Password sheet:** a bordered sheet docked above the keyboard: SSID title, password field with a show/hide eye, **Cancel** (outlined) and **Connect** (selected fill, accent text). The OSK comes up under it.
- **Network actions:** sheet with the SSID and three full-width outlined buttons: **Disconnect**, **Forget** (urgent text), **Cancel**.
- **Reached by:** Wi-Fi tile chevron or long-press; `summon omamobile.quicksettings '{"page":"wifi"}'`; tap a secured network; long-press a saved network. **Source:** `WifiPanel.qml`, `WifiModel.js`.

#### 014 · Bluetooth panel

![Bluetooth](screenshots/014-bluetooth-panel.png)

- Same frame as Wi-Fi: back, "Bluetooth", refresh. "Use Bluetooth" switch (off), empty-state caption "Turn on Bluetooth to see devices". When on (not captured, Bluetooth was off): "Make visible to other devices" with a countdown, "Paired devices", "Available devices", "Show N unnamed devices", pairing sheets (6-digit code with Pair/Cancel, passkey digits, PIN field).
- **Reached by:** Bluetooth tile chevron; `summon omamobile.quicksettings '{"page":"bluetooth"}'`. **Source:** `BluetoothPanel.qml`, `BluetoothModel.js`, `bin/omamobile-bt-agent`.

#### 015 · Mobile network

*Screenshot `015-mobile-network.png` deleted: it showed the carrier and its APN. The description below still applies.*

- Back, "Mobile network", "×". Carrier header (signal glyph in accent, carrier name bold, "Connected · LTE" muted), "Signal: …" line, rows with switches: **Mobile data**, **Data roaming** (on), "Access point (APN)" section: current APN + source, a text field "Automatic (from the SIM)" + **Save** (disabled), **Advanced** switch ("The APN the modem registers with"), "SIM PIN lock: Unknown" with a lock glyph.
- **Reached by:** Mobile data tile chevron, Setup › Mobile network, `summon omamobile.mobilenetwork '{}'`. **Source:** `plugins/omamobile.mobilenetwork/MobileNetwork.qml`, `MobileNetworkModel.js`.

#### 016 · Notification toast

![Toast](screenshots/016-notification-toast.png)

- Top-right stacked cards (380 px wide, 2 px accent border, background fill, padding 12 × 10): app icon (40 px slot, or a letter tile), summary (14 px bold), body (14 px), time (11 px), "×" close (44 px target, 28 px press circle). Cards stack 6 px apart; arrive 250 ms, leave 200 ms; timeouts 5 s (low) / 8 s (normal). Swipe sideways to dismiss (patch 0017); inline reply where the sender offers it (patch 0015).
- **Source:** Omarchy `plugins/notifications/` (patches 0015, 0017, 0019, 0020).

#### 017 · Notification shade · 018 · Media card

*Screenshot `017-notification-shade.png` deleted: it showed the Wi-Fi network name. The description below still applies.*

*Screenshot `018-quicksettings-media-card.png` deleted: it showed the Wi-Fi network name. The description below still applies.*

- Shade card (8 px under the sheet, same surface): "Notifications · N" (13 px bold) and "Clear all" (112 px outlined button, two taps: "Clear all?"). Rows (≥ 44 px, 3 px apart): 18 px bell/app glyph, "App · age" (12 px, muted), summary (12 px bold), body (2 lines). Swipe a row away (140 ms), spring back 200 ms OutBack.
- Media card (top of the shade while a player plays or is paused): bordered art tile (72 px), app name (muted) + title (bold) + artist, seek row 36 px with a 4 px track and an 18 px knob, previous / play-pause (selected-fill square, accent glyph) / next, 48 px targets.
- **Source:** `NotificationRow.qml`, `NotificationsModel.js`, `MediaCard.qml`, `MediaSource.qml`, `MediaModel.js`.

### 9.5 App drawer (launcher)

#### 019 · Drawer, all apps

![Drawer](screenshots/019-drawer-apps.png)

- Full-screen `menu.background` sheet under the bar: header "Apps" (caption) + centred grab handle (40 × 5, foreground @ 45 %, accent while pulled), two 44 px tabs **Linux** / **Android** (current = 1 px accent border, bold accent text), a 4-column grid (cells 116 × 100, icon 44 px 10 px from the top, 12 px label 6 px below, up to 2 lines), an A–Z rail along the right edge (28 px wide, letters ≤ 20 px apart, muted), the 48 px search field pinned at the bottom.
- **Reached by:** swipe up on home, tap the dock pill; `summon omamobile.launcher '{}'`. **Source:** repo `plugins/omamobile.launcher/Launcher.qml`, `LauncherModel.js`, `bin/omamobile-launcher-index`.

#### 020 · Letter filter · 021 · App search · 022 · Calculator · 023 · Settings search · 024 · Ask the agent · 025 · Android tab

![Letter](screenshots/020-drawer-letter-filter.png)

![Search](screenshots/021-drawer-search-apps.png)

![Calculator](screenshots/022-drawer-search-calculator.png)

![Settings search](screenshots/023-drawer-search-settings.png)

![Ask agent](screenshots/024-drawer-ask-agent.png)

![Android](screenshots/025-drawer-android-tab.png)

- **Letter filter:** header "C · 4 apps" + "Show all" outlined button, the rail's letter on an accent circle (while scrubbing, a 60 px accent bubble with a 24 px bold letter), the matching apps stacked at the bottom by the thumb.
- **Search:** header counts ("24 apps · 4 settings"); results stack upward from the input (rows 56 px, section headers 30 px); setting rows show glyph, name, breadcrumb ("Settings › Trigger › Capture", muted); the best match is outlined (1 px accent) with accent text; a 52 px "Ask Claude Code" row (agent mark, prompt echoed in muted) sits above the input.
- **Calculator:** answer row "= 87" with "12*7+3 · tap to copy", highlighted.
- **Ask the agent:** with prompt-like text the agent row becomes primary (accent outline, ↵ glyph) and the input glyph turns into the agent mark; "Nothing matches" empty state.
- **Android tab:** Waydroid apps in the same grid.
- **IPC:** `omarchy-shell shell call omamobile.launcher letter|search|tab …`.

#### 026 · App menu · 027 · App info · 028 · Uninstall confirm

![App menu](screenshots/026-drawer-app-menu.png)

*Screenshot `027-drawer-app-info.png` deleted: it showed the user name in a file path. The description below still applies.*

![Uninstall](screenshots/028-drawer-uninstall-confirm.png)

- Centred popup card (320 px wide, padding 6, 2 px accent border) over `menu.background` @ 75 %. Opens with fade (120 ms) + scale 0.94 → 1 (140 ms). Header row 52 px: icon + name (bold) + generic name (muted) over a separator (foreground @ 12 %); rows 48 px, pressed tint @ 14 %. Rows (glyph in accent + label): desktop actions ("New Terminal"), **Add to home**, **Hide from drawer**, **App info**, **Uninstall** (urgent glyph and text). App info: label/value pairs (Source, Runs, Entry) + "← Back". Uninstall: question text, **Cancel** (outlined) and **Uninstall** (urgent fill, dark text).
- **Reached by:** long-press an app; `call omamobile.launcher menu <id>`.

### 9.6 On-screen keyboard

#### 041 Letters · 042 Shift · 043 Numbers · 044 Symbols · 045 Accents

![Letters](screenshots/041-keyboard-letters.png)

![Shift](screenshots/042-keyboard-shift.png)

![Numbers](screenshots/043-keyboard-numbers.png)

![Symbols](screenshots/044-keyboard-symbols.png)

![Accents](screenshots/045-keyboard-accents.png)

- squeekboard, themed from the Omarchy theme by `bin/omamobile-keyboard-theme`. Background = `dark_background`, with a 2 px accent line along the top edge. Action row: **Mic** (2 px red outline, red text), **Paste**, **Emoji**, **Hide** (2 px muted outlines, glyph + label). Keys = `lighter_background` `#24283b`, no border, radius 0; modifiers = key + 10 % foreground (`#31364a`); pressed = key + 28 % foreground; Return and latched keys (Shift, active layer) = accent `#7aa2f7` with background-coloured glyph (latched bold, locked adds a 3 px bottom line). Monospace labels. Key widths in layout units: letters 35.657 × 52, special 44.571, view switch 53.485, space 142.63; action row 106.971 / 71.314 × 40. German QWERTZ layout here (ß, Ä/ä layer). The white home pill sits under it in the 44 px strip.
- **Reached by:** focus a text field; quick settings Keyboard tile; double-tap the home pill. **Source:** repo `packages/omamobile-shell/squeekboard/` (layouts, `generate`), `bin/omamobile-keyboard-theme`, `hooks/theme-set-keyboard`, `bin/omamobile-osk*`, `plugins/omamobile.keyboard/`.

#### 046 · Keyboard language sheet · 047 · Emoji picker

![Language](screenshots/046-keyboard-language-sheet.png)

![Emoji](screenshots/047-emoji-picker.png)

- **Language sheet:** bottom sheet over the keyboard (≤ 75 % height, 2 px accent border, grab handle, 180 ms reveal, swipe down 60 px to close): 48 px header "Keyboard language", 56 px rows ("English (US)" with a remove "×", "German" checked on the selected fill with accent text), "+ Add a language".
- **Emoji picker (Omarchy):** centred card (400 × 500 max) with "Search emojis…", an 8-column emoji grid, the first cell on the selected fill.
- **Reached by:** keyboard globe key / Emoji key. **Source:** repo `plugins/omamobile.keyboard/LanguageSheet.qml`, `LanguageWindow.qml`; Omarchy `plugins/emojis/`.

### 9.7 Overlays, sheets and dialogs

#### 038 Volume OSD · 039 Brightness OSD · 040 Message OSD

![Volume](screenshots/038-osd-volume.png)

![Brightness](screenshots/039-osd-brightness.png)

![Message](screenshots/040-osd-message.png)

- Bottom-centre card 67 px above the screen bottom, 64 px tall, padding 16, gap 16, background @ 97 %, 2 px accent border: a 28 px glyph (speaker / monitor / bell-off), a 142 × 6 progress bar (accent on popup text @ 45 %, 140 ms OutCubic) and the value ("45%", 14 px bold); or glyph + message ("Silent", the alert slider; 10 px gap). Shown for 1.2 s, appears and disappears without a fade, no input region.
- **Source:** Omarchy `plugins/osd/Osd.qml`, `OsdModel.js`; `omarchy-osd -i <icon> -p <0-100> | -m <text>`.

#### 048 · Clipboard history · 049 · Theme picker

*Screenshot `048-clipboard-history.png` deleted: it showed the owner's clipboard entries (blurred, but partly readable). The description below still applies.*

![Theme](screenshots/049-theme-picker.png)

- **Clipboard:** full-width card (min(875, screen)), rows 50 px: "Search clipboard…", a list on the left (image thumbs or text, selected row on the selected fill with accent text), a preview pane on the right separated by a hairline. 
- **Theme picker:** Omarchy's carousel over the desktop: theme previews as skewed slices, the selected one framed in accent, the theme name ("Tokyo Night") in large outlined text.
- **Source:** Omarchy `plugins/clipboard/`, `plugins/image-picker/` (patch 0005 adds touch swipe).

#### 050 · Voice bar · 051 · Voice settings

![Voice bar](screenshots/050-voice-bar-listening.png)

![Voice settings](screenshots/051-voice-settings.png)

- **Voice bar:** bottom card docked above the dock, padding 10, 2 px border (urgent while recording, accent with a result), 48 px rows: destination dropdown ("Ask Claude Code ⌄"), an 8 px red recording dot pulsing (opacity 1 ↔ 0.45, 600 ms) + timer, a level meter of 4 px bars 3 px apart (lit = urgent, unlit = muted), "listening", **Cancel** (outlined) and **Done · ask** (urgent outline + text).
- **Voice settings:** full-height card: title + "×", explainer paragraph, "Speech model" choice rows (Fast / Balanced / Accurate, the one "In use" on the selected fill with accent text, others with "Download"), "Longest recording" rows, "More" section with three switch rows.
- **Source:** repo `plugins/omamobile.voice/Voice.qml`, `VoiceModel.js`, `bin/omamobile-voice`.

#### 052 · Fingerprint setup · 053 · Fingerprint target · 054 · Target detail

![Fingerprint setup](screenshots/052-fingerprint-setup-intro.png)

![Target](screenshots/053-fingerprint-target-verify.png)

![Target detail](screenshots/054-fingerprint-target-crop.png)

- **Setup intro:** full-screen overlay (`menu.background` @ 98 %, padding 24, top inset 64): "Fingerprint unlock" (28 px bold), body 13 px, explanation, "1 fingerprint added.", the fingerprint glyph in a ring over the under-display sensor, **Delete all fingerprints** (outlined, urgent text), **Cancel** (outlined), **Start** (selected fill, accent text). Later steps (not captured, they need a finger): "Touch the sensor", progress ring, "Lift, then touch again", "Fingerprint added" with Add another / Done.
- **Target:** while any verification runs (lock, sudo, polkit), a faint fingerprint glyph in a ring exactly over the sensor (centre 240, 909 logical, sensor radius ≈ 37): spot black @ 25 % with a foreground border at opacity 0.45. During enrollment a progress ring (radius 1.55 × sensor, accent on foreground @ 15 %, 350 ms) and a breathing glyph (scale 1 → 1.12, 700 ms InOutSine).
- **Source:** repo `plugins/omamobile.fingerprint/Fingerprint.qml`, `LightDisc.qml`, `FpButton.qml`, `FrameNote.qml`, `SensorModel.js`.

#### 055 · Update sheet, checking · 056 · Update sheet

![Checking](screenshots/055-update-sheet-checking.png)

![Update](screenshots/056-update-sheet.png)

- Full-height card: "Omarchy update" + "×", headline ("Checking for updates..." / "11 package updates"), body, status lines with glyphs (battery, phone patches, a warning triangle), footer **Check again** (outlined) and **Update** (selected fill, accent text; disabled while checking).
- **Reached by:** Update › Omarchy, the update toast; `summon omamobile.update '{}'`. **Source:** repo `plugins/omamobile.update/Update.qml`, `UpdateModel.js`.

#### 057 · Permission sheet

![Permission](screenshots/057-permission-sheet.png)

- Bottom sheet (2 px accent border, 180 ms reveal) over a dimmed screen: app icon tile (letter fallback) with a small accent badge glyph (camera), title "Allow Camera to use the camera?" (title size, centred, bold), body (muted, centred), **Allow** (selected fill, accent text) above **Don't allow** (outlined), both 56 px tall.
- **Reached by:** an app asking xdg-desktop-portal for the camera/mic/location; captured with `call omamobile.access request <json>` and dismissed by IPC. **Source:** repo `plugins/omamobile.access/Access.qml`, `AccessSheet.qml`, `bin/omamobile-portal-access`.

#### 058 · Polkit (administrator) prompt

![Polkit](screenshots/058-polkit-auth-dialog.png)

- Over a background @ 50 % scrim: a 28 px caption pill "Authorize running '/usr/bin/true'" (11 px) and a single input card (312 × 78, padding 18, 2 px accent border): 18 px lock glyph (accent) in a 26 px slot, a 42 px field with "Enter PIN" (18 px), an "ABC" switch (44 px wide, 13 px bold accent). The keyboard comes up under it. Errors turn the border and text urgent and shake the card (−8/+8/0 px over 140 ms). Fingerprint mode is a 78 × 78 square.
- **Source:** Omarchy `plugins/polkit/` (patches 0010, 0011).

#### 059 · Emergency call info

![Emergency](screenshots/059-emergency-call-info.png)

- Full-screen, a dark red-tinted gradient at the top (`#d9362b` @ 22 % → 18 %): a red circle with a 60 px "!", "Emergency calls don't work yet" (30 px bold, centred), explanation (19 px), **Close** (rounded pill, lighter fill). The call screens are the one place with hard-coded round shapes.
- **Reached by:** lock screen "Emergency call"; `call omamobile.call emergency ''`. **Source:** repo `plugins/omamobile.call/EmergencyInfo.qml`. The in-call card and heads-up (`CallCard.qml`, `HeadsUp.qml`) need a live call and were not captured.

### 9.8 Apps, switcher and gestures

#### 060 · App with the home pill · 061 · Terminal keyboard · 062 · An app (Messages)

![Home pill](screenshots/060-app-with-home-pill.png)

![Terminal keyboard](screenshots/061-app-terminal-keyboard.png)

*Screenshot `062-app-messages.png` deleted: it showed message contacts (blurred, but partly readable). The description below still applies.*

- Each app is full screen between the status bar and a 44 px `bar.background` strip with the **home pill**: a 120 × 6 bar, white @ 90 % with a 1 px black @ 55 % outline, on a 126 × 12 halo of black @ 22 %, fully round, centred. Swipe up on it → home; swipe up and hold → switcher; double-tap → keyboard. In a terminal the keyboard switches to its terminal layout (Tab, Strg, Alt, Umsch, arrows row; `>_` key).
- Messages is a separate app (omatel); its screenshot was deleted.
- **Source:** repo `plugins/omamobile.launcher/Launcher.qml` (home strip), `bin/omamobile-launch`, `bin/omamobile-home`.

#### 063 · App switcher (recent apps)

*Screenshot `063-app-switcher.png` deleted: it showed message contacts (blurred, but partly readable). The description below still applies.*

- Backdrop `menu.background` @ 94 %; live previews of each app as cards 346 px wide (72 % of the screen) and 68 % of its height, 18 px apart, centre 24 px above the middle, `background` fill with a 2 px border (foreground @ 25 %), the 12 px app title 8 px above. Swipe a card up to close it. Bottom, 28 px from the edge, 40 px apart: **Clear all** (44 px tall, background tinted urgent @ 18 %, solid urgent when armed) and **Home**.
- **Reached by:** swipe up and hold on the pill; `summon omamobile.switcher '{}'`. **Source:** repo `plugins/omamobile.switcher/Switcher.qml`, `SwitcherModel.js`.

#### 064 · Back gesture

*Screenshot `064-back-gesture-arrow.png` deleted: it showed message contacts (blurred, but partly readable). The description below still applies.*

- Swiping in from the left or right edge (14 px grab zone) draws a 40 px round badge (`bar.background`, accent when armed; 1 px border bar text @ 30 %; opacity 0.4 + 0.55 × progress; 24 px chevron 󰅁/󰅂) that follows the finger and arms past ~56 px. Release → Escape to the app.
- **Source:** repo `plugins/omamobile.back/Back.qml`, `BackModel.js`.

### 9.9 System screens

#### 065 · Screensaver · 066 · About

![Screensaver](screenshots/065-screensaver.png)

![About](screenshots/066-about.png)

- **Screensaver:** full-screen black terminal running Omarchy's text effect over the logo (green on black here, from the theme). **About:** a terminal with the Omarchy logo (stacked for a narrow screen) and fastfetch sections (Hardware / Software / Age).
- **Reached by:** System › Screensaver, About. **Source:** `omarchy-launch-screensaver` + repo `branding/screensaver.txt`, `branding/foot-screensaver.ini`; `omarchy-launch-about` (patches 0028, 0030).

#### 067–072 · Omarchy shell dev gallery (component reference)

![Gallery 1](screenshots/067-dev-gallery-1.png)

![Gallery 2](screenshots/068-dev-gallery-2.png)

![Gallery 3](screenshots/069-dev-gallery-3.png)

![Gallery 4](screenshots/070-dev-gallery-4.png)

![Gallery 5](screenshots/071-dev-gallery-5.png)

![Gallery 6](screenshots/072-dev-gallery-6.png)

- Omarchy's live gallery of every `qs.Ui` component rendered with the phone's theme: the type scale with px values, theme tokens, PanelSectionHeader, PanelSeparator, CursorSurface rows, Button states, ButtonGroup, PanelActionButton, PanelToolTip, Slider, TextField, NumberField, Toggle, ToggleSwitch (+ busy), Dropdown, SearchableDropdown and a composed Wi-Fi row. This is the most precise visual reference for the shared components.
- **Reached by:** `omarchy-shell shell summon omarchy.dev-gallery '{}'`. **Source:** Omarchy `plugins/dev-gallery/`.

#### 073 · Omarchy apps picker

![Apps picker](screenshots/073-omarchy-apps-picker.png)

- The root menu's "Apps" row: a centred card with "Search apps…", a 2-column icon grid with labels, the first item on the selected fill.
- **Source:** Omarchy `plugins/dock/`.

### 9.10 Settings (Omarchy menu)

The phone has no separate settings app: Settings is Omarchy's menu, opened by the gear in quick settings (`omarchy-menu summon root`), a long press on Power (System), or a launcher search hit. Every submenu is the same component: a centred card (300 px wide, 520 for a few wide submenus; padding 18; 2 px `menu.border` = foreground), a 34 px header "‹ Title…" (16 px, muted; a 44 px back button; swipe right also goes back, patch 0018), rows 50 px tall (58 with a detail line) and 3 px apart: an 18 px glyph in a 36 px slot, a 16 px Medium label, a "›" chevron for submenus, "✓" after checked rows, dimmed rows with "✓" for installed software, the selected row on `menu.selected-background` (foreground @ 8 %) with accent text and glyph; disabled rows at 0.4. Long lists fade out over 28 px at the top and bottom. The rest of the screen gets a background @ 50 % scrim. Open and close are instant. An empty submenu shows a crossed-eye glyph and "Nothing here yet". The search field takes the keyboard when the menu opens (100); the other captures fold the keyboard to show the whole card.

**Source:** Omarchy `plugins/menu/Menu.qml`, `MenuModel.js`; the tree is `/usr/share/omarchy/default/omarchy/omarchy-menu.jsonc` plus the phone's extension (`~/.config/omarchy/extensions/menu.jsonc`, written by `omamobile-setup-user`: Setup › Voice, System › PIN, Setup › Security › Fingerprint, and rows hidden on the phone).

#### 100 · Root, as it opens (keyboard up) · 101 · Root

![Root with keyboard](screenshots/100-settings-menu-root-with-keyboard.png)

![Root](screenshots/101-settings-menu-root.png)

- Header "Go…" (search placeholder). Rows: Apps, Learn ›, Appearance ›, Trigger ›, Setup ›, Install ›, Remove ›, Update ›, About, System ›.

#### 102 · Learn

![Learn](screenshots/102-settings-learn.png)

- Route: `omarchy-menu summon learn` · header text "Learn…"
- Rows defined: Omarchy (action); Hyprland (action); Arch (action); Neovim (action); Bash (action); Community (action)

#### 103 · Appearance

![Appearance](screenshots/103-settings-appearance.png)

- Route: `omarchy-menu summon appearance` · header text "Appearance…"
- Rows defined: Theme (action); Background (action); Font (submenu); Menu Bar (submenu); Windows (submenu); Branding (submenu); Animations On (action, conditional); Animations Off (action, conditional)

#### 104 · Appearance › Font

![Appearance › Font](screenshots/104-settings-appearance-font.png)

- Route: `omarchy-menu summon appearance.font` · header text "Font…"
- Rows come from the `fonts` provider at runtime

#### 105 · Appearance › Menu Bar

![Appearance › Menu Bar](screenshots/105-settings-appearance-top-bar.png)

- Route: `omarchy-menu summon appearance.top-bar` · header text "Menu Bar…"
- Rows defined: Position Bar (submenu); Bar Background (submenu); Bar Indicators (submenu)

#### 106 · Appearance › Menu Bar › Position Bar

![Appearance › Menu Bar › Position Bar](screenshots/106-settings-appearance-top-bar-position.png)

- Route: `omarchy-menu summon appearance.top-bar.position` · header text "Position Bar…"
- Rows defined: Top Bar (action)

#### 107 · Appearance › Menu Bar › Bar Background

![Appearance › Menu Bar › Bar Background](screenshots/107-settings-appearance-top-bar-background.png)

- Route: `omarchy-menu summon appearance.top-bar.background` · header text "Bar Background…"
- Rows defined: Opaque Bar (action, ✓ when active); Glassy Bar (action, ✓ when active); Clear Bar (action, ✓ when active)

#### 108 · Appearance › Menu Bar › Bar Indicators

![Appearance › Menu Bar › Bar Indicators](screenshots/108-settings-appearance-top-bar-indicators.png)

- Route: `omarchy-menu summon appearance.top-bar.indicators` · header text "Bar Indicators…"
- Rows defined: Show Battery % (action, conditional); Hide Battery % (action, conditional); Clock (submenu)

#### 109 · Appearance › Menu Bar › Bar Indicators › Clock

![Appearance › Menu Bar › Bar Indicators › Clock](screenshots/109-settings-appearance-top-bar-indicators-clock.png)

- Route: `omarchy-menu summon appearance.top-bar.indicators.clock` · header text "Clock…"
- Rows defined: Sunday 14:30 (action, conditional, ✓ when active); Sunday 2:30 PM (action, conditional, ✓ when active); Sunday 14:30:05 (action, conditional, ✓ when active); Sunday 2:30:05 PM (action, conditional, ✓ when active); 14:30 (action, conditional, ✓ when active); 2:30 PM (action, conditional, ✓ when active); Sun 3 May 14:30 (action, conditional, ✓ when active); Sun 3 May 2:30 PM (action, conditional, ✓ when active); 3 May W18 2026 (action, conditional, ✓ when active); 2026-05-03 14:30 (action, conditional, ✓ when active); 14 — 30 (action, conditional, ✓ when active); 2 — 30 PM (action, conditional, ✓ when active); 03 May W18 '26 (action, conditional, ✓ when active); 14 30 (action, conditional, ✓ when active)

#### 110 · Appearance › Windows

![Appearance › Windows](screenshots/110-settings-appearance-windows.png)

- Route: `omarchy-menu summon appearance.windows` · header text "Windows…"
- Rows defined: Window Gaps On (action, conditional); Window Gaps Off (action, conditional); Window Corners (submenu); Window Opacity (submenu)

#### 111 · Appearance › Windows › Window Corners

![Appearance › Windows › Window Corners](screenshots/111-settings-appearance-windows-corners.png)

- Route: `omarchy-menu summon appearance.windows.corners` · header text "Window Corners…"
- Rows defined: Theme Corners (action, ✓ when active); Sharp Corners (action, ✓ when active); Rounded Corners (action, ✓ when active)

#### 112 · Appearance › Windows › Window Opacity

![Appearance › Windows › Window Opacity](screenshots/112-settings-appearance-windows-transparency.png)

- Route: `omarchy-menu summon appearance.windows.transparency` · header text "Window Opacity…"
- Rows defined: Opaque Windows (action, ✓ when active); Transparent Windows (action, ✓ when active); Glassy Windows (action, ✓ when active)

#### 113 · Appearance › Branding

![Appearance › Branding](screenshots/113-settings-appearance-branding.png)

- Route: `omarchy-menu summon appearance.branding` · header text "Branding…"
- Rows defined: Screensaver (submenu); About (submenu)

#### 114 · Appearance › Branding › Screensaver

![Appearance › Branding › Screensaver](screenshots/114-settings-appearance-branding-screensaver.png)

- Route: `omarchy-menu summon appearance.branding.screensaver` · header text "Screensaver…"
- Rows defined: Edit Text (action); Set From Image (action); Restore Default (action)

#### 115 · Appearance › Branding › About

![Appearance › Branding › About](screenshots/115-settings-appearance-branding-about.png)

- Route: `omarchy-menu summon appearance.branding.about` · header text "About…"
- Rows defined: Edit Text (action); Set From Image (action); Restore Default (action)

#### 116 · Trigger

![Trigger](screenshots/116-settings-trigger.png)

- Route: `omarchy-menu summon trigger` · header text "Trigger…"
- Rows defined: Toggle (submenu); Emoji (action); Clipboard History (action); Reminder (submenu); Capture (submenu); Transcode (action); Share (submenu); Hardware (submenu); Speed Test (submenu)

#### 117 · Trigger › Toggle

![Trigger › Toggle](screenshots/117-settings-trigger-toggle.png)

- Route: `omarchy-menu summon trigger.toggle` · header text "Toggle…"
- Rows defined: Stay Awake (action, conditional); Allow Sleep (action, conditional); Notifications On (action, conditional); Silence Notifications (action, conditional); Nightlight On (action, conditional); Nightlight Off (action, conditional); Screensaver On (action, conditional); Screensaver Off (action, conditional); Crash Capture On (action, conditional); Crash Capture Off (action, conditional)

#### 118 · Trigger › Reminder

![Trigger › Reminder](screenshots/118-settings-trigger-reminder.png)

- Route: `omarchy-menu summon trigger.reminder` · header text "Reminder…"
- Rows defined: Set one (action); Show all (action); Clear all (action)

#### 119 · Trigger › Capture

![Trigger › Capture](screenshots/119-settings-trigger-capture.png)

- Route: `omarchy-menu summon trigger.capture` · header text "Capture…"
- Rows defined: Screenshot (action); Screenrecord (submenu); Text (action); QR Code (action); Color (action)

#### 120 · Trigger › Capture › Screenrecord

![Trigger › Capture › Screenrecord](screenshots/120-settings-trigger-capture-screenrecord.png)

- Route: `omarchy-menu summon trigger.capture.screenrecord` · header text "Screenrecord…"
- Rows defined: Stop Screenrecording (action, conditional); With no audio (action); With desktop audio (action); With desktop + microphone audio (action); With desktop + microphone audio + webcam (action, conditional)

#### 121 · Trigger › Share

![Trigger › Share](screenshots/121-settings-trigger-share.png)

- Route: `omarchy-menu summon trigger.share` · header text "Share…"
- Rows defined: Clipboard (action); File (action); Folder (action); Receive (action)

#### 122 · Trigger › Hardware

![Trigger › Hardware](screenshots/122-settings-trigger-hardware.png)

- Route: `omarchy-menu summon trigger.hardware` · header text "Hardware…"
- Rows defined: Laptop Display On (action, conditional); Laptop Display Off (action, conditional); Display Mirroring On (action, conditional); Display Mirroring Off (action, conditional); Switch to Hybrid GPU (action, conditional); Switch to Integrated GPU (action, conditional); Enable Touchpad (action, conditional); Disable Touchpad (action, conditional); Touchpad Haptics (submenu); Enable Touchscreen (action, conditional); Disable Touchscreen (action, conditional)

#### 123 · Trigger › Hardware › Touchpad Haptics

![Trigger › Hardware › Touchpad Haptics](screenshots/123-settings-trigger-hardware-touchpad-haptics.png)

- Route: `omarchy-menu summon trigger.hardware.touchpad-haptics` · header text "Touchpad Haptics…"
- Rows defined: low (action, conditional, ✓ when active); mid (action, conditional, ✓ when active); high (action, conditional, ✓ when active)

#### 124 · Trigger › Speed Test

![Trigger › Speed Test](screenshots/124-settings-trigger-tests.png)

- Route: `omarchy-menu summon trigger.tests` · header text "Speed Test…"
- Rows defined: Network Speed Test (action); Disk Speed Test (action)

#### 125 · Setup

![Setup](screenshots/125-settings-setup.png)

- Route: `omarchy-menu summon setup` · header text "Setup…"
- Rows defined: Monitors (action); Keybindings (action, conditional); Input (action, conditional); Typing (submenu, conditional); Language (submenu); Network (submenu); Defaults (submenu); Plugins (submenu); Security (submenu); Config (submenu); Reset Computer (action, conditional); Keyboard (submenu, conditional); Mobile network (action, conditional); Voice (action)

#### 126 · Setup › Typing

![Setup › Typing](screenshots/126-settings-setup-typing.png)

- Route: `omarchy-menu summon setup.typing` · header text "Typing…"
- Rows defined: Keyboard Layouts (action, conditional); Input Methods (action, conditional)

#### 127 · Setup › Keyboard

![Setup › Keyboard](screenshots/127-settings-setup-keyboard.png)

- Route: `omarchy-menu summon setup.keyboard` · header text "On-screen keyboard…"
- Rows defined: Standard (action, ✓ when active); Tactus (action, ✓ when active)

#### 128 · Setup › Language

![Setup › Language](screenshots/128-settings-setup-language.png)

- Route: `omarchy-menu summon setup.language` · header text "Language…"
- Rows come from the `languages` provider at runtime

#### 129 · Setup › Network

![Setup › Network](screenshots/129-settings-setup-network.png)

- Route: `omarchy-menu summon setup.network` · header text "Network…"
- Rows defined: DNS (submenu); QR Code (action, conditional)

#### 130 · Setup › Network › DNS

![Setup › Network › DNS](screenshots/130-settings-setup-network-dns.png)

- Route: `omarchy-menu summon setup.network.dns` · header text "DNS…"
- Rows defined: DHCP (action, ✓ when active); Cloudflare (action, ✓ when active); Google (action, ✓ when active); Custom (action, ✓ when active)

#### 131 · Setup › Defaults

![Setup › Defaults](screenshots/131-settings-setup-default.png)

- Route: `omarchy-menu summon setup.default` · header text "Defaults…"
- Rows defined: Agent (submenu); Browser (submenu); Dictation (submenu); Terminal (submenu); Editor (submenu)

#### 132 · Setup › Defaults › Agent

![Setup › Defaults › Agent](screenshots/132-settings-setup-default-agent.png)

- Route: `omarchy-menu summon setup.default.agent` · header text "Default Agent…"
- Rows defined: Amp (action, ✓ when active); Antigravity (action, ✓ when active); Claude (action, ✓ when active); Codex (action, ✓ when active); Command Code (action, ✓ when active); Copilot (action, ✓ when active); Crush (action, ✓ when active); Cursor CLI (action, ✓ when active); DeepSeek Harness (action, ✓ when active); Devin CLI (action, ✓ when active); Freebuff (action, ✓ when active); Grok (action, ✓ when active); Kilo (action, ✓ when active); Kimi (action, ✓ when active); Kiro CLI (action, ✓ when active); MiniMax Code (action, ✓ when active); Muse Code (action, ✓ when active); omp (action, ✓ when active); OpenClaw (action, ✓ when active); OpenCode (action, ✓ when active); Ori (action, ✓ when active); Pi (action, ✓ when active); Qwen Code (action, ✓ when active)

#### 133 · Setup › Defaults › Browser

![Setup › Defaults › Browser](screenshots/133-settings-setup-default-browser.png)

- Route: `omarchy-menu summon setup.default.browser` · header text "Default Browser…"
- Rows defined: Chromium (action, ✓ when active); Chrome (action, ✓ when active); Brave (action, ✓ when active); Brave Origin (action, ✓ when active); Edge (action, ✓ when active); Firefox (action, ✓ when active); Zen (action, ✓ when active)

#### 134 · Setup › Defaults › Dictation

![Setup › Defaults › Dictation](screenshots/134-settings-setup-default-dictation.png)

- Route: `omarchy-menu summon setup.default.dictation` · header text "Default Dictation…"
- Rows defined: Superwhisper (action, ✓ when active); Voxtype (action, ✓ when active)

#### 135 · Setup › Defaults › Terminal

![Setup › Defaults › Terminal](screenshots/135-settings-setup-default-terminal.png)

- Route: `omarchy-menu summon setup.default.terminal` · header text "Default Terminal…"
- Rows defined: Alacritty (action, ✓ when active); Foot (action, ✓ when active); Ghostty (action, ✓ when active); Kitty (action, ✓ when active)

#### 136 · Setup › Defaults › Editor

![Setup › Defaults › Editor](screenshots/136-settings-setup-default-editor.png)

- Route: `omarchy-menu summon setup.default.editor` · header text "Default Editor…"
- Rows defined: Neovim (action, ✓ when active); VSCode (action, ✓ when active); Cursor (action, ✓ when active); Zed (action, ✓ when active); Sublime Text (action, ✓ when active); Helix (action, ✓ when active); Vim (action, ✓ when active); Emacs (action, ✓ when active)

#### 137 · Setup › Plugins

![Setup › Plugins](screenshots/137-settings-setup-plugin.png)

- Route: `omarchy-menu summon setup.plugin` · header text "Plugins…"
- Rows defined: Enable Plugin (action); Disable Plugin (action); Add Plugin (action); Clone Plugin (action); Remove Plugin (action, conditional)

#### 138 · Setup › Security

![Setup › Security](screenshots/138-settings-setup-security.png)

- Route: `omarchy-menu summon setup.security` · header text "Security…"
- Rows defined: Fingerprint (action, conditional); Fido2 (action); SSHD (action); SSH Agent (action, conditional); Sudoless Docker (action, conditional); Passwordless Sudo (action)

#### 139 · Setup › Config

![Setup › Config](screenshots/139-settings-setup-config.png)

- Route: `omarchy-menu summon setup.config` · header text "Config…"
- Rows defined: Git (action); Hyprland (action); Hyprsunset (action); XCompose (action)

#### 140 · Install

![Install](screenshots/140-settings-install.png)

- Route: `omarchy-menu summon install` · header text "Install…"
- Rows defined: Package (action); AI (submenu); Service (submenu); Development (submenu); Editor (submenu); Style (submenu); Gaming (submenu); Browser (submenu); Web App (action); Terminal (submenu); TUI (action); AUR (action); Preinstalls (action, dim ✓ when installed)

#### 141 · Install › AI

![Install › AI](screenshots/141-settings-install-ai.png)

- Route: `omarchy-menu summon install.ai` · header text "AI…"
- Rows defined: Amp Desktop (action, dim ✓ when installed); Claude Desktop (action, dim ✓ when installed); Grok Bot (action, dim ✓ when installed); Ollama (action, dim ✓ when installed); OpenClaw (action, dim ✓ when installed); Perplexity (action, dim ✓ when installed); T3 Code (action, dim ✓ when installed)

#### 142 · Install › Service

![Install › Service](screenshots/142-settings-install-service.png)

- Route: `omarchy-menu summon install.service` · header text "Service…"
- Rows defined: 1Password (action, dim ✓ when installed); Bitwarden (action, dim ✓ when installed); Chromium Account (action, conditional, dim ✓ when installed); Microsoft (action, dim ✓ when installed); Notion (action, dim ✓ when installed); ONCE (action, dim ✓ when installed); Signal (action, dim ✓ when installed); Slack (action, dim ✓ when installed); Tailscale (action, dim ✓ when installed)

#### 143 · Install › Development

![Install › Development](screenshots/143-settings-install-development.png)

- Route: `omarchy-menu summon install.development` · header text "Development…"
- Rows defined: Ruby on Rails (action, dim ✓ when installed); Docker DB (action); JavaScript (submenu); Go (action, dim ✓ when installed); PHP (submenu); Python (action, dim ✓ when installed); Elixir (submenu); Zig (action, dim ✓ when installed); Rust (action, dim ✓ when installed); Java (action, dim ✓ when installed); .NET (action, dim ✓ when installed); OCaml (action, dim ✓ when installed); Clojure (action, dim ✓ when installed); Scala (action, dim ✓ when installed)

#### 144 · Install › Development › JavaScript

![Install › Development › JavaScript](screenshots/144-settings-install-development-javascript.png)

- Route: `omarchy-menu summon install.development.javascript` · header text "JavaScript…"
- Rows defined: Node.js (action, dim ✓ when installed); Bun (action, dim ✓ when installed); Deno (action, dim ✓ when installed)

#### 145 · Install › Development › PHP

![Install › Development › PHP](screenshots/145-settings-install-development-php.png)

- Route: `omarchy-menu summon install.development.php` · header text "PHP…"
- Rows defined: PHP (action, dim ✓ when installed); Laravel (action, dim ✓ when installed); Symfony (action, dim ✓ when installed)

#### 146 · Install › Development › Elixir

![Install › Development › Elixir](screenshots/146-settings-install-development-elixir.png)

- Route: `omarchy-menu summon install.development.elixir` · header text "Elixir…"
- Rows defined: Elixir (action, dim ✓ when installed); Phoenix (action, dim ✓ when installed)

#### 147 · Install › Editor

![Install › Editor](screenshots/147-settings-install-editor.png)

- Route: `omarchy-menu summon install.editor` · header text "Editor…"
- Rows defined: VSCode (action, dim ✓ when installed); Cursor (action, dim ✓ when installed); Zed (action, dim ✓ when installed); Sublime Text (action, dim ✓ when installed); Helix (action, dim ✓ when installed); Vim (action, dim ✓ when installed); Emacs (action, dim ✓ when installed)

#### 148 · Install › Style

![Install › Style](screenshots/148-settings-install-style.png)

- Route: `omarchy-menu summon install.style` · header text "Style…"
- Rows defined: Theme (action); Background (action); Font (submenu)

#### 149 · Install › Style › Font

![Install › Style › Font](screenshots/149-settings-install-style-font.png)

- Route: `omarchy-menu summon install.style.font` · header text "Font…"
- Rows defined: Cascadia Mono (action); Meslo LG Mono (action); Fira Code (action); Victor Code (action); Bitstream Vera Mono (action); Iosevka (action)

#### 150 · Install › Gaming

![Install › Gaming](screenshots/150-settings-install-gaming.png)

- Route: `omarchy-menu summon install.gaming` · header text "Gaming…"
- Rows defined: RetroArch (action, dim ✓ when installed); Xbox Cloud Gaming (action, dim ✓ when installed); RetroArch Game Launcher (action)

#### 151 · Install › Browser

![Install › Browser](screenshots/151-settings-install-browser.png)

- Route: `omarchy-menu summon install.browser` · header text "Browser…"
- Rows defined: Brave (action, dim ✓ when installed); Brave Origin (action, dim ✓ when installed); Firefox (action, dim ✓ when installed); Zen (action, dim ✓ when installed)

#### 152 · Install › Terminal

![Install › Terminal](screenshots/152-settings-install-terminal.png)

- Route: `omarchy-menu summon install.terminal` · header text "Terminal…"
- Rows defined: Alacritty (action, dim ✓ when installed); Foot (action, dim ✓ when installed); Ghostty (action, dim ✓ when installed); Kitty (action, dim ✓ when installed)

#### 153 · Remove

![Remove](screenshots/153-settings-remove.png)

- Route: `omarchy-menu summon remove` · header text "Remove…"
- Rows defined: Package (action); AI (submenu); Dictation (submenu, conditional); Services (submenu); Development (submenu); Theme (action); Gaming (submenu); Browser (submenu); Web App (action, conditional); TUI (action, conditional); Windows (action, conditional); Preinstalls (action, conditional); Security (submenu)

#### 154 · Remove › AI

![Remove › AI](screenshots/154-settings-remove-ai.png)

- Route: `omarchy-menu summon remove.ai` · header text "Remove…"
- Rows defined: Hermes Desktop (action, conditional); Amp Desktop (action, conditional); ChatGPT Desktop (action, conditional); Claude Desktop (action, conditional); Grok Bot (action, conditional); LM Studio (action, conditional); Ollama (action, conditional); OpenClaw (action, conditional); Perplexity (action, conditional); T3 Code (action, conditional)

#### 155 · Remove › Dictation

![Remove › Dictation](screenshots/155-settings-remove-dictation.png)

- Route: `omarchy-menu summon remove.dictation` · header text "Dictation…"
- Rows defined: Superwhisper (action, conditional); Voxtype (action, conditional)

#### 156 · Remove › Services

![Remove › Services](screenshots/156-settings-remove-service.png)

- Route: `omarchy-menu summon remove.service` · header text "Remove…"
- Rows defined: 1Password (action, conditional); Dropbox (action, conditional); Tailscale (action, conditional); Microsoft (action, conditional); SSH Agent (action, conditional)

#### 157 · Remove › Development

![Remove › Development](screenshots/157-settings-remove-development.png)

- Route: `omarchy-menu summon remove.development` · header text "Remove…"
- Rows defined: Ruby on Rails (action, conditional); JavaScript (submenu); Go (action, conditional); PHP (submenu); Python (action, conditional); Elixir (submenu); Zig (action, conditional); Rust (action, conditional); Java (action, conditional); .NET (action, conditional); OCaml (action, conditional); Clojure (action, conditional); Scala (action, conditional)

#### 158 · Remove › Development › JavaScript

![Remove › Development › JavaScript](screenshots/158-settings-remove-development-javascript.png)

- Route: `omarchy-menu summon remove.development.javascript` · header text "Remove…"
- Rows defined: Node.js (action, conditional); Bun (action, conditional); Deno (action, conditional)

#### 159 · Remove › Development › PHP

![Remove › Development › PHP](screenshots/159-settings-remove-development-php.png)

- Route: `omarchy-menu summon remove.development.php` · header text "Remove…"
- Rows defined: PHP (action, conditional); Laravel (action, conditional); Symfony (action, conditional)

#### 160 · Remove › Development › Elixir

![Remove › Development › Elixir](screenshots/160-settings-remove-development-elixir.png)

- Route: `omarchy-menu summon remove.development.elixir` · header text "Remove…"
- Rows defined: Elixir (action, conditional); Phoenix (action, conditional)

#### 161 · Remove › Gaming

![Remove › Gaming](screenshots/161-settings-remove-gaming.png)

- Route: `omarchy-menu summon remove.gaming` · header text "Remove…"
- Rows defined: Steam (action, conditional); RetroArch (action, conditional); Minecraft (action, conditional); NVIDIA GeForce NOW (action, conditional); Xbox Cloud Gaming (action, conditional); Xbox Controllers (󰂯) (action, conditional); Battle.net (action, conditional); Lutris (action, conditional); Heroic (Epic Games) (action, conditional)

#### 162 · Remove › Browser

![Remove › Browser](screenshots/162-settings-remove-browser.png)

- Route: `omarchy-menu summon remove.browser` · header text "Remove…"
- Rows defined: Chrome (action, conditional); Edge (action, conditional); Brave (action, conditional); Brave Origin (action, conditional); Firefox (action, conditional); Zen (action, conditional)

#### 163 · Remove › Security

![Remove › Security](screenshots/163-settings-remove-security.png)

- Route: `omarchy-menu summon remove.security` · header text "Remove…"
- Rows defined: Fingerprint (action, conditional); Fido2 (action, conditional); SSHD (action, conditional); Sudoless Docker (action, conditional)

#### 164 · Update

![Update](screenshots/164-settings-update.png)

- Route: `omarchy-menu summon update` · header text "Update…"
- Rows defined: Omarchy (action); Config (submenu); Extra Themes (action, conditional); Process (submenu); Hardware (submenu); Password (submenu); Timezone (action); Time (action)

#### 165 · Update › Config

![Update › Config](screenshots/165-settings-update-config.png)

- Route: `omarchy-menu summon update.config` · header text "Reset to default…"
- Rows defined: Hyprsunset (action); Tmux (action)

#### 166 · Update › Process

![Update › Process](screenshots/166-settings-update-process.png)

- Route: `omarchy-menu summon update.process` · header text "Restart…"
- Rows defined: Hyprsunset (action); Shell (action)

#### 167 · Update › Hardware

![Update › Hardware](screenshots/167-settings-update-hardware.png)

- Route: `omarchy-menu summon update.hardware` · header text "Restart…"
- Rows defined: Audio (action); Wi-Fi (action); Bluetooth (action)

#### 168 · Update › Password

![Update › Password](screenshots/168-settings-update-password.png)

- Route: `omarchy-menu summon update.password` · header text "Password…"
- Rows defined: User (action)

#### 169 · System

![System](screenshots/169-settings-system.png)

- Route: `omarchy-menu summon system` · header text "System…"
- Rows defined: Screensaver (action); Lock (action); Suspend (action, conditional); Hibernate (action, conditional); Reboot (action); Shutdown (action); PIN (action)


## 10. Not captured

| Screen | Why | Where it is drawn |
| --- | --- | --- |
| Lock screen PIN pad, and the lock with its notification list | Locking the session cuts USB data on this phone (`omamobile-usb`, no USB data while locked), which dropped the capture link; the lock preview has its input off and can't show the pad. Described from source in 9.1 | Omarchy `plugins/lock/LockView.qml`, `Keypad.qml`; patches 0003, 0011, 0014, 0023 |
| Fingerprint enrollment steps (Touch the sensor, progress ring, Fingerprint added, errors) | Need a finger on the sensor; starting an enrollment writes to fprintd | `plugins/omamobile.fingerprint/Fingerprint.qml` |
| Incoming call, in-call card, call heads-up, call chip in the bar | Need a live call through the modem | `plugins/omamobile.call/CallCard.qml`, `HeadsUp.qml`, `Call.qml` |
| Bluetooth panel with devices, visibility countdown and pairing sheets | Bluetooth was off; turning it on and pairing changes the phone's state | `plugins/omamobile.quicksettings/BluetoothPanel.qml` |
| Status-bar cards (cellular, clock, battery, network) | `cardsOnTap` is off on this phone, and there is no IPC to open them | `plugins/omamobile.bar/CellularPanel.qml`, `TimePanel.qml`; Omarchy `plugins/panels/{power,network}` |
| Drawer and quick settings mid-gesture (rising with the finger), home page swipe | Transitional states; see Motion | `Launcher.qml`, `QuickSettings.qml`, `HomePager.qml` |
| Home media widget, OWL widgets (analog clock, forecast, feeds…) | Not on the user's pages; the built-ins were placed temporarily and the layout restored | `MediaWidget.qml`, `plugins/omamobile.home/owl/` |
| Wi-Fi QR, Speed test, Disk speed test panels | Show the Wi-Fi password as a QR code / run network or disk load tests | Omarchy `plugins/panels/` |
| First-run onboarding | A terminal (gum) flow that writes the user's git identity and PIN | `bin/omamobile-onboarding` |
| Screen recording indicator, screenshot editor | Start a recording / open an editor on a capture | `RecordPanel.qml`, `bin/omamobile-screenshot-edit` |
| Undo chip after removing a home item | Needs a real removal from the user's layout | `Home.qml` |
| Low-battery bar state, DND / Bluetooth glyphs in the bar | Phone was charging at 62–63 %, DND and Bluetooth off | `Bar.qml`, `BatteryIndicator.qml` |
| Polkit prompt error state, wrong-PIN shake on the lock | Need a failed authentication | Omarchy `plugins/polkit/`, `plugins/lock/` |

Captured with `grim` over USB SSH as the session user, with the shell's IPC (`omarchy-shell …`) and synthetic touches written to the touchscreen's evdev node. Nothing on the phone was changed permanently: test notifications were sent and cleared, the home layout was backed up and restored byte for byte, apps opened for the captures were closed, the permission request and polkit prompt were dismissed, the voice bar was cancelled.
