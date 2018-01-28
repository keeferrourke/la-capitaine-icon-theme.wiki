# Design Guidelines
This document details some guidelines for designing icons for the La Capitaine project.
This document is a work in progress, and is evolving as a set of guidelines are standardized for the project.

## Fonts
Should any icons require text of any kind, you should use a font from the Roboto family:
  * Roboto (Sans Serif; regular or light)
  * Roboto Slab (serif; to be avoided unless there is good reason)
  * Roboto Mono (mono-spaced font)

This is of particular concern to mimetype icons, which usually include a short text-descriptor at the bottom of the image.

## Application icons
When designing a new application icon, be sure to use the provided [template](https://github.com/keeferrourke/la-capitaine-icon-theme/blob/master/.product/template.svg).

Application icons should be sized at 44x44 px, centered on a 48x48 px canvas, with a 2px border. For irregularly sized icons, at least one dimension (x or y) should be 44px (wide or tall).