## Description

Shape drawing class.

<br/>

## Constructor

The class constructor expects a JSON object with the following settings:

<table>

<tr>
  <td valign="top"><b>Ctx</b><br><i>required</i></td>
  <td><i>Object</i></td>
  <td>An HTML canvas 2D context.</td>
</tr>

</table>

<br/>

## Methods

#### draw(shapes):

Draws every Shape object in the given array.

<table>

<tr>
<td valign="top"><b>input</b></td>
<td><i>Array</i>
<td>An array of Shape objects.</td>
</tr>

<tr>
<td valign="top"><b>output</b><br></td>
<td colspan="3">None</td>
</tr>

</table>

***

#### drawBoundingBox():

Draws the rectangular bounding box of a given Shape.

<table>

<tr>
<td valign="top"><b>input</b></td>
<td><i>Object</i>
<td>A Shape object.</td>
</tr>

<tr>
<td valign="top"><b>output</b><br></td>
<td colspan="3">None</td>
</tr>

</table>

***

#### drawPolygon(points, strokeColor, fillColor):

Draws any given polygon defined by a list of points, with the given colors.

<table>

<tr>
<td colspan="3"><b>Inputs</b></td>
</tr>

<tr>
<td valign="top"><b>points</b></td>
<td><i>Array</i></td>
<td>Rotation value (in radians).</td>
</tr>

<tr>
<td valign="top"><b>strokeColor</b></td>
<td><i>Number</i></td>
<td>Scaling value.</td>
</tr>

<tr>
<td valign="top"><b>fillColor</b></td>
<td><i>Number</i></td>
<td>Translation value.</td>
</tr>

<tr>
<td colspan="3"><b>Output</b></td>
</tr>

<tr>
<td colspan="3"><i>None</i></td>
</tr>

</table>