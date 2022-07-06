# HTML inliner

## Overview

This document is intended to provide information about how HTML inliner utility works and what its expected behaviour is.

## Technical details

The HTML inliner class is **HtmlAttributeInliner**. It is a simple utility class that can create HTML attributes when certain CSS selectors are present and targeted by his specific configuration (**HtmlInlinerConfiguration**).

It exposes only one public method, _process_, which takes the following parameters:
1. _element_: the HTML element currently processed
2. _styleToken_: the element-related final (i.e. merged from current element style and stylesheet) StyleToken
3. _htmlInlinerConfiguration_: the related HtmlInlinerConfiguration.
This method will processes the HTML element and, if all criteria has been met, creates a new HTML attribute.

## HtmlInlinerConfiguration
This configuration can be customized in "Styles inliner configuration" OSGi config. It is possible to create multiple configurations for HTML inliner, so the related property ("HTML inliner configuration") is a list of object.

The HTML inliner configuration is used for its execution to:
1. Select whether an HTML element is suitable for HTML inliner execution;
2. Select (with a regular expression) which CSS property should be used to create a new HTML attribute;
3. Extract (with a regular expression) the value of the CSS property;
4. Specify the name to be used for the creation of the new HTML attribute;
5. Select whether an existing HTML attribute should be overridden with the HTML inliner result.

To create a new HTML inliner configuration, user must create a new JSON object with the following structure:

> {
>    "elementType":"**ELEMENT_TYPE**",
>    "cssPropertyRegEx":"**CSS_PROPERTY_REGEX**",
>    "cssPropertyOutputRegEx":"**CSS_PROPERTY_OUTPUT_REGEX**",
>    "htmlAttributeName":"**HTML_ATTRIBUTE_NAME**",
>    "overrideIfAlreadyExisting":**OVERRIDE_IF_ALREADY_EXISTING**
> }

Where:
1. CSS_PROPERTY_REGEX (string) is the target HTML element;
2. CSS_PROPERTY_REGEX (string) is the regular expression to select the proper CSS property;
3. CSS_PROPERTY_OUTPUT_REGEX (string) is the regular expression to select the value of the CSS property. It will be applied to the value part of the CSS property (for example, for the property "width: 500px", CSS_PROPERTY_OUTPUT_REGEX will be applied to the string "500px"). To get the full value of the CSS property, just use the regular expression **.***;
4. HTML_ATTRIBUTE_NAME (string) is the name of the new HTML attribute to be created;
5. OVERRIDE_IF_ALREADY_EXISTING (boolean) is _true_ if already existing HTML attributes should be overridden with HTML inliner results, _false_ otherwise. 

Its execution is embedded in **StylesInlinerServiceImpl**.

## Tests and coverage
The class HtmlAttributeInlinerTest is the JUnit test class. Tests that cover the features required for this utility are defined here. The code coverage (retrieved from Intellij Idea Coverage window) is:
1. Class: 100%
2. Method: 100%
3. Lines: 93%