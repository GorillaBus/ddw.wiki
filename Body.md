## Description

Represents a basic physical entity in DDW. As a virtual physical object it has mass, a shape (described by a set of points), a position in the world and can be affected by forces. A body can iterate with other bodies in the world, for example, by collision, gravity pull, repealing, etc.
In DDW the shape of an Body is represented by a Model object that can be transformed to model, world and view. It also contains animation functionality.
A body has a position vector to define its location in the world, a velocity vector that describes the body's movement and an acceleration vector to which forces are applied to affect the body's velocity.

To facilitate different tasks like broad-phase collision detection a bounding box is always computed for each Body. This bounding box is accesible by the Body's model object as well as the radius of its bounding circle.

<br/>

## Constructor

The class constructor expects a JSON object with the following settings:

<table>

<tr>
  <td valign="top"><b>x</b><br><i>optional</i></td>
  <td><i>Float</i></td>
  <td>X axis position of the body's center in the world. <i>0 by default.</i></td>
</tr>

<tr>
  <td valign="top"><b>y</b><br><i>optional</i></td>
  <td><i>Float</i></td>
  <td>Y axis position of the body's center in the world. <i>0 by default.</i></td>
</tr>

<tr>
  <td valign="top"><b>scale</b><br><i>optional</i></td>
  <td><i>Float</i></td>
  <td>Scale factor. <i>1 by default.</i></td>
</tr>
<tr>
  <td valign="top"><b>angle</b><br><i>optional</i></td>
  <td><i>Float</i></td>
  <td>The body's orientation angle in radians. <i>0 by default.</i></td>
</tr>
<tr>
  <td valign="top"><b>speed</b><br><i>optional</i></td>
  <td><i>Float</i></td>
  <td>Movement speed on the current direction. <i>0 by default.</i></td>
</tr>
<tr>
  <td valign="top"><b>width</b><br><i>optional</i></td>
  <td><i>Float</i></td>
  <td>The width of the entity. <i>0 by default.</i></td>
</tr>
<tr>
  <td valign="top"><b>height</b><br><i>optional</i></td>
  <td><i>Float</i></td>
  <td>The height of the entity. <i>0 by default.</i></td>
</tr>
<tr>
  <td valign="top"><b>radius</b><br><i>optional</i></td>
  <td><i>Float</i></td>
  <td>The radius of the entity. <i>0 by default.</i></td>
</tr>
<tr>
  <td valign="top"><b>visible</b><br><i>optional</i></td>
  <td><i>Boolean</i></td>
  <td>Wether this entity is graphicable or not. <i>True by default.</i></td>
</tr>
<tr>
  <td valign="top"><b>modelData</b><br><i>required</i></td>
  <td><i>Array</i></td>
  <td>A list of Shapes to build a Model object that will represent the Body in the 2D world.</td>
</tr>

</table>

<br/>

## Methods

#### update():

Updates the current position of the Body. Usually executed on each world time step.

***

#### transformToWorld():

Performs a **world** transformation on the entity's Model to reflect the current state (position, scale, speed, etc) in the view.

***

#### transformToView():

Performs a **View** transformation on the entity's Model to reflect the current state (position, scale, speed, etc) in the view.

***

#### getWidth():
Returns the computed _width_ of the body.

***

#### getHeight():
Returns the computed _height_ of the body.

***

#### getRadius():
Returns the computed _radius_ of the body.


***

#### setPosition(vector):

Sets the body's position to the given Vector object.


<table>

<tr>
<td valign="top"><b>input</b></td>
<td><i>Vector</i>
<td>A Vector object representing the desired position in the world.</td>
</tr>

<tr>
<td valign="top"><b>output</b><br></td>
<td colspan="3">None</td>
</tr>

</table>

***

#### applyForce(vector):

Given a Vector representing a force it will divide it by the entity's mass and add the result to it's acceleration.

<table>

<tr>
<td valign="top"><b>input</b></td>
<td><i>Vector</i>
<td>A Vector object representing the force to be applied.</td>
</tr>

<tr>
<td valign="top"><b>output</b><br></td>
<td colspan="3">None</td>
</tr>

</table>

***

#### applyNetForce(vector):

A variation of _applyForce_ that will add to the body's acceleration without dividing by its mass, as a net force.

***

#### resetVelocity():

Multiplies the Body's velocity by 0.

***

#### gravitateTo(body):

Computes the attraction force from a given Body. The magnitude will depend on both object's mass, distance and current speeds.

<table>

<tr>
<td valign="top"><b>input</b></td>
<td><i>Body</i></td>
<td>A Body to compute the interaction force.</td>
</tr>

<tr>
<td valign="top"><b>output</b><br></td>
<td><i>Vector</i></td>
<td>The force resulted from the interaction.</td>
</tr>

</table>