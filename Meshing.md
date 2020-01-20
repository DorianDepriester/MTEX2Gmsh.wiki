The meshing procedure is run with the following command:

    mesh(G,file)

This command will: 
1. convert the geometry defined by the variable `G` (of class `gmshGeo`) into a temporary Gmsh-readable file;
2. open this file with Gmsh;
3. mesh the geometry;
4. save the mesh at the specified location;
5. delete the temporary file.

The output file format is automatically defined, depending on its extension (see the [here](http://gmsh.info/doc/texinfo/gmsh.html#Command_002dline-options) for the full list of Gmsh-compatible output formats). 

## Prerequities
The `mesh` command normally works out of the box if Gmsh belongs to your `PATH`. Check out [this thread](https://stackoverflow.com/questions/27696626/how-to-add-a-program-in-this-case-gmsh-to-the-path) so see how to do this. If Gmsh is not reachable from MATLAB, you will be prompted to locate the Gmsh executable file (eg. gmsh.exe on Windows) everytime you run the `mesh` command.

Alternatively, you can dump the geometry into an external file, as detailed [below](https://github.com/DorianDepriester/mtex2Gmsh/wiki/Meshing/_edit#export-the-geometry-in-an-ascii-file), then run Gmsh outside MATLAB.


## Setting the element sizes
### Constant size
By default, the element size is set to be approximately equal to the EBSD resolution. It can be set using the optional ('ElementSize',value) pair of arguments, eg:

    mesh(G,'small.inp','ElementSize',50)

![Mesh with constant element size](https://user-images.githubusercontent.com/7643875/57288918-b8e8c000-70ba-11e9-8a23-e2f47fc7242f.png)

<h3>Size gradient</h3>
The element size can be set as an increasing function with increasing distance from the grain boundaries. For instance, the following command sets the local element size to be equal to s=s0+k.d:

    mesh(G,'small.inp','ElementSize',s0,'gradient',k);

where s0 is the element size at grain boundaries, k is the slope and d is the euclidean distance from the closest grain boundary.

![Mesh with size gradient](https://user-images.githubusercontent.com/7643875/57290884-a1abd180-70be-11e9-8383-8675d1221f93.png)


### Depending on the curvature of the grain boundaries### 

⚠️ **Experimental!**

The element size at grain boundaries can computed depending on their curvature. For instance, the following command use 5 nodes to describe a full circle:

    mesh(G,'small.inp','Curvature',5);

![Element size depending on the curvature of the grain boundaries](https://user-images.githubusercontent.com/7643875/57290988-cf911600-70be-11e9-84d6-8c566e2a0f63.png)


<h2>Element type</h2>
The default element type is wedge (6-node elements). Brick elements can be used instead (8-node elements):

    mesh(G,'small.inp','ElementType','Brick');

![Mesh with brick elements](https://user-images.githubusercontent.com/7643875/57291110-1979fc00-70bf-11e9-90fd-e2c6be13d713.png)

## Export the geometry in an ASCII file
The geometry can be exported into a Gmsh-readable (and somehow human-readable) format using the following command:

    savegeo(G,'small.geo',optArgs)

The optional arguments are the same as those detailed above. This function is useful if you want to run Gmsh outside MATLAB (e.g. if it does not belong to your [`PATH`](https://stackoverflow.com/questions/27696626/how-to-add-a-program-in-this-case-gmsh-to-the-path)) or if you want to keep trace of the meshing conditions.

This file can open from the Graphical User Interface (GUI) of Gmsh, or from command line:

    gmsh small.geo -o small.inp -3
