# art-movements-ux

<p align="center">
  <img src="assets/works/albers.jpg" height="96" alt="Studies for Homage to the Square (installation view, Tate Modern)">
  <img src="assets/works/mondrian.jpg" height="96" alt="Composition C (No. III) with Red, Yellow and Blue">
  <img src="assets/works/lissitzky.jpg" height="96" alt="Beat the Whites with the Red Wedge">
  <img src="assets/works/muller-brockmann.jpg" height="96" alt="Beethoven, Tonhalle Zürich (poster)">
  <img src="assets/works/barragan.jpg" height="96" alt="Casa Gilardi, Mexico City (street facade)">
  <img src="assets/works/hokusai.jpg" height="96" alt="Under the Wave off Kanagawa (The Great Wave)">
  <img src="assets/works/klimt.jpg" height="96" alt="The Kiss">
  <img src="assets/works/agnes-martin.jpg" height="96" alt="Morning">
  <img src="assets/works/riley.jpg" height="96" alt="Movement in Squares">
  <img src="assets/works/scher.jpg" height="96" alt="National Theatre 50th anniversary (poster)">
  <img src="assets/works/haeckel.jpg" height="96" alt="Kunstformen der Natur, Tafel 4: Diatomea">
  <img src="assets/works/eames.jpg" height="96" alt="ESU 421-C (Eames Storage Unit)">
  <img src="assets/works/leonardo.jpg" height="96" alt="The muscles of the shoulder and arm">
  <img src="assets/works/gris.jpg" height="96" alt="Fantômas">
  <img src="assets/works/alhambra.jpg" height="96" alt="Mirador de Lindaraja, entrance jamb: tile dado, inscription bands, carved stucco and muqarnas">
  <img src="assets/works/monet.jpg" height="96" alt="Stacks of Wheat (Sunset, Snow Effect)">
  <img src="assets/works/santelia.jpg" height="96" alt="La Città Nuova. Particolare (apartment building with external lifts, gallery and covered passage on three street levels)">
</p>

**Eighty-five artists, seventeen movements, one design system that looks like none of them.** Plus twenty composers, filmmakers and title designers for anything that moves.

Ask a model for a UI and you get the statistical median: rounded cards on soft shadows, a centered hero, Inter at three weights, one brand blue. This skill replaces that default with a studio method. It reads your product's real design problems, pulls the artworks that already solved them, and distils those solutions into a locked brand book and UI kit. Every screen is then built from that kit, and only from it.

You never get "the Mondrian one". You get Mondrian's *reason* for a move, calibrated by his numbers, rebuilt in your brand's colours and your content's shapes.

## Why it's different

**It carries processes, not looks.** Every artist is written down as an ordered process with parameters ("freeze the geometry so that colour is the only variable"), the perceptual reason it works, when it fails, and the signature traits that must never travel together.

**It's checked against the actual works.** The entries started from museum and scholarly texts, then the key works were downloaded from open-access collections and colour-sampled (k-means in CIELAB). Hundreds of claims were corrected against the pixels. [`CHANGELOG.md`](CHANGELOG.md) records every one.

**It produces one coherent system.** Two failures are banned equally: *pastiche* (the product reads as one artist) and *patchwork* (each screen answers to a different artist). One mood board, one kit, lock rules after that.

**It has a median detector.** Rounded 12–16px cards, glassmorphism, `300ms ease-in-out` on everything, pure `#FFFFFF`: all purged unless a kit rule adopts them with a reason. The library's own habits (cream paper, one vermilion, a rotated label) are purged too.

## How it works

| Stage | What happens | Output |
|---|---|---|
| **1 · Brief** | Case, inventory, the content's own shape, 4–7 recurring design problems ranked, with one crux | Problem list |
| **2 · Mood board** | 5–9 plates, each one artwork that solved one of those problems, plus case plates (your brand, your worst real content) | Board with a thesis and one owner per layer |
| **3 · Kit** | Tokens by role with area budgets, structure, type, motion, interaction, components, voice, Do/Don't. Name, swap, elsewhere and median tests | `kit.css`, `brand-book.html`, frozen as v1.0 |
| **4 · Screens** | Built from the kit only, every decision cited by rule ID, no artist names, token lint and budget check | One HTML file per screen |
| **5 · Guardrails** | WCAG AA, reduced motion, no text on vibrating fields, 44px targets, colour never the only signal | Pass on every screen |

A single-screen request runs a **light path** through the same stages, so the next screen has a kit to obey.

### Exploration mode: ten fused triads

When nobody knows the direction yet, the skill draws **ten random triads** of artists (`scripts/triads.py`, seeded and reproducible), fuses each into one board with a cast of three roles (Skeleton owns structure, Charge owns colour, Behaviour owns motion), renders a specimen of your crux screen per triad, and lays all ten side by side. You pick one, or mix by layer (`T03.S + T07.C`). No hand-picking of artists, no re-rolling for a prettier draw: the awkward combinations are where the non-median ideas live.

### Dynamic content: time-based companions

Asked for a video, an animation or a presentation, the skill makes the still design first, then pairs it with one composer or filmmaker chosen by fit (two at most, from different territories: the long form, the single event, the join between pieces, or the held view and the spoken line). The companion owns timing only, and the work starts from a written score and storyboard. Every frame must hold when frozen, work without sound, and survive reduced motion.

## Use it

Install the folder as a skill:

```bash
cp -r art-movements-ux ~/.claude/skills/
```

Then ask for design work and say you want it art-informed, or name the method:

> Design the home screen of a budgeting app. Use art-movements-ux.

> Run an art-movements-ux exploration for our onboarding flow.

> Turn this quarterly deck into an animated presentation, with a time-based companion.

> What would Barragán do with this checkout? Single-artist study, then back to our kit.

The two helper scripts need Python 3; `measure_palette.py` also needs `pip install -r scripts/requirements.txt` (numpy, Pillow).

| Script | What it does |
|---|---|
| `scripts/triads.py` | Draws triads for Exploration mode. `--seed`, `--level artists\|movements\|mixed`, `--exclude`, `--redraw` |
| `scripts/measure_palette.py` | Clusters a screenshot or artwork into colour roles with area share, L and C, for the budget check |

## Worked example

A mobile bank, end to end: board **"Rail"** → kit → Home → Send money, with the kit's v1.1 change recorded along the way.

> *The month is one rail. What is still open sits above today, what is settled sits below, and the one thing that needs you appears on the rail ahead of you.*

Read [`references/WORKED-EXAMPLE-rail.md`](references/WORKED-EXAMPLE-rail.md), open the built files in [`references/worked-example/`](references/worked-example/), and see two triad fusions (one plain, one hard) in [`references/EXPLORATION-EXAMPLE.md`](references/EXPLORATION-EXAMPLE.md).

## The library: 17 movements, 85 artists

Each image is one work the study examines. Each name links to the full study: key works examined (and which were visually checked), process and measured relations, composition, colour, type, motion, UI translations, what the artist would reject, and sources. One-line summaries live in [`references/library.md`](references/library.md); the problem-to-process index is [`references/principles.md`](references/principles.md).

### 01 · Bauhaus

*Form follows role; shape and colour carry meaning; design as a teachable grammar.*

| Work | Artist | Process |
|:---:|---|---|
| <img src="assets/works/albers.jpg" width="150" alt="Studies for Homage to the Square (installation view, Tate Modern)"> | **[Josef Albers](references/01-bauhaus/albers.md)**<br><sub>*Studies for Homage to the Square (installation view, Tate Modern)*, 1950s–1960s</sub> | Freeze the geometry so that colour is the only variable, then tune each colour by its neighbours until one edge dissolves and another jumps. |
| <img src="assets/works/bayer.jpg" width="150" alt="universal alphabet (proof)"> | **[Herbert Bayer](references/01-bauhaus/bayer.md)**<br><sub>*universal alphabet (proof)*, 1925</sub> | Decide the order in which things must reach the eye, then give each rank a channel of its own (size, the one colour, orientation, attachment) and delete every variant that carries no information. |
| <img src="assets/works/kandinsky.jpg" width="150" alt="Composition VIII"> | **[Wassily Kandinsky](references/01-bauhaus/kandinsky.md)**<br><sub>*Composition VIII*, 1923</sub> | Set opposed forces against each other on a charged, mostly open plane: one heavy pole that holds the field, lighter counter-forces that pull away from it, and every role distinct in several properties at once. |
| <img src="assets/works/klee.jpg" width="150" alt="Ad Parnassum"> | **[Paul Klee](references/01-bauhaus/klee.md)**<br><sub>*Ad Parnassum*, 1932</sub> | Grow the surface in strata from one small module: tile the whole field, step the tone tile by tile toward a core, then let a fine lattice, a single thin line and one odd note travel over it. |
| <img src="assets/works/moholy-nagy.jpg" width="150" alt="Composition A.XX"> | **[László Moholy-Nagy](references/01-bauhaus/moholy-nagy.md)**<br><sub>*Composition A.XX*, 1924</sub> | Treat every surface as a filter of light with a declared state, and let overlap carry depth: wherever two planes cross, a third value must appear. |

### 02 · De Stijl

*Orthogonal planes, primaries plus non-colours, balance through inequality.*

| Work | Artist | Process |
|:---:|---|---|
| <img src="assets/works/mondrian.jpg" width="150" alt="Composition C (No. III) with Red, Yellow and Blue"> | **[Piet Mondrian](references/02-de-stijl/mondrian.md)**<br><sub>*Composition C (No. III) with Red, Yellow and Blue*, 1935</sub> | Strike an equilibrium between unequal parts: one large quiet mass held in place by small intense counterweights at the frame. |
| <img src="assets/works/van-doesburg.jpg" width="150" alt="Simultaneous Counter-Composition"> | **[Theo van Doesburg](references/02-de-stijl/van-doesburg.md)**<br><sub>*Simultaneous Counter-Composition*, 1929–30</sub> | Set two orders against each other at one angle, the order the content obeys and the order the field obeys, on a shared module, so the surface never comes to rest. |
| <img src="assets/works/rietveld.jpg" width="150" alt="Red Blue Chair"> | **[Gerrit Rietveld](references/02-de-stijl/rietveld.md)**<br><sub>*Red Blue Chair*, 1918 (painted c. 1923)</sub> | Keep every part whole and readable as itself: let parts pass each other at the joints instead of merging, and spend colour only on what ends or moves. |
| <img src="assets/works/van-der-leck.jpg" width="150" alt="Composition 1917 No. 4 (Leaving the Factory)"> | **[Bart van der Leck](references/02-de-stijl/van-der-leck.md)**<br><sub>*Composition 1917 No. 4 (Leaving the Factory)*, 1917</sub> | Reduce a real subject to the fewest separate marks that still read as it, and let the untouched field between the marks do the joining. |
| <img src="assets/works/huszar.jpg" width="150" alt="Vignet voor De Stijl (De Stijl masthead design)"> | **[Vilmos Huszár](references/02-de-stijl/huszar.md)**<br><sub>*Vignet voor De Stijl (De Stijl masthead design)*, 1917</sub> | Build word, picture and surface from one unit, and lay colour over them as a separate sheet, so any arrangement of the pieces is a finished composition. |

### 03 · Constructivism & Suprematism

*Design as a working device: diagonal force, two inks, red as action, no decoration.*

