# Polygons

Sum of all angles is (n-2) * pi. So if we have ordered edges we can check if they look inward or outward by summing up their ordered angles. We have to use atan2 for this, cant use acos(a dot b).

Cross product gives area of triangle defined by vectors. Interestingly depending on order of application it is either positive or negative. So we can find out if we move cw or ccw by checking the sign of the cross product of two edges. for two edges ab bc we check cross(b-a, c-b).

