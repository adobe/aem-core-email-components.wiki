# Integrate CSS Styles Inliner code from EL project

## Overview

This document is intended to provide information about how CSS styles inliner service work and what its expected behavior is.

## Technical details

The entry point is the class **StylesInlinerService**/**Impl**. Its core is derived from Eli Lilly project source code.

Execution can be invoked by calling the _getHtmlWithInlineStyles()_ method, which takes the following arguments:
1. resourceResolver: **org.apache.sling.api.resource.ResourceResolver** object, used to retrieve external CSS stylesheets.
2. html: the actual HTML;
3. styleMergerMode: enum **StyleMergerMode**, which identifies the 3 ways of merging pre-existing style on HTML components with that which comes with CSS stylesheets.
and simply returns a **String**, which contains the HTML page where all the CSS rules have been inlined, with a "style" tag with all unmatched or non-inlinable rules(media queries, pseudo-selectors...).

StyleMergerMode can have 3 different values, which are:
1. _PROCESS_SPECIFICITY_: conflicting CSS properties with higher CSS specificity (see [CSS specificity](https://developer.mozilla.org/en-US/docs/Web/CSS/Specificity) are kept, non-conflicting properties are always added, styles already present in HTML components are inserted at the end of the "style" property (to override overlapping properties that comes from CSS stylesheet).
2. _IGNORE_SPECIFICITY_: conflicting CSS properties are always overridden, non-conflicting properties are always added, styles already present in HTML components are inserted at the beginning of the "style" property.
3. _ALWAYS_APPEND_: all properties are always added (ignoring duplication), styles already present in HTML components are inserted at the beginning of the "style" property.

The main actors involved in execution are:
1. **StyleExtractor**: utility that extracts CSS from external links **and** from internal style tag.
2. **StyleSpecificityFactory**: utility that calculates the CSS specificity of each CSS rule.
3. **StyleTokenizer**: utility that parses the CSS file, splitting it into a list of **StyleToken** objects. Every StyleToken contains a single CSS rule, along with its selectors, properties and CSS specificity.
4. **StyleTokenFactory**: utility that simplifies **StyleToken**s handling (creation and update).
5. **StyleMerger**: utility that merges CSS style already present in HTML components with that coming from CSS stylesheet. Its behavior can be selected from 3 different modes.

Execution is automatically triggered by a filter (**StylesInlinerFilter**) that processes **only** email pages displayed with wcmmode=disabled option; in that case, the style merger mode option can be selected using EmailPage page properties ("Style merger mode" field, default value: _PROCESS_SPECIFICITY_). 

## Execution steps
1. The HTML document is parsed using Jsoup (see [Jsoup](https://jsoup.org/)) 
2. The CSS style is retrieved by **StyleExtractor**
3. The CSS style is parsed by **StyleTokenizer**
4. Style is merged with HTML components by **StyleMerger**
5. If there are CSS rules unmatched or non-inlinable, are added to the resulting HTML page in "style" tag
5. Result is returned
6. If any error occurs during these steps, a **StylesInlinerException** is thrown (it will wrap the original exception/error)

## Tests and coverage
There are multiple jUnit classes that cover the features requested for the CSS Styles Inliner. The code coverage (retrieved from Intellij Idea Coverage window) is:
1. Class: 88%
2. Method: 89%
3. Lines: 92%