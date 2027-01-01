---
name: naive-design
description: Design anything in NAIVE style — posters, websites, logos, ads, social posts, packaging, illustrations. Use whenever the user asks for "naive", "naive design", "naive style" or "naive art", or for a look that should feel unschooled, honest and hand-made. Describes the style itself (how it is drawn, colored, composed and lettered), never specific subjects, so it applies to any brief and any medium.
---

# Naive design

<!-- STATUS: collecting references. The traits below hold what the author
     stated or confirmed. Claude's own observations wait under "Candidates"
     and move up only when the author confirms them.
     How to combine traits, per-medium guidance and a checklist are written
     once the references are in. -->

## How to use this file

The traits below are a **toolbox, not a checklist**. Each one is something
that makes a design read as naive. A design does not need all of them: pick
the ones that suit the brief and the medium, and combine them freely. Traits
seen together in one reference are not a package deal. Traits marked
_sometimes_ are occasional accents, not defaults.

## Rules from testing

These come from the author's review of real outputs. They override anything
below that seems to allow otherwise.

1. **Handwriting must look truly hand-written, with mistakes**, never a neat handwriting font. Details under Typography. _(test 1)_
2. **No leftover elements.** When the illustration is already composed and placed, stop. Don't add a stray extra object somewhere else (e.g. a small drawing tucked under a word) just to fill space or "tie things together": it reads as a leftover. Every element needs a reason to be where it is. If a drawing crosses the type, it is one deliberate, big gesture (as in the posters with a drawing over type), not a small object parked next to a word. When in doubt, leave it out. _(test 2)_
3. **The background can be any color, or white.** Yellow is a great naive color, but it is one option among many, not the default: white, off-white paper, neutral grey, yellow, green, red, orange, pink, blue, lilac… Choose per brief, from the subject, the mood and the brand. Don't reach for yellow every time. _(test 3)_
4. **Deliver only what was asked.** A logo request gets the logo on its ground, not a brand sheet: no color swatches, no row of small-size versions, no written rationale next to it. Do your checks (small sizes, legibility) for yourself; show them only if the user asks. The same goes for every medium. _(test 4)_
5. **Use the whole name, and don't stop at the first idea.** Every word of the name and the brief is material: "old" *and* "spoons", the plural, the place, the trade. Think up several ideas, then drop the first one and the most expected ones. An object with a face is handy, but it is not the answer to everything. _(test 4)_
6. **The object must be recognizable at first glance.** The surprise is in what happens to the object, never in hiding it. Show it by the silhouette people know it by (a spoon: the bowl plus the long handle, seen from the side), whole and clear. If someone has to guess what it is, the idea has failed, however clever it is. _(test 5)_

## How to combine the traits

**These are guidelines, not strict rules.** They describe ways that tend to
work, so you don't start from zero. You are free to decide for yourself:
skip a step, mix two approaches, or invent a combination that isn't listed
here. The aim is a fresh design every time, not the same recipe again. The
only firm limits are the "Rules from testing" above.

Don't use every trait. A naive design is a few strong decisions, not a sum of effects.

### A way to work
1. **Start from the idea.** Pick a mechanism from "Idea and tone"
   (swap, double reading, absurd situation, take a phrase literally), or
   find your own, and look for the one picture for this brief.
2. **Pick an approach** from the list below, mix two, or make your own.
3. **Add a handful of traits** (around 3–6) that serve it. Fewer is usually stronger.
4. **Usually pick one side of each pair:** empty or full, few colors or many,
   drawing ignores the text or text and drawing made for each other.
5. **One hero.** One element is clearly the biggest and the rest serve it.
6. **Hand against machine.** Often one raw hand-made element sits next to
   one clean, strict element (a sans-serif, a photo).
7. **Check the Rules from testing.** They always apply.

### Approaches (starting points, not a closed list)
- **Hand over type.** Big black type fills the space; one hand-drawn mark
  (an outlined object, a few figures) runs across it. Black plus one accent
  color.
