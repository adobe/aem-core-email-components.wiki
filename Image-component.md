Simple image element.

Provides the following edit dialog options:
* Asset tab
* Metadata tab
  - Image is decorative (when checked, adds `role="presentation"` to the `img` element)
  - Alternate text (with an option to get it from DAM)
  - Link (adds `<a href>`)
  - Width (in pixels)
  - Scale image to available width (when checked, adds `style="width: 100%;"`)
  - HTML ID

Provides the same page policy (aka design dialog) options as the core image component, minus the smart and lazy loading options with responsive resizing.

Requirements:
* The image must not require any JavaScript on the publish instance.
* It must allow specifying a width in pixels and it will compute the corresponding height in pixel for the HTML output.