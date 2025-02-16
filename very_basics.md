# Carnutes' logic

The goal of Carnutes is to control the design of a roundwood structure with simple geometries: lines and polylines.

To that effect, Carnutes needs two things: 
* An intersecting wireframe, such that Carnutes knows *which* elements should intersect with *which other* element, and *where* this intersection happens 
* A layer name such as `0.2`, such that Carnutes knows that the (poly)lines in this layer should have an approximate diameter of 0.2 meters

Sometimes, you will want your elements to go through points that are not connection points of the structure. To do that, Carnutes also supports points, which you can use as "markers" to say "I want my element to go through there as well", but without adding an element that will be replaced. Points are taken into account when calculating the connectivity of the elements but are discarded after.

Once Carnutes knows what is needed, it opens the database of trees it has, and attempts at finding the best tree (or tree part) in this database that meets the needed intersections with the least error, assuming there is such a tree (if you ask for a 80m long tree, it will fail, naturally)

Once the tree (or tree part) has been found, it is removed from the database, and added to the Rhino workspace. The database can be reset by clicking on the [`reset_database`](../reset_database) button.