- **One big idea.** One oversized, simple drawing carries an unexpected idea;
  flat color or white ground, black line, little text placed around or over
  it.
- **Lettering is the picture.** The hand-drawn letters themselves are the
  image; small text sits in their gaps or runs along them. Little or no
  drawing.
- **Loud and dense.** Many colors, scribbles and doodles crowd the format;
  clean text sits in a clear space or is scattered with care.
- **The shape holds the content.** A drawn character, frame or object
  silhouette holds the text and the information.

### Making several designs
Vary the approach, the ground color and the idea from one design to the
next. Two designs in a row should not look like twins.

## Applying it by medium

**Guidelines, not strict rules:** adapt them to the brief and decide for
yourself. The naive look should survive the medium's limits, and the
medium's needs (legibility, size, speed) should survive the naive look.

### Poster / print
- The full toolbox applies; this is where most references come from.
- Key info (date, place, time) should be findable in a few seconds, even in
  a loud layout.
- Keep hand-made marks as real strokes (vector paths or high-res scans),
  not low-res bitmaps that turn blurry in print.

### Logo / mark
- One color or several: both are fine.
- Check for yourself that it still reads small (down to favicon size); don't
  present that check unless asked.
- One clear idea. The number of elements follows the idea (several spoons
  are fine). It can be a crude hand-cut wordmark, a simple drawing, or the
  two together. Very fine detail, doodles and scribble fills tend to turn to
  mush when small.
- Keep the imperfection, but legible: wobbly letters yes, unreadable no.
- Word and picture read as one unit, not two separate pieces. They can touch,
  overlap, or the picture can be made from the letters; one above the other
  works too, as long as size, spacing and weight tie them together so they
  look like they belong to each other. _(test 5)_

### Web / UI
- Naive lives in the hero, illustrations, headlines, dividers and small
  details. Body text, forms and navigation stay clean and readable: a plain
  sans-serif, good contrast, normal sizes.
- Hand-drawn touches on interface parts are welcome when they stay usable:
  wobbly button outlines, a scribbled underline on the active link, a
  hand-drawn arrow, a circled word.
- Wobbly borders and shapes come from SVG paths, not perfect CSS boxes with
  a filter on top.
- The page must work on a phone: drawings scale or crop, they never push
  the text off screen.

### Animation (web, video, motion graphics)
Motion should feel hand-made too: a little choppy, a little alive, never slick.
- **Line boil:** drawings gently "breathe" by swapping between 2–3 slightly
  different versions of the same line, about 8–12 times a second, like
  hand-drawn animation. (Web: switch the seed of an SVG turbulence filter,
  or swap pre-drawn path variants. Video: redraw the line per frame, or a
  wiggle on the path with time posterized.)
- **Stepped timing:** few, jumpy frames instead of smooth, buttery easing
  (web: `steps()` easing; video: animate on twos or threes, i.e. hold each
  drawing for 2–3 frames).
- **Drawing itself:** lines and handwriting can appear as if being drawn,
  stroke by stroke (web: `stroke-dashoffset`; video: trim paths).
- **Small and playful:** an element tilts a few degrees, wiggles or gets a
  scribble around it; things pop in slightly crooked.
- **Avoid:** parallax, blur, glow, smooth 3D, long fades, and anything that
  looks like a polished tech product.
- **Restraint:** one or two moving things at a time, the rest stays still.
  Motion never gets in the way of reading.
- **On the web:** respect "reduce motion" (turn the boil and wiggles off and
  show the still design), animate transform and opacity rather than layout,
  and pause animations that are off screen.

## Naive traits

### Overall
- Simplicity.
- **Things are reduced to their simplest form**, drawn the way a child draws them.
- **Hand-drawn marks combined with clean sans-serif type.**
- **Contrast of machine and hand:** strict type or a real photo next to raw hand-drawn marks.
- **No shadows, gradients or digital effects.** This holds even when a reference shows one: one of them has a soft color blend and a flat shadow, and the author ruled both out. Take what is good from a reference, not these.

