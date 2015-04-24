# Polygons

Sum of all angles is (n-2) * pi. So if we have ordered edges we can check if they look inward or outward by summing up their ordered angles. We have to use atan2 for this, cant use acos(a dot b).

Cross product gives area of triangle defined by vectors. Interestingly depending on order of application it is either positive or negative. So we can find out if we move cw or ccw by checking the sign of the cross product of two edges. for two edges ab bc we check cross(b-a, c-b).


Here external links: [[see|polygon links]]

now there's an interesting tidbit doing inner/outer angles:
<http://math.stackexchange.com/questions/149959/how-to-find-the-interior-angle-of-an-irregular-pentagon-or-polygon>

π−arccos(((P2−P1)⋅(P3−P2))/(|P2−P1||P3−P2|))

"If you need a computer algorithm: don't store the angles as you go, store the signed ‘arccos()‘ values directly. These are the difference in direction between sides (exterior angles in a convex polygon). Sign them by giving them a third z-coordinate of 0, and computing the cross product (P2−P1)×(P3−P2). You'll get one non-zero value along the 'z' direction. If it's negative, you're turning right. If it's positive, you're turning left. Give the arccos() values the sign of their corresponding cross-products. Start off by assuming the polygon is on your left. Use this assumption, the above calculation, and the cross product to compute those signed arccos() values. Also keep a running total of the angle you've turned: what we're looking for is something like the winding number. If your total angle traversed at the end is 2π, then your assumption that the polygon was on your left was correct, and your angles are π minus the values you stored. If your total angle traversed is −2π, then your assumption was wrong, and you should take π plus the values you stored instead."