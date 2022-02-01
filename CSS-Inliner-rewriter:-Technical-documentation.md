# CSS inliner rewriter

## Overview

This document is intended to provide information about how CSS inliner rewriter utility work and what its expected behaviour is.

## Technical details

The CSS inliner rewriter class is com.adobe.cq.email.core.components.internal.css.CssInliner. It is a simple, stateless utility that can be instantiated and used multiple times with different input. Its execution core is largely derived from the previous StyleRewriter POC.

CssInliner's only public endpoint is the **process** method, that takes raw HTML (which may contain a style tag) as input and returns a CssInliner.Result object.

CssInliner.Result object is a simple POJO that contains 3 different information:
1. inlineStyle: the content of the <style> tag on the source HTML file
2. selectorMap: data structure (map) that contains the current CSS style and keeps a reference to the related HTML selectors
3. outputHtml: HTML after the processing, in which the style has been inlined into the HTML selectors

Errors and exceptions that occur during execution are caught within the **process** method, and are always re-thrown wrapped in a CssInlinerException (to make error handling easier for users).

Below is the list of steps taken when executing the **process** method:
1. The HTML document is parsed using Jsoup (https://jsoup.org/) 
2. The CSS style is retrieved from the HTML document and added to the "inlineStyle" property of Result POJO
3. "selectorMap" is built from "inlineStyle" and added to Result POJO
4. "outputHtml" is built using HTML document and "selectorMap", and added to Result POJO
5. Result is returned
6. If any error occurs during these steps, a CssInlinerException is thrown (it will contain the related exception/error)

## Tests and coverage
The class com.adobe.cq.email.core.components.internal.css.CssInlinerTest is the JUnit test class. Tests that cover the features required for this utility are defined here. The code coverage (retrieved from Intellij Idea Coverage window) is:
1. Class: 100%
2. Method: 100%
3. Lines: 98%