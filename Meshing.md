<h1>Meshing</h1>
The .geo file is self consistent, that is it contains all the required options for meshing (characteristic length, element type etc.). This allows to easily reproduce the meshes from a given geometry. As a result, all the meshing conditions should be specified when creating the .geo file (although one can easily change them "by hand" from a text editor).

Gmsh can be launch outside the MATLAB scope to read the .geo file. Alternatively, one can run Gmsh within MATLAB using the following command:

    Gmsh('file.geo',format)

Gmsh will then read the .geo file, mesh the volumes and export the mesh into the requested format (such as 'INP' for Abaqus ; see the [Gmsh format specification](http://gmsh.info/doc/texinfo/gmsh.html#index-Command_002dline-options) for details).

<h2>Element size</h2>
<h3>Constant size</h3>
By default, the element size is set to be approximately equal to the EBSD resolution. It can be set using the optional ('ElementSize',<value>) pair of arguments, eg:

    savegeo(G,'small.geo','ElementSize',50)

![Mesh with constant element size](https://user-images.githubusercontent.com/7643875/57288918-b8e8c000-70ba-11e9-8a23-e2f47fc7242f.png)

<h3>Size gradient</h3>
The element size can be set as an increasing function with increasing distance from the grain boundaries. For instance, the following command set the local element size to be equal to s=s0+k.d:

    savegeo(G,'small.geo','ElementSize',s0,'gradient',k);

where s0 is the size at grain boundaries, k is the slope and d is the euclidean distance from the closest grain boundary.

![Mesh with size gradient](https://user-images.githubusercontent.com/7643875/57290884-a1abd180-70be-11e9-8383-8675d1221f93.png)


<h3>Depending on the curvature of the grain boundaries</h3>

**Experimental!**

The element size at grain boundaries can computed depending on their curvature. For instance, the following command use 5 nodes to describe a full circle:

    savegeo(G,'small.geo','Curvature',5);

![Element size depending on the curvature of the grain boundaries](https://user-images.githubusercontent.com/7643875/57290988-cf911600-70be-11e9-84d6-8c566e2a0f63.png)


<h2>Element type</h2>
The default element type is wedge (6-node elements). Brick elements can be used instead (8-node elements):

    savegeo(G,'small.geo','ElementType','Brick');

![Mesh with brick elements](https://user-images.githubusercontent.com/7643875/57291110-1979fc00-70bf-11e9-90fd-e2c6be13d713.png)
