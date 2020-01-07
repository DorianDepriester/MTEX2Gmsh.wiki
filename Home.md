<h1>Quick start</h1>
<h2>Requirements</h2>
This toolbox has been designed using the following configuration:

 - MATLAB R2013b 
 - The [MTEX toolbox](https://mtex-toolbox.github.io/) v 5.1.1 
 - [Gmsh](http://gmsh.info/) 4.4.1

However, it may work on newer versions of the aforementioned softwares/packages.

<h2>Installation</h2>

Just add the root files to your working directory. Alternatively, you can add it to your [Matlab path](https://github.com/DorianDepriester/mtex2Gmsh/wiki/Installation).

<h2>Pre-processing</h2>
<h3>Load EBSD data</h3>

First, EBSD data must be loaded into the Matlab environment. For instance, the following command loads the example dataset, provided by MTEX, called "small" in the variable named `ebsd`:

    mtexdata small
    
Read the [MTEX manual](https://mtex-toolbox.github.io/files/doc/EBSDAnalysis.html) about loading and processing EBSD data.

<h3> Reconstruct grains </h3>

Then, the grains must be computed from EBSD data using the calcGrains function. e.g.:

    grains=calcGrains(ebsd);

Here, the variable `grains` is an object of class `grain2d`.

<h2>Mesh generation</h2>
<h3>Compute the grain geometries</h3>

This object can be used to construct an object of class `gmshGeo`:

    G=gmshGeo(grains);

The latter fully describes the grain geometries and their intrinsic properties (phase name and mean orientation).

<h3>Export the grain geometries</h3>

The geometry stored in the variable `G` must be exported into a Gmsh-readable format (`.geo` file):

    savegeo(G,'small.geo');
    
Note that the meshing conditions (e.g. element size or type) are defined at this step. Read the ["meshing" topic][1] for further details.
    
<h3>Mesh the geometry</h3>

Provided that you have already added Gmsh to your [`PATH`](https://stackoverflow.com/questions/27696626/how-to-add-a-program-in-this-case-gmsh-to-the-path), the following command opens the file named `small.geo` with Gmsh and saves the mesh to the specified format (Abaqus INP here):

    Gmsh('small.geo','inp')

Alternatively, you can open the file from the graphical interface of Gmsh.

Here is an example of mesh with constant element size:

![Mesh with constant element size](https://user-images.githubusercontent.com/7643875/57288918-b8e8c000-70ba-11e9-8a23-e2f47fc7242f.png)


<h3>Alternative: mesh the geometry on-the-fly</h3>
Instead of first exporting the geometry in a .geo file, then meshing it (as detailed above), one can do both at the same time using the mesh() method:

    mesh(G,'small.inp');

<h3>Export the grain properties</h3>

To retrieve the properties of each grain (phase and crystalline orientation), tabular data can be created in an external CSV file:

    exportGrainProps(G,'small.csv');

This file is intended to be loaded in your favorite FEM solver in order to assign the local properties. See the documentation of the FEM solver about it. Abaqus users may have a look on the [MTEX2Abaqus](https://github.com/DorianDepriester/mtex2Gmsh/tree/master/MTEX2Abaqus).

  [1]: https://github.com/DorianDepriester/mtex2Gmsh/wiki/Meshing
