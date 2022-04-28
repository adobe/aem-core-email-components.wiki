# Button component
## Overview

This document is intended to provide information about the Button Component for the email page with personalization plugin integration. 

## Technical details

This component inherit its structure and behavior from the Button component (v2) of the core.wcm.component package.
The only change is the integration of the personalization plugin, which results in the addition of the Adobe Campaign Classic button on "Text" and "Link" fields on:
1. Configuration dialog toolbar
2. Fullscreen configuration dialog toolbar

## Tests and coverage
The class ButtonIT is the Selenium test class. It checks for the existence of the ACC buttons in each of the previously mentioned windows.