| Work | Artist | Process |
|:---:|---|---|
| <img src="assets/works/malevich.jpg" width="150" alt="Suprematist Composition: Airplane Flying"> | **[Kazimir Malevich](references/03-constructivism/malevich.md)**<br><sub>*Suprematist Composition: Airplane Flying*, 1915</sub> | Make the empty field the subject: float a few unequal planes in it, clear of the frame, and rank them so that the largest is the quietest and the loudest is the thinnest. |
| <img src="assets/works/lissitzky.jpg" width="150" alt="Beat the Whites with the Red Wedge"> | **[El Lissitzky](references/03-constructivism/lissitzky.md)**<br><sub>*Beat the Whites with the Red Wedge*, 1919</sub> | Set one active form against one passive mass on a line of force and make everything else point along it, so that the eye, and then the hand, travels a route. |
| <img src="assets/works/rodchenko.jpg" width="150" alt="Lengiz: Books in All Branches of Knowledge (poster)"> | **[Alexander Rodchenko](references/03-constructivism/rodchenko.md)**<br><sub>*Lengiz: Books in All Branches of Knowledge (poster)*, 1924</sub> | Fix one source and make the whole surface project from it: the message swells toward the reader, the ground converges back on the source, and the darkest colour holds the loudest one. |
| <img src="assets/works/popova.jpg" width="150" alt="Painterly Architectonic"> | **[Lyubov Popova](references/03-constructivism/popova.md)**<br><sub>*Painterly Architectonic*, 1917</sub> | Lay two systems over each other, soft fields beneath and hard vectors above, and tie the vectors to the frame so that the surface reads as a structure holding a load. |
| <img src="assets/works/stepanova.jpg" width="150" alt="Chevron flannel, Tsindel factory"> | **[Varvara Stepanova](references/03-constructivism/stepanova.md)**<br><sub>*Chevron flannel, Tsindel factory*, 1924</sub> | Set a tiny budget first (one unit, one way of building, two inks and the ground) and get every variety from repetition, offset, inversion and use. |

### 04 · Swiss / International Typographic Style

*Modular grids, flush-left grotesques, meaning through position and interval.*

| Work | Artist | Process |
|:---:|---|---|
| <img src="assets/works/muller-brockmann.jpg" width="150" alt="Beethoven, Tonhalle Zürich (poster)"> | **[Josef Müller-Brockmann](references/04-swiss/muller-brockmann.md)**<br><sub>*Beethoven, Tonhalle Zürich (poster)*, 1955</sub> | Measure the field from the text line, hang everything from one off-centre axis, and let a single figure generated by a ratio carry all the scale while the words stay small and exact. |
| <img src="assets/works/hofmann.jpg" width="150" alt="Henry Moore and Oskar Schlemmer exhibition (poster)"> | **[Armin Hofmann](references/04-swiss/hofmann.md)**<br><sub>*Henry Moore and Oskar Schlemmer exhibition (poster)*, 1955</sub> | Oppose one hard, still sign and one soft, moving image at extreme scale, let them touch at exactly one point, and give changing information a fixed slot so the opposition never has to move. |
| <img src="assets/works/ruder.jpg" width="150" alt="Typographische Monatsblätter No. 10 (cover)"> | **[Emil Ruder](references/04-swiss/ruder.md)**<br><sub>*Typographische Monatsblätter No. 10 (cover)*, 1961</sub> | Compose the unprinted area first, as the largest shape on the page; make every dark thing a grey texture of one family; and produce variety by stepping one variable at a time. |
| <img src="assets/works/gerstner.jpg" width="150" alt="kalte Kunst? (book cover)"> | **[Karl Gerstner](references/04-swiss/gerstner.md)**<br><sub>*kalte Kunst? (book cover)*, 1957</sub> | Do not compose: list the parameters of the problem, give each a short ordered row of values, and treat every design as one selection, so the set of selections is the work. |
| <img src="assets/works/crouwel.jpg" width="150" alt="New Alphabet"> | **[Wim Crouwel](references/04-swiss/crouwel.md)**<br><sub>*New Alphabet*, 1967</sub> | Declare one square cell and build everything from whole cells, the big word included; freeze the constants of the series, so the only free choices left are one whole-region colour and what the cells spell. |

### 05 · Modernist Architecture

*The body moving through space: proportion, free planes, sequence, light and material.*

| Work | Artist | Process |
|:---:|---|---|
| <img src="assets/works/le-corbusier.jpg" width="150" alt="Villa Savoye, Poissy"> | **[Le Corbusier](references/05-modernist-arch/le-corbusier.md)**<br><sub>*Villa Savoye, Poissy*, 1928–31</sub> | Measure everything on two interlocked scales taken from one body dimension, free the partitions from the structure, and string the views on one continuous path; colour then sets each plane's depth. |
| <img src="assets/works/mies.jpg" width="150" alt="Barcelona Pavilion (1986 reconstruction)"> | **[Ludwig Mies van der Rohe](references/05-modernist-arch/mies.md)**<br><sub>*Barcelona Pavilion (1986 reconstruction)*, 1929</sub> | Make the system so regular that it disappears, so attention falls on the space flowing between a few free planes and on the one surface where all the richness is spent. |
| <img src="assets/works/wright.jpg" width="150" alt="Tree of Life window, Darwin D. Martin House (Princeton University Art Museum)"> | **[Frank Lloyd Wright](references/05-modernist-arch/wright.md)**<br><sub>*Tree of Life window, Darwin D. Martin House (Princeton University Art Museum)*, 1904</sub> | Grow every part from one unit, pin the whole to one heavy core, and throw long low bands outward past their support, so the eye is led out along the horizon. |
| <img src="assets/works/aalto.jpg" width="150" alt="Paimio Sanatorium"> | **[Alvar Aalto](references/05-modernist-arch/aalto.md)**<br><sub>*Paimio Sanatorium*, 1929–33</sub> | Start from the body's real posture, keep a strict plain frame, and break it exactly once with a free curve where people gather; strong colour marks only what hands and feet follow. |
| <img src="assets/works/barragan.jpg" width="150" alt="Casa Gilardi, Mexico City (street facade)"> | **[Luis Barragán](references/05-modernist-arch/barragan.md)**<br><sub>*Casa Gilardi, Mexico City (street facade)*, 1975–77</sub> | Shut the world out, then ration what returns: one colour, one light and one opening per room, each felt against the room before. |

### 06 · Japanese Ma & Wabi-Sabi

*The meaningful gap, emptiness as invitation, the indirect approach, one material.*

| Work | Artist | Process |
|:---:|---|---|
| <img src="assets/works/hokusai.jpg" width="150" alt="Under the Wave off Kanagawa (The Great Wave)"> | **[Katsushika Hokusai](references/06-japanese-ma/hokusai.md)**<br><sub>*Under the Wave off Kanagawa (The Great Wave)*, c. 1830–32</sub> | Keep one small subject constant and make each view by changing what stands in front of it: the largest, busiest form is context, and its hollow points at the subject. |
| <img src="assets/works/ando.jpg" width="150" alt="Church of the Light, Ibaraki"> | **[Tadao Ando](references/06-japanese-ma/ando.md)**<br><sub>*Church of the Light, Ibaraki*, 1989</sub> | Close the container in one surface treatment, empty its middle, and admit the opposite end of the value scale through a single exact cut that the user must cross the emptiness to reach. |
| <img src="assets/works/hara.jpg" width="150" alt="White (book, Lars Müller)"> | **[Kenya Hara](references/06-japanese-ma/hara.md)**<br><sub>*White (book, Lars Müller)*, 2009</sub> | Leave the surface nearly bare, spend its only saturation on one figure, and press every piece of information back to the edges, so the viewer supplies the meaning. |
| <img src="assets/works/tanaka.jpg" width="150" alt="Nihon Buyo (poster)"> | **[Ikko Tanaka](references/06-japanese-ma/tanaka.md)**<br><sub>*Nihon Buyo (poster)*, 1981</sub> | Assemble the image from a few flat planes snapped to a coarse grid and held by one dark mass, so that every edge is two colours meeting and the eye finishes the figure. |
| <img src="assets/works/sejima.jpg" width="150" alt="21st Century Museum of Contemporary Art, Kanazawa"> | **[Kazuyo Sejima (SANAA)](references/06-japanese-ma/sejima.md)**<br><sub>*21st Century Museum of Contemporary Art, Kanazawa*, 2004</sub> | Remove rank: pack unequal rooms into one soft envelope at a single line weight and a constant gap, and let the only emphasis be a small shift of position or what shows through. |

### 07 · Art Nouveau & Vienna Secession

*Ornament as a system and the total work of art, designed down to the spoon.*

| Work | Artist | Process |
|:---:|---|---|
| <img src="assets/works/mucha.jpg" width="150" alt="Gismonda (Sarah Bernhardt)"> | **[Alphonse Mucha](references/07-art-nouveau-secession/mucha.md)**<br><sub>*Gismonda (Sarah Bernhardt)*, 1894–95</sub> | Build a fixed frame that does the pointing (one large quiet shape behind the focus, bands that hold the words), then change only one colour key and one emblem per variant. |
| <img src="assets/works/klimt.jpg" width="150" alt="The Kiss"> | **[Gustav Klimt](references/07-art-nouveau-secession/klimt.md)**<br><sub>*The Kiss*, 1908–09</sub> | Flood the surface with intensity, then make the one calm, differently rendered patch the focus; separate things by a change of texture, not by lines. |
| <img src="assets/works/gaudi.jpg" width="150" alt="Casa Batlló facade"> | **[Antoni Gaudí](references/07-art-nouveau-secession/gaudi.md)**<br><sub>*Casa Batlló facade*, 1904–06</sub> | Let position decide everything: a strict repeated structure whose members change girth where they carry more, coloured one step at a time along its length, with the colour broken into fragments and allowed to fall on the neutral parts. |
| <img src="assets/works/hoffmann.jpg" width="150" alt="Palais Stoclet, Brussels"> | **[Josef Hoffmann](references/07-art-nouveau-secession/hoffmann.md)**<br><sub>*Palais Stoclet, Brussels*, 1905–11</sub> | Take one square as the unit of everything, leave the planes blank, and let a thin line on every edge and a cluster of small squares at every opening do all the describing. |
| <img src="assets/works/mackintosh.jpg" width="150" alt="Glasgow School of Art, north front"> | **[Charles Rennie Mackintosh](references/07-art-nouveau-secession/mackintosh.md)**<br><sub>*Glasgow School of Art, north front*, 1897–99 / 1907–09</sub> | Raise tall plain bays in a strict repeat, spend all the ornament at one height and all the irregularity in one narrow bay. |

### 08 · Minimalism / Light & Space

*No composition, only order, interval, material and light. Perception is the medium.*

| Work | Artist | Process |
|:---:|---|---|
| <img src="assets/works/judd.jpg" width="150" alt="Untitled (stack)"> | **[Donald Judd](references/08-minimalism/judd.md)**<br><sub>*Untitled (stack)*, 1980</sub> | Abolish ranking: one stated rule sets both the units and the gaps between them, so the interval counts as much as the thing and the run is read as a whole. |
| <img src="assets/works/agnes-martin.jpg" width="150" alt="Morning"> | **[Agnes Martin](references/08-minimalism/agnes-martin.md)**<br><sub>*Morning*, 1965</sub> | Hold every difference just above the threshold of notice: one even division and near-equal fills, so the surface is a single tone from far away and a patient structure up close. |
| <img src="assets/works/flavin.jpg" width="150" alt="untitled (Marfa project)"> | **[Dan Flavin](references/08-minimalism/flavin.md)**<br><sub>*untitled (Marfa project)*, 1996–2000</sub> | Colour is thrown, not applied: thin sources on the edges light an empty field, and zones are made by whose light reaches them. |
| <img src="assets/works/turrell.jpg" width="150" alt="The Color Inside (Skyspace)"> | **[James Turrell](references/08-minimalism/turrell.md)**<br><sub>*The Color Inside (Skyspace)*, 2013</sub> | Hold one field and one opening still, and change what the opening looks like only by changing its surround, more slowly than the eye can follow. |
| <img src="assets/works/lewitt.jpg" width="150" alt="Six Geometric Figures (+ Two) (Wall Drawings)"> | **[Sol LeWitt](references/08-minimalism/lewitt.md)**<br><sub>*Six Geometric Figures (+ Two) (Wall Drawings)*, 1980–81</sub> | State a rule, run it to exhaustion, and show every result in an identical cell in sorted order: completeness replaces choice. |

