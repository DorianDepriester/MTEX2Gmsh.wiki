## Example
Here, let us start with another example EBSD dataset, provided along with MTEX and denoted `titanium`:

    mtexdata titanium
    grains = calcGrains(ebsd);
    plot(grains,grains.meanOrientation)

This results in:

![grains](https://user-images.githubusercontent.com/7643875/72357535-6c469180-36eb-11ea-96b0-bfbc101f54b1.png)

As you can see, the grain boundaries are heavily serrated because of the hexagonal grid used for EBSD indexing. This drawback obviously also apply when constructing the `gmshGeo` object (despite the [smoothing property](https://en.wikipedia.org/wiki/B-spline#Properties) of the BSpline approximation). Indeed,

    G=gmshGeo(grains);	
    plot(G);

gives:

![original](https://user-images.githubusercontent.com/7643875/72358526-03f8af80-36ed-11ea-8d20-779842c17c52.png)

## Smoothing the grain boundaries
The constrained [laplacian smoothing](https://en.wikipedia.org/wiki/Laplacian_smoothing), already implemented for objects of class `grain2d` in the MTEX toolbox, can be used for smoothing the grain boundaries.

    G_smooth=smooth(G,grains);
    plot(G_smooth)

![smooth](https://user-images.githubusercontent.com/7643875/72358600-1ecb2400-36ed-11ea-9276-8689756595bb.png)

The `smooth` method from the `gmshGeo` class uses the definition of the [the eponymous function](https://mtex-toolbox.github.io/grain2d.smooth.html) from MTEX, except that it keeps the singular points (triple junctions, corners, etc.) unchanged. Indeed, you can see that the corners are still sharp in the smoothed geometry.

## Simplify the geometry
In order to simplify the description of the whole geometry, redundant vertices can be removed using a [Douglas–Peucker algorithm](https://en.wikipedia.org/wiki/Ramer%E2%80%93Douglas%E2%80%93Peucker_algorithm), implemented in the `simplify` method for the `gmshGeo` class:

    G_simple=simplify(G_smooth);
    plot(G_simple)

![simple](https://user-images.githubusercontent.com/7643875/72359618-e4628680-36ee-11ea-8f14-4592528fada4.png)

As evidenced by the figures above, the differences between the simplified geometry and the original one are barely visible. Still, the number of vertices required for describing all the segments have drastically decreased. For instance, let us plot the number of vertices per segment of boundary, as histograms:

    n1=cellfun('length',G_smooth.Segments);
    n2=cellfun('length',G_simple.Segments);
    hist([n1 n2])
    legend({'Smoothed boundaries','Simplified boundaries'})
    xlabel('Number of vertices per segment')

![hist](https://user-images.githubusercontent.com/7643875/72359989-969a4e00-36ef-11ea-83c4-ccc7e97c39ee.png)

