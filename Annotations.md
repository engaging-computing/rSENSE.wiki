Annotations in iSENSE offer the ability to comment on a visualization.  If a point is selected, you get a gray callout annotation that is locked onto the point, and otherwise you get a darker draggable comment that stays in its relative position.  For more information about the usage, check the [tutorial](https://isenseproject.org/tutorials) page.

### Implementation

#### I. Annotation Class (`annotations.coffee.erb`)
This class represents one of the annotations you would see on the screen.  The annotation does make use of Highcharts "labels", so this class is restricted to charts.

##### Member Variables
    
- `@msg` is the HTML contents of the annotation, including the raw text AND formatting.  There is a limited amount of HTML features supported in Highcharts.  Some that are used in iSENSE are `<a>`, `<i>`, `<b>`, and the font size CSS property.  Some things that are known to not work are `<a target="_blank">`, as of the time of this writing.
    
-  `@id1` and `@id2` are general identifiers that can be used however you want.  For instance, for annotations on a scatter plot we (may) use them for the dataset ID and point ID.  However, they do not necessarily need to be numerical. They could also mark an X and Y coordinate if the position of the annotation is permanent.  If no ID is provided, a negative number will be assigned.  If you have no need to search for annotations programmatically, go for the latter option.
    
- `@last_x_pt` and `@last_y_pt` indicate the last known coordinates of the annotation.  They are used internally to some methods to help with dragging and redrawing.
    
- `@callout` indicates whether to draw a callout bubble.  The dragging feature is disabled for callouts, as the implication is that they are attached to something. Default is `false`.
    
- `@canvas` indicates which vis (or canvas in general) the annotation is assigned to.  This is required so that we can save which vis an annotation goes on.

- `@field` indicates which field the annotation is assigned to. For instance, if it only should show up on points when "Dissolved Oxygen" is being plotted, `field` should be the numerical index of the fiels "Dissolved Oxygen". It is optional for annotations which are not assigned to a data point. If an annotation is associated with a point and the field is not indicated, the behavior is undefined.

Due to the following static variables, each annotation is aware of whether another is selected.  Therefore, *you don't need an Annotation Set to create an annotation*.  See below for more details about the AnnotationSet class.
    
- `Annotation.selectedAnnotation` is a boolean which indicates whether an annotation is selected.

- `Annotation.selectedAnnotationId1` indicates the first ID of the selected annotation.

- `Annotation.selectedAnnotationId2` indicates the second ID of the selected annotation.

##### Constructor
`Annotation(msg, canvas, callout = false, id1 = null, id2 = null, field = null)`

##### Methods
- `.draw(chart, onSelection)` draws an annotation on the given `chart`.  It sets up click bindings, draggability, and style.  To specify additional actions to bind for when the annotation is selected, pass a function as `onSelection` (optional).  In addition to this, the actual drawing is done using a Highcharts [label](http://api.highcharts.com/highcharts/Renderer.label).

- `.initDraw(x, y)` initializes `@last_x_pt` and `@last_y_pt`.

- `.isBold()` returns a boolean indicating if the message is set to print in bold type.

- `.isItalic()` returns a boolean indicating if the message is set to print in italic type.

- `.isSmall()` returns a boolean indicating if the message is set to print in smaller font size.

- `.href()` returns a string containing the URL the annotation is configured to go to.

- `.raw()` returns `@msg` without any HTML tags.

#### II. Annotation Set Class (`annotations.coffee.erb`)

This offers a way to group annotations into a collection for easy mass re-drawing and searching through annotations of a certain type.

##### Member Variables

- `@list` is a list of Annotation objects.

##### Constructor

`AnnotationSet(list = [])`

##### Methods

- `.addToList(elt)` adds the Annotation `elt` to the list.

- `.hasAnnotationAt(id1, id2, canvas, field)` returns a boolean of whether there is an annotation with the matching IDs. `canvas` and `field` are optional paramaters which further narrow the search.

- `.getElement(id1, id2, canvas, field)` is similar to `hasAnnotationAt`, but it returns the element rather than simply a boolean.  If no element is found, `null` is returned.

- `.deleteElement(id1, id2, canvas, field)` deletes the first element found which matches the properties.  You should, of course, aim to make the IDs unique so that the first is always the *only* element.

- `.drawAll(chart, canvas, onSelection)` calls `Annotation.draw(chart, onSelection` on each element which is on the given canvas.  `onSelection` is still optional.

- `.deselect()` is a static function, and it is more of a utility function, as it deselects all annotations on the page.  It could be placed somewhere else in future implementations.

#### III. Current Use of these Classes in iSENSE
Annotations are controlled with a single button, the "+" button in the upper right of the screen.  It is drawn at the same time as the other controls in all Highcharts visualizations, by calling `@drawAnnotationControls` (see `baseVis.rb`).

This function sets up the functionality of the editor whose layout is marked up in `_vis.html.erb`.  The contents of the editor are always the same initially, which is why no Handlebars were used. A majority of `@drawAnnotationControls` is JQuery `.dialog` and `.click` functions setting up these controls.  When the dialog opens, some parameters need to be filled in, so there is code to change checkboxes, etc.

When the user opens the dialog for the first time, a global AnnotationSet object is created called `globals.annotationSet`.  It is saved with the other globals when you save a Visualization or Make Default, and loaded back up next time the Visualization is opened.  This is the ONLY way to have your annotations persist.

Whenever an annotation is added, the chart is redrawn.  Whenever the chart is redrawn, annotations are cleared and `globals.annotationSet.drawAll` is called for the active canvas. Due to some browsers, we also need to re-draw the annotations when saving as a PNG, PDF, or SVG.

The class for the annotations is `.highcharts-block-annotation` for block annotations and `.highcharts-annotation` for callouts.  Due to `<g>` elements used for rendering by Highcharts, using CSS to modify these classes is not always reliable.

#### IV. More Information
Feature added in Summer 2017. ([Associated Pull Request](https://github.com/isenseDev/rSENSE/pull/2672))

Author was [Doug](https://github.com/doug-salvati). Feel free to contact if anything was unclear, missing, or needs fixing.