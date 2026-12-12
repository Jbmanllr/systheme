# What travels with a theme?

A creator likes the way one theme frames a card and the way another sets type. Can they combine the two and predict what will happen to the rest of the screen?

## The recommendation

Start with complete art directions. Let a creator borrow a recognizable decision from one, see precisely what came with it and refine a single exception. **Keep the choice stable even when its visible consequences change.** A compact field can grow taller when the reader enlarges the text.

The strongest reason to build Systheme is the ability to change how things belong together. With exactly the same colors and type, an interface can read as a continuous page, a collection of distinct panels or a sequence of nested sections. A theme should be able to express all three on the same prepared interface.

I recommend testing **nine choices** across the application. Color and typography give it a voice. Composition, framing and spacing organize it. Shape and depth describe surfaces. Emphasis and state styling identify what is actionable or selected. Motion gives transitions a character. Keep surface finishes and graphic assets open to separate refinement. These are hypotheses about what people might borrow. The number of controls and their names remain open.

> The critical distinction is between placing regions on a page and grouping parts inside a component. Let someone take the second without disturbing the first.

## One screen, four edits

Use a familiar project settings page. [GitLab documents a project description](https://docs.gitlab.com/user/project/working_with_projects/#edit-a-project) and [a visibility setting](https://docs.gitlab.com/user/public_access/#change-project-visibility). The test adds a navigation rail, a card containing another group, a long heading, a selected phrase in an unsaved draft and a popup rendered elsewhere in the document. These are experimental conditions. No assumption about GitLab’s markup or keyboard behavior is needed.

**Direction A** has continuous navigation, a header that flows into the body and generous controls. **Direction B** detaches the navigation, divides the header from the body, encloses the nested group and tightens the controls. Both have square corners, flat surfaces, the same words, type and color roles. The same palette can cover different amounts of the page.

Begin with A. Try each edit alone, then compare the result with B.

| Request                                       | What travels                                                                       | What to watch                                                                                     |
| --------------------------------------------- | ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| Detach the sidebar                            | Its relationship to the canvas, including the space that reveals its edge          | The rail may lose width. The cards keep their internal structure.                                 |
| Borrow only B’s framing                       | The header boundary, the inset around the inner group and the clearance each needs | The heading may wrap. The sidebar stays attached and controls stay roomy.                         |
| Tighten the controls                          | Field insets and repeated intervals                                                | Observe the label and its field. They must still read as a pair.                                  |
| Align the title with the text inside the card | The page title’s alignment reference                                               | The title moves even though the card, its padding and every step of the spacing scale stay fixed. |

The revealing combination is **nested, flat, square and compact**. Try it without rounding a corner or adding a shadow. Enclosure and relative intervals can still show which fields belong together. Then enlarge the type. If the heading now appears to label the wrong field, the saved choices survived but the composition failed.

## Design foundations

### Art and perception

A point can attract attention. Repeated points establish an interval. A line can connect two marks or divide a plane. Empty space can do either job too. Before naming theme axes, distinguish the material available to an artist, the relationships the artist constructs and what a viewer perceives.

[Arthur Wesley Dow’s _Composition_](https://gutenberg.org/cache/epub/45410/pg45410-images.html) distinguishes boundaries, the distribution of light and dark masses, and color. [The Met’s account of the Bauhaus curriculum](https://www.metmuseum.org/essays/the-bauhaus-1919-1933) adds materials and formal relationships to color study. These teaching traditions suggest a useful exercise. Remove hue from a screen. Does the distribution of light and dark still place attention where the task requires it?

In [Josef Albers’s nested squares](https://artmuseum.princeton.edu/art/stories-perspectives/teach-collections-josef-albers-folder-5-formulation-articulation-volume-1), surrounding colors affect impressions of depth and transparency. In [Mondrian’s _Broadway Boogie Woogie_](https://www.moma.org/audio/196), interruptions in bands of color suggest movement on a still canvas. A solid side panel can dominate a page simply by occupying more area. Rhythm can change while every animation stays off.

[Stephen Palmer’s common-region demonstrations](https://pubmed.ncbi.nlm.nih.gov/1516361/) show how an enclosing contour can compete with proximity. Picture eight equally spaced marks. Draw two boxes around four marks each, then three boxes around two, four and two. No distance between marks changed. This supports a distinct framing choice. It does not tell us whether a particular card is legible or whether people will want to exchange that choice.

**Design implication.** Give people control over boundaries, value relationships, proportions, repetition and accents. Evaluate emphasis, balance, grouping and rhythm in the result. A control labeled “hierarchy” would leave the creator guessing which of those inputs would move.

### Graphic design and typography

A grid answers a question a list of distances cannot answer. Which edges should line up? [Carbon’s grid guidance](https://www.carbondesignsystem.com/building-blocks/foundations/2x-grid/guidelines) shows gutter arrangements for aligning containers or their contents. An editorial layout can maintain a shared text edge even when a panel disappears. A dashboard can prioritize the silhouettes of adjacent panels. A repeated alignment can be part of an identity.

A font choice also carries relationships. In [USWDS’s normalization example](https://designsystem.digital.gov/design-tokens/typesetting/overview/), a nominal 24 px size becomes 22.86 px for Roboto Mono and 25.55 px for Source Sans Pro. The system also adjusts line height. [Its typesetting guidance](https://designsystem.digital.gov/components/typography/) relates line length to leading and proximity to a heading’s meaning. A type pairing should bring its optical adjustments and script support. The creator should still be able to change the contrast between headings and body text.

Treat the following as distinct uses of space. The column determines available line length. Type governs the rhythm within a paragraph. Framing keeps a heading with its group. Spacing sets how tightly repeated items fit. The eye experiences all four as density. A single scale factor would make a poor explanation of what just changed.

### Branding and art direction

[Pentagram’s MIT Media Lab identity](https://www.pentagram.com/work/mit-media-lab) uses a shared seven-by-seven grid to generate distinct marks for 23 research groups. [The Whitney’s identity](https://whitney.org/about/new-identity) uses a W whose geometry responds to nearby art and type. One system holds the grid still. The other lets a mark move. In each, a rule connects different compositions.

[Duolingo’s tab redesign](https://blog.duolingo.com/core-tabs-redesign/) offers a close UI analogy. Its designers varied header sizes by purpose and kept title positions consistent. [Mailchimp’s voice guide](https://styleguide.mailchimp.com/voice-and-tone/) treats the circumstances of the reader as a reason to adjust tone. These are accounts of design intent. They do not measure brand recognition.

**Design implication.** Let an author explain what makes a direction recognizable across screens. Examples include an aligned title, a recurring silhouette, a photographic point of view or a characteristic pace. A theme can carry prepared visual choices. A brand also needs guidance on imagery, illustration, language, tone and moments when restraint matters. A photograph of the actual project and the words of a warning remain content.

### What an identity can preserve

Imagine an identity based on a dark vertical band, a fine horizontal rule and a generous margin around display type. Carry it from the overview to the settings page. The band can mark a navigation region. The rule can separate a heading. The margin can distinguish a display title from a field label. In a compact variation the band can narrow while the title and rule still begin on the same line.

Now borrow an unrelated palette. The hues may change beautifully and the band may lose its weight. Compare the relative lightness and area of the band against the canvas before changing the palette again. This is a useful refinement inside color, independent of hue. It also explains why two directions can use the same swatches and still feel unrelated.

Finally, move the same visual language to a small, single-column view. There may be no room for a vertical band. A designer could preserve the alignment or the repeated rule instead. That judgment calls for an authored alternative where the application supports it. A theme cannot infer which feature of a brand is essential from its token values.

### Web and UI systems

| Documented practice                                                                                                                                                                                                                                         | What it challenges                                                                                                                        |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| [Adobe Spectrum](https://spectrum.adobe.com/foundations/layout-and-structure/spacing/component-spacing) uses density on collections and containers. Individual buttons and fields have different sizing concerns.                                           | A compact table can retain generous buttons. Keep row spacing and internal control size separately refinable.                             |
| [Radix Themes](https://www.radix-ui.com/themes/docs/components/theme) exposes radius, scaling and panel background as separate options. [Fluent’s shape guidance](https://fluent2.microsoft.design/shapes/) treats joins specially.                         | A single radius applied everywhere can leave a notch at a shared edge. Framing determines the join. Shape determines the exposed contour. |
| [Fluent’s material guidance](https://fluent2.microsoft.design/material/) uses opaque surfaces across elevations. [Atlassian’s elevation guidance](https://atlassian.design/foundations/elevation/) distinguishes visual treatments from stacking positions. | A texture can lie flat. A menu can overlap another surface without looking raised. Actual stacking belongs to the application.            |
| [IBM’s icon guidance](https://www.ibm.com/design/language/iconography/ui-icons/design/) allows optical corrections around the drawing.                                                                                                                      | A family of glyphs can travel together with its own corrections. A global stroke width cannot redraw an arbitrary set of symbols well.    |

### UX and attention

[Don Norman’s account of signifiers](https://jnd.org/signifiers-not-affordances/) explains why a visible clue can tell someone where to act. In a [desktop eye-tracking study by Nielsen Norman Group](https://www.nngroup.com/articles/flat-ui-less-attention-cause-uncertainty/), weakening those clues made finding targets harder overall. Three of the nine page pairs showed no gaze-pattern difference. The result supports testing the particular composition. A blanket ban on flat interfaces would exceed the evidence.

Ask what is visible **before, during and after** an action. A menu needs a recognizable trigger, a distinguishable active item and an understandable result. [Carbon’s motion guidance](https://carbondesignsystem.com/elements/motion/overview/) varies motion by purpose, distance and size. Borrowing a calmer transition should preserve the current item, confirmation and keyboard behavior. Hover and animation can reinforce the message. Give the message a persistent visual form too.

## What travels together

A design axis earns its place when a creator can describe a useful exchange, keep the neighboring choices and predict the result on a second screen. It can govern a family of relationships. A CSS property can contribute to several of them.

| Proposed axis       | Borrow as a unit                                                                                             | Leave in place                                                    | Counterexample to check                                                   |
| ------------------- | ------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------- | ------------------------------------------------------------------------- |
| Color               | Foreground and ground pairs, accents, tonal steps, state colors by role and mode                             | Which region exists and which action matters                      | Two whites coincide in light mode. An edit to one should spare the other. |
| Typography          | Faces by role, metric adjustments, weight, scale, leading and appropriate tracking                           | Words, semantic heading levels and control insets                 | A Latin display face lacks Arabic glyphs.                                 |
| Composition         | Alignment references, proportions, margins and gutters between prepared regions                              | Navigation structure, content order and internal grouping         | Detaching a rail must not turn it into a drawer that needs a new action.  |
| Framing             | Which parts share a surface, how it divides, where nesting begins and the clearance needed to read it        | Page placement, field padding, palette, corner character and lift | A divided header looks like the preceding section’s footer.               |
| Spacing             | Room inside controls and intervals in repeated sets, with separate refinements                               | Reading size, line height, region membership and usable targets   | A tight list may still need a large action button.                        |
| Shape               | Silhouettes, exposed corners and how curves relate across sizes                                              | Which parts meet, depth and material                              | Two joined sections acquire a notch.                                      |
| Depth               | How tone, edge and shadow suggest relative planes                                                            | Actual stacking, ability to dismiss and surface texture           | A flat popup merges into its background.                                  |
| Emphasis and states | Filled, outlined or underlined treatments, focus indication and the appearance of hover, press and selection | Action priority, available states, palette and timing             | A selected item is recognizable only while hovered.                       |
| Motion              | Pace, easing, direction and emphasis of existing transitions, including a restrained treatment               | What happens, focus movement and how long work takes              | The current selection disappears as soon as the transition ends.          |

### A choice easy to miss

**Interaction styling** deserves explicit control. Consider two themes with the same palette and motion. One underlines the selected destination, the other fills its whole row. A creator may want to borrow that distinction across navigation and tabs. Test it as a borrowable axis. If people never take the state treatment separately, keep it as a refinement within each direction. The shared system keeps the meaning and availability of every state.

### Two optional extensions

**Finish** covers stroke character, opacity, grain, blur and related surface treatments. Test an opaque raised menu beside a flat translucent panel. The ability to exchange one independently of lift is useful. A universal materials library would also need to preserve contrast against changing backgrounds. Begin with compatible treatments where prepared.

**Graphic language** includes icon families, expressive marks, patterns and decorative illustration. [Google’s identity account](https://design.google/library/evolving-google-identity) shows how a few moving dots can express different stages of an interaction. Their shape is transferable only with the right meanings. Keep recognizable actions and accessible names. Offer compatible prepared assets through CSS tokens. Preserve editorial control over meaningful imagery. [UW–Madison’s guidance on cropping](https://brand.wisc.edu/visual-identity/photography/) explains how a different crop can change a photograph’s meaning.

### Where independence breaks

Suppose B distinguishes a nested panel entirely by shadow. The destination explicitly asks for flat surfaces. Copying that shadow would break the depth choice. Dropping it could erase the group. [Spectrum’s container styles](https://spectrum.adobe.com/foundations/layout-and-structure/containers) illustrate available alternatives, including a boundary, background or interval. [Carbon’s contextual layers](https://carbondesignsystem.com/elements/color/usage/) illustrate how the same role can draw from a different tone at another nesting level.

**Proposed response.** Preserve the requested grouping with a prepared flat treatment using the destination’s colors. Explain the substitution. If the person explicitly wanted that exact shadow, offer the companion depth change separately. When no supported expression keeps the group legible, identify the conflict and retain the last usable presentation. Never rewrite a saved variation to hide the failure.

The same principle applies to geometry. Borrowing a tighter inset can change the curve needed inside it. [Spectrum’s nested corners](https://spectrum.adobe.com/foundations/styles/object-styles/rounding) illustrate the relationship and its optical exceptions. Preserve the chosen shape rule. Show which rendered radii changed as a consequence.

## Competing models

| Model                                         | On the same settings screen                                             | Cost to the creator                                             | Cost to the integrator                                         |
| --------------------------------------------- | ----------------------------------------------------------------------- | --------------------------------------------------------------- | -------------------------------------------------------------- |
| Authored directions only                      | Pick A or B in one step                                                 | A third direction is needed for B’s header with A’s controls    | Every useful combination needs authorship and maintenance      |
| Independent values                            | Copy the rule, fill, insets, joins and spacing one at a time            | Maximum precision, with the burden of reconstructing the design | Expose many styling points and diagnose arbitrary combinations |
| Coordinated effects only                      | Ask for a separate, quieter group and let the system choose the means   | Fast exploration, with uncertainty about what else moved        | Define priorities and exceptions for competing effects         |
| Complete directions with borrowable decisions | Take B’s framing, keep A’s other choices, inspect consequences and undo | Learn the boundaries and track deliberate exceptions            | Prepare relationships once and verify meaningful combinations  |

The fourth option best fits the requested journey. It is also more demanding than a preset library. The smallest version worth comparing could combine composition with framing and leave motion and state styling as authored defaults with refinement. That leaves six exchanges. It sacrifices easy reuse of alignment, interaction cues and pace. The nine-choice proposal gives those three a fair trial without requiring nine decisions to get started.

## Where the studies differ

Each investigation recommends seven choices. Counting them hides the disagreement. The first lets the creator preserve a specific detail. The second tries to prevent a group from losing its only visible boundary. Each protects something valuable.

| Question                     | First investigation                                                 | Independent investigation                                                          | Synthesis for Systheme                                                                                                                       |
| ---------------------------- | ------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| What defines a surface?      | Exchange framing and visual depth separately. Keep finish optional. | Coordinate line, tone, gap, shadow and overlay treatment in one surface choice.    | Offer the whole surface treatment together. Allow framing alone to travel and explicitly handle a missing boundary cue.                      |
| Where does alignment belong? | Begin within framing and observe demand.                            | Keep composition largely with the application and local design.                    | Separate the alignment and proportions of prepared regions. Leave structural changes to the application. This is the least certain addition. |
| What becomes compact?        | Focus on controls and repeated intervals.                           | Adjust openness across containers and collections. Handle control size separately. | Let a compact direction coordinate both. A variation can own only the insets or only the gaps. Preserve the reader’s type size.              |
| What identifies an action?   | Distribute state cues across color, shape and motion.               | Give emphasis and state their own choice.                                          | Favor the second view. Exchanging a filled selection for an underline is a useful independent operation.                                     |
| What can vary freely?        | Retain shape, color, type and motion separately.                    | Keep form, color, type and motion separate, with optical adjustments inside each.  | Keep those choices, with explicit relationships wherever a change affects another result.                                                    |

**Why nine?** Begin with the first study’s seven. Add the second study’s emphasis and state treatment. Add page composition because aligning a page title to a card’s content can change independently of any internal frame. The ninth is an editorial judgment to test. No source establishes an optimal count.

**A decisive comparison.** On paper, draw four ways of distinguishing a group, using a line, tone, a gap or a shadow. Cross these with flat, subtly raised and strongly raised surfaces. Ask which of the twelve combinations retain the intended grouping and which require the designer to repair the result. If failures recur whenever the means and depth diverge, favor the second study’s coordinated surface choice by default. If people can predict and keep unusual combinations without repairs, preserve separate borrowing.

A quiet boundary can be a deliberate artistic choice. Distinguish a preference from a lost capability. Flag a weak visual hierarchy for review. Protect the ability to identify and operate a required control even when someone intentionally removes decoration.

## In a live application

**The common design system** preserves roles, relationships that convey meaning, available actions, states, reading order and operational guarantees. A theme authors how those roles look. A linked variation changes only the choices it owns. A local exception can preserve one continuous header within an otherwise divided theme. Return it to the common choice and check that unrelated edits survive.

**Context** can alter the rendering without becoming a saved exception. Save a variation that tightens only control spacing. Replace the base type pairing. The variation should inherit the new faces and associated metrics. A longer heading can now wrap and move the menu trigger lower. Preserve the selected spacing, allow rows to grow and keep the new location usable.

Try a German compound, then an Arabic heading with a Latin project name. [W3C’s translation examples](https://www.w3.org/International/articles/article-text-size.en.html) show why headings need room to grow. [Arabic layout guidance](https://www.w3.org/TR/alreq/) explains cursive joining. Revisit tracked Latin labels in that script. [Document and input direction](https://www.w3.org/International/questions/qa-html-dir) comes from content and markup. Adapt logical alignment without assuming that every mark, reading habit or image should mirror.

**Runtime continuity** is an existing Systheme requirement. A prepared component must express every supported theme change through CSS tokens in place, including preview, apply, switch and undo. No rebuild, reload, markup edit, remount or component exchange is acceptable. If a desired relationship requires an absent part, name the limit. Initial preparation is a real cost.

[The DTCG Format](https://www.designtokens.org/tr/2025.10/format/) and [Resolver](https://www.designtokens.org/tr/2025.10/resolver/) Community Group reports describe ways to represent values and compose contexts. They leave the semantics of these choices and their rendered quality to the product. [CSS custom properties normally inherit](https://www.w3.org/TR/css-variables-1/#defining-variables) through the element tree. [A portal](https://react.dev/reference/react-dom/createPortal) can place a popup outside the locally themed subtree. Verify the actual popup against the trigger, including after reflow. The choice of CSS framework remains open.

**Cost to watch.** One gesture can affect every visible instance, the contextual preview and its explanation. Measure whether adding a hundred identical cards causes a hundred extra parses of the same theme or repeated configuration reads. Separate that avoidable work from layout and painting. No performance threshold has been established.

### Checks for combinations

The following are selected checks for a WCAG 2.2 AA target, with the criteria’s own scope and exceptions. They cover only part of conformance.

- Exercise [200% text resizing](https://www.w3.org/TR/WCAG22/#resize-text), [reflow at 320 CSS pixels wide](https://www.w3.org/TR/WCAG22/#reflow) for this ordinary vertical page and [applicable text spacing overrides](https://www.w3.org/TR/WCAG22/#text-spacing) separately. The spacing values in the test describe user overrides.
- Check [pointer target size](https://www.w3.org/TR/WCAG22/#target-size-minimum), generally 24 by 24 CSS pixels with exceptions including a specific spacing test. A small glyph can have a generous target.
- Check [text contrast](https://www.w3.org/TR/WCAG22/#contrast-minimum), generally 4.5:1 for normal text and 3:1 for large text. Check [required visual control and state cues](https://www.w3.org/TR/WCAG22/#non-text-contrast) at 3:1 against adjacent colors where applicable. A decorative rule has a different job from the only visible edge identifying a control.
- Require [visible keyboard focus](https://www.w3.org/TR/WCAG22/#focus-visible) and verify that author content does not [entirely obscure a newly focused component](https://www.w3.org/TR/WCAG22/#focus-not-obscured-minimum). Under [forced color adjustment](https://www.w3.org/TR/css-color-adjust-1/#forced-colors-properties), shadows can disappear. Test a persistent focus cue without them.

For this study, also respect [reduced motion](https://www.w3.org/WAI/WCAG22/Techniques/css/C39) and preserve feedback without decorative movement. [Disabling nonessential interaction-triggered motion](https://www.w3.org/TR/WCAG22/#animation-from-interactions) is an AAA criterion.

## How to challenge it

Use the project’s [agreed comparison](https://github.com/Jbmanllr/systheme/issues/7#issuecomment-7641113963). Give the same creator equal exploration time with their usual tools and with Systheme. Record setup separately. Keep the settings page unseen until the transfer test. These are proposed probes, with no user outcomes claimed.

1. **Predict before borrowing.** On an overview, offer unlabeled examples of both directions. Ask the creator to keep the typography, take the inner grouping and leave navigation alone. Ask what will move before revealing the second screen. If people consistently want the rail and inner frame together and never take alignment separately, fold composition into framing. If they repeatedly borrow only materials across screens, elevate finish.
2. **Find a broken relationship.** On the unseen settings page compare a rule alone, unequal intervals alone and both in the flat, square, compact case. Repeat after changing the inherited type pairing and enlarging text. Ask which field belongs to each heading. If a rule alone remains as clear, relax the proposed tie to clearance. If the combined version still confuses people, revise the grouping itself. Compare the live result with the contextual preview in both color modes.
3. **Continue the interrupted action.** Trigger the switch externally so the test itself does not steal focus. In one run, select “first editions” in a draft. Verify the same mounted field, focus, value, selection range and direction. Typing should replace exactly those words. In another run keep a popup open outside the card. Verify its identity, anchor, visible active item and next keyboard action according to the actual widget. Undo and repeat with reduced motion. A remount or lost state disqualifies the integration.

Count directions a person can compare, keep and recover. Record surprises, assistance, repairs and whether the creator would ship the result. A larger vocabulary is justified only if it helps someone make a better choice.

## Evidence and limits

Two independent investigations received the same written brief. Each delegated six inquiries covering art and perception, graphic design and typography, brand identity, web and UI systems, UX and motion, and inclusion and technical limits. Both were asked to derive their own dimensions, compare models on the same screen and attack a tentative split. Knowledge of that split and the shared scenario could bias both. Some sources overlap. Twelve inquiries do not represent twelve observations of creators.

This synthesis uses museum and practitioner accounts for interpretations and intent, perceptual demonstrations for narrow claims about grouping, design manuals for examples of choices in use, and specifications for their stated requirements. The primary-source links sit beside the claims they support. Some original leads were inaccessible or available only as abstracts. Unconfirmed details and claims about universal cultural preferences were excluded.

The settings screen is a thought experiment. The findings leave [the choice of design axes](https://github.com/Jbmanllr/systheme/issues/5) and [the translation of framing across components](https://github.com/Jbmanllr/systheme/issues/18) open. No creator study, live application trial, accessibility audit or performance measurement has been completed here.