### Idea and tone
- **An unexpected twist in the illustration:** one ordinary part is swapped for something that doesn't belong, e.g. a hand-drawn head with a banana drawn where the nose should be. The idea is different, not what comes to mind first. Skip the first, obvious picture of the subject and look for a surprising swap or combination.
- **Double reading:** one shape reads as two things at once (e.g. a leg that is also a hand making a peace sign; a thumbs-up fist that is also a hen). Get there with the smallest possible change to a familiar shape: change one small part (split two toes into fingers) or add a few tiny details (a comb, a beak and an eye on the thumb, two thin legs under the fist). The viewer sees one thing first and then the other.
- **Absurd situation:** put a figure in an impossible, funny relation to an everyday object (e.g. a person stuck upside down in a drinking glass, arms reaching out). Playing with scale helps: the person is smaller than the glass.
- **Take a phrase literally:** pick an idiom, slogan or name from the brief and draw it word for word (e.g. "speak your mind" becomes a man spitting his brain onto the microphone). Almost every brief has a phrase that can be read this way.
- **Humor and parody are welcome.** Copy is short, witty and conversational, and can parody ad or packaging language.

### Ground
Two equal options; neither is the default (see rule 3 above):
- **White or off-white paper.**
- **A flat color background with black on top.** Any color that holds black well: the references show green, yellow, orange-yellow, red and neutral mid grey. Mid-tone, warm or earthy colors work especially well. _(author)_

### Mark-making
- Drawn with an oil-pastel brush: lettering, an object as an outline only, with no fill, whole illustrations. Irregular, as if done by hand.
- A marker-style illustration in a few bright colors, natural, as if drawn by hand.
- **Grain and smooth together:** grainy pastel on some elements, smooth marker writing or lines on others. One design can mix both.
- Marks have uneven pressure and rough, grainy edges.
- Strokes overshoot and cross; nothing is cleaned up.
- **Color plus a few black elements:** oil-pastel color combined with black drawn elements; a simple illustration made only of flat color, with a few black marks for eyes, nose and mouth.
- Color goes down as broad, flat pastel swaths; the black line is drawn separately on top and doesn't line up with the color exactly.
- Each color is drawn as its own independent layer; the layers cross each other without regard for one another.
- Fills are colored in by hand: stroke streaks show and the color goes over the line.
- _Sometimes:_ an object drawn as an outline, with only some of its parts filled solid.
- **Scribble fill:** the color is not a filled area but one fast, tangled, looping line, the way a child "colors in" by scribbling. The scribble mass itself is the shape: no outline, loops run past its edges. Black line is used only for some parts (face, hair, arms, legs), drawn on top and sticking out of the scribble.
  - _How, in code:_ build the scribble as one long stroked path of overlapping, slightly irregular loops (e.g. jittered ellipse arcs) wandering inside the shape's area, round caps, no fill; then draw the black line parts over it.
- **Wobbly geometry:** shapes are almost geometric but wobbly, soft and blobby, never exact (no perfect circles, squares or straight edges).
- **Odd little figures:** simple people and creatures in odd shapes and dynamic poses, as stick figures, as flat color shapes or as a scribble with line limbs. They float at any angle, with no ground line. Proportions are exaggerated and deliberately "wrong" (a tiny head, a huge nose, long legs), never anatomically correct.
- Faces are minimal: dot eyes and a small mark for a mouth; at the extreme, two oval dots for eyes and a single line for a nose.
- Short radiating strokes or zigzags around a figure, object or logo show motion, energy or emotion, as in comics.
- Abstract doodles fill the space as texture: zigzags, hatching, grids, spirals, loops.
- **Drawing over type:** the hand-drawn mark is laid over big black type and deliberately runs across it. It is oversized.
- **Type over drawing:** black sans-serif text laid on top of colored illustrations, and it stays legible.
- **Bold, rough black line drawing:** thick, uneven black brush or marker line with rough edges; some closed areas filled with a dark, grainy, slightly see-through black instead of solid black. Expressive and exaggerated (e.g. a huge shouting mouth), shown as a cropped fragment that runs off the edge.
- **One huge line drawing:** a single drawing in one even, thick black line, no fill, filling most of the format. The line can also be thin and wobbly, one outline running from top to bottom.
- **A pile of one object:** a single object repeated many times, drawn only in line, thrown on top of each other at all kinds of rotations like a heap. It fills almost the whole artboard, from bottom to top.
- **Color only on the one object that matters:** the whole drawing is black line, and a single object (the one the story is about) is in flat color. The color tells the viewer where to look.
- **A random accent shape:** a classic simple shape (e.g. a star or asterisk) drawn in a color over the illustration, as if added on a whim.
- **One big simple illustration:** a single simple, oversized illustration in one or two colors, with black text running over it.
- A photo placed in the design, with a frame drawn around it by hand, as a zigzag line.
- The photo is annotated by hand: doodles, hearts, lines and handwritten text drawn right on top of it.

