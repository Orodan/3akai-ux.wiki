In its present form, this page exists to pose questions and collect answers about implementing a document preview widget in OAE.

> _Outstanding questions are formatted as italicized blocks of text, just like this one._

## Purpose

The document preview widget lets users look at the contents of a document uploaded to the OAE. While viewing a document, users can navigate through the document, share the document with others, and view comments related to the document.

## Design Sketches

The widget's design is captured by the following sketch.

![](http://cl.ly/image/3o2Q2W2i3H01/docview-01.png)

An alternative version provides somewhat more advanced options in the toolbar.

![](http://cl.ly/image/3s1c111x093o/docview-02.png)

Icons can also be used instead of textual commands.

![](http://cl.ly/image/2b1b350k0c0c/docview-03.png)

> _Are all of these variations (basic, extended, icons) to be supported? If so, what determines which variation is displayed? User preference?_

The user can also see (and add to) a list of comments related to the document.

![](http://cl.ly/image/1j1H243r2E0N/docview-04.png)

## Interface

On creation, the widget is provided with a reference to the document to be previewed. It uses this reference (and the OAE API) to retrieve information about the document.

> _Is the reference in the form of a `contentId` string as used by the `oae.api.content.js` API?_

> _What format will the OAE use to provide the document? Presumably the client-side code won't process the document, e.g. for pagination, but, rather, the server will provide reference(s) to all of the individual pages (and thumbnails) comprising the document, as well as the section names and reference(s). It seems like the individual pages must be images? If so, will there be difference references for different resolutions or will the client code always just retrieve the full-size image and rely on the browser to scale (e.g. zoom) appropriately?_ 

## Functionality

### "Display" options

Users can select the content of the right column from among the following options

* **_Thumbnail pages._** The right column shows thumbnail images of each page in the document. Users may navigate to any page by clicking on that page in the thumbnail.
* **_Table of contents._** The right column shows a list of section headings in the document. Users may navigate to the beginning of any section by clicking on that section in the thumbnail.
* **_Fullscreen._** No right column is present; rather, the main document view expands to fill that space on the web page.

### Magnification options

Users can select a magnification option for the currently displayed page. Possible values include 50%, 75%, 90%, 110%, 125%, 150%, 200%, and "fit to width of window".

In the icon-based toolbar, the "zoom in" and "zoom out" icons advance to the next (or previous) setting in that list; the "full screen" setting is a separate icon.

### Sharing functionality

While viewing a document, the user can share that document (subject to constraints and permissions established for the document and in place for the user).

> _What is the API for finding the sharing options of a content resource and of a user?_

> _Is sharing handled completely by its own widget or must the document viewer widget take part in the action?_

### Commenting functionality

While viewing a document, users can view the comments related to a document. While viewing existing comments, they can add their own comment.

> _How does the commenting widget interact with the document viewer widget, if at all?_