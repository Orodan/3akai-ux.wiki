This text collects some possibly foolish ideas on the OAE front end development environment. Its intended audience is folks much more knowledgable than me with the hope that they’ll prevent me from wasting time trying to actually implement anything that’s completely crazy.

## Goals

The main motivation behind these ideas is simplifying the use of test driven development (TDD) for front end code. There is no intent whatsoever to require TDD; rather, for those developers that choose to use TDD, the process should be completely free of any friction.

> Note: Although there is no intent to require TDD for OAE team members, there may well be merit in requiring TDD for casual contributors to the project (e.g. students), especially considering that OAE team members may not be able to escape responsibility for maintenance of those contributions.

Meeting the primary goal _may_ also bring some secondary benefits, including:

* the ability to develop front end code without requiring an active server infrastructure
* the ability to create, share, demonstrate, etc. OAE prototypes that don’t need a server infrastructure. (Example use case: email a .zip file to a faculty member; the faculty member simply unzips the archive and double-clicks on `index.html`, which launches an operating prototype.)

## Assumptions

The first opportunity for foolish ideas is in my assumptions.

* All OAE content other than scaffolding is packaged and delivered  to the browser as widgets, indicated either by `data-widget` attributes in the markup or as explicit objects created in JavaScript.
* The `oae.api.widget.js` code loads all widgets (as needed, either immediately or based on event triggers) and their resources as identified (primarily) by each widget’s manifest.
* The scaffolding is minimal and (relatively) static and can be updated manually on an as-needed (i.e. occasional) basis.
* Should clips be considered part of the scaffolding or are they a variant of a widget?
* Widgets access OAE resources entirely via AJAX calls to a REST API.

## Developing Widgets

If it’s feasible (based on the above assumption) to consider all significant front end development to be widget development, then the goal can be simplified to the restricted case of making TDD for widget development as easy as possible.

### Mocking REST APIs

* Since widgets rely on REST APIs for their data, TDD will require some method to mock the OAE REST APIs. Tools exist that make it relatively easy to create such mocks (e.g. [Sinon.js](http://sinonjs.org), [Mockjax](https://github.com/appendto/jquery-mockjax), or even [Mocky](http://www.mocky.io) or [static-api](https://github.com/benhughes/static-api). It may be beneficial to develop an OAE-specific wrappers around one of these tools.
* Since multiple widgets may need to access the same API, it should be simple for a mock created for testing one widget to be reused by a different widget. The documentation for each API might be a convenient place to catalog mock(s) developed for that API.
* If an API warrants multiple mocks, then the different mocks should be categorized by the type of OAE user they’re simulating, not the widget they’re intended to test. (I.e. identify a mock as “Heavy Video Uploader” rather than “for Testing Video Upload.”) Initially a single persona (e.g. “Basic User”) may be sufficient for most APIs.

### Simulating Events

Widgets must also respond to events, either custom events triggered by other widgets or standard user interface events. Widget testing will necessarily require simulating those events; fortunately event simulation is trivial in most JavaScript environments.

### Test Driven Development for OAE Widgets

For the most part widget development and unit testing can take place independently of a full web page. A widget developer creates the widget’s JavaScript, HTML, and CSS resources, selects from the catalog of API mocks (creating new mocks if necessary) and develops the widget’s unit tests (including event simulation).

## OAE Prototypes and Demonstrations

If a widget requires testing or development in a live context (i.e. a full web page), the API mocks developed for isolated testing may be fed to all widgets on the page. The same approach may also provide a convenient way to demonstrate OAE prototypes without a full server infrastructure. _Further investigation is needed here._

This approach necessarily requires a different behavior in the prototype environment than in a production environment. (I.e. use of API mocks instead of the full API.) The build process should provide the necessary hooks to indicate which environment is active. Possible implementation ideas:

* The build process itself, through a build flag or configuration, includes different JavaScript components or sets flags accessible by the JavaScript components that determines their behavior. (E.g. r.js pragmas.)
* A single component can centralize the decision to mock APIs (possible by overriding the `$.ajax()` function) or access production APIs.