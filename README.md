# Median-of-two-sorted-arrays
Median of two sorted arrays using Binary search partition method
##Approach:
-perform binary search on the smaller array
-partition both arrays such that left part contains half of the elements and right part contains other half
-adjust partitions
-calculate median (if length is odd max(left,right) or (if even (max(leftA,leftB)+min(rightA,rightB))/2)
##COMPLEXITY:
TIME:O(log(min(m,n)))
SPACE:O(1)
##AUTHOR:
V.Reshma Sri
