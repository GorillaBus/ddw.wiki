## Description

Manages the different bodies within a scene, handling updating, drawing, body iterations. Usually when creating a scene a group of bodies would be created and added to a BodyManager, but bodies can be added or removed dynamically during the scene's playback. A special object of type Viewport can be specified to be used as a camera.

<br/>

## Constructor

The class constructor expects a JSON object with the following settings:

<table>

<tr>
  <td valign="top"><b>debug</b><br><i>optional</i></td>
  <td><i>Boolean</i></td>
  <td>Display debugging information (like bounding boxes). <i>False by default.</i></td>
</tr>

<tr>
  <td valign="top"><b>bodies</b><br><i>optional</i></td>
  <td><i>Array</i></td>
  <td>A list of Body objects.</td>
</tr>
<tr>
  <td valign="top"><b>drawer</b></td>
  <td><i>Object</i></td>
  <td>A Drawer object.</td>
</tr>
<tr>
  <td valign="top"><b>intersector</b></td>
  <td><i>Object</i></td>
  <td>An Intersector object.</td>
</tr>
<tr>
  <td valign="top"><b>collisionResolver</b></td>
  <td><i>Object</i></td>
  <td>A CollisionResolver object.</td>
</tr>
</table>

<br/>

## Methods

#### setViewport(viewport):

Sets the Viewport object to be used as a camera. All transformations made to the viewport will directly affect how other bodies in the scene are showed when drawing the view in "viewport" mode (ex: when the viewport is scaled up all bodies are scaled down by the same magnitude, same for rotation and translation). Check Viewport object for more information.

***

#### transformToWorld():

Performs a **world** transformation on the entity's Model to reflect the current state (position, scale, speed, etc) in the view.

***

#### transformToView():

Performs a **View** transformation on the entity's Model to reflect the current state (position, scale, speed, etc) in the view, from the point of view of a Viewport object that is used as a camera.

***

#### getLength():

Returns the total amount of bodies holded by the BodyManager.

***

#### add(bodies):

It will add an array of Body objects to the BodyManager.

***

#### update():

Iterates through all the bodies updating their position, velocity and world transformation.


***

#### runInteractions():

Runs a collision test between the different bodies and handles the collision resolution when required. Applies other interaction forces like gravity or repealing.

***

#### drawWorldTransform():

Draws the _world_ transformation of each body in the view.

***

#### drawViewportTransform():

Creates the _view_ transformation for each body and draws it on the view.
