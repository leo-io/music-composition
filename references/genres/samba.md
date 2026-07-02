# Samba

> **Snapshot note:** Last content review snapshot: 2026-07-02. Use this file for durable composition conventions, but verify current Brazilian pop crossover, sample-based, and platform-specific samba-adjacent trends with active web research. See `../research/web-music-trend-research.md` and `../research/reference-track-digging.md`.

Samba is Brazil's foundational popular rhythm and song tradition, rooted in Afro-Brazilian religious and cultural practice and centered on interlocking percussion, syncopated melody, and communal call-and-response. It is **not** a single rhythm or loop — samba is a family of related sub-traditions (samba de gafieira, samba-canção, samba-enredo, partido alto, pagode) with different tempos, instrumentation, and social functions, and it is the direct ancestor of bossa nova.

This file covers samba specifically; for the broader modern Brazilian pop/funk crossover landscape (MPB, sertanejo, funk carioca), which is outside this skill's current genre scope, see general Brazilian-music research via `../research/web-music-trend-research.md`. For Portuguese-language lyric prosody, see `../fundamentals/prosody-and-language.md`.

## When to consult this file

- The user wants samba, samba-canção, samba de gafieira, partido alto, or pagode writing
- The user wants Brazilian percussion-driven groove and interlocking rhythmic parts
- The user asks for bossa nova and wants to understand its samba roots, or wants to move between the two
- The user wants Portuguese-language lyric or vocal phrasing in a samba context

## Core idea

Samba's identity lives in the **interlocking percussion ensemble**, not in the chord progression. A samba groove is built from several distinct, repeating rhythmic parts that lock together — no single instrument states "the beat" alone. Composition and arrangement decisions should start from the percussion architecture, then layer harmony and melody on top.

## Rhythm and percussion (batucada)

The core percussion ensemble (bateria) in traditional samba, and its composition-facing roles:

| Instrument | Role |
|---|---|
| Surdo (low, mid, high drums) | The rhythmic foundation — low surdo marks beat 2 (the "heartbeat"), mid and high surdos interlock around it |
| Caixa (snare) | Dense, continuous 16th-note pattern that drives the energy |
| Tamborim | Sharp, syncopated accent pattern, often the most recognizable rhythmic hook |
| Pandeiro | Versatile hand percussion, common in smaller/acoustic samba settings (samba de gafieira, pagode) |
| Cavaquinho | Small four-string guitar; plays syncopated rhythmic chord stabs that double as a percussion voice |
| Agogô, reco-reco, cuíca | Color and texture instruments — the cuíca's friction-drum "talking" sound is a signature samba timbre |

**Composition-facing shorthand**:

```text
Feel: syncopated 2/4, strong emphasis on the "and" of beats, surdo anchors the pulse
Core job: each part is simple alone; the interlock is the groove
```

Writing priorities:
- Build the groove from multiple simple interlocking parts rather than one busy pattern.
- Give the cavaquinho (or guitar, in less traditional settings) a syncopated rhythmic-chord role, not a strummed pad.
- Leave rhythmic space for a tamborim-like accent hook — it often becomes the most memorable rhythmic element.
- Avoid using one generic "shaker loop" to represent samba; the genre's identity is the interlock of distinct parts.

## Sub-traditions

- **Samba de gafieira**: instrumental, ballroom-dance samba with jazz-influenced harmony and horn arrangements; closer to swing/jazz voicings than street samba.
- **Samba-canção**: slower, lyrical, romantic samba song form — the direct precursor to bossa nova's harmonic sophistication.
- **Samba-enredo**: the driving, large-ensemble samba written for Carnival parade competitions (samba schools); fast tempo, massive bateria, singable unison melody built to be shouted by thousands.
- **Partido alto**: syncopated, improvisatory call-and-response samba, often centered on a repeating rhythmic-harmonic vamp under improvised sung verses.
- **Pagode**: intimate, small-ensemble samba (cavaquinho, pandeiro, tantã, banjo) developed for backyard/informal gatherings; conversational lyrics, communal chorus.

**Artists**: Cartola, Clara Nunes, Beth Carvalho, Zeca Pagodinho, Paulinho da Viola, Martinho da Vila, Elza Soares, Alcione.

## Harmony

Harmony ranges from simple diatonic loops (samba-enredo, pagode) to sophisticated jazz-descended color (samba de gafieira, samba-canção — the direct root of bossa nova harmony).

Simple samba/pagode loop:

```text
| I | V/vi | vi | V |
| IV | I/3 | ii V | I |
```

More harmonically developed (samba de gafieira / samba-canção):