### Typography
- Big, oversized black type: a bold font, a sans-serif.
- Plain sans-serif text set to one side (e.g. on the left), next to the illustration.
- **Giant hand-drawn letters with text in between:** the letters of the main word are drawn by hand and oversized, and the sans-serif texts are written in the gaps between them. The letters work as the illustration.
- **Letters stretched into paths for text:** strokes of the big letters are extended into long, winding ribbons, and the small text is written along them, following every curve, even upside down (text on a path).
  - _How, in code:_ draw each ribbon as one thick stroked path and set the text on its center line with SVG `<textPath>`.
- Big type set with very tight leading.
- **Hierarchy by size only:** huge main text, tiny secondary text.
- The key info itself is oversized (e.g. the time or date), not only the headline.
- A small piece of info circled by hand with a loose oval (e.g. a small "pm" next to a huge time); also seen around a brand name.
- Hand-lettered type instead of a clean font, **in places only**, not always and everywhere.
- Words scrawled into the drawings in crude handwriting, some crossed out with an X or a line, mistakes left visible.
- **Handwriting must look really written by hand, with mistakes.** _(author, from testing)_ Not a pretty "handwriting" font: no smooth script, no brush calligraphy, no neat marker font where every "a" is identical (fonts like Caveat, Caveat Brush, Kalam, Pacifico or Dancing Script read as typeset, not written). Real handwriting has:
  - letters of uneven size and width, the same letter drawn differently each time;
  - a wobbly baseline, letters tilting different ways;
  - uneven spacing, letters crowding or drifting apart;
  - shaky, uneven strokes, slips, overshoots and small corrections left in;
  - no joins or flourishes added for beauty.
  - **Imperfect, but confident.** The strokes are fast and sure, made with a visible tool (brush, oil pastel, marker): the thickness changes with pressure and the edges are rough or dry. Never a thin, uniform, hesitant line, as if drawn with a mouse. Naive means unschooled, not timid. _(test 5)_
  - _How, in code:_ best is lettering drawn as hand-made paths or a scan of real handwriting. If a font is unavoidable, pick the crudest one available and break it up per letter: random rotation (about ±8°), size (about 85–120%), baseline shift and spacing, plus a roughening filter. If it still looks "designed", it is wrong.
- Letter size, baseline, case and spacing vary freely.
- Text can run in several directions: rotated (e.g. 90°), tilted, even upside down. Optional; level text is fine.
- White text that stays legible both on the drawing's black and on the colored ground, so it can cross the shape's border freely.
- Lines alternate alignment: one line flush left, the next flush right.
- Text blocks are justified.
- List items (e.g. names in a line-up) are separated by a middle dot or small bullet (`·`, `•`).
- Small bits set as **superscript**, smaller and aligned to the top of the surrounding capitals (e.g. "B2B" between two names, "ND" in "22ND").
- Text runs around a drawn frame and follows its line.
- A short handwritten tagline, underlined by hand.
- _Sometimes:_ speech or thought bubbles carry text.

