## Description

Represents a single 2D shape that can be transformed, projected and drawn.

<br/>

## Constructor

The class constructor expects a JSON object with the following settings:

<table>

<tr>
<td valign="top"><b>points</b><br><i>required</i></td>
<td><i>Array</i></td>
<td>A list of JSON objects representing the different points of the shape to be created.<br/>Points are notated as: <i>{ x: value, y: value }</i>.
</td>
</tr>

<tr>
<td valign="top"><b>visible</b><br><i>optional</i></td>
<td><i>Boolean</i></td>
<td>Wether the shape will be visible or hidden.</td>
</td>
</tr>

<tr>
<td valign="top"><b>strokeColor</b><br><i>optional</i></td>
<td><i>String</i></td>
<td>HEX color code for stroke color.</td>
</td>
</tr>


<tr>
<td valign="top"><b>fillColor</b><br><i>optional</i></td>
<td><i>String</i></td>
<td>HEX color code for fill color.</td>
</td>
</tr>

</table>

<br/>

## Methods

#### getBounds():
Returns the maximum and minimum values for X and Y within a shape's points. Used to build the rectangular box that surrounds a shape (or bounding box).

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

<br/>

#### getBoundingBox():

Creates the four points of the rectangular bounding box that contains the shape.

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


#### copy():
Creates a copy of the shape.

<table>

<tr>
<td valign="top"><b>input</b></td>
<td><i>None</i></td>
</td>
</tr>

<tr>
<td valign="top"><b>output</b><br></td>
<td>Shape object.</td>
</tr>

</table>