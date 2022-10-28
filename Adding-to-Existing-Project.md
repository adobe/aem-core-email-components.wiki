# Adding Email Core Components to an Existing Project

This wiki explains how to integrate the Email Core Components into an existing AEM project.

## Overview

Integrating the Email Core Components into an existing project consists of four steps:

1. Add Core Email Components dependencies to `all` package.
1. Add proxy components for the Email Core Components.
1. Add an email clientlib to include the Email Core Component styles.
1. Add some sample content.

This wiki provides example code for each step and assumes basic familiarity with AEM development projects. The code is based on the [AEM Project Archetype.](https://experienceleague.adobe.com/docs/experience-manager-core-components/using/developing/archetype/overview.html)

## Add Core Email Components Dependencies to all Package

You first add the dependency in your `pom.xml` file.

```
...
    <core.email.components.version>0.18.0</core.email.components.version>
  </properties>
...
      <dependency>
         <groupId>com.adobe.cq</groupId>
         <artifactId>core.email.components.core</artifactId>
         <version>${core.email.components.version}</version>                    
       </dependency>

       <dependency>
         <groupId>com.adobe.cq</groupId>
         <artifactId>core.email.components.content</artifactId>
         <version>${core.email.components.version}</version>
         <type>zip</type>
       </dependency>
...
```

Then the Email Core Components must be added to your project's `all` package. You do this by including the necessary lines in your `all/pom.xml` file.

```
...
                     <embedded>
                             <groupId>com.adobe.cq</groupId>
                             <artifactId>core.email.components.core</artifactId>
                             <target>/apps/myemailsite-packages/application/install</target>
                         </embedded>
                         <embedded>
                             <groupId>com.adobe.cq</groupId>
                             <artifactId>core.email.components.content</artifactId>
                             <type>zip</type>
                             <target>/apps/myemailsite-packages/application/install</target>
                         </embedded>
...
        <dependency>
             <groupId>com.adobe.cq</groupId>
             <artifactId>core.email.components.core</artifactId>
         </dependency>
         <dependency>
             <groupId>com.adobe.cq</groupId>
             <artifactId>core.email.components.content</artifactId>
             <type>zip</type>
         </dependency>
...
```

## Add Proxy Components for the Email Core Components

AEM best practice require the creation of proxy components so your project does not point directly to the Email Core Components themselves. You can find more about this proxy pattern in the [Core Components documentation.](https://experienceleague.adobe.com/docs/experience-manager-core-components/using/developing/guidelines.html#proxy-component-pattern)

You do this by adding the necessary `.content.xml` files representing each component. The following is an example of the Title Component under the path `ui.apps/src/main/content/jcr_root/apps/<yoursite>/components/email/title/.content.xml`, but would need to be replicated for every Email Core Component.

```
<?xml version="1.0" encoding="UTF-8"?>
 <!--~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
   ~ Copyright 2022 Adobe
   ~
   ~ Licensed under the Apache License, Version 2.0 (the "License");
   ~ you may not use this file except in compliance with the License.
   ~ You may obtain a copy of the License at
   ~
   ~     http://www.apache.org/licenses/LICENSE-2.0
   ~
   ~ Unless required by applicable law or agreed to in writing, software
   ~ distributed under the License is distributed on an "AS IS" BASIS,
   ~ WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   ~ See the License for the specific language governing permissions and
   ~ limitations under the License.
   ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~-->
 <jcr:root xmlns:sling="http://sling.apache.org/jcr/sling/1.0" xmlns:cq="http://www.day.com/jcr/cq/1.0" xmlns:jcr="http://www.jcp.org/jcr/1.0"
     jcr:description="Title Component for the Core E-Mail Components Library"
     jcr:primaryType="cq:Component"
     jcr:title="Title"
     sling:resourceSuperType="core/email/components/title/v1/title"
     componentGroup="My E-Mail enabled Site - E-Mail"/> 
```

## Add an Email clientlib to Include the Email Core Component Styles

AEM's mechanism for providing the CSS necessary for its content pages is the [clientlib.](https://experienceleague.adobe.com/docs/experience-manager-core-components/using/developing/including-clientlibs.html) You must add a clientlib for the Email Core Components to your project.

In the file `ui.apps/src/main/content/jcr_root/apps/<yoursite>/clientlibs/clientlib-email/.content.xml`

```
<?xml version="1.0" encoding="UTF-8"?>
 <jcr:root xmlns:cq="http://www.day.com/jcr/cq/1.0" xmlns:jcr="http://www.jcp.org/jcr/1.0"
     jcr:primaryType="cq:ClientLibraryFolder"
     allowProxy="{Boolean}true"
     categories="[myemailsite.email]"
     embed="[core.email.components.container,core.wcm.components.tabs.v1,core.email.components.experiencefragment,core.email.components.teaser,core.email.components.image.v1.image,core.email.components.text.v1.text,core.email.components.segmentation.v1.segmentation]"/>
```

Add your CSS and JS to the following files:

* `ui.apps/src/main/content/jcr_root/apps/<yoursite>/clientlibs/clientlib-email/css.txt`.
* `ui.apps/src/main/content/jcr_root/apps/<yoursite>/clientlibs/clientlib-email/js.txt`

## Add Some Sample Content

Finally, you need to add some sample content that makes use of the Email Core Components via your proxy components.

### ui.content/src/main/content/META-INF/vault/filter.xml

Make sure that you update your vault filter to include the Email Core Components.

```
<?xml version="1.0" encoding="UTF-8"?>
 <workspaceFilter version="1.0">
     <filter root="/conf/myemailsite" mode="merge"/>
     <filter root="/content/myemailsite" mode="merge"/>
     <filter root="/content/campaigns/myemailsite" mode="merge"/>
     <filter root="/content/dam/myemailsite/asset.jpg" mode="merge"/>
     <filter root="/content/experience-fragments/<yoursite>" mode="merge"/>
 </workspaceFilter>
```

### 
