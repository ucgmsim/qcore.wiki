# Bounding Box

A bounding box of a set of points $P$ in two-dimensions is a rectangle that encloses the
points. The rectangle may be rotated. The following coloured rectangles are
all examples of a bounding box:

![Image of a number of bounding boxes](bounding_box.png)

While a set of points may have many bounding boxes, there are two that are most often used:

1. A _minimum area bounding box_. This is a bounding box that has the smallest
possible area. These are not necessarily unique.
2. An _axis-aligned minimum area bounding box_. This is a bounding box that
has the smallest possible area, _and_ whose sides are parallel to some
two-dimensional axes. For a given axes, axis-aligned minimum area bounding boxes are unique.

Considering the earlier example we can see the minimum area bounding box
(in green), and the axis-aligned minimum area bounding box (in red) for the
axis indicated in the bottom left. Notice that the axis-aligned minimum area
bounding box is often considerably larger than the minimum area bounding box.

![A large axis-aligned area bounding box vs a smaller minimum area bounding box](axis_aligned_minimum.png)

To see a pathological example where a minimum area bounding box is not
unique, consider the task of bounding a circle. Here any square whose four
sides are tangent to the circle will be a minimum area bounding box.

![A series of minimum area bounding boxes for a circle](bounding_box_circle.png)

We use bounding boxes in two places commonly within the simulation pipeline:
1. In the construction of regions for plotting faults in _gmt_. Here you
start with an axis-aligned (with respect to latitude and longitude) bounding
box and typically pad it a little bit on each edge.
1. In determining the bounds of the velocity model, which must be a rectangle,
but which can be rotated. Here we are trying to completely minimise the area
because the bounds of the velocity model are also the simulation bounds. 
The larger the velocity model, the more computationally expensive the simulation is.
Typically, the bounds of the velocity model must include the fault geometry
plus a radius of interest for simulation, but otherwise are cut down as
small as they can be.

We will now describe the algorithms to find the bounding boxes in both cases.

# Axis-Aligned Bounding Box
Finding an axis-aligned bounding box is very simple. First, we find the
minimum and maximum x and y values of the point-set with respect to the
chosen axis. Then, the axis-aligned minimum area bounding box is simply the
box with corners
$$\{(x_{\text{min}}, y_{\text{max}}), (x_{\text{max}}, y_{\text{max}}), (x_{\text{max}}, y_{\text{max}}), (x_{\text{min}}, y_{\text{min}})\}.$$
# Minimum Area Bounding Box
Finding a minimum area bounding box is considerably trickier. The most
efficient algorithms use the rotating callipers method. We do not use this
method, and sacrifice speed for a conceptually simpler algorithm. The central
observation is this: the minimum area bounding box has an edge parallel with
a side of the convex hull. To see this consider the following point cluster:
![A cluster points to find the minimum area bounding box](point_cluster.png)
The _convex hull_ is the minimum area polygon that encloses all the points in the cluster.
![A cluster of points with a convex hull](point_cluster_with_hull.png)
To find the minimum area bounding box we first find the convex hull of these
points (with scipy), and then we create a bunch of transformed point sets, that
are rotated so that each segment is _flat_ with respect to the standard axes.
![A series of rotated point sets with segments flat to the axes](rotated_convex_hull.png)

To actually perform the rotation, we calculate the angle of each edge of the
convex hull, and then rotate the set of points by multiplying each with the
[2-D rotation matrix](https://en.wikipedia.org/wiki/Rotation_matrix) for this angle.
For each of these rotated point sets, we create an axis-aligned minimum area bounding box.
![A series of rotated point sets with segments flat to the axes and axis-aligned minimum area bounding box](rotated_minimum_boxes.png)

The minimum area bounding box is then taken as the smallest bounding box
by area among this set. This box is then rotated back to match the original
input. This is precisely the green box in this image.
![A large axis-aligned area bounding box vs a smaller minimum area bounding box](axis_aligned_minimum.png)
