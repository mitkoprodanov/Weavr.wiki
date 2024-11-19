Welcome to the Weavr Wiki!

This is a procedural planet mesh generator under Unity. It is just a quick tech demo for myself and I hope others might enjoy it too.

In the **_SampleScene_** scene you can find a **_WeaverObject_** entity.
By selecting it you can see the main components in the Editor's Inspector panel.

The **_GeodesicSphere component_** creates and holds the mesh information of a tessellated sphere based on a [geodesic polyhedron](https://en.wikipedia.org/wiki/Geodesic_polyhedron).
It creates the mesh by subdividing a base shape, and then projecting it on a sphere.
All the parameters: the base shape, the subdivision resolution and the sphere's radius can be given in the Inspector panel.
The Update Mesh button triggers the recalculation of the mesh by the given parameters. It is going to be a new white mesh.

The **_TerrainGenerator component_** generates the terrain details and modifies the tessellated sphere model. It uses a noise generator for the height, then maps the color by height. You can change many noise parameters in the Inspector, as well as the color mapping by a gradient.

Adding the vegetation and then exporting this data would be a next direction to this project at some unexpected point in the future, but currently they are not to be safely used.
