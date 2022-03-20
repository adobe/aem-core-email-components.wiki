# UrlMapperService
## Overview

This document is intended to provide information about the UrlMapperService. 

## Technical details

This service receives a relative content path for a resource and returns its absolute path.
Its only public method is:

_String getMappedUrl(ResourceResolver resourceResolver, SlingHttpServletRequest request, String contentPath);_

Which takes (as arguments):
1. resourceResolver: org.apache.sling.api.resource.ResourceResolver
2. request: org.apache.sling.api.SlingHttpServletRequest
3. contentPath: relative path of current resource

And returns the absolute URL of current resource.

First, it tries to retrieve the absolute URL from ResourceResolver, and if its result is invalid (e.g. null or still a relative path), then it tries to get the absolute path from com.day.cq.commons.Externalizer service. If com.day.cq.commons.Externalizer also fails to return an absolute URL, it simply returns the initial relative path.

## Tests and coverage
The UrlMapperServiceImplTest class is the jUnit test class. The code coverage (calculated by IntelliJ Idea) is:
1. Class, %: 100%
2. Method, %: 100%
3. Line, %: 96%