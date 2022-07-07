# Container Component
Core E-mail Components Container Component.

## Features
* Configurable layout with dropdown of different column split up options.
* Extends the core container component 

## Use Object
The Container component uses the `com.adobe.cq.wcm.core.components.models.ContainerModel` Sling model as its Use-object.

## Edit Dialog Properties
The following properties are written to JCR for this Container component and are expected to be available as Resource properties:
###  Container Properties
Defines the layout type with the following column split up, either full-width, half | half, one-third | two-third, two-third | one-third and third | third | third. 
### Common Properties
1. ./backgroundImageReference - defines the container background image.
1. ./backgroundColor - defines the container background color.
1. ./id - defines the component HTML ID attribute.

Client Libraries
The component provides a core.email.components.container client library category that contains a recommended base CSS styling and JavaScript component. It should be added to a relevant site client library using the embed property.

When using a proxy component of the container the cq:template folder from the container superType has to be copied.