### 09 · Op & Kinetic Art

*Colour and movement happen in the eye and in the viewer's own motion.*

| Work | Artist | Process |
|:---:|---|---|
| <img src="assets/works/riley.jpg" width="150" alt="Movement in Squares"> | **[Bridget Riley](references/09-op-kinetic/riley.md)**<br><sub>*Movement in Squares*, 1961</sub> | Repeat one unit over the whole field, lock every property but one, and move that one along a single axis on a composed tempo: long calm, geometric build, off-centre climax, shorter release. |
| <img src="assets/works/vasarely.jpg" width="150" alt="Vega-Nor"> | **[Victor Vasarely](references/09-op-kinetic/vasarely.md)**<br><sub>*Vega-Nor*, 1969</sub> | Write a closed alphabet of two-layer units, fill the field with it without a gap, then bend the whole lattice with one function, so that volume and focus come from distortion and never from shading. |
| <img src="assets/works/cruz-diez.jpg" width="150" alt="Physichromie No. 113"> | **[Carlos Cruz-Diez](references/09-op-kinetic/cruz-diez.md)**<br><sub>*Physichromie No. 113*, 1963, reconstructed 1976</sub> | Do not paint the colour you want: set narrow bands side by side so that it arises between them, and make which colour arises depend on where the viewer is. |
| <img src="assets/works/soto.jpg" width="150" alt="Cardinal"> | **[Jesús Rafael Soto](references/09-op-kinetic/soto.md)**<br><sub>*Cardinal*, 1965</sub> | Hang a sparse layer of identical strokes a small gap in front of a dense one, draw no shape, and let form exist only as density, as one hue, and as the interference the viewer's own movement makes. |
| <img src="assets/works/le-parc.jpg" width="150" alt="Continual Mobile, Continual Light"> | **[Julio Le Parc](references/09-op-kinetic/le-parc.md)**<br><sub>*Continual Mobile, Continual Light*, 1963</sub> | Close the set of parts and the order of colours, state one rule, and let the rule, chance and the user's hand run every variation, with no variation and no part ranked above another. |

### 10 · Postmodern & New Wave

*Against good-taste functionalism: personality, collision, layered depth, type as voice.*

| Work | Artist | Process |
|:---:|---|---|
| <img src="assets/works/weingart.jpg" width="150" alt="Kunsthalle Basel, Kunstkredit 76/77 (poster)"> | **[Wolfgang Weingart](references/10-postmodern-newwave/weingart.md)**<br><sub>*Kunsthalle Basel, Kunstkredit 76/77 (poster)*, 1977</sub> | Keep the inherited structure in plain sight and overdrive one of its variables at a time (spacing, step, frame weight, layer) until text starts to read as image, while a plainly set copy stays within reach. |
| <img src="assets/works/sottsass.jpg" width="150" alt="Carlton room divider (Memphis)"> | **[Ettore Sottsass (Memphis)](references/10-postmodern-newwave/sottsass.md)**<br><sub>*Carlton room divider (Memphis)*, 1981</sub> | Build the thing as a standing figure: separately treated parts joined in the open, mirrored about one axis, and balanced on a base narrower than its reach. |
| <img src="assets/works/greiman.jpg" width="150" alt="Design Quarterly #133, &quot;Does It Make Sense?&quot;"> | **[April Greiman](references/10-postmodern-newwave/greiman.md)**<br><sub>*Design Quarterly #133, "Does It Make Sense?"*, 1986</sub> | Compose in depth, not on the sheet: stack planes that each keep the grain of the tool that made them, tilt the planes, and keep the words level. |
| <img src="assets/works/carson.jpg" width="150" alt="National Theatre 50th anniversary (poster)"> | **[David Carson](references/10-postmodern-newwave/carson.md)**<br><sub>*National Theatre 50th anniversary (poster)*, 2013</sub> | On a surface meant to be looked at before it is read, let one display element carry the feeling of the piece as an image, against a quiet ground and square small text (expressive surfaces only). |
| <img src="assets/works/scher.jpg" width="150" alt="National Theatre 50th anniversary (poster)"> | **[Paula Scher](references/10-postmodern-newwave/scher.md)**<br><sub>*National Theatre 50th anniversary (poster)*, 2013</sub> | Fill the frame with words at the volume they would be spoken, and hold the crowd with one blunt structure: one flat ground, one host shape and one rule about angle. |

### 11 · Growth & Form

*Biology, engineering and computation: forms grown by a rule, found by forces, or opened once.*

| Work | Artist | Process |
|:---:|---|---|
| <img src="assets/works/haeckel.jpg" width="150" alt="Kunstformen der Natur, Tafel 4: Diatomea"> | **[Ernst Haeckel](references/11-growth-form/haeckel.md)**<br><sub>*Kunstformen der Natur, Tafel 4: Diatomea*, 1899</sub> | Order by counting: build every body from one unit turned a whole number of times, double the count at each ring outward, and seat the bodies in mirrored slots round one axis. |
| <img src="assets/works/blossfeldt.jpg" width="150" alt="Urformen der Kunst, Plate 54: Adiantum pedatum"> | **[Karl Blossfeldt](references/11-growth-form/blossfeldt.md)**<br><sub>*Urformen der Kunst, Plate 54: Adiantum pedatum*, 1928</sub> | Subtract until only the repeating module is left, enlarge it to fill the frame on its axis, and let the interval between repeats, never the module, carry time. |
| <img src="assets/works/frei-otto.jpg" width="150" alt="Roofs of the Olympic Park, Munich (with Behnisch & Partner)"> | **[Frei Otto](references/11-growth-form/frei-otto.md)**<br><sub>*Roofs of the Olympic Park, Munich (with Behnisch & Partner)*, 1968-72</sub> | Place only the supports and say which edges are free; everything between them is found by relaxing one continuous surface to equilibrium, so every change is shared by the whole field. |
| <img src="assets/works/hepworth.jpg" width="150" alt="Pelagos"> | **[Barbara Hepworth](references/11-growth-form/hepworth.md)**<br><sub>*Pelagos*, 1946</sub> | Make one closed convex whole, then open it once, off-centre; the opening, finished as the inside of the same surface, becomes the subject. |
| <img src="assets/works/nervous-system.jpg" width="150" alt="Hyphae series"> | **[Nervous System](references/11-growth-form/nervous-system.md)**<br><sub>*Hyphae series*, 2011</sub> | Design the rule and not the object: a seed, an environment and one gradient, stepped locally until the space is full, and shown as a family of outcomes. |

### 12 · Cranbrook & Organic Modernism

*One school, every scale: forms moulded to body and load, one frame carried from campus to chair, variety left to the user.*

| Work | Artist | Process |
|:---:|---|---|
| <img src="assets/works/eliel-saarinen.jpg" width="150" alt="Saarinen House, dining room"> | **[Eliel Saarinen](references/12-cranbrook/eliel-saarinen.md)**<br><sub>*Saarinen House, dining room*, 1928–30</sub> | Lay one axis to a compact goal seen from the first step, pass one plain figure down through every scale and change it by one step per level, rule every surface by symmetry and nested grids, then move exactly one element off the axis; the strongest colour goes to the smallest, most recessed places. |
| <img src="assets/works/eero-saarinen.jpg" width="150" alt="Tulip (Pedestal) armchair, Model 150"> | **[Eero Saarinen](references/12-cranbrook/eero-saarinen.md)**<br><sub>*Tulip (Pedestal) armchair, Model 150*, 1955–56</sub> | Find the one element that carries the view and make it the whole form: nothing else bears, supports gather to a few narrow contacts that widen into what they hold, thickness follows load, and the only strong colour goes where the user touches. |
| <img src="assets/works/eames.jpg" width="150" alt="ESU 421-C (Eames Storage Unit)"> | **[Charles and Ray Eames](references/12-cranbrook/eames.md)**<br><sub>*ESU 421-C (Eames Storage Unit)*, 1949–50</sub> | Set out one plain, uncoloured frame of equal cells and a short catalogue of infill types named by job; fill each cell as its own decision, keep the parts inside separate with visible joints, place strong colour only as small cells that never touch, and leave the variety to what the user puts in. |
| <img src="assets/works/knoll.jpg" width="150" alt="Paste-up for Cowles Publications offices"> | **[Florence Knoll](references/12-cranbrook/knoll.md)**<br><sub>*Paste-up for Cowles Publications offices*, c. 1961–62</sub> | Lay every surface flat with real samples and settle the area shares before composing any view; then clear the centre, give colour to whole planes only (one extreme, one inset hue), and split a tiny accent into two or three small pieces around the open middle. |
| <img src="assets/works/bertoia.jpg" width="150" alt="Diamond chair (model 421)"> | **[Harry Bertoia](references/12-cranbrook/bertoia.md)**<br><sub>*Diamond chair (model 421)*, 1952</sub> | Build the form as an open field of one thin unit with gaps as wide as the unit, and draw with crowding and thinning in place of outlines; weight goes only to a rim or root, hue only to one applied solid patch, and the viewer's movement finishes it. |

### 13 · Renaissance

*Construction as content: a stated unit and axis first, measures written into the view, notes tied to their parts.*

| Work | Artist | Process |
|:---:|---|---|
| <img src="assets/works/leonardo.jpg" width="150" alt="The muscles of the shoulder and arm (RCIN 919003)"> | **[Leonardo da Vinci](references/13-renaissance/leonardo.md)**<br><sub>*The muscles of the shoulder and arm (RCIN 919003)*, c. 1510–11</sub> | Rule the measuring scaffold first and leave it showing; give one object a dominant view, with its cut, turned and changed-state views around it at a fixed lower scale; let the notes take the shape of the gaps and tie them to the parts by shared letters; put the one colour on the subject only. |
| <img src="assets/works/piero.jpg" width="150" alt="Flagellation of Christ"> | **[Piero della Francesca](references/13-renaissance/piero.md)**<br><sub>*Flagellation of Christ*, c. 1455–60</sub> | Fix an exact centre axis, one datum line and one unit before any content; stack the subject on the axis and split the field once, off-centre, with a divider that holds nothing; hang items of unequal scale from the datum and hold their key parts in one narrow band; leave a measured empty interval between groups; letter every station and tabulate it in the same view. |
| <img src="assets/works/alberti.jpg" width="150" alt="Palazzo Rucellai, Florence"> | **[Leon Battista Alberti](references/13-renaissance/alberti.md)**<br><sub>*Palazzo Rucellai, Florence*, c. 1446–51</sub> | Fix the whole as one simple figure and divide it only by halving; stack every singular thing in one channel that lines up through all registers; fill the rest with one repeated module per level, each a whole fraction of the whole; draw that grid as a flat second-value layer over whatever lies beneath, and state it in numbers so the view can be rebuilt without the picture. |
| <img src="assets/works/durer.jpg" width="150" alt="Constructed capitals K and L, Underweysung der Messung"> | **[Albrecht Dürer](references/13-renaissance/durer.md)**<br><sub>*Constructed capitals K and L, Underweysung der Messung*, 1525</sub> | Declare one square module and take every stroke, gap and size from it; print the rule beside its result at the same height and line weight, one rule feeding a row of outcomes that differ only in where their inner divisions fall; name every division level with its line; sign and date each view in its open corner. |
| <img src="assets/works/palladio.jpg" width="150" alt="Villa Rotonda, I quattro libri dell'architettura, Book II"> | **[Andrea Palladio](references/13-renaissance/palladio.md)**<br><sub>*Villa Rotonda, I quattro libri dell'architettura, Book II*, 1570</sub> | Draw every size from one short list of whole-number ratios and derive the rest as means; show one object as two views stacked on one axis at one scale and width; write each measure inside the thing it measures; spend tone on openings only. |

