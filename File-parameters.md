These parameters control the file input/output!

# `-input (path)`
Input file path. If a folder is specified, pngsmasher will glitch all of the images in that folder.  
  
# `-output (path)`  
Output file path. If a folder is specified, multi-file conversions will be written to it.  
This parameter has special behavior:
* If an output path is a folder (no extension) but the input is a file (has extension), the output will be written in the output folder as "output.png".  
* If the input path is a folder, -output will direct all of the images to the specified folder.  