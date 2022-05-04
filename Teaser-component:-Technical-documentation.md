# Teaser component
## Overview

This document is intended to provide information about the Teaser Component for the email page with personalization plugin integration. 

## Technical details

This component inherit its structure and behavior from the Title component (v2) of the core.wcm.component package.
The changes are the integration of the personalization plugin, which results in the addition of the Adobe Campaign Classic button on:
1. Configuration dialog toolbar
2. Fullscreen configuration dialog toolbar
And the capability to display the image as a background image or as a regular image.

## Tests and coverage
The class TeaserIT is the Selenium test class. It checks for the existence of the ACC button in each of the previously mentioned windows.