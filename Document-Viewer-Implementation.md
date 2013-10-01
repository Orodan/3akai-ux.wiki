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

The user can also see (and add to) a list of comments related to the document.

![](http://cl.ly/image/1j1H243r2E0N/docview-04.png)

## Interface

On creation, the widget is provided with a reference to the document to be previewed. It uses this reference (and the OAE API) to retrieve information about the document.

> _Is the reference in the form of a `contentId` string as used by the `oae.api.content.js` API?_

## Functionality

### "Display" options

Users can select the content of the right column from among the following options

* **_Thumbnail pages._** The right column shows thumbnail images of each page in the document. Users may navigate to any page by clicking on that page in the thumbnail.
* **_Table of contents._** The right column shows a list of section headings in the document. Users may navigate to the beginning of any section by clicking on that section in the thumbnail.
* **_Fullscreen._** No right column is present; rather, the main document view expands to fill that space on the web page.