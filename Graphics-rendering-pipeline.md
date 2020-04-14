## DDW Graphics rendering pipeline

Rendering is the process of converting information about geometric objects into a visual image on a computer screen. The graphics pipeline is, in practice, a sequence of processes that are made over every object in a **DDW** _scene_ to represent the object itself (in its current state) as graphical figures on the screen.

The process of converting virtual physical objects into geometrical shapes that can be painted in your screen is as follows:

1. **World update** - Each frame update starts by updating the position, velocity, rotation angle and other properties of the different _body_ objects, that may vary on each frame as a consequence of collisions, interactions with other objects or forces or just because they are moving in some direction.

2. **World transform** - All the _body_ objects in a scene are represented by models: sets of geometrical shapes, usually polygons, made up by points and lines. During this step all models are transformed (rotated, scaled and translated) to represent the "physical" object in the world.

3. **Collisions** - Collision between objects is verified and resolved during this phase. This can also be considered as one part of the physics phase of the pipeline, but as it usually involves a collision resolution that may change the state of the object, it is excuted separately. In **DDW** collision detection is optimized with a spatial partition method -implemented in the _SpatialPartitioner_ class- that will only check collisions between a body objects and the ones allocated in a group of neighbor areas.

4. **Physics** - Interactions between objects are computed within this phase. There are two kind of interactions in **DDW**: spatial interactions, that are computed between objects of a certain area, and global interactions, that are computed between all objects in the world. Gravity is -for now- being computed as a global interaction: on each frame, the gravity pull force is calculated for each object pair. Like with collisions, interactions can also be computed between a group of neighbors (in fact, the collision check is a spatial interaction). The two different interactions are implemented in the _SpatialInteraction_ and _GlobalInteraction_ classes.

5. **View transform** - The way the world is displayed depends on the perspective of the viewport. In **DDW**, the _viewport_ is an extension of the _body_ class and works like a camera but it is in fact a rectangle of the size of your screen that you can move around the world or even attach it to other moving objects. All models in the world are transformed to be rendered based on the point of reference of the viewport: its position, rotation and scale (i.e.: if the viewport scales up, the objects intersecting the viewport will display smaller, if the viewport rotates 10º around it's center, all objects will rotate -10º around the viewport's center).

6. **Drawing** - The last step is drawing the view-transformed models over the HTML canvas. Models are just sets of points that represent a polygonal shape, but can also have some properties like color, gradients, inner shadow and child models. During this process the **DDW** _drawer_ will paint the polygonal shapes by painting lines from point to point, fill it with color and/or gradients and also apply filters like blur.