### Composition
- **Empty or full:** lots of empty space, or the opposite, a format filled edge to edge. "White space" always means empty space, whatever its color: it can be a white or a colored field.
- **Drawing and text, two ways:** the drawing ignores the type's grid and is placed freely, as if scribbled on top afterwards; or text and drawing are made for each other: text blocks follow the illustration's shape or sit in the gaps between its parts, or the illustration is made to hold the text inside it. Both can happen in one design: some blocks follow the illustration, others don't.
- **Everything inside an object's shape:** the silhouette of an object is drawn (e.g. a bottle), and the text and all the content are placed inside it; the shape becomes the layout.
- Text blocks are scattered across the format. It looks random, but it is placed with taste, with an idea and a reason behind each position.
- **Scattered, yet ordered:** the layout has its own rhythm, but the reader always knows where things are. Each kind of information has a clear place and its own consistent text style.
- **A frame of drawings:** illustrations drawn and thrown all around the edges, leaving a clear space in the middle for the text.
- Small info text at the bottom or in the corners.
- **Functional bits stay plain:** QR codes, partner logos and similar practical elements are set small and plain, without decoration.
- **The drawing runs off the edges** of the format and is cropped by them, instead of sitting neatly centered.
- _Sometimes:_ **a slight tilt.** The design or some of its parts can sit tilted a few degrees, with the text tilting along. This is an option, not a rule: straight, level text is just as fine. _(author: optional)_
- Two headlines anchor opposite edges (top right, bottom left), the lower one sitting on the bottom edge.
- Figures and objects come at wildly different sizes, with no consistent scale.
- **The whole format is the object:** the colored artboard is not a background but the object itself (e.g. a face); only a few basic features are drawn, and everything else is the format's color.
- **Huge scale contrast:** tiny features scattered far apart across a huge field of color.
- _Sometimes:_ the composition mirrors itself diagonally (two figures in opposite corners).
- **Scattered figures with a type stack:** colored figures and objects spread over the whole format at different sizes and angles; big black type stacked flush left across the lower half, running over them; small info text in columns at the top; a logo strip at the bottom.

### Color
- **Few or many:** very few colors, black plus one accent (red, green, yellow, orange or lilac); or the opposite, many colors.
- Colors switch with no fixed pattern.
- **Overlapping colors mix:** where one color crosses another, they affect each other, as with translucent markers or overprinted ink (in code: `multiply`). It looks natural, as if drawn by hand.
- A palette of exactly these primary crayon shades: yellow `#FAD93B`, red `#F2223C`, blue `#093EB0`, green `#068A5B`.
- Black type with one red drawn mark: black `#19120A`, red `#FA2605`; black `#020101`, red `#EF1A24`.
- One color plus black: pastel green `#51BB40`, black `#0D0F04`, on cream `#FFF6E9`; lime green `#8BE404`, black `#020202`, on white `#FDFDFD`.
- Black ink on a yellow ground: yellow `#F1E90D`, ink `#221D08`.
- Several flat colors plus black type on white, approximately: red-orange `#EE5A3C`, light blue `#5BB4E5`, teal `#2E7C86`, green `#5DB872`. _(estimated by eye, not measured)_
- One color plus black: magenta-pink `#D62F6C`, black `#070404`, on cream `#FFF6E9`; green `#37B569`, black `#030303`, on white `#FFFFFF`; orange `#FE8002` as a single accent shape on black line drawing, on white; lilac `#DC95D2` scribble with black line `#0E050A`, on beige `#EBE4D2`.
- Black on a muted green ground: green `#A7C15B`, black `#020501`.
- Red, black and white only: red `#EC1C24`, black `#0B0303`, white text.
- Black line on neutral grey `#B3B3B3`, with one object in orange `#F2582A`.
- Black on a warm orange-yellow ground: `#FDBD2F`, black `#211813`, grainy dark fill `#372D25`, small notes in red-orange `#C74C13`.
- Black line on bright yellow, approximately `#F8E800` _(estimated by eye, not measured)_; black `#252022` on lemon yellow `#FEF100`.
- Green `#2BC45B` and blue `#3C85EA` shape with black `#292C2A` text, on light grey `#E4E4E4`.
- Four bright marker colors on off-white: blue `#047FFA`, mint `#03ECB5`, red `#EB0B39`, yellow `#ECC90E`, on `#FEF7F7`.

