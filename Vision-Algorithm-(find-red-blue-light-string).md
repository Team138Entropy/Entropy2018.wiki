1. Capture a frame [works with file]
2. Convert to HSV from RGB [Done]
3. Separate by color (red or blue) creating a mask (red or blue depending what we are looking for) [Done]
4. Get rid of small holes using dilate function [Done]
5. Construct a mask from #4 above (255 is of interest and 0 is not of interest) [Done]
6. Mask (and) the gray scale image img[,,3] and mask [Done]
7. Threshold the resulting gray scale at the 90'th percentile so only the brightest pixels are left [Done]

7.1 (new) Filter out pixel dirt (resulting in very small contours) [Done]
8. Locate the contours [Done]
9. Histogram the contour area and eliminate large and very small contours [Done;Did not appear to help]
10. Call the line sort function that attempts to locate contours evenly spaced along a line; report the line and eliminate the contours that contributed
11. Repeat until no co-linear contours are left. The result for each line is the start, end point for each line string that has more than 4 lights (bright contours) associated with it.
12. Attempt to eliminate reflections using a TBD algorithm that analyzes the line geometry
13. Use endpoints to compute orientation and the bright contour spacing to estimate distance considering the line orientation.



