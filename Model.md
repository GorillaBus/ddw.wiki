## Description

A graphicable representation of a Body object.

Represents an entity in the 2D world. It's compound of one or more shape objects, and thus, it can also be transformed, projected and drawn. Model templates can be stored in JSON format as seen on the examples in _src/modes/_ and accessed from ```ddw.Models```.

<br/>

## Constructor

The class constructor expects a JSON object with the following settings:

<table>

<tr>
<td valign="top"><b>shapes</b><br><i>required</i></td>
<td><i>Array</i></td>
<td>A list of Shape object definitions as seen on _src/models/_ or one of the pre-defined models like ddw.Models.square, ddw.Models.point, ddw.Models.triangle, etc.
</td>
</tr>

</table>

<br/>

## Methods

#### getBounds():
Finds the maximum and minimum values for the X and Y components between all the shapes that conform the model. Required to compute the model's bounding box.

<table>

<tr>
<td valign="top"><b>input</b></td>
<td><i>None</i></td>
</td>
</tr>

<tr>
<td valign="top"><b>output</b><br></td>
<td>Json object with four point elements described as: { xMin, yMin, xMax, yMax }</td>
</tr>

</table>

***

#### getBoundingBox():

Creates the four points of the rectangular bounding box that contains the model.

<table>

<tr>
<td valign="top"><b>input</b></td>
<td><i>None</i></td>
</td>
</tr>

<tr>
<td valign="top"><b>output</b><br></td>
<td>Array of Vector objects representing the four points of the bounding box</td>
</tr>

</table>

***

#### getCenter():

Computes the center point of the model's bounding box (not the model's centroid).

<table>

<tr>
<td valign="top"><b>input</b></td>
<td><i>None</i></td>
</td>
</tr>

<tr>
<td valign="top"><b>output</b><br></td>
<td>A Vector object.</td>
</tr>

</table>

***

#### initDimensions():

Initialization helper. Calculates the width, height and radius of the model and saves the values in class properties.

***

#### getShapes():

Returns a reference to the current model's shapes.

***

#### hide(idx):

Sets a model's shape to invisible by its index.

***

#### show(idx):

Sets a model's shape to visible by its index.

***

#### createShape(settings):

An initialization helper that creates a Shape object given some shape settings.

***

#### transform():

Applies a transformation to every shape that conforms the model. It expects _rotation_, _scale_ and _translation_ values to be applied equaly to each model's shape.

<table>

<tr>
<td colspan="3"><b>Inputs</b></td>
</tr>

<tr>
<td valign="top"><b>r</b></td>
<td><i>Number</i></td>
<td><i>Rotation value (in radians).</i></td>
</tr>

<tr>
<td valign="top"><b>s</b></td>
<td><i>Number</i></td>
<td><i>Scaling value.</i></td>
</tr>

<tr>
<td valign="top"><b>t</b></td>
<td><i>Number</i></td>
<td><i>Translation value.</i></td>
</tr>

<tr>
<td colspan="3"><b>Output</b></td>
</tr>

<tr>
<td colspan="3">A new transformed version of the model.</td>
</tr>

</table>

***

#### transformViewport(view, r, s):

Transforms scale and rotation but keeps translation attached to some other reference object like a viewport/camera.

<table>

<tr>
<td colspan="3"><b>Inputs</b></td>
</tr>

<tr>
<td valign="top"><b>Reference object</b></td>
<td><i>Model</i></td>
<td><i>A reference model (for example, the viewport/camera).</i></td>
</tr>

<tr>
<td valign="top"><b>r</b></td>
<td><i>Number</i></td>
<td><i>Rotation value (in radians).</i></td>
</tr>

<tr>
<td valign="top"><b>s</b></td>
<td><i>Number</i></td>
<td><i>Scaling value.</i></td>
</tr>

<tr>
<td colspan="3"><b>Output</b></td>
</tr>

<tr>
<td colspan="3">A new transformed version of the model.</td>
</tr>

</table>

***

#### transformView(view):

Performs on the model all transformations from the given reference view (a viewport/camera object).

<table>

<tr>
<td colspan="3"><b>Inputs</b></td>
</tr>

<tr>
<td valign="top"><b>Reference object</b></td>
<td><i>Model</i></td>
<td><i>A reference model (for example, the viewport/camera).</i></td>
</tr>

<tr>
<td colspan="3"><b>Output</b></td>
</tr>

<tr>
<td colspan="3">A new transformed version of the model.</td>
</tr>

</table>

<br/>