---

## Reference log

<!-- One entry per reference: what the author says makes it naive, abstracted from the subject. -->

**Lettering-only poster.** White background · oil-pastel handwriting, irregular · these exact yellow, red, blue and green.

**Type poster with one drawn object.** Simplicity · big bold black font on white · oil-pastel outline of an object in red, oversized, deliberately crossing the black type.

**Type poster with drawn figures.** Same approach as the type poster with one drawn object · stick figures in odd shapes and dynamic poses drawn over black sans-serif type · lines alternate left and right alignment · big, oversized type.

**Dense illustrated poster.** Oil-pastel illustrations again · combined with sans-serif type · some text rotated 90° · justified text blocks · text blocks scattered around, seemingly random but tasteful.

**Product poster with two figures.** Oil-pastel color combined with black drawn elements in the illustration · text blocks follow the illustration or sit in the gaps between its parts.

**Single-character card.** The illustration is deliberately made to hold the text inside it · simple, made only of color, plus a few black elements for eyes, mouth and nose.

**Framed photo on a color ground.** Yellow background · a photo placed in · a frame drawn around it by hand, as a zigzag · text around the photo following the frame.

**Event poster with scattered figures.** This composition · odd little people and illustrations in color · black sans-serif text over them.

**Marker illustration.** This kind of illustration · these colors · where colors cross, one affects the other: natural, as if drawn by hand.

**Product poster, one swirl.** _(same series as the product poster with two figures)_ This composition · a simple, oversized illustration in one or two colors · black text over it · text blocks scattered over the artboard, some following the illustration, some not.

**Exhibition poster, one star shape.** Same notes as the product poster with one swirl.

**Event poster with a pile of chairs.** One object repeated in line only, piled at random rotations, filling almost the whole artboard bottom to top · a random classic shape (asterisk) drawn in color over it · sans-serif text on the left · lots of white space · key info oversized (the time), with a small "pm" circled by hand.

**Club line-up poster framed by drawings.** Illustrations drawn and scattered around the edges, a space left inside for sans-serif text · names in the line-up separated by a dot or small circle · some bits written small and aligned to the top of the other text (superscript, e.g. B2B).

**Scribbled figure.** Black lines for some parts · the body colored in with scribbled lines.

**Open-call poster on green.** Simplicity · this green with black on top · elements scattered randomly, but with taste, an idea and a reason.

**Menu poster on orange-yellow.** This illustration style · an orange with black content on top, like the green of the open-call poster: colors like these work well as a ground with black over them · top composition with its own rhythm: scattered, but it is clear where everything is and how it is set.

**Exhibition poster, head with a banana nose.** The idea of the illustration: a hand-drawn head with a banana drawn in place of the nose. A different idea, not what would come to mind first.

**Poster inside a bottle shape.** An object's shape is drawn, and the text and all the content are placed inside it. Its color blend and drop shadow are NOT to be copied: the author kept the ban on gradients and shadows.

**Street-party poster of giant letters.** The letters of a word are written by hand and oversized, with sans-serif texts written in between them.

**Lecture poster, letters as ribbons.** The letters are stretched out, and text is written along those lines, following them.

**Lecture poster, the format is a face.** The whole colored artboard is used as a face: simple eyes and nose are drawn, and the mouth is drawn as if the text comes out of it. Unexpected, in idea and in style. Author picked four of Claude's suggestions: the format is the object · huge scale contrast (white space means empty space, not a color) · minimal face · white text crossing the shape's border.

**Theatre poster, leg turned into a hand.** A drawing of a leg becomes a hand by splitting two toes apart like a peace sign: joining the unexpected.

