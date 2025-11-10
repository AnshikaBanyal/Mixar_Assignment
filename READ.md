OBSERVATION:
TASK 1 - The code is successfully able   to show the mesh to us
TASK 2 - The code contain 2 methods of normalization:
            MinMax : We bring the coordinates of all the vertices here in range of (0,1) using
                Formula: x' = (x – x_min) / (x_max – x_min)
                x = og vertex
                x_min and x_max = min and max vertex across all points
            
            UnitSphere : here we decrease the size to fit the model inside a circle with 1unit radii using,
                Formula = x' = (x - c)/(max||x - c||2)
                x = og vertex
                c = (1/N)∑(i=1 to N)x = centroid of all points
                ||*||2 = Euclidean mean
             it gives us the range of (-1,1) which is later changes to (0,1) by,
                x'' = (x'+1)/2

    Then we quantize them using: 
        q = int(x'*(n_bins – 1)) 

    When visualize then we notice that  just from my naked eyes, when we visualize the code, the Unit Sphere method does a better job in preventing the mesh structure uniform whereas MinMax is making it distorted and blur as if lossing a lot of details

TASK 3 - First we reconstruct the mesh from the rocessed messes we got from Task 2 and for that maths formulas used are:
            