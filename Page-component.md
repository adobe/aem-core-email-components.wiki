Provides the following edit dialog options:
* Main tab
  - Email subject (`jcr:title`)
  - Pre-header (RTE with capability to use the Campaign personalization fields)
  - Description
  - Language + language root
  - Tags
  - HTML ID
* Advanced
  - Cloud configuration
  - Template settings
  - Authentication requirement
  - Export configuration
* Thumbnail

Provides the following page policy (aka design dialog) options:
* Main tab
  - Client libraries
* Styles tab

Requirements:
* Extends the base or core page component.
* Functions with Editable Templates.
* Inlines all CSS into the HTML output on a STYLE element that is then further inlined as STYLE attributes on the individual elements by the CSS inliner rewriter.
* Includes no JS from any of the included clientlibs.
* Pre-header adds the entered content at the top of the page body as follows:<br>`<span style="display: none; …">${page.preheader}</span>`