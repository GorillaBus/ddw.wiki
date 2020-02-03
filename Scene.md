## Description

Handles world updates, entitiy interaction and orchestrates drawing.

<br/>

## Constructor

The class constructor expects a JSON object with the following settings:

<table>

<tr>
<td valign="top"><b>ctx</b><br><i>required</i></td>
<td><i>Array</i></td>
<td>Html canvas 2D context.</td>
</tr>

<tr>
<td valign="top"><b>width</b><br><i>optional</i></td>
<td><i>Integer</i></td>
<td>Width in pixels. <i>800 by default.</i></td>
</tr>

<tr>
<td valign="top"><b>height</b><br><i>optional</i></td>
<td><i>Integer</i></td>
<td>Width in pixels. <i>600 by default.</i></td>
</tr>

<tr>
<td valign="top"><b>view</b><br><i>optional</i></td>
<td><i>String</i></td>
<td>View reference ['world', 'viewport']. <i>'viewport' by default.</i></td>
</tr>

<tr>
<td valign="top"><b>viewScale</b><br><i>optional</i></td>
<td><i>Float</i></td>
<td>Scale value. <i>1 by default.</i></td>
</tr>

<tr>
<td valign="top"><b>viewport</b><br><i>required</i></td>
<td><i>Viewport</i></td>
<td>Viewport object, generally used as the camera reference object.</td>
</tr>

<tr>
<td valign="top"><b>drawer</b><br><i>required</i></td>
<td><i>Drawer</i></td>
<td>A Drawer object.</td>
</tr>

<tr>
<td valign="top"><b>intersector</b><br><i>required</i></td>
<td><i>Intersector</i></td>
<td>An Intersector object, used to test intersection between viewport and Scene entities.</td>
</tr>

</table>

<br/>

## Methods

#### init():

Initialization routine executed after construction.

***

#### update():

Abstract method, should be implemented with code to update the scene.

***

#### drawWorld():

Uses Drawer to draw the scene in **world** perspective.

***

#### drawViewport():

Uses Drawer to draw the scene in **viewport** perspective.

***

#### draw():

Draws all scene elements in the set perspective: _world_ or _viewport_.

***

#### addBodies(bodies):

Adds all the Body objects in the _bodies_ array to the scene.

<table>

<tr>
<td valign="top"><b>input</b></td>
<td><i>Array</i></td>
<td>Am array of Body objects.</td>
</tr>

<tr>
<td valign="top"><b>output</b><br></td>
<td colspan="2"><i>None</i></td>
</tr>

</table>

***

#### updatebodies():

Iterates and updates all the scene elements.

***

#### setView(reference):

Sets the view reference to one of 'world' or 'viewport'.

<table>

<tr>
<td valign="top"><b>input</b></td>
<td>String</td>
<td>The reference view: 'world' or 'viewport'.  <i>'viewport'</i> by default.</td>
</tr>

<tr>
<td valign="top"><b>output</b><br></td>
<td colspan="2">None</td>
</tr>

</table>

***

#### isCamera(body):

Verifies if the given Body object is the current scene Viewport or not.

<table>

<tr>
<td valign="top"><b>input</b></td>
<td>Body</td>
<td>A Body object.</td>
</tr>

<tr>
<td valign="top"><b>output</b><br></td>
<td colspan="2">Boolean</td>
</tr>

</table>

***

#### print(text, x, y):

Prints _text_ in the given _x_ and _y_ location.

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
