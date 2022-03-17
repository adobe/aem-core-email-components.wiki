# Segmentation Component
Segmentation component written in HTL extending Tabs core component.

## Features
* Allows the creation of different containers for each segment and it's content.
* Allowed components can be configured through policy configuration.
* Navigation between container panels via toolbar.
* Allows addition of Segmentation Item Component.

## Component Policy Configuration Properties
The component policy dialog allows definition of allowed components for the Segmentation component.

## Edit Dialog Properties
The following properties are written to JCR for this Segmentation component and are expected to be available as Resource properties:

* ./activeItem - defines the name of the item that is active by default.
* ./id - defines the component HTML ID attribute.

## Client Libraries
The component provides a core.wcm.components.tabs.v1 client library category that contains a recommended base CSS styling and JavaScript component. It should be added to a relevant site client library using the embed property.