```text
Key: C
| Cmaj7 | Bm7♭5 E7♭9 | Am7 | Gm7 C7 |
| Fmaj7 | Fm6 | Em7 A7 | Dm7 G7 |
```

Chromatic bass descents, secondary dominants, and borrowed iv/♭VI chords give samba-canção its bittersweet, lyrical quality — this is the same harmonic language bossa nova would later refine and slow down.

## Melody and vocals

- Melodies tend to sit rhythmically against the syncopated groove rather than doubling it — the vocal phrase often starts or lands on an off-beat.
- Call-and-response is central, especially in partido alto and samba-enredo (a lead voice states, the group answers).
- Portuguese prosody matters: place important words on strong syncopated accents, and let open vowels carry sustained notes. See `../fundamentals/prosody-and-language.md`.
- Samba-enredo melodies are written to be sung in unison by a large crowd — keep range and rhythm simple and immediately learnable.

## Form

Common samba forms:

```text
Intro (percussion establishes groove) → Verse → Refrain/chorus (often the most repeated, chantable section) → Verse → Refrain → Extended percussion break → Refrain out
```

Partido-alto and pagode often use a call-and-response vamp form: a repeating harmonic/rhythmic cell under which verses are improvised or exchanged between singers, punctuated by a fixed chorus.

## Arrangement

- **Percussion-forward mix**: the bateria (or a scaled-down pandeiro/tamborim/surdo combination) should read clearly even under harmony and vocals.
- **Cavaquinho or guitar**: syncopated chordal rhythm function, doubling as a percussion voice, not a sustained harmonic pad.
- **Bass**: often syncopated and melodically active, working with (not just under) the surdo pattern.
- **Horns** (samba de gafieira): jazz-descended section writing — punchy figures answering the melody, similar in spirit to soul horn writing (see `soul.md`) but with samba's own syncopation.

## Common pitfalls when advising

- **Don't reduce samba to a single shaker or clave loop.** The genre's identity is the interlock of multiple distinct percussion parts (surdo, caixa, tamborim, pandeiro); a single loop erases what makes it samba.
- **Don't collapse all samba sub-traditions into one sound.** Samba-enredo is a massive-ensemble Carnival form; pagode is intimate and conversational; samba de gafieira is jazz-harmonized ballroom music. Ask which frame the user means.
- **Don't confuse samba with bossa nova.** Bossa nova is samba's harmonically sophisticated, rhythmically softened descendant meant for intimate listening, not a synonym for samba itself.
- **Don't confuse this with funk carioca ("Brazilian funk").** That is a separate, largely electronic, MC-driven tradition with its own history and conventions, outside this file's scope.
- **Don't use caricature percussion.** Name the specific instrument and its rhythmic function rather than a generic "Latin percussion" gesture.
- **Don't treat Portuguese lyric writing like Spanish-language Latin pop.** Stress and vowel placement conventions differ; work from `../fundamentals/prosody-and-language.md` or with a native speaker for real lyrics.

## Quick decision matrix

| Want | Try |
|---|---|
| Traditional street/percussion samba | Full interlocking bateria (surdo/caixa/tamborim), call-and-response chorus, simple diatonic loop |
| Massive Carnival energy | Samba-enredo: fast tempo, huge ensemble, singable unison melody built for crowd participation |
| Intimate, conversational | Pagode: cavaquinho, pandeiro, tantã, small ensemble, communal but low-key chorus |
| Jazz-harmonized, instrumental | Samba de gafieira: horn section, extended jazz chords, ballroom-dance tempo |
| Lyrical, romantic, slower | Samba-canção: sophisticated harmony, chromatic bass motion, intimate vocal delivery |
| Improvisatory call-and-response | Partido alto: repeating vamp, improvised verses, fixed chorus answer |

## Cross-references

- Portuguese prosody → `../fundamentals/prosody-and-language.md`
- Jazz-descended extended harmony → `jazz-styles.md`, `../harmony/jazz-harmony.md`, `../harmony/reharmonization.md`
- Horn section writing (samba de gafieira) → `soul.md`, `../instrument-idiom/brass.md`
- Guitar/cavaquinho rhythmic function → `../instrument-idiom/guitar.md`
- Bass idiom → `../instrument-idiom/bass.md`
- Drums/percussion idiom → `../instrument-idiom/drums-percussion.md`
- Groove and interlocking rhythm → `../rhythm-groove/groove-and-feel.md`, `../rhythm-groove/rhythmic-devices.md`
- Current Brazilian pop/crossover research → `../research/web-music-trend-research.md`, `../research/reference-track-digging.md`
