1. Capture a frame
2. Convert to HSV from RGB
3. Separate by color (red or blue) creating a mask (red or blue depending what we are looking for)
4. Get rid of small holes using dilate function
5. Construct a mask from #4 above (255 is of interest and 0 is not of interest)
6. Mask (and) the gray scale image img[,,3] and mask
7. Threshold the resulting gray scale at the 90'th percentile so only the brightest pixels are left
8. Locate the contours
9. Histogram the contour area and eliminate large and very small contours
10. Call the line sort function that attempts to locate contours evenly spaced along a line; report the line and eliminate the contours that contributed
11. Repeat until no co-linear contours are left. The result for each line is the start, end point for each line string that has more than 4 lights (bright contours) associated with it.
12. Attempt to eliminate reflections using a TBD algorithm that analyzes the line geometry
13. Use endpoints to compute orientation and the bright contour spacing to estimate distance considering the line orientation.



