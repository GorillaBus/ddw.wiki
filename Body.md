## Description

A basic physical entity in DDW. Can iterate with forces and with other objects in the world. It is usually linked to a Model object to be graphically represented.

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
Returns the _width_ of the entity from the world transformation.

***

#### getHeight():
Returns the _height_ of the entity from the world transformation.

***

#### getRadius():
Returns the _radius_ of the entity from the world transformation.


***

#### setPosition(vector):

Sets the entity's position to the given Vector object.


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

#### createShape(settings):

An initialization helper that creates a Shape object given some shape settings.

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