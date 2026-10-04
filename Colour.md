# Colour

| Swatch | Colour | Hex | Use |
|---|---|---|---|
| <img src="https://raw.githubusercontent.com/sournd/assets/main/docs/swatches/F3F0EA.svg" width="40" height="40" alt="#F3F0EA"> | **Paper** | `#F3F0EA` | Light surface; text on petrol and raspberry buttons |
| <img src="https://raw.githubusercontent.com/sournd/assets/main/docs/swatches/1D2226.svg" width="40" height="40" alt="#1D2226"> | **Ink** | `#1D2226` | Light text; text on amber and on the dark-mode primary |
| <img src="https://raw.githubusercontent.com/sournd/assets/main/docs/swatches/141A1C.svg" width="40" height="40" alt="#141A1C"> | **Night** | `#141A1C` | Dark surface |
| <img src="https://raw.githubusercontent.com/sournd/assets/main/docs/swatches/EDF0EE.svg" width="40" height="40" alt="#EDF0EE"> | **Chalk** | `#EDF0EE` | Dark-mode text only, never an accent |
| <img src="https://raw.githubusercontent.com/sournd/assets/main/docs/swatches/3A97A3.svg" width="40" height="40" alt="#3A97A3"> <img src="https://raw.githubusercontent.com/sournd/assets/main/docs/swatches/6BBCC6.svg" width="40" height="40" alt="#6BBCC6"> | **Light petrol** | `#3A97A3`<br>dark `#6BBCC6` | THE primary accent: buttons, links, selection, focus, icon tile. Paper text on light; ink text on dark |
| <img src="https://raw.githubusercontent.com/sournd/assets/main/docs/swatches/0E7482.svg" width="40" height="40" alt="#0E7482"> <img src="https://raw.githubusercontent.com/sournd/assets/main/docs/swatches/3A97A3.svg" width="40" height="40" alt="#3A97A3"> | **Deep petrol** | `#0E7482`<br>dark `#3A97A3` | Logo only (the s and nd) |
| <img src="https://raw.githubusercontent.com/sournd/assets/main/docs/swatches/9E1F4A.svg" width="40" height="40" alt="#9E1F4A"> <img src="https://raw.githubusercontent.com/sournd/assets/main/docs/swatches/E0577F.svg" width="40" height="40" alt="#E0577F"> | **Raspberry** | `#9E1F4A`<br>dark `#E0577F` | Secondary accent: controls, control buttons, live states, knob pointers, fader thumbs, playhead. Never fills a surface or marks status. Paper text on it |
| <img src="https://raw.githubusercontent.com/sournd/assets/main/docs/swatches/F4A340.svg" width="40" height="40" alt="#F4A340"> | **Amber** | `#F4A340` | Highlights (new, picks), never a warning. Ink text on it |
| <img src="https://raw.githubusercontent.com/sournd/assets/main/docs/swatches/545B60.svg" width="40" height="40" alt="#545B60"> <img src="https://raw.githubusercontent.com/sournd/assets/main/docs/swatches/A7B1B3.svg" width="40" height="40" alt="#A7B1B3"> | **Muted** | `#545B60`<br>dark `#A7B1B3` | Secondary text and labels |
| <img src="https://raw.githubusercontent.com/sournd/assets/main/docs/swatches/7F868A.svg" width="40" height="40" alt="#7F868A"> <img src="https://raw.githubusercontent.com/sournd/assets/main/docs/swatches/6F7B7E.svg" width="40" height="40" alt="#6F7B7E"> | **Control border** | `#7F868A`<br>dark `#6F7B7E` | 1px control borders |
| <img src="https://raw.githubusercontent.com/sournd/assets/main/docs/swatches/D9D5CC.svg" width="40" height="40" alt="#D9D5CC"> <img src="https://raw.githubusercontent.com/sournd/assets/main/docs/swatches/283235.svg" width="40" height="40" alt="#283235"> | **Divider** | `#D9D5CC`<br>dark `#283235` | Dividers |

| Swatch | Text colour | Hex |
|---|---|---|
| <img src="https://raw.githubusercontent.com/sournd/assets/main/docs/swatches/9A4A0B.svg" width="40" height="40" alt="#9A4A0B"> | Amber, as text on light | `#9A4A0B` |
| <img src="https://raw.githubusercontent.com/sournd/assets/main/docs/swatches/EE8FA6.svg" width="40" height="40" alt="#EE8FA6"> | Raspberry, as text on dark | `#EE8FA6` |

## How to use it

- **Light petrol is the one accent.** Buttons, links, selection, focus rings and the icon tile. Text
  on it is paper; on the dark-mode primary it is ink.
- **Raspberry is the colour of the thing you touch.** Controls, control buttons, live states, knob
  pointers, fader thumbs and the playhead. It never fills a surface and never marks status.
- **Amber highlights** new things and picks. It is never a warning. Text on amber is ink.
- **Deep petrol is for the logo only**, the s and nd of the wordmark.
- **Paper and night are surfaces; ink and chalk are text.** Chalk is never an accent.
- **Links** are ink, underlined 2px in light petrol with a 3px offset.
- **Status is always a symbol and a word**, never colour alone.

## Contrast

- Ink on paper 14.1:1.
- Paper on light petrol 3.0:1 (below AA, kept as a brand call: buttons use 500 weight at 15px or larger).
- Paper on raspberry 7.4:1.
- Ink on amber 7.8:1.
- Light petrol as text on paper 3.6:1, so links are ink with a light-petrol underline.
- Chalk on night 15.2:1.
- Dark primary #6BBCC6 on night 9.4:1, ink text on it 11.9:1.
- Raspberry as text on paper 7.4:1; on dark use #EE8FA6.

## In code

Every colour is a CSS custom property in `tokens/tokens.css`, switching with light and dark mode:
`var(--sournd-petrol)`, `var(--sournd-surface)`, `var(--sournd-text)`. See [[Using the packages]].
