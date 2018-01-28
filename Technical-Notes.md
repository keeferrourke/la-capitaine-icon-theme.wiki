# Supported Environments
La Capitaine is an SVG icon theme for modern desktop environments including GNOME, MATE, KDE, XFCE and Budgie.

La Capitaine does not support older environments that do not support SVG themes properly. Environments like Windowmaker are known not to display icons correctly without the icons being rasterized in advance. In the future, a script may be provided to rasterize the SVGs to various appropriate sizes, but at the moment this is beyond the scope of this project. If you insist on using an unsupported environment, you'll have to rasterize these images yourself and write a new theme index. This is possible using Inkscape.

If you've come here asking for support on Windows machines, you're out of luck. It may be possible to use this on a Mac, but I honestly have no idea.

# Good SVG Markup Practices
- Design to the [SVG Tiny 1.2](https://www.w3.org/TR/SVGMobile12/) as [supported by Qt](https://doc.qt.io/qt-5/svgrendering.html).
  - `ClipPath` of a non-`rect` is not supported.
- Clean up Inkscape junk after designing in a plain text editor.
  - Remove `<metadata>` and everything in it.
  - `viewBox` in `<svg>` (viewBox shouldn't be needed for icons).
  - Remove unneeded `id` attributes in `defs`, `stop`, `path`, `circ`, `rect`, etc.
  - Remove unneeded `stroke-opacity`, `stroke`, `fill-opacity`, `stroke-linecap`, `stroke-linejoin`, `stroke-miterlimit`, `stroke-dasharray`, etc.
  - Remove unneeded `<g>`.
  - Remove unneeded `transform` attributes.
- Simplify SVG markup
  - Change all `#XXYYZZ` to `#XYZ`.
  - Change CSS `style` attributes to XML attributes (eg. `style="fill:#FF0"` to `fill="#FF0"`).
  - If possible, use `objectBoundingBox` (default) instead of `userSpaceOnUse` for gradient units.
  - If possible, redraw `path` using `circle`, `polyline`, `rect`, or `polygon`.
  - If possible, manually write `path` shapes.
  - If possible, make widths, heights, positions into integers or round to nearest 0.5 or 0.25 to keep everything consistent, symmetrical and generally nice.