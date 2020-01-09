## Plotting the whole geometry
The following command plots the geometry stored in variable G, of class `gmshGeo`:

    plot(G)


![Plot the whole geometry](https://user-images.githubusercontent.com/7643875/57291925-bdb07280-70c0-11e9-8b0e-5c6ff0f7c081.png)

For the sake of consistency, the axis orientation is inherited from the [MTEX preferences][1].

## Plotting specific grains
If you want to plot only a specific grain, or a specific range of grains, you can take easily take advantage of the linear indexing. For instance:

    G(1)

will return data about the 1st grain only, whereas

    G([1 2])

will return data about grains numbered 1 and 2. 

As a result, 

    plot(G([1:9]))

plots the grains 1 to 9, as illustrated below.

![Plot 1 to 9](https://user-images.githubusercontent.com/7643875/57291998-f6504c00-70c0-11e9-8cc7-8969d5443813.png)


  [1]: https://mtex-toolbox.github.io/files/doc/configuration.html
