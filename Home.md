The `adegraphics` package is a complete reimplementation of the
graphical functionalities of the `ade4` package [@Dray2007]. The package
has been initially designed to improve the representation of the outputs
of multivariate analyses performed with `ade4` but as its graphical
functionalities are very general, they can be used for other purposes.

The `adegraphics` package provides a flexible environment to produce,
edit and manipulate graphs. We adopted an *object oriented* approach (a
graph is an object) using `S4` classes and methods and used the
visualization system provided by the `lattice` [@Sarkar2008] and `grid`
[@Murrell2005] packages. In `adegraphics`, graphs are R objects that can
be edited, stored, combined, saved, removed, etc.

Note that we tried to facilitate the handling of `adegraphics` by `ade4`
users. Hence, the name of functions and parameters has been preserved in
many cases. The main changes are listed in the appendix of this vignette
so that it should be quite easy to use `adegraphics`. However, several
new functionalities (graphical parameters, creation and manipulation of
graphical objects, etc.) are now available and detailed in this
vignette.

The *adelist* mailing list can be used to send questions and/or comments
on `adegraphics` (see <https://listes.univ-lyon1.fr/sympa/info/adelist>)
<br>



  * [An overview of object classes](adegraphics#an-overview-of-object-classes)
  * [Simple graph (ADEg object)](adegraphics#simple-graph-adeg-object)
    * [User functions](adegraphics#user-functions)
    * [Arguments](adegraphics#arguments)
    * [Slots and Methods](adegraphics#slots-and-methods)
  * [Multiple graph (ADEgS object)](adegraphics#multiple-graph-adegs-object)
    * [Slots and Methods](adegraphics#slots-and-methods-1)
    * [Creating an ADEgS object by hand](adegraphics#creating-an-adegs-object-by-hand)
      * [The basic methods for superposition, juxtaposition and insertion](adegraphics#the-basic-methods-for-superposition-juxtaposition-and-insertion)
      * [The ADEgS function](adegraphics#the-adegs-function)
    * [Automatic collections](adegraphics#automatic-collections)
      * [Partitioning the data (facets)](adegraphics#partitioning-the-data-facets)
      * [Multiple axes](adegraphics#multiple-axes)
      * [Multiple score](adegraphics#multiple-score)
      * [Multiple variable](adegraphics#multiple-variable)
      * [Outputs of the ade4 package](adegraphics#outputs-of-the-ade4-package)
  * [Customizing a graph](adegraphics#customizing-a-graph)
    * [Parameters in trellis.par ](adegraphics#parameters-in-trellispar)
    * [Parameters in adeg.par ](adegraphics#parameters-in-adegpar)
      * [Global assignment](adegraphics#global-assignment)
      * [Local assignment](adegraphics#local-assignment)
    * [Parameters in g.args ](adegraphics#parameters-in-gargs)
    * [Parameters applied on a ADEgS ](adegraphics#parameters-applied-on-a-adegs)
  * [Using adegraphics functions in your package](adegraphics#using-adegraphics-functions-in-your-package)
  * [Examples](adegraphics#examples)
    * [Labels customization](adegraphics#labels-customization)
    * [Ellipses, stars and convex hulls](adegraphics#ellipses-stars-and-convex-hulls)
    * [Values and legend](adegraphics#values-and-legend)
    * [1-D plot](adegraphics#1-d-plot)
    * [Maps and neighbor graphs](adegraphics#maps-and-neighbor-graphs)
    * [Ternary plots](adegraphics#ternary-plots)
  * [Appendix](adegraphics#appendix)
  * [References](adegraphics#references)
