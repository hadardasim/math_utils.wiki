Issues with bspline we want to handle:
1. Even though bspline do not pass through the control points, it is quite common that you would want them to go through the end points.  
2. each degree of spline create a time offset which we want to eliminate
[[images/no_clamp_no_offset.png]]

example of clamped 2D spline.
Using uniform knots + duplication of end points
[[images/spline2d.png]]

using the same control points to generate 5 clamped curves
[[images/splines_1d.png]]

first derivatives for all of the above splines.
Note the derivatives are calculated analytically by the spline class.
[[images/splines_1d_nu1.png]]

Taking the k=3 spline
[[images/spline1d_nu_0_1_2.png]]

p.s.
Thanks to MIKE HADLOW
http://mikehadlow.blogspot.com/2014/03/how-to-add-images-to-github-wiki.html

