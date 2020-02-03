## Description

Handles scene playback.

<br/>

## Constructor

The class constructor expects a JSON object with the following settings:

<table>

<tr>
<td valign="top"><b>scene</b><br><i>required</i></td>
<td><i>Scene</i></td>
<td>The Scene object that is going to be played.</td>
</tr>

<tr>
<td valign="top"><b>fps</b><br><i>optional</i></td>
<td><i>Integer</i></td>
<td>Frames per second. <i>30 by default.</i></td>
</tr>

</table>

<br/>

***

## Methods

#### play():

Starts playing the scene or resumes if previously stopped.

***

#### stop():

Stops the current playback.

***

#### forward():

Calls the scene's update method recursively through _window.requestAnimationFrame_. Receives a _timestamp_ from the named window method and also alculates _delta_ time and passes it to the scene's update method.


<table>

<tr>
<td valign="top"><b>input</b></td>
<td><i>Float</i></td>
<td>A timestamp passed by window.requiestAnimationFrame().</td>
</tr>

<tr>
<td valign="top"><b>output</b><br></td>
<td colspan="2"><i>None</i></td>
</tr>

</table>
