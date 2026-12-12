# What follows when Paper changes?

**Try two edits in the trial.** First change a shared font size. Then switch Paper to another typography set. Two designs can share a value yet require someone to repeat the second choice.

On one screen of cards, keep the typography, borrow another palette and compare square with rounded corners. Save the rounded result as **Paper** with 16 px of padding. Give **Paper Compact** 8 px. When Paper’s text grows from 16 to 18 px, a linked variation should show 18 px text and retain 8 px padding.

## WordPress Site Editor

**On the site.** With a block theme offering a [color variation](https://wordpress.org/documentation/article/styles-overview/) in WordPress 6.6 or later, switch colors alone. For cards built as [Group blocks](https://wordpress.org/documentation/article/group-block/), compare the two radii in sequence and reduce padding. Changing the Group defaults in Styles affects Groups across the site.

**After saving.** A theme author can supply named [style variations](https://developer.wordpress.org/themes/global-settings-and-styles/style-variations/) as files. WordPress copies their settings into the database on selection. If Compact contains a copy of Paper’s font size, editing Paper’s file leaves that copy unchanged. To pick up a revised Compact file, switch away and back. For inheritance, a developer can instead make Paper the parent theme and override only padding in a [child theme](https://developer.wordpress.org/themes/advanced-topics/child-themes/). In that setup, changes to Paper’s default typography reach Compact. [Saved user choices](https://developer.wordpress.org/themes/core-concepts/global-settings-and-styles/) still take precedence.

## Figma Design

**On the canvas.** [Bind the card properties](https://help.figma.com/hc/en-us/articles/15343107263511-Apply-variables-to-designs) to variables. With separate palette and corner collections, [switch modes](https://help.figma.com/hc/en-us/articles/15343816063383-Modes-for-variables) independently on the same frame. Keep font size and padding together in a Paper collection.

**After saving.** A new mode copies the first column’s values. A copied literal font size needs a second edit. With edit access on Enterprise, Government or Education (K–12), [extend Paper](https://help.figma.com/hc/en-us/articles/36346281624471-Extend-a-variable-collection) as Paper Compact and override padding alone. The extension inherits 18 px text. Resetting that override restores Paper’s padding. This links one collection. The guide does not describe saving every frame choice as a single linked theme.

An explicit mode on a child frame stays fixed when its parent switches modes. Set it to [Auto](https://help.figma.com/hc/en-us/articles/15343816063383-Modes-for-variables) to follow the parent again.

## Tokens Studio for Figma

**In the plugin.** Apply [tokens to the card](https://docs.tokens.studio/debug/inspect-tokens) and keep typography active while switching palette and radius sets independently. [Creating named themes](https://docs.tokens.studio/get-started/pro-licence) requires Team or higher. Free users can switch existing themes.

**After saving.** [Save two combinations](https://docs.tokens.studio/manage-themes/simple-switch-guide) with the same base sets. In Compact, enable one extra set below the base sets. Give it just one token with the same padding name and a value of 8 px. [The lowest enabled set wins](https://docs.tokens.studio/manage-tokens/token-sets/) for a repeated name. Both combinations use the updated 18 px font size. If Paper switches to a different typography set, plan to repeat that selection in Compact. The guide documents shared sets but gives no guarantee that one saved combination follows another.

## What to verify in the application

The Figma workflows above preview a design file. Checking the result in a running application requires a separate integration, for example by [transforming the theme files into code](https://docs.tokens.studio/manage-themes/themes-overview). Ask the person to predict both edits before trying them on their own content. Record repeated choices and trips between tools. If their existing workflow already handles both edits in place, test where else they lose time. Documentation alone cannot establish ease or preference.
