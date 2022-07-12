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

There is some custom logic on the Java model class (**com.adobe.cq.email.core.components.models.TextModel**) related to link handling.
Specifically, the _getText_ method calls the **com.adobe.cq.email.core.components.util.HrefProcessor** utility class, which processes the actual content of Rich Text Component and looks for link elements. If they are present, it checks to see if the "href" attribute contains some URL-encoded ACC markup: if so, it decodes it and adds the **x-cq-linkchecker="skip"** attribute (to skip AEM link checker execution on this link).

## Tests and coverage
The class EmailTextIt is the Selenium test class. It checks for the existence of the ACC button in each of the previously mentioned windows.