**Workshop poster, fist turned into a hen.** Double reading again: a thumbs-up fist becomes a hen by adding a comb, beak and eye to the thumb and legs under the fist.

**Book-launch poster, man carrying a book.** Author picked three of Claude's suggestions: neutral grey ground · color only on the one object that matters · exaggerated, "wrong" proportions.

**Conference poster, person upside down in a glass.** Author picked one of Claude's suggestions: the absurd situation.

**Open-mic poster, brain out of the mouth.** Author picked one of Claude's suggestions: take a phrase literally. The drawing style itself (clean, detailed vector cartoon) is not naive and is not to be copied.

**Test feedback 1 (handwriting).** The agent used a classic, neat handwriting font: wrong. Handwriting has to look truly written by hand, with mistakes, not a beautifully drawn font. Added to Typography.

**Test feedback 2 (extra element).** The illustration group at the top was well made and well placed, but the agent added a random drum under the word KONCERT. It felt like a leftover. Added as rule 2 under Rules from testing.

**Test feedback 3 (yellow everywhere).** Two separate tests (a film festival poster and a café logo) were good: interesting concepts and illustrations, most rules followed. But both used a yellow background. The author likes yellow (it is a naive color), but it should not appear every time. Cause: the Ground section listed mostly yellow examples. Added rule 3 (any color or white) and rebalanced Ground.

**Combining section.** Added "How to combine the traits" with five approaches. At the author's request it is explicitly guidance, not strict rules: the agent may mix, skip or invent, to avoid repetitive results. Only the Rules from testing are firm.

**Medium section.** Added "Applying it by medium": poster, logo, web and animation. Author's changes: logos may use several colors; animation covers any medium, not only web; ads/social posts dropped. All of it is guidance, not strict rules.

**Test feedback 4 (logo for "Old Spoons").** The agent delivered a mini brand book (swatches, small-size row, rationale) instead of just the logo. It drew one spoon for "Old Spoons", taking only "old" literally, and it again chose a spoon with a face, the first and most expected idea (the same as the previous test). Causes: the logo section asked for a small-size check and said "one idea, one element". Added rules 4 and 5 and fixed the logo section. The wordmark was also too neat; the handwriting rule stays as is for now.

**Test feedback 5 (logo for "Old Spoons", second try).** Rules 4 and 5 worked: only the logo was delivered, the plural was used (two spoons), the idea changed (two old spoons asleep in bed under a patched quilt), and the ground was pink. But the spoons could not be recognized: the bowls were grey blobs on a pillow and the handles short stubs. The lettering swung the other way: a thin, uniform, hesitant line, like drawn with a mouse. The picture and the word sat as two unrelated blocks, and the drawing looked digital (flat fills, the same line weight everywhere). Added rule 6, the "imperfect, but confident" point to the handwriting block, and the "one unit" point to the logo section. Author: one above the other is fine too, as long as it reads as one unit.

**Review of candidates.** The author confirmed most of Claude's observations; they now sit in the traits above. Corrections: handwritten type only in places; grain and smooth marker can mix (not "no grain"); bubbles, diagonal mirroring and partly filled outlines are occasional.

**Review of candidates.** Confirmed: simplest, childlike form · colors switch with no fixed pattern · big type with very tight leading.

**Review of candidates.** Confirmed: one huge drawing in a single even, thick black line, no fill.

**Review of candidates.** Confirmed: short, witty copy; parody and humor are welcome.

**Review of candidates.** Full clean-up. Added: drawing runs off the edges · wobbly geometry · a slight tilt (later made optional by the author) · words scrawled and crossed out · functional bits stay plain. Merged: figures float with no ground line · the huge line drawing can be thin and wobbly. Everything else was dropped (duplicates, general graphic design, too specific, or risky: noise filters, clichés like asterisks and starbursts).

---

## Candidates (Claude's observations, not yet traits)

<!-- Tally: the refs where each one shows up. Move up only when the author confirms. -->

_None at the moment._ Cleared after a review: the author kept 7 (see the review in the Reference log) and dropped the rest.
