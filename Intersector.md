## Description

Provides a collection of intersection detecting tests between different geometries. This is an essential component of the collision detecting system.

<br/>

## Constructor

_None_

<br/>

## Methods

#### pointsInsideRectangle(points, rectangle):

Verifies if any of the points in _points_ array intersects with _rectangle_ rectangle.

<table>

<tr>
<td colspan="3"><b>Inputs</b></td>
</tr>

<tr>
<td valign="top">points</td>
<td><i>Array</i></td>
<td>A list of points expressed as Vector objects.</td>
</tr>

<tr>
<td valign="top">rectangle</td>
<td><i>Object</i></td>
<td>JSON object representing a rectangle, expressed as: { x, y, width, height }</td>
</tr>

<tr>
<td colspan="3"><b>Output</b></td>
</tr>

<tr>
<td><i>Boolean</i></td>
<td colspan="2">Wether the geometries intersect or not.</td>
</tr>

</table>

***

#### pointInRectangle(point, rectangle):

Verifies if the given _point_ intersects with the given _rectangle_.

<table>

<tr>
<td colspan="3"><b>Inputs</b></td>
</tr>

<tr>
<td valign="top">point</td>
<td><i>Object</i></td>
<td>JSON object representing a point, expressed as: { x, y }.</td>
</tr>

<tr>
<td valign="top">rectangle</td>
<td><i>Object</i></td>
<td>JSON object representing a rectangle, expressed as: { x, y, width, height }</td>
</tr>

<tr>
<td colspan="3"><b>Output</b></td>
</tr>

<tr>
<td><i>Boolean</i></td>
<td colspan="2">Wether the geometries intersect or not.</td>
</tr>

</table>

***

#### circleInRectangle(circle, rectangle):

Verifies if the given _circle_ intersects with the given _rectangle_.

<table>

<tr>
<td colspan="3"><b>Inputs</b></td>
</tr>

<tr>
<td valign="top">circle</td>
<td><i>Object</i></td>
<td>JSON object representing a circle, expressed as: { x, y, radius }.</td>
</tr>

<tr>
<td valign="top">rectangle</td>
<td><i>Object</i></td>
<td>JSON object representing a rectangle, expressed as: { x, y, width, height }</td>
</tr>

<tr>
<td colspan="3"><b>Output</b></td>
</tr>

<tr>
<td><i>Boolean</i></td>
<td colspan="2">Wether the geometries intersect or not.</td>
</tr>

</table>
