# Image component

## Overview
This document is intended to provide information about the Image Component for the email page. 

## Technical details
This component inherits its structure and behavior from the Image (v3) component of the core.wcm.component package.

The changes are:
1. Addition of the numeric field "Fixed width (px)" in the edit dialog ("Metadata" tab), which defines the width (in pixels) of the image
2. Addition of the checkbox "Scale image to available width" in the edit dialog ("Metadata" tab), which forces the image to be displayed in full screen mode
3. Addition of the numeric field "Default width (px)" in the edit template dialog, which defines the default value for "Fixed width (px)" field when no value is present.
4. The image URL in the "src" HTML attribute is now absolute (see [UrlMapperService: Technical documentation](https://github.com/adobe/aem-core-email-components/wiki/UrlMapperService:-Technical-documentation) for details).

## Best practices for image size in emails
According to [statcounter](https://gs.statcounter.com/screen-resolution-stats#monthly-202201-202203), the most common resolutions (across all platforms) between January and March 2022 are 1920*1080 (9.04% to 9.43%) and 1366x768 (7.35% to 7.57%). Given that, the width of 1280 (default for the Image component) is perfectly in the range, so it should be fine.

## Tests and coverage
The ImageIT class is the Selenium test class. It verifies that the image renders correctly when a fixed width is selected and when the scale is set to full size. In both cases, it checks that the "src" HTML attribute of the image contains an absolute URL.