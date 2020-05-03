## This section is being edited.

### Collision detection in Panda3D.

I would like to clarify the following statement. Because this introduces some confusion to the understanding about the collision system in Panda3D.

[Quote doc Panda3D](https://docs.panda3d.org/1.10/python/programming/collision-detection/index#collision-detection)

> There are two ways to go about collision detection. One is to create special collision geometry, such as spheres and polygons, to determine collisions. The other is to allow collisions against all geometry. While the first is somewhat more complex and takes more effort to implement, it is much faster to execute and is a better long-term solution. For quick-and-dirty applications, though, collision with geometry can be a fine solution.

The second method actually refers to the CollisionPolygon, which can take any shape in real time including geometry with animation. In essence, this trick consists of creating a CollisionPolygon on the fly from the grid data.

[Quote doc Panda3D](https://docs.panda3d.org/1.10/python/programming/collision-detection/collision-solids#collisionpolygon)

> Like a plane and a capsule, a CollisionPolygon is only a good choice as an “into” object. It doesn’t support collision tests as a “from” object.

It follows that this can't be the second way, so you won't be able to detect an object colliding with anything. If you need to put something like a decal on a dynamic model, this is a good choice. However, this should be disabled when not necessary, this will offload the processor.

### General information about the collision.

Keep in mind that the visualization geometry and the collision are not related in any way. They can be nodes of the same object. Remember this scheme, according to which you must work separately on the geometry of the model and also separately take care of the collision shape for this model.

![Collision](https://github.com/serkkz/res/blob/master/collision.png)

To detect a collision between a brick and a Panda model, you must attach a collision geometry for each . All calculations of collisions under the engine hood will occur at the level of the collision geometry, while the model geometry is displayed on the screen only for clarity and no more.

![Collision](https://github.com/serkkz/res/blob/master/collision1.png)

### Exporting a collision.

Panda supports loading geometry of the collision of the EGG files.