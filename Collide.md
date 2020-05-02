[Quote doc Panda3D](https://docs.panda3d.org/1.10/python/programming/collision-detection/index)

> There are two ways to go about collision detection. One is to create special collision geometry, such as spheres and polygons, to determine collisions. The other is to allow collisions against all geometry. While the first is somewhat more complex and takes more effort to implement, it is much faster to execute and is a better long-term solution. For quick-and-dirty applications, though, collision with geometry can be a fine solution.

In fact, I suggest that you forget about the second method forever. The second method refers to a `CollisionPolygon` that can take any form, including a geometry rendered. 

[Quote doc Panda3D](https://docs.panda3d.org/1.10/python/programming/collision-detection/collision-solids#collisionpolygon)

> Like a plane and a capsule, a CollisionPolygon is only a good choice as an “into” object. It doesn’t support collision tests as a “from” object.

![Collision](https://github.com/serkkz/res/blob/master/collision.png)

[quote="J"]
For some reason everything floats up. Can you help?
[/quote]