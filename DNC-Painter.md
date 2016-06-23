The `DncPainterExample` class shows how to set up a simple Glimpse plot with a `DncPainter`. This involves several lines of code to create a `RenderCache`, which does on-the-fly projection, and manages the cache files in the DNC_RENDER directory. Then the `RenderCache` is used to create a `DncPainter`, which is added to the plot:

![](images/DncPainterExample.png)


### DncExplorer Example

The `DncExplorer` example demonstrates several more advanced DNC features: spatial queries, coverage activation/deactivation, and color theme switching.

`DncExplorer` uses DNC spatial queries to highlight chart features inside the axis crosshairs -- enlarging the icon on the chart, and showing feature attributes in the side panel:

![](images/DncExplorer1.png)


The chart can be made less cluttered by disabling some coverages, using the checkboxes in the left panel:

![](images/DncExplorer2.png)


The color scheme can also be switched to Night Mode:

![](images/DncExplorer3.png)