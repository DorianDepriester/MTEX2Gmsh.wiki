<h2>Plotting the whole geometry</h2>
The following command plots the geometry stored in variable G, of class `gmshGeo`:

    plot(G)


![Plot the whole geometry](https://user-images.githubusercontent.com/7643875/57291925-bdb07280-70c0-11e9-8b0e-5c6ff0f7c081.png)

For the sake of consistency, the axis orientation is inherited from the [MTEX preferences][1].

<h2>Plotting specific grains</h2>
An array of grain IDs to be plotted can be passed as an optional argument, e.g.:

    plot(G,[1:9])

![Plot 1 to 9](https://user-images.githubusercontent.com/7643875/57291998-f6504c00-70c0-11e9-8cc7-8969d5443813.png)


  [1]: https://mtex-toolbox.github.io/files/doc/configuration.html
