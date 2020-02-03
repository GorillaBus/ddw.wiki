## Description

An extension of Body that works as a view-reference. It can be moved around or even attached to other Body elements in a Scene to function as a 'camera'. Can be scaled up/down to achieve a zoom effect.

<br/>

## Constructor

The class constructor expects a JSON object with the following settings:

<table>

<tr>
<td valign="top"><b>attachedTo</b><br><i>required</i></td>
<td><i>Body</i></td>
<td>Attach the viewport to the given Body.</td>
</tr>

</table>

<br/>

## Methods

#### attachTo(body) 

Attaches itself to the given _body_ object. When attached, it will change its location to the one of the passed Body object on each update.

<table>

<tr>
<td valign="top"><b>body</b></td>
<td><i>Body</i></td>
<td>A Body object.</td>
</tr>

<tr>
<td valign="top"><b>output</b><br></td>
<td colspan="2"><i>None</i></td>
</tr>

</table>

***

#### detach() 

Detaches from any previously attached Body object (making its location independent again).

***

#### rotateLeft() 

Rotates the Viewport to the left.

***

#### rotateRight() 

Rotates the Viewport to the right.

***

#### scaleUp() 

Scales the Viewport up, achieving a zoom-out effect.

***

#### scaleDown() 

Scales the Viewport down, achieving a zoom-in effect.

***

#### move(x, y) 

Moves the Viewport to the given _x_ and _y_ coordinates.

<table>

<tr>
<td colspan="3"><b>Inputs</b></td>
</tr>

<tr>
<td valign="top">x</td>
<td><i>Float</i></td>
<td>X coordinate</td>
</tr>

<tr>
<td valign="top">y</td>
<td><i>Float</i></td>
<td>Y coordinate</td>
</tr>

<tr>
<td colspan="3"><b>Output</b></td>
</tr>

<tr>
<td colspan="3">None</td>
</tr>

</table>


***

#### getLocation() 

Returns the current Viewport location.

<table>

<tr>
<td valign="top"><b>input</b></td>
<td colspan="2"><i>None</i></td>
</tr>

<tr>
<td valign="top"><b>output</b><br></td>
<td><i>Vector</i></td>
<td>Current location.</td>
</tr>

</table>

***

#### setLocation(location) 

Sets the location to the given _location_ Vector.

<table>

<tr>
<td valign="top"><b>input</b></td>
<td><i>Vector</i></td>
<td>Vector object representing the desired location.</td>
</tr>

<tr>
<td valign="top"><b>output</b><br></td>
<td><i>None</i></td>
</tr>

</table>

***

#### getScale() 

Returns the current scale value.

***

#### setScale(value) 

Set the scale value to _value_.

***

#### getAngle() 

Returns the current _angle_ value (in radians).

***

#### setAngle(angle) 

Sets the Viewport angle to _angle_ (in radians).