### 14 · Cubism

*Several views on one flat plane: shared edges and no gutters, a few exact signs that name the whole, and a change of mode where planes cross.*

| Work | Artist | Process |
|:---:|---|---|
| <img src="assets/works/picasso.jpg" width="150" alt="Guitar, Sheet Music, and Glass"> | **[Pablo Picasso](references/14-cubism/picasso.md)**<br><sub>*Guitar, Sheet Music, and Glass*, 1912</sub> | Start from one named subject and set its name flat; split it into views and parts, turn each square to the surface and butt them, without gutters, on an upright stack that thickens toward one axis; string a few tiny exact signs down that axis; make each part differently and draw no outline round the whole; state one part by a notch of ground; spend chroma only at the centre. |
| <img src="assets/works/braque.jpg" width="150" alt="Fruit Dish and Glass"> | **[Georges Braque](references/14-cubism/braque.md)**<br><sub>*Fruit Dish and Glass*, 1912</sub> | Keep line, colour and lettering as separate layers that only overlap: leave over half of one ground open; draw the subject as one cluster with half-closed outlines; keep a few identifying details whole in an open body; park flat colour pieces beside the drawing and let the line cross them, inverting; set one level word as the datum; give the smallest area the strongest contrast. |
| <img src="assets/works/gris.jpg" width="150" alt="Fantômas"> | **[Juan Gris](references/14-cubism/gris.md)**<br><sub>*Fantômas*, 1915</sub> | Fix two right-angled frames of direction before any content, the format's own and one turned by a single angle; cut an active field into flat planes on them, one mode and one colour per plane; lay the content across the plane edges so it keeps its place and size and changes only its mode; run one word through several planes, changing only its ink; shade edges, never things. |
| <img src="assets/works/leger.jpg" width="150" alt="The City (La Ville)"> | **[Fernand Léger](references/14-cubism/leger.md)**<br><sub>*The City (La Ville)*, 1919</sub> | Sort every element into two classes that never mix: flat areas, which alone take strong colour, and shaded things, which stay near-neutral. Make dark and light working surfaces of a quarter each and put a neutral between any two hues; let no area dominate a dense view, or isolate one object; place one shaded solid off-centre; repeat units in short countable runs; cut uprights with a diagonal. |
| <img src="assets/works/sonia-delaunay.jpg" width="150" alt="La Prose du Transsibérien, with Blaise Cendrars (detail)"> | **[Sonia Delaunay](references/14-cubism/sonia-delaunay.md)**<br><sub>*La Prose du Transsibérien, with Blaise Cendrars (detail)*, 1913</sub> | Fix a few shared axes with equal columns and staggered rows; run each continuous shape across them and change its fill at every crossing while its path holds; draw no outline and ration contrast edge by edge, with the darkest tone as an area; give words an equal column and put colour only where the lines leave space; open quietly and keep the one picture for the end. |

### 15 · Islamic Geometry

*A whole field grown from one hidden construction: a closed rule, a frame fitted to it, and nested scales that close on the same count.*

| Work | Artist | Process |
|:---:|---|---|
| <img src="assets/works/topkapi-scroll.jpg" width="150" alt="Topkapı Scroll, panel 28 (Necipoğlu cat. no. 28): three superimposed layers, black strapwork, red-dotted polygons, orange large-scale pattern"> | **[The Topkapı Scroll masters](references/15-islamic-geometry/topkapi-scroll.md)**<br><sub>*Topkapı Scroll, panel 28 (Necipoğlu cat. no. 28): three superimposed layers, black strapwork, red-dotted polygons, orange large-scale pattern*, late 15th or 16th century</sub> | Close a set of two to six directions and cut each panel's proportion to it; lay a hidden scaffold from corners and mid-edges; run every line through the middle of a cell edge until it meets another; leave nodes blank; lock one larger figure to the small centres; erase the scaffold, code layer and state by weight and hue, and ship the smallest unit, frameless where the field continues. |
| <img src="assets/works/alhambra.jpg" width="150" alt="Mirador de Lindaraja, entrance jamb: tile dado, inscription bands, carved stucco and muqarnas"> | **[The Nasrid workshops at the Alhambra](references/15-islamic-geometry/alhambra.md)**<br><sub>*Mirador de Lindaraja, entrance jamb: tile dado, inscription bands, carved stucco and muqarnas*, c. 1362-1391 (reign of Muhammad V)</sub> | Stack the view in three registers by who touches them, widest contrast at the hand; lay one uniform hidden lattice under each dense field, fitted so no unit is cut, and group only by colour, shared by halves; put the words on the joints as straight bands; close every band's count on the shared width; nest three scales; keep the centre and four fifths of the view plain. |
| <img src="assets/works/ibn-al-bawwab.jpg" width="150" alt="Qur&#x27;an of Ibn al-Bawwab, f.9v (Commons f.9b): headings for chapters 1 and 2 with text, verse markers and marginal medallions, Chester Beatty Is 1431"> | **[Ibn al-Bawwab](references/15-islamic-geometry/ibn-al-bawwab.md)**<br><sub>*Qur'an of Ibn al-Bawwab, f.9v (Commons f.9b): headings for chapters 1 and 2 with text, verse markers and marginal medallions, Chester Beatty Is 1431*, 1000-01 (AH 391)</sub> | Take the reading face's dot as the unit and set letter height, row interval and a fixed row count from it; leave the reading column bare and put counts and section names in one outer column, level with their lines; never stretch letters, let one stroke and the margin take the slack; keep frames, pattern and the single fenced colour for the first and last views. |
| <img src="assets/works/qavam-al-din.jpg" width="150" alt="Gawhar Shad mausoleum, Herat: painted squinch-net vault seen from below"> | **[Qavam al-Din Shirazi](references/15-islamic-geometry/qavam-al-din.md)**<br><sub>*Gawhar Shad mausoleum, Herat: painted squinch-net vault seen from below*, 1417-38 (mausoleum c. 1432)</sub> | Name the two frames a view must join and make the join the widest band; lay a few wide plain members across the whole field so their crossings draw the next, smaller figure; double the count at each level until it reads as continuous; keep members one width, carrying only words; vary every cell between them; put light and colour at the seams. |
| <img src="assets/works/sinan.jpg" width="150" alt="Selimiye Mosque, Edirne: dome on eight arches, seen from below"> | **[Mimar Sinan](references/15-islamic-geometry/sinan.md)**<br><sub>*Selimiye Mosque, Edirne: dome on eight arches, seen from below*, 1568-1575</sub> | Fix one whole figure at half the view's width and carry it on four, six or eight slim supports; step it down to the frame one marked band at a time, in smaller copies of itself; make every count a multiple of the supports and show them by omission; fill between with one constant lattice the boundary crops; keep strong colour for the connectors and one target zone. |

### 16 · Impressionism

*The condition, not the thing: a fixed frame, one variable changed at a time, hue instead of shadow, and the states kept as a series.*

| Work | Artist | Process |
|:---:|---|---|
| <img src="assets/works/monet.jpg" width="150" alt="Stacks of Wheat (Sunset, Snow Effect)"> | **[Claude Monet](references/16-impressionism/monet.md)**<br><sub>*Stacks of Wheat (Sunset, Snow Effect)*, 1890-91</sub> | Fix one frame, three bands and one plain off-centre outline; for each condition set one key that tints every surface inside a narrow value band; hold the subject at a constant value interval from its surroundings; turn shade to the opposite hue with a small value step; mark the event at equal lightness in the opposing hue, very small; show the states side by side. |
| <img src="assets/works/degas.jpg" width="150" alt="The Dance Lesson"> | **[Edgar Degas](references/16-impressionism/degas.md)**<br><sub>*The Dance Lesson*, c. 1879</sub> | Keep a small stock of parts, each drawn once, and compose by moving, mirroring and overlapping them; use two sizes three to four times apart, with one near secondary item as the lever; leave one connected empty field of 15–35% opposite the crowd; stand one finished barrier in front; set the frame last so it cuts two sides; then lock positions and change tone alone between states. |
| <img src="assets/works/morisot.jpg" width="150" alt="In the Dining Room"> | **[Berthe Morisot](references/16-impressionism/morisot.md)**<br><sub>*In the Dining Room*, 1886</sub> | Lay a tinted middle-value ground and let it show; finish one place under 1% of the view and set one thin dark mark against it; step the detail down in four levels to an edge left open; hold subject and ground within 10 L on one side, told apart by hue and mark direction; cross the subject with a plain bar; add one small saturated touch off-centre. |
| <img src="assets/works/pissarro.jpg" width="150" alt="The Boulevard Montmartre on a Winter Morning"> | **[Camille Pissarro](references/16-impressionism/pissarro.md)**<br><sub>*The Boulevard Montmartre on a Winter Morning*, 1897</sub> | Fix one window, an off-centre far point and a few hard landmarks; build every zone and item from one small unit, so direction and density do the drawing; give each layer its own clock and re-key only the layer that has changed, inside a narrow value band; spread a tiny accent over many items; show the states as a bordered set. |
| <img src="assets/works/cassatt.jpg" width="150" alt="The Letter"> | **[Mary Cassatt](references/16-impressionism/cassatt.md)**<br><sub>*The Letter*, 1890-1891</sub> | Name the one point where two parties meet and cut it out of the ground, small and off-centre; fuse the parties into one cropped mass around it and close one edge with a plain block; separate near-equal values by ruling one region and leaving the other flat; relay one small accent; then freeze the outline and revise tone only, keeping every state. |

### 17 · Futurism

*Movement on a still surface: one governing direction or route, each variable bound to one property, and a quiet field that pays for the loud passage.*

