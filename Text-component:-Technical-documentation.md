# Text component
## Overview

This document is intended to provide information about the Rich Text Component for the email page with personalization plugin integration. 

## Technical details

This component inherit its structure and behavior from the Text component (v2) of the core.wcm.component package.
The only change is the integration of the personalization plugin, which results in the addition of the Adobe Campaign Classic button on:
1. Inline editor toolbar
2. Full screen editor toolbar
3. Configuration dialog toolbar
4. Fullscreen configuration dialog toolbar

## Tests and coverage
The class EmailTextIt is the Selenium test class. It checks for the existence of the ACC button in each of the previously mentioned windows.