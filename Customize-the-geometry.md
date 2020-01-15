## Thickness

The mesh is always one element thick. Thus, its default thickness is given by the minimal element size (element size at grain boundaries if a [size-gradient](https://github.com/DorianDepriester/mtex2Gmsh/wiki/Meshing) is used). This value may be overwritten as follows:

    mesh(G,'small.inp','Thickness',100)

## Add a surrounding medium

One may want to embed the ROI into a prismatic surrounding medium, for instance to evaluate the local behavior of the ROI when surrounded by an homogenized material.

The following command creates a surrounding box of size *dX* x *dY* x *dZ* (the ROI is centered along X and Y):

    mesh(G,'filename.inp','Medium',[dX dY dZ]);
    
The mesh in the medium is composed of tetrahedrons.
    
For instance,

    mesh(G,'small.inp','thickness',50,'medium',[5000 5000 200]);

results in:


![Adding a surrounding medium](https://user-images.githubusercontent.com/7643875/57289333-7673b300-70bb-11e9-9466-ad20af8bac99.png)


The element size is increasing with increasing distance from the ROI. To set the element size at the borders of the medium equal to *S*, use the following command:

    mesh(G,'filename.inp','Medium',[dX dY dZ],'mediumElementSize',S);
    
For instance,

    mesh(G,'small.inp','thickness',50,'medium',[5000 5000 200],'mediumElementSize',200);

results in:

![Medium with larger element size](https://user-images.githubusercontent.com/7643875/57289465-b76bc780-70bb-11e9-8487-3521286edc0d.png)