| Work | Artist | Process |
|:---:|---|---|
| <img src="assets/works/boccioni.jpg" width="150" alt="States of Mind II: Those Who Go (second version, MoMA)"> | **[Umberto Boccioni](references/17-futurism/boccioni.md)**<br><sub>*States of Mind II: Those Who Go (second version, MoMA)*, 1911</sub> | Fix one frame for every state and give each state one governing direction, carried by a quiet all-over field of fine marks that runs through the subject too; keep the user's own item central, largest and calmest; draw the route as the only continuous line; give each plane one hard and one lost edge; stand three or four facts upright, flat and sharp, with the strongest colour under 3%. |
| <img src="assets/works/balla.jpg" width="150" alt="Dynamism of a Dog on a Leash"> | **[Giacomo Balla](references/17-futurism/balla.md)**<br><sub>*Dynamism of a Dog on a Leash*, 1912</sub> | Fix the frame and a few upright references and keep two thirds of the view calm; show a change as all its positions at once, the body single and sharp, its changed part repeated at a ruled interval and fading with age; draw the path as a separate thin line; cross the row with a fixed scale at another pitch; let the surround continue the content's bands more quietly. |
| <img src="assets/works/marinetti.jpg" width="150" alt="Une assemblée tumultueuse. Sensibilité numérique (fold-out)"> | **[Filippo Tommaso Marinetti](references/17-futurism/marinetti.md)**<br><sub>*Une assemblée tumultueuse. Sensibilité numérique (fold-out)*, 1919</sub> | Keep most views one level text face on one measure; bind weight, size, width and position each to one property of the content, with sizes on one stated ratio ladder; let one bounded passage carry most of the marks inside an empty margin; step its sequence along one shared direction with every word level; keep the plain fact as one level block; run concurrent streams as parallel columns. |
| <img src="assets/works/depero.jpg" width="150" alt="Padiglione del Libro / Architettura tipografica, page from Depero Futurista (the bolted book)"> | **[Fortunato Depero](references/17-futurism/depero.md)**<br><sub>*Padiglione del Libro / Architettura tipografica, page from Depero Futurista (the bolted book)*, 1927</sub> | Pack one idea into one compact, plain-edged block held clear in an undivided ground; let the parts touch and fit every display line to one measure by letter width; rank loudness in steps of two from a single head; make the names of the parts the block's edges; keep sentences level; swap an element's colour where it crosses a boundary; change the ground, never the ink, for a new section. |
| <img src="assets/works/santelia.jpg" width="150" alt="La Città Nuova. Particolare (apartment building with external lifts, gallery and covered passage on three street levels)"> | **[Antonio Sant'Elia](references/17-futurism/santelia.md)**<br><sub>*La Città Nuova. Particolare (apartment building with external lifts, gallery and covered passage on three street levels)*, 1914</sub> | List the levels and the ways between them; stand the route in front of the content as one thin dark spine with one connector per level; put the present level on a single flat line and step the others back from one edge at a fixed ratio; leave the masses blank, spend tone only on what moves or opens, and keep a third of the view empty. |

## Time-based companions: 4 schools, 20 artists

For anything that unfolds in time: a video, an animation, a presentation, kinetic type, a data story. Composers and filmmakers are kept apart from the movements: they are never shuffled into the triads and never own layout, colour or type. One is chosen by fit and paired with a design made from the movements, where it rules timing only. Summaries: [`references/time/library.md`](references/time/library.md).

### Process Music

*Rules left to run: one change at a time, held long enough to learn, over cycles of unequal length, with emptiness given a stated share.*

| Work | Artist | Process |
|:---:|---|---|
| <img src="assets/works/reich.jpg" width="150" alt="Pendulum Music (handwritten text score)"> | **[Steve Reich](references/time/process-music/reich.md)**<br><sub>*Pendulum Music (handwritten text score)*, 1968</sub> | Set one short cell on a grid of 8 or 12 equal slots and lay an identical copy beside it; state one rule in a sentence and change one slot per step, holding each state long enough to learn; lock emphasis and value set, show more by filling gaps, never by size or speed; draw every state as an equal module and end where the rule began. |
| <img src="assets/works/glass.jpg" width="150" alt="Einstein on the Beach, Knee Play 3 (manuscript fragment)"> | **[Philip Glass](references/time/process-music/glass.md)**<br><sub>*Einstein on the Beach, Knee Play 3 (manuscript fragment)*, 1975–76</sub> | Fix one pitch and a small stock of units; repeat a short figure until it is known, then change only its length, one named rule at a time, adding whole units at one end while size, weight and tint stay level; bring in a new layer only while the length is still; join blocks by a cut; write every count beside its stage as a sum. |
| <img src="assets/works/part.jpg" width="150" alt="Für Alina (autograph, first page)"> | **[Arvo Pärt](references/time/process-music/part.md)**<br><sub>*Für Alina (autograph, first page)*, 1976</sub> | Fix one home value and end every sequence on it; give each free value a companion limited to three fixed values, set by one rule; grow sequences by one unit in mirrored pairs; mark each return with one unchanging sign across an empty band; size every gap from its group; break the rule once, late; end by removing layers and leaving the last unit out. |
| <img src="assets/works/eno.jpg" width="150" alt="Music for Airports (back-cover graphic scores)"> | **[Brian Eno](references/time/process-music/eno.md)**<br><sub>*Music for Airports (back-cover graphic scores)*, 1978</sub> | Set a few plain parts on cycles of near, unequal length over an exactly held frame, counted in visits or rows and not on a clock; leave at least two thirds of each cycle empty; let each event return weaker by equal steps until gone; change state only by opening, shutting or filtering a layer; print the rules and tune them, never a result. |
| <img src="assets/works/cage.jpg" width="150" alt="Fontana Mix (score materials superimposed)"> | **[John Cage](references/time/process-music/cage.md)**<br><sub>*Fontana Mix (score materials superimposed)*, 1958</sub> | Fix the frame before the content and divide it by one short series used at two scales; fill its cells by a seeded draw from a closed chart in which empty is an entry with a stated share; change the chart, never a cell; run one second layer on an unrelated interval; write starts and ends as overlapping ranges; print one scale line; join sections by cuts. |

### Visual Music

*Events before drawing: each lands whole, decays on one law and leaves a residue or a blank; unison and stillness are spent where they count.*

| Work | Artist | Process |
|:---:|---|---|
| <img src="assets/works/fischinger.jpg" width="150" alt="An American March (graphic notated score)"> | **[Oskar Fischinger](references/time/visual-music/fischinger.md)**<br><sub>*An American March (graphic notated score)*, c. 1939–41</sub> | Rule the time before the form: give every event a start and a length on one ruler of 40ms units. Open each figure from a hairline at its own place within one to five units and let it decay many times longer on one fixed law; overlap the next, keep a thin residue of each, spend the residue in one unison per section, then hold a short blank. |
| <img src="assets/works/mclaren.jpg" width="150" alt="Synchromy (film frame)"> | **[Norman McLaren](references/time/visual-music/mclaren.md)**<br><sub>*Synchromy (film frame)*, 1971</sub> | Fix one mark and one operation, and count the events in time units before drawing. Land each mark whole on its event, let it lose half at once and leave its place empty; map one slow series strictly and mark half of the rest; travel at constant speed and accelerate only into a break; grow by one slow rule, then return to one. |
| <img src="assets/works/lye.jpg" width="150" alt="A Colour Box (film frame)"> | **[Len Lye](references/time/visual-music/lye.md)**<br><sub>*A Colour Box (film frame)*, 1935</sub> | Cut the run into short phrases at the joins the process already has. Hold one figure and one ground through each phrase and swap one of them in a single step. Redraw a working thing in place, move a travelling one at constant speed, show every pause as bare ground for under a second, and stop nearly all motion while words are read. |
| <img src="assets/works/bute.jpg" width="150" alt="Synchromy No. 4: Escape (film frame)"> | **[Mary Ellen Bute](references/time/visual-music/bute.md)**<br><sub>*Synchromy No. 4: Escape (film frame)*, 1937–38</sub> | List the events before drawing; give each kind one plain mark at a fixed seat on a carrier that stays still; let a mark either stay to be counted or flash to acknowledge, never both; time to the frame only the sparse, sharp events and carry the rest by slow light; raise emphasis by peak or rate, and close on one figure held still. |
| <img src="assets/works/whitney.jpg" width="150" alt="Arabesque (film frame)"> | **[John Whitney](references/time/visual-music/whitney.md)**<br><sub>*Arabesque (film frame)*, 1975</sub> | Give every member of a set one rule of motion and a whole-number rate of its own on one shared period. Choose the simple fractions at which the rates agree, slow and dwell there, and let the set drift between. Loop exactly, enter copies a fixed step apart, start each new figure in the gap of the last, and show only the resolved states when motion is off. |
### Film Titles & Montage

*Hold what must be read, change what is under it, and spend pace in steps: every cut keeps one thing, every burst is paid for with stillness.*

| Work | Artist | Process |
|:---:|---|---|
| <img src="assets/works/bass.jpg" width="150" alt="Anatomy of a Murder, title sequence (frame at the moment the cut-out body is complete and the title lands)"> | **[Saul Bass](references/time/titles-montage/bass.md)**<br><sub>*Anatomy of a Murder, title sequence (frame at the moment the cut-out body is complete and the title lands)*, 1959</sub> | Reduce the content to one figure of a few parts and give every ordinary line the same hold, sized to the longest line. Add one part per step in a short hard move, then hold everything still while that part's line is read inside it. Complete the figure once and hold the key line about twice as long. Clear before each new build, and allow one burst. |
| <img src="assets/works/ferro.jpg" width="150" alt="Dr. Strangelove or: How I Learned to Stop Worrying and Love the Bomb, main titles (Peter Sellers credit)"> | **[Pablo Ferro](references/time/titles-montage/ferro.md)**<br><sub>*Dr. Strangelove or: How I Learned to Stop Worrying and Love the Bomb, main titles (Peter Sellers credit)*, 1964</sub> | Keep one carrier running and never stop it for a word; put words that must be read on one fixed period, counted at 3–6 characters a second; hold what successive cards share; give a glance-sentence one word per card at one seat, between pictures of matching value; divide the held frame instead of cutting it; land on the longest wordless hold. |
| <img src="assets/works/cooper.jpg" width="150" alt="Se7en (main title sequence, title card frame)"> | **[Kyle Cooper](references/time/titles-montage/cooper.md)**<br><sub>*Se7en (main title sequence, title card frame)*, 1995</sub> | Count each short line's characters and set its hold from the count. Keep the line small and still at one seat while the layer beneath changes around one kept shape. Give every line the same entry, exit and slot. Show the key term in its source before setting it. Open on one unchanging state, let change step up from it, and show one numbered still per line without motion. |
| <img src="assets/works/eisenstein.jpg" width="150" alt="Battleship Potemkin, the third of the three stone lions (the risen pose), film 54:49; the three poses are cut at one seat and scale so only the state changes"> | **[Sergei Eisenstein](references/time/titles-montage/eisenstein.md)**<br><sub>*Battleship Potemkin, the third of the three stone lions (the risen pose), film 54:49; the three poses are cut at one seat and scale so only the state changes*, 1925</sub> | Find two unlike pieces that make a point only together. Alternate them at fixed seats until known, then shorten toward one event. Show that event three or four times from different sides. Pay for the burst with a hold several times its length. Cut words in as pieces of their own, sized by weight, held by length. Carry one thing across every join. |
| <img src="assets/works/vertov.jpg" width="150" alt="Man with a Movie Camera (Elizaveta Svilova at the editing table, film 23:08)"> | **[Dziga Vertov](references/time/titles-montage/vertov.md)**<br><sub>*Man with a Movie Camera (Elizaveta Svilova at the editing table, film 23:08)*, 1929</sub> | Plan the run as a few level tempos and step between them, never ramp. Open on words alone. Weigh every word and let weight, not length, set its hold and size. Cross-cut three strands and tighten by dropping a member. Stop the motion once and lay out the stock as stills. Set one long piece in a short slow block inside the fast stretch. |
### Tableau Cinema

*Hold the view and let one thing at a time enter, change or leave; return to known views; part sections with empty ones; let the key line stand alone after a pause.*

| Work | Artist | Process |
|:---:|---|---|
| <img src="assets/works/anderson.jpg" width="150" alt="The Grand Budapest Hotel (Interview with Zero clip): Mr. Mosher appears in the oval window after a whip-tilt up the facade, held before he answers"> | **[Wes Anderson](references/time/tableau-cinema/anderson.md)**<br><sub>*The Grand Budapest Hotel (Interview with Zero clip): Mr. Mosher appears in the oval window after a whip-tilt up the facade, held before he answers*, 2014</sub> | Give each recurring thing one seat and hold the view still while one thing at a time enters, changes or leaves. Change view by a cut that keeps the seat, or by one level or upright move at walking pace that lands on a hold. Leave the view empty before an arrival. Put each change inside the spoken pause, and let one short line stand alone. |
| <img src="assets/works/ozu.jpg" width="150" alt="Tokyo Story (Tōkyō monogatari): the corridor held empty after Kyoko has left the frame"> | **[Yasujirō Ozu](references/time/tableau-cinema/ozu.md)**<br><sub>*Tokyo Story (Tōkyō monogatari): the corridor held empty after Kyoko has left the frame*, 1953</sub> | Tell a section through a small stock of still views held near one unit length and joined by cuts. Return to a known view with only its occupant changed, and stay briefly after something leaves. Part sections with three to five voiceless empty views of content length. Slow the dialogue, keep silent while anything moves, and end on one short line alone, then a view already seen. |
| <img src="assets/works/tati.jpg" width="150" alt="Playtime (the glass apartments at night, two flats in one fixed frame)"> | **[Jacques Tati](references/time/tableau-cinema/tati.md)**<br><sub>*Playtime (the glass apartments at night, two flats in one fixed frame)*, 1967</sub> | Hold one wide view still around one unchanging anchor and run several small actions in it at once, sizing the hold from their number. Start one at a time through a fixed opening and mark each with a single short cue on a quiet floor. Leave the view empty after an exit, announce the next view before a plain cut, and speak little, each needed line alone after a pause. |
| <img src="assets/works/akerman.jpg" width="150" alt="Jeanne Dielman, 23, quai du Commerce, 1080 Bruxelles (veal cutlets scene, the empty kitchen held mid-shot)"> | **[Chantal Akerman](references/time/tableau-cinema/akerman.md)**<br><sub>*Jeanne Dielman, 23, quai du Commerce, 1080 Bruxelles (veal cutlets scene, the empty kitchen held mid-shot)*, 1975</sub> | Give one action one unmoving view for its whole real length and let its own steps set the beat. Show the view empty before the actor enters, while it is away and after it has finished. Change content inside the view, not by cutting. Move rarely, slowly, one way. Mass speech into dense, even blocks on a separate clock, the address set alone. |
| <img src="assets/works/parajanov.jpg" width="150" alt="The Color of Pomegranates (Sayat Nova), Parajanov&#x27;s cut, 2014 restoration"> | **[Sergei Parajanov](references/time/tableau-cinema/parajanov.md)**<br><sub>*The Color of Pomegranates (Sayat Nova), Parajanov's cut, 2014 restoration*, 1969</sub> | Give each item one locked view and put words on cards of their own, with no voice under them. Return one home view between the others at a fixed, shorter hold, and run like items at one equal hold. Change a held view by one slow event or by swapping one seat's occupant on a cut. Switch sound only on a cut. Speak in single lines with long gaps. |

## What's inside

```
art-movements-ux/
├── SKILL.md                   the method: stages, lock rules, guardrails, templates
├── CHANGELOG.md               every correction made after checking the real works
├── references/
│   ├── library.md             85 artist processes (opened in Stages 2–3 only)
│   ├── principles.md          UI problems → processes, calibration ranges, tensions
│   ├── 01-bauhaus/ … 17-futurism/   one full study per artist
│   ├── time/                  time-based companions: own library.md, process-music/, visual-music/, titles-montage/, tableau-cinema/
│   ├── WORKED-EXAMPLE-rail.md
│   ├── EXPLORATION-EXAMPLE.md
│   ├── worked-example/        kit.css, brand-book.html, home.html, send.html
│   └── BRIEF.md               the research brief each study was written to
├── assets/works/             one thumbnail per artist, credits.json
└── scripts/
    ├── triads.py
    ├── measure_palette.py
    └── requirements.txt
```

## Provenance

Entries were written from museum, foundation and scholarly sources, then checked against open-access images of the key works where they could be obtained. Hex values are measured samples, kept only for strict studies and homage; a kit takes its hues from your brand or your case. Music studies were measured from recordings and read from scores and spectrograms; nobody listened to them. Film studies were measured from transfers and read frame by frame. Where a work could not be obtained, the entry says so.

## Image credits

Thumbnails illustrate the commentary on each artist's method. Copyrighted works are shown small, credited to their rights holders.

<details>
<summary>All 105 works, sources and licenses</summary>

| Artist | Work | License | Source |
|---|---|---|---|
| Josef Albers | [Studies for Homage to the Square (installation view, Tate Modern), 1950s–1960s](https://commons.wikimedia.org/wiki/File:Josef_Albers%27_Studies_for_Homage_to_the_Square.jpg) | © The Josef and Anni Albers Foundation / ARS, small thumbnail for commentary (photo CC BY 2.0) | Photo: Selena N. B. H., via Wikimedia Commons |
| Herbert Bayer | [universal alphabet (proof), 1925](https://collections.vam.ac.uk/item/O1348589) | © Herbert Bayer estate / VG Bild-Kunst, small thumbnail for commentary | Victoria and Albert Museum, London |
| Wassily Kandinsky | [Composition VIII, 1923](https://commons.wikimedia.org/wiki/File:37.262_ph_web-1.jpg) | Public domain | Solomon R. Guggenheim Museum, via Wikimedia Commons |
| Paul Klee | [Ad Parnassum, 1932](https://commons.wikimedia.org/wiki/File:Ad_Parnassum,_Paul_Klee_(1932,_274).jpg) | Public domain | Kunstmuseum Bern, via Wikimedia Commons |
| László Moholy-Nagy | [Composition A.XX, 1924](https://commons.wikimedia.org/wiki/File:Laszlo_moholy-nagy,_composizione_A.XX,_1924.JPG) | Public domain (artwork); photo CC BY 3.0 | Photo: Sailko, via Wikimedia Commons (Centre Pompidou) |
| Piet Mondrian | [Composition C (No. III) with Red, Yellow and Blue, 1935](https://commons.wikimedia.org/wiki/File:Composition_C_(No.III)_with_Red,_Yellow_and_Blue_-_Mondrian_(1935).jpg) | CC BY-SA 4.0 | Photo: Egrabczewski, via Wikimedia Commons (Tate) |
| Theo van Doesburg | [Simultaneous Counter-Composition, 1929–30](https://commons.wikimedia.org/wiki/File:Simultaneous_Counter-Composition_1929-30_Theo_van_Doesburg.jpg) | Public domain | Museum of Modern Art, via Wikimedia Commons |
| Gerrit Rietveld | [Red Blue Chair, 1918 (painted c. 1923)](https://collections.vam.ac.uk/item/O142927) | © Gerrit Rietveld estate / Pictoright, small thumbnail for commentary | Victoria and Albert Museum, London |
| Bart van der Leck | [Composition 1917 No. 4 (Leaving the Factory), 1917](https://www.krollermuller.nl/en/collection/bart-van-der-leck-composition-1917-no-4-leaving-the-factory-km-100-312) | © Bart van der Leck estate / Pictoright, small thumbnail for commentary | Kröller-Müller Museum, Otterlo |
| Vilmos Huszár | [Vignet voor De Stijl (De Stijl masthead design), 1917](https://www.centraalmuseum.nl/en/collection/27425-vignet-voor-de-stijl-vilmos-huszar) | © Vilmos Huszár estate, small thumbnail for commentary | Centraal Museum, Utrecht |
| Kazimir Malevich | [Suprematist Composition: Airplane Flying, 1915](https://commons.wikimedia.org/wiki/File:Suprematist_Composition_-_Airplane_Flying_(Malevich,_1915).jpg) | Public domain | Museum of Modern Art, via Wikimedia Commons |
| El Lissitzky | [Beat the Whites with the Red Wedge, 1919](https://commons.wikimedia.org/wiki/File:Beat_the_Whites_with_the_Red_Wedge.jpg) | Public domain | Wikimedia Commons |
| Alexander Rodchenko | [Lengiz: Books in All Branches of Knowledge (poster), 1924](https://en.wikipedia.org/wiki/File:1924_Poster_by_Alexander_Rodchenko,_showing_Lilya_Brik_saying_in_Russian_Books_(Please)_in_all_branches_of_knowledge.jpg) | © A. Rodchenko estate, small thumbnail for commentary | English Wikipedia file page |
| Lyubov Popova | [Painterly Architectonic, 1917](https://commons.wikimedia.org/wiki/File:NY_Moma_popova_architectonic.JPG) | Public domain | Museum of Modern Art, via Wikimedia Commons |
| Varvara Stepanova | [Chevron flannel, Tsindel factory, 1924](https://collections.vam.ac.uk/item/O1371413) | © Varvara Stepanova estate, small thumbnail for commentary | Victoria and Albert Museum, London |
| Josef Müller-Brockmann | [Beethoven, Tonhalle Zürich (poster), 1955](https://commons.wikimedia.org/wiki/File:Josef_M%C3%BCller-Brockmann._beethoven_poster(1955).jpg) | © Josef Müller-Brockmann estate, small thumbnail for commentary | Wikimedia Commons |
| Armin Hofmann | [Henry Moore and Oskar Schlemmer exhibition (poster), 1955](https://collections.vam.ac.uk/item/O121807/) | © Armin Hofmann estate, small thumbnail for commentary | V&A |
| Emil Ruder | [Typographische Monatsblätter No. 10 (cover), 1961](https://fontsinuse.com/uses/18507/typographische-monatsblaetter-1961-no-10) | © Emil Ruder estate, small thumbnail for commentary | Fonts In Use |
| Karl Gerstner | [kalte Kunst? (book cover), 1957](https://commons.wikimedia.org/wiki/File:Karl_Gerstner_Kalte_Kunst_1957.jpg) | © Karl Gerstner estate, small thumbnail for commentary | Wikimedia Commons |
| Wim Crouwel | [New Alphabet, 1967](https://commons.wikimedia.org/wiki/File:NewAlphabetSpec2.png) | © Wim Crouwel estate, small thumbnail for commentary | Wikimedia Commons |
| Le Corbusier | [Villa Savoye, Poissy, 1928–31](https://en.wikipedia.org/wiki/File:VillaSavoye.jpg) | CC BY-SA 3.0 (photo) | Wikipedia |
| Ludwig Mies van der Rohe | [Barcelona Pavilion (1986 reconstruction), 1929](https://commons.wikimedia.org/wiki/File:The_Barcelona_Pavilion,_Barcelona,_2010.jpg) | CC BY 3.0 | Ashley Pomeroy, Wikimedia Commons |
| Frank Lloyd Wright | [Tree of Life window, Darwin D. Martin House (Princeton University Art Museum), 1904](https://commons.wikimedia.org/wiki/File:Tree_of_Life_window_for_the_Darwin_D._Martin_House,_by_Frank_Lloyd_Wright,_American,_1904,_glass,_brass_-_Princeton_University_Art_Museum_-_DSC06964.jpg) | Public domain | Daderot, Wikimedia Commons |
| Alvar Aalto | [Paimio Sanatorium, 1929–33](https://commons.wikimedia.org/wiki/File:Paimio_Sanatorium.jpg) | CC BY 2.0 | Leon Liao, Wikimedia Commons |
| Luis Barragán | [Casa Gilardi, Mexico City (street facade), 1975–77](https://commons.wikimedia.org/wiki/File:Casa_Gilardi_de_Luis_Barrag%C3%A1n,_2024.jpg) | CC BY-SA 4.0 | TSolange, Wikimedia Commons |
| Katsushika Hokusai | [Under the Wave off Kanagawa (The Great Wave), c. 1830–32](https://commons.wikimedia.org/wiki/File:Tsunami_by_hokusai_19th_century.jpg) | Public domain | Metropolitan Museum of Art, via Wikimedia Commons |
| Tadao Ando | [Church of the Light, Ibaraki, 1989](https://commons.wikimedia.org/wiki/File:Ibaraki_Kasugaoka_Church_light_cross.jpg) | CC BY-SA 3.0 | Bergmann, Wikimedia Commons |
| Kenya Hara | [White (book, Lars Müller), 2009](https://a-g-i.org/user/kenyahara/) | © Kenya Hara, small thumbnail for commentary | AGI |
| Ikko Tanaka | [Nihon Buyo (poster), 1981](https://collections.vam.ac.uk/item/O1161237/nihon-buyo-poster-tanaka-ikko/) | © Ikko Tanaka estate, small thumbnail for commentary | V&A |
| Kazuyo Sejima (SANAA) | [21st Century Museum of Contemporary Art, Kanazawa, 2004](https://commons.wikimedia.org/wiki/File:Curved_glass_facade_of_the_21st_Century_Museum_of_Contemporary_Art,_Kanazawa,_September_2024.jpg) | CC BY-SA 4.0 | NevinThompson, Wikimedia Commons |
| Alphonse Mucha | [Gismonda (Sarah Bernhardt), 1894–95](https://commons.wikimedia.org/wiki/File:Alphonse_Mucha_-_Poster_for_Victorien_Sardou%27s_Gismonda_starring_Sarah_Bernhardt.jpg) | Public domain | Alphonse Mucha; restoration by Adam Cuerden, Wikimedia Commons |
| Gustav Klimt | [The Kiss, 1908–09](https://commons.wikimedia.org/wiki/File:The_Kiss_-_Gustav_Klimt_-_Google_Cultural_Institute.jpg) | Public domain | Belvedere, Vienna, via Google Arts & Culture / Wikimedia Commons |
| Antoni Gaudí | [Casa Batlló facade, 1904–06](https://commons.wikimedia.org/wiki/File:Casa_Batll%C3%B3_01.jpg) | CC BY-SA 3.0 | Bernard Gagnon, Wikimedia Commons |
| Josef Hoffmann | [Palais Stoclet, Brussels, 1905–11](https://commons.wikimedia.org/wiki/File:Palais_Stoclet,_vue_ensemble.JPG) | CC BY-SA 3.0 | Busoni, Wikimedia Commons |
| Charles Rennie Mackintosh | [Glasgow School of Art, north front, 1897–99 / 1907–09](https://commons.wikimedia.org/wiki/File:Wfm_glasgow_school_of_art.jpg) | CC BY-SA 3.0 | John a s, Wikimedia Commons |
| Donald Judd | [Untitled (stack), 1980](https://www.tate.org.uk/art/artworks/judd-untitled-t03087) | © Judd Foundation, small thumbnail for commentary | Tate |
| Agnes Martin | [Morning, 1965](https://www.tate.org.uk/art/artworks/martin-morning-t01866) | © Estate of Agnes Martin, small thumbnail for commentary | Tate |
| Dan Flavin | [untitled (Marfa project), 1996–2000](https://chinati.org/collection/dan-flavin/) | © Stephen Flavin, small thumbnail for commentary | Chinati Foundation |
| James Turrell | [The Color Inside (Skyspace), 2013](https://landmarks.utexas.edu/artwork/color-inside) | © James Turrell, small thumbnail for commentary | Landmarks, The University of Texas at Austin; photo Paul Bardagjy |
| Sol LeWitt | [Six Geometric Figures (+ Two) (Wall Drawings), 1980–81](https://www.tate.org.uk/art/artworks/lewitt-six-geometric-figures-two-wall-drawings-t03100) | © Estate of Sol LeWitt, small thumbnail for commentary | Tate |
| Bridget Riley | [Movement in Squares, 1961](https://artscouncilcollection.org.uk/artwork/movement-squares) | © Bridget Riley, small thumbnail for commentary | Arts Council Collection, Southbank Centre |
| Victor Vasarely | [Vega-Nor, 1969](https://buffaloakg.org/artworks/k196929-vega-nor) | © Estate of Victor Vasarely, small thumbnail for commentary | Buffalo AKG Art Museum |
| Carlos Cruz-Diez | [Physichromie No. 113, 1963, reconstructed 1976](https://www.tate.org.uk/art/artworks/cruz-diez-physichromie-no-113-t02094) | © Carlos Cruz-Diez estate, small thumbnail for commentary | Tate |
| Jesús Rafael Soto | [Cardinal, 1965](https://www.tate.org.uk/art/artworks/soto-cardinal-t00793) | © Estate of Jesús Rafael Soto, small thumbnail for commentary | Tate |
| Julio Le Parc | [Continual Mobile, Continual Light, 1963](https://www.tate.org.uk/art/artworks/le-parc-continual-mobile-continual-light-t00678) | © Julio Le Parc, small thumbnail for commentary | Tate |
| Wolfgang Weingart | [Kunsthalle Basel, Kunstkredit 76/77 (poster), 1977](https://collections.vam.ac.uk/item/O1155283/) | © Wolfgang Weingart estate, small thumbnail for commentary | V&A |
| Ettore Sottsass | [Carlton room divider (Memphis), 1981](https://commons.wikimedia.org/wiki/File:Ettore_sottsass_per_memphis_srl.,_libreria_carlton,_milano_1981.jpg) | CC BY 3.0 (photo) | Wikimedia Commons |
| April Greiman | [Design Quarterly #133, "Does It Make Sense?", 1986](https://commons.wikimedia.org/wiki/File:DQ133.jpg) | CC BY-SA 4.0 (photo) | Wikimedia Commons |
| David Carson | [National Theatre 50th anniversary (poster), 2013](https://collections.vam.ac.uk/item/O1364133/) | © David Carson, small thumbnail for commentary | V&A |
| Paula Scher | [National Theatre 50th anniversary (poster), 2013](https://collections.vam.ac.uk/item/O1364138/) | © Paula Scher, small thumbnail for commentary | V&A |
| Ernst Haeckel | [Kunstformen der Natur, Tafel 4: Diatomea, 1899](https://commons.wikimedia.org/wiki/File:Haeckel_Diatomea.jpg) | Public domain | Ernst Haeckel, via Wikimedia Commons |
| Karl Blossfeldt | [Urformen der Kunst, Plate 54: Adiantum pedatum, 1928](https://commons.wikimedia.org/wiki/File:Karl_Blossfeldt_Adiantum_pedatum_1928.jpg) | Public domain | Karl Blossfeldt, via Wikimedia Commons |
| Frei Otto | [Roofs of the Olympic Park, Munich (with Behnisch & Partner), 1968-72](https://commons.wikimedia.org/wiki/File:Olympic_Roof_Munich,_July_2018_-02.jpg) | CC BY-SA 4.0 | Martin Falbisoner, Wikimedia Commons |
| Barbara Hepworth | [Pelagos, 1946](https://www.tate.org.uk/art/artworks/hepworth-pelagos-t00699) | © Bowness, small thumbnail for commentary | Tate |
| Nervous System | [Hyphae series, 2011](https://n-e-r-v-o-u-s.com/pressKit/hyphaeLamp.html) | © Nervous System, small thumbnail for commentary | Nervous System |
| Eliel Saarinen | [Saarinen House, dining room, 1928–30](https://cranbrookartmuseum.org/artwork/eliel-saarinen-saarinen-house-dining-room/) | © Cranbrook Art Museum, small thumbnail for commentary | Cranbrook Art Museum |
| Eero Saarinen | [Tulip (Pedestal) armchair, Model 150, 1955–56](https://www.brooklynmuseum.org/opencollection/objects/1588) | © Eero Saarinen estate / Knoll, small thumbnail for commentary | Brooklyn Museum |
| Charles and Ray Eames | [ESU 421-C (Eames Storage Unit), 1949–50](https://collections.vam.ac.uk/item/O70986/) | © Eames Office LLC, small thumbnail for commentary | V&A |
| Florence Knoll | [Paste-up for Cowles Publications offices, c. 1961–62](https://knoll.com/story/shop/the-planning-unit) | © Knoll, Inc., small thumbnail for commentary | Knoll Archive |
| Harry Bertoia | [Diamond chair (model 421), 1952](https://commons.wikimedia.org/wiki/File:Diamond_Chair_-_Harry_Bertoia_MNAM.jpg) | © Harry Bertoia Foundation, small thumbnail for commentary | Wikimedia Commons (Centre Pompidou) |
| Leonardo da Vinci | [The muscles of the shoulder and arm (RCIN 919003), c. 1510–11](https://col.rct.uk/collection/919003/the-muscles-of-the-shoulder-and-arm-and-the-bones-of-the-neck) | Public domain | Royal Collection Trust, via Wikimedia Commons |
| Piero della Francesca | [Flagellation of Christ, c. 1455–60](https://en.wikipedia.org/wiki/Flagellation_of_Christ_(Piero_della_Francesca)) | Public domain | Galleria Nazionale delle Marche, via Web Gallery of Art |
| Leon Battista Alberti | [Palazzo Rucellai, Florence, c. 1446–51](https://commons.wikimedia.org/wiki/File:Palazzo_Rucellai_2018.jpg) | Public domain (work); photo via Wikimedia Commons | Wikimedia Commons |
| Albrecht Dürer | [Constructed capitals K and L, Underweysung der Messung, 1525](https://archive.org/details/vnderweysungderm00drer) | Public domain | Getty Research Institute, via Internet Archive |
| Andrea Palladio | [Villa Rotonda, I quattro libri dell'architettura, Book II, 1570](https://archive.org/details/HArteR07T25) | Public domain | Internet Archive |
| Steve Reich | [Pendulum Music (handwritten text score), 1968](https://exhibits.library.utoronto.ca/items/show/29575) | © Steve Reich / Universal Edition, small thumbnail for commentary | University of Toronto Libraries, online exhibits |
| Philip Glass | [Einstein on the Beach, Knee Play 3 (manuscript fragment), 1975–76](https://miskatonic.org/2012/07/08/knee-play-3) | © Philip Glass / Dunvagen Music Publishers, small thumbnail for commentary (photograph by William Denton, site text CC BY 4.0) | Miskatonic University Press (William Denton), photographed from Einstein on the Beach, ed. Vicky Alliata, 1976 |
| Arvo Pärt | [Für Alina (autograph, first page), 1976](https://www.arvopart.ee/en/arvo-part/work/477/) | © Arvo Pärt / Universal Edition; scan © Arvo Pärt Centre, small thumbnail for commentary | Arvo Pärt Centre (arvopart.ee) |
| Brian Eno | [Music for Airports (back-cover graphic scores), 1978](https://musicbrainz.org/release/38f225c8-135a-4434-a410-5049ee285c70) | © Brian Eno / E.G. Records, small thumbnail for commentary | Cover Art Archive / MusicBrainz (Japanese Polydor LP MPF 1229 scan) |
| John Cage | [Fontana Mix (score materials superimposed), 1958](https://indeterminacy.ac.uk/?p=2636) | © Henmar Press / C. F. Peters (John Cage), small thumbnail for commentary | The Future of Indeterminacy, indeterminacy.ac.uk |
| Oskar Fischinger | [An American March (graphic notated score), c. 1939–41](https://www.centerforvisualmusic.org/Fischinger/OFProcess.htm) | © Center for Visual Music, small thumbnail for commentary | Center for Visual Music (gift of Fischinger Trust) |
| Norman McLaren | [Synchromy (film frame), 1971](https://www.youtube.com/watch?v=_UA40sL06sU) | © National Film Board of Canada, small thumbnail for commentary | National Film Board of Canada (NFB YouTube channel) |
| Len Lye | [A Colour Box (film frame), 1935](https://www.youtube.com/watch?v=fOEqTwwkB3Y) | © Len Lye Foundation / rights holder, small thumbnail for commentary | YouTube transfer by optimisticwombatninja08 |
| Mary Ellen Bute | [Synchromy No. 4: Escape (film frame), 1937–38](https://www.youtube.com/watch?v=hwIMQcDldu0) | © Estate of Mary Ellen Bute / Center for Visual Music, small thumbnail for commentary | YouTube, Visual Music // Música Visual (Unseen Cinema transfer, courtesy Anthology Film Archives) |
| John Whitney | [Arabesque (film frame), 1975](https://www.youtube.com/watch?v=cxkbScwt77g) | © Whitney Editions / the estate of John Whitney, small thumbnail for commentary | YouTube, Gorkab (LaserDisc transfer) |
| Pablo Picasso | [Guitar, Sheet Music, and Glass, 1912](https://www.wikiart.org/en/pablo-picasso/guitar-sheet-music-and-wine-glass-1912) | © Succession Picasso, small thumbnail for commentary | WikiArt (work: McNay Art Museum, San Antonio, 1950.112) |
| Georges Braque | [Fruit Dish and Glass, 1912](https://www.metmuseum.org/art/collection/search/490612) | © Georges Braque / ARS, New York / ADAGP, Paris, small thumbnail for commentary | The Metropolitan Museum of Art (Leonard A. Lauder Cubist Collection, 2016.237.33); image via WikiArt |
| Juan Gris | [Fantômas, 1915](https://commons.wikimedia.org/wiki/File:Juan_Gris,_Fant%C3%B4mas,_1915,_NGA_56101.jpg) | CC0 | National Gallery of Art, Washington, via Wikimedia Commons |
| Fernand Léger | [The City (La Ville), 1919](https://commons.wikimedia.org/wiki/File:Fernand_L%C3%A9ger,_1919,_The_City_(La_Ville),_oil_on_canvas,_231.1_x_298.4_cm,_Philadelphia_Museum_of_Art.jpg) | Public domain | Philadelphia Museum of Art (A. E. Gallatin Collection), via Wikimedia Commons |
| Sonia Delaunay | [La Prose du Transsibérien, with Blaise Cendrars (detail), 1913](https://otago.ourheritage.ac.nz/items/show/8510) | © Pracusa (Sonia Delaunay), small thumbnail for commentary | OUR Heritage, University of Otago (scan of the 2008-09 Beinecke / Yale University Press facsimile, 1913 sheet) |
| The Topkapı Scroll masters | [Topkapı Scroll, panel 28 (Necipoğlu cat. no. 28): three superimposed layers, black strapwork, red-dotted polygons, orange large-scale pattern, late 15th or 16th century](https://commons.wikimedia.org/wiki/File:Panel29.JPG) | Public domain | Wikimedia Commons; original Topkapı Palace Museum Library, MS H. 1956 |
| The Nasrid workshops at the Alhambra | [Mirador de Lindaraja, entrance jamb: tile dado, inscription bands, carved stucco and muqarnas, c. 1362-1391 (reign of Muhammad V)](https://commons.wikimedia.org/wiki/File:Alhambra_Mirador_of_Lindaraja_DSCF6953.jpg) | CC BY-SA 4.0 | R Prazeres, Wikimedia Commons |
| Ibn al-Bawwab | [Qur'an of Ibn al-Bawwab, f.9v (Commons f.9b): headings for chapters 1 and 2 with text, verse markers and marginal medallions, Chester Beatty Is 1431, 1000-01 (AH 391)](https://commons.wikimedia.org/wiki/File:Headings_for_Chapter_1,_al-Fatiha,_and_for_Chapter_2,_al-Baqara_(CBL_Is_1431,_f.9b).jpg) | Public domain | Chester Beatty, Dublin, via Wikimedia Commons |
| Qavam al-Din Shirazi | [Gawhar Shad mausoleum, Herat: painted squinch-net vault seen from below, 1417-38 (mausoleum c. 1432)](https://commons.wikimedia.org/wiki/File:2009_Musalla_Complex_Herat_Afghanistan_4112214896.jpg) | CC BY-SA 2.0 | Photo: Marius Arnesen, via Wikimedia Commons |
| Mimar Sinan | [Selimiye Mosque, Edirne: dome on eight arches, seen from below, 1568-1575](https://commons.wikimedia.org/wiki/File:Interior_of_dome,_Selimiye_Mosque,_Edirne_-_Tarik_Kaan_Muslu.jpg) | CC BY-SA 4.0 | Tarik Kaan Muslu (Tarikkaanmuslu), Wikimedia Commons |
| Claude Monet | [Stacks of Wheat (Sunset, Snow Effect), 1890-91](https://commons.wikimedia.org/wiki/File:Claude_Monet_-_Stacks_of_Wheat_(Sunset,_Snow_Effect)_-_1922.431_-_Art_Institute_of_Chicago.jpg) | Public domain | Art Institute of Chicago (1922.431), via Wikimedia Commons |
| Edgar Degas | [The Dance Lesson, c. 1879](https://www.nga.gov/artworks/93045-dance-lesson) | Public domain | National Gallery of Art, Washington (open access file via Wikimedia Commons) |
| Berthe Morisot | [In the Dining Room, 1886](https://commons.wikimedia.org/wiki/File:Berthe_Morisot,_In_the_Dining_Room,_1886,_NGA_46660.jpg) | Public domain | National Gallery of Art, Washington (Chester Dale Collection, 1963.10.185), via Wikimedia Commons |
| Camille Pissarro | [The Boulevard Montmartre on a Winter Morning, 1897](https://www.metmuseum.org/art/collection/search/437310) | Public domain | The Metropolitan Museum of Art (Open Access) |
| Mary Cassatt | [The Letter, 1890-1891](https://www.nga.gov/artworks/46726-letter) | Public domain | National Gallery of Art, Washington, 1963.10.251 (open access, CC0; cropped to the plate) |
| Umberto Boccioni | [States of Mind II: Those Who Go (second version, MoMA), 1911](https://commons.wikimedia.org/wiki/File:UmbertoBoccioniStatesofMindIIThoseWhoGo1911.jpg) | Public domain (painting); file CC BY-SA 4.0 | Wikimedia Commons |
| Giacomo Balla | [Dynamism of a Dog on a Leash, 1912](https://buffaloakg.org/artworks/196416-dinamismo-di-un-cane-al-guinzaglio-dynamism-dog-leash) | © holder, small thumbnail for commentary | Buffalo AKG Art Museum, 1964:16; © Estate of Giacomo Balla / ARS, New York / SIAE, Rome |
| Filippo Tommaso Marinetti | [Une assemblée tumultueuse. Sensibilité numérique (fold-out), 1919](https://commons.wikimedia.org/wiki/File:A_Tumultuous_Assembly._Numerical_Sensibility_(Une_Assembl%C3%A9e_tumultueuse._Sensibilit%C3%A9_num%C3%A9rique)_published_in_Les_mots_en_libert%C3%A9_futuristes_MET_DP371750.jpg) | CC0 | The Metropolitan Museum of Art, via Wikimedia Commons |
| Fortunato Depero | [Padiglione del Libro / Architettura tipografica, page from Depero Futurista (the bolted book), 1927](https://www.boltedbook.com/page-by-page/) | © Fortunato Depero estate (SIAE), small thumbnail for commentary | Designers & Books / boltedbook.com, with Mart (Rovereto) and CIMA; copy No. 843 |
| Antonio Sant'Elia | [La Città Nuova. Particolare (apartment building with external lifts, gallery and covered passage on three street levels), 1914](https://commons.wikimedia.org/wiki/File:Casa_Sant%27Elia.jpg) | Public domain | Wikimedia Commons |
| Saul Bass | [Anatomy of a Murder, title sequence (frame at the moment the cut-out body is complete and the title lands), 1959](https://www.youtube.com/watch?v=QccJ2L-7DVk) | © Columbia Pictures / Saul Bass estate, small thumbnail for commentary | YouTube, MovieTitles channel (The Movie Title Stills Collection) |
| Pablo Ferro | [Dr. Strangelove or: How I Learned to Stop Worrying and Love the Bomb, main titles (Peter Sellers credit), 1964](https://www.youtube.com/watch?v=e5hX0RdD34s) | © Columbia Pictures, small thumbnail for commentary | YouTube, MovieTitles channel |
| Kyle Cooper | [Se7en (main title sequence, title card frame), 1995](https://www.youtube.com/watch?v=FD7w2l88dl8) | © New Line Cinema, small thumbnail for commentary | YouTube upload (Andrew P. Alderete); title design Kyle Cooper / R/Greenberg Associates |
| Sergei Eisenstein | [Battleship Potemkin, the third of the three stone lions (the risen pose), film 54:49; the three poses are cut at one seat and scale so only the state changes, 1925](https://www.youtube.com/watch?v=a_bkBbrdyyw) | Public domain | Mosfilm (official YouTube channel) |
| Dziga Vertov | [Man with a Movie Camera (Elizaveta Svilova at the editing table, film 23:08), 1929](https://www.youtube.com/watch?v=64jLxgCWukY) | Public domain | YouTube upload of the 1929 VUFKU film (Harry Steiman channel) |
| Wes Anderson | [The Grand Budapest Hotel (Interview with Zero clip): Mr. Mosher appears in the oval window after a whip-tilt up the facade, held before he answers, 2014](https://www.youtube.com/watch?v=fmH0tKU0B4g) | © Twentieth Century Fox / Searchlight Pictures, small thumbnail for commentary | YouTube, SearchlightPictures channel |
| Yasujirō Ozu | [Tokyo Story (Tōkyō monogatari): the corridor held empty after Kyoko has left the frame, 1953](https://www.youtube.com/watch?v=1RV-bnqQdPw) | © Shochiku, small thumbnail for commentary | YouTube (4K Vintage Movie Archive upload) |
| Jacques Tati | [Playtime (the glass apartments at night, two flats in one fixed frame), 1967](https://www.youtube.com/watch?v=PSpmJtc4Tbs) | © Les Films de Mon Oncle / Specta Films C.E.P.E.C., small thumbnail for commentary | YouTube (Vieux Film En Français upload) |
| Chantal Akerman | [Jeanne Dielman, 23, quai du Commerce, 1080 Bruxelles (veal cutlets scene, the empty kitchen held mid-shot), 1975](https://www.youtube.com/watch?v=Ih3nBxjkBH8) | © Paradise Films / Unité Trois, distributed by The Criterion Collection, small thumbnail for commentary | Criterion Collection (YouTube) |
| Sergei Parajanov | [The Color of Pomegranates (Sayat Nova), Parajanov's cut, 2014 restoration, 1969](https://en.wikipedia.org/wiki/The_Color_of_Pomegranates) | © Armenfilm / Hayfilm (restoration: Cineteca di Bologna, The Film Foundation), small thumbnail for commentary | Frame from the 2014 restoration (Cineteca di Bologna, The Film Foundation); film page: Wikipedia |

</details>
