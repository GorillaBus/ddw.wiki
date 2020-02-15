## Description

Coordinates space, time and elements in the world. Offers an interface between user components and controls like playback, character control, etc. 

<br/>

## Constructor

The class constructor expects a JSON object with the following settings:

<table>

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
<td valign="top"><b>bodyManager</b></td>
<td><i>BodyManager</i></td>
<td>A BodyManager object.</td>
</tr>

<tr>
<td valign="top"><b>ctx</b></td>
<td><i>Object</i></td>
<td>An HTML Canvas 2D context object.</td>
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

#### drawBodies():

Draws all scene elements in the set perspective: _world_ or _viewport_.

***

#### updatebodies():

Iterates and updates all the scene elements.

***

#### setViewReference(reference):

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
