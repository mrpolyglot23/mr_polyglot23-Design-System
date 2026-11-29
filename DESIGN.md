---
name: Mr. Polyglot
handle: "@mr_polyglot23"
owner: Sumeru Paul
version: 4.0
updated: 2026-11-29
signature: Interpreter Channel
tagline: "Speak first. Study second."
replaces: "v3.0 (cream editorial look) — kept as DESIGN-v3.0-cream.md"

colors:
  booth:       "#0F0D0A"   # ground (top of frame #17130E → bottom #0B0907)
  console:     "#1D1913"   # channel key, idle
  console-hi:  "#2A241C"   # key top edge / raised surfaces
  gold:        "#D4AF6A"   # the live key, one underline, the feed tag — jewellery, never wallpaper
  cream:       "#F6F0E4"   # the spoken phrase, names
  sand:        "#E2D7C3"   # translation, handle, secondary text
  muted:       "#BDB2A0"   # idle key numbers (AA on console)
  on-air:      "#D2413A"   # the single red lamp
  paper-theme: { ground: "#F6F0E4", live: "#8A3B2E", phrase: "#14110D", feed: "#3F382F" }   # LinkedIn & documents only

typography:
  display: { family: "Bodoni Moda", weights: [600, 800], italic: 500 }   # the phrase, names, the promise
  text:    { family: "Hanken Grotesk", weights: [400, 500, 600] }          # interpreter feed, handle, sentences
  mono:    { family: "JetBrains Mono", weights: [500, 700] }               # channel numbers ONLY (01 ENG, CH 02 · FRA)
  scale_1080: { phrase: "up to 180, auto-fit to one line within 868 px", name: 124, promise: 104, feed: 72, sentence: 48, label: 39, channel: 33 }

motion:
  ease: "cubic-bezier(0.16, 1, 0.3, 1)"
  signature: "the channel switch"

logo:
  rule: "Never recoloured, redrawn or reshaped. Original bronze + white PNG, soft drop shadow only; light sweeps are masked to the logo's own shape."
---

# Mr. Polyglot — DESIGN.md v4.0 · Interpreter Channel

**One voice. Every channel.** Mr. Polyglot is Sumeru Paul speaking live with native speakers and switching languages. The brand looks like an interpretation booth at night: a gold key lights the language being spoken, the phrase lands big, then the English channel answers.

## 1. Signature — the channel rail
- Four keys, always in this order: `01 ENG · 02 FRA · 03 ESP · 04 DEU` (future: `05 ITA · 06 RU · 07 AR · 08 ZH`).
- Idle key: console gradient, number in mono (muted), code in Hanken Grotesk 600 (sand).
- Live key: fills gold, text turns booth-black, lifts 6 px with a soft offset shadow, one light sweep.
- **The switch:** source key and live key are lit together for one beat (~150 ms), then only the live key holds. A soft console click marks it.

## 2. Components
| Component | Spec |
|---|---|
| ON AIR lamp | Steady red dot + `ON AIR` (mono 700, tracking .14em). Never pulses. Top-right, ending at x 940. |
| Identity | Logo (102 px at 1080) + `mr_polyglot23 · N° 002` in sand. Top-left. |
| Live line | 5-bar gold voice meter + "Live on channel 3 · Español" (Hanken 500, gold). |
| Spoken phrase | Bodoni Moda 800, cream, never all-caps; keyword in Bodoni italic 500 gold with a 9 px gold underline. |
| Interpreter feed | Gold hairline draws first, then `CH 01 · ENG` (mono, gold) + translation (Hanken 400, sand) revealed left → right. |
| Your turn | "Your turn — *say it out loud.*" Hanken 500; the second half in gold. |
| Voice ribbons | Thin sine ribbons (one gold, others sand at low opacity) that swell while a voice is speaking. Decoration only, below the text. |
| Lower third (Reels) | Booth-black panel at 86% with blur, `CH 02 · FRA` gold chip, phrase in Bodoni, feed line below. |

## 3. Colour rules
- Booth black does 70%+ of every frame. Gold is jewellery: the live key, one underline, the feed tag, the meter — never backgrounds or long text.
- One red element only: the ON AIR lamp.
- No spotlight halos, no glowing edges, no gradient text, no neon.
- Paper theme (LinkedIn, documents): same layout, cream ground, the live colour becomes oxblood `#8A3B2E` (gold fails contrast on paper).

## 4. Type rules
- The phrase is the hero: one line when possible, never in capitals (assertive yet polite).
- Max three sizes per frame. Mono only for channel numbers and tags — never as decoration.
- Diacritics and punctuation per language: « guillemets » with narrow no-break spaces in French, ¿¡ in Spanish.

## 5. Motion (After-Effects feel, brand palette only)
- Cinematic push-in on the whole frame (scale 1.00 → 1.05).
- Letters ride in on a wave: rise 90 px, rotate 8°, blur 14 px → sharp, staggered.
- One light sweep across the live key, the underline and the logo (masked to its shape).
- The English feed opens only after the phrase has been spoken.
- Word of the Day (ms): switch 300 · phrase 420 (voice 500) · underline 950 · English feed 1400 (voice) · "Your turn" 3450 · out-fade last 320.
- Intro (ms): waves sweep in 0 · keys click 180/320/460/600 · logo sweep 520 · "Mr. Polyglot" 560 (voice) · "*Speak* first." 2200 · underline 2450 · "Study second." 3450.

## 6. Sound
- Original kit made in code (`scripts/make-sounds.mjs`): warm pad, felt bells per element, air swish, pen swipe on underlines, console key clicks.
- Voices: ElevenLabs clones (English, Español, Français). Phrase in its language first, then the English translation. Voices ≈ −13 dB speech; music ducks ~12 dB under voices.

## 7. Platforms & safe zones
9:16 1080×1920 — all text and the channel rail within **x 72–940, y 220–1500** (the right edge is reserved for TikTok / Reels / Shorts like-comment-share buttons). The phrase auto-sizes to stay on one line inside that width. Decorative voice ribbons may run full-bleed below y 1500. Reels / TikTok / Shorts / YouTube / 𝕏 use the booth theme; LinkedIn uses paper.

## 8. Files
- Remotion templates: `D:\Mr.Polyglot\mr_polyglot23 Remotion Templates\mr-polyglot-templates` (`src/brand.ts` holds these tokens).
- Prototype & brand board: `D:\Mr.Polyglot\mr_polyglot23 Brand Board\signature.html`.
- Previous system: `DESIGN-v3.0-cream.md` and `..\Remotion Templates\Backup - Cream look (2026-11-29)`.
