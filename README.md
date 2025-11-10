HOW TO RUN:
1. REQUIREMENTS:
    Make sure you have:
        - Python verion = 3.8 to 3.12
        - Jupyter Notebook/ VS Code with Jupyter extension
        - Installed Libraries -
                pip install -r req.txt

2. PROJECT STRUCTURE:
    Mixar_Assignment/
    |
    ├── Problem Statement.pdf
    |
    ├── 8samples/                  # Folder with input .obj mesh files
    ├── scr/
    │   ├── Task1.ipynb            # Mesh loading and visualisation
    │   ├── Task2.ipynb            # Normalization & Quantization
    │   ├── Task3.ipynb            # Reconstruction & Error analysis
    │
    ├── Results/
    |   ├──normalize/              # Normalize mesh outputs
    |   |   ├── MinMax/
    |   |   ├── UnitSphere/
    |   |
    │   ├── Quantize/              # Quantized mesh outputs
    |   |   ├── MinMax/
    |   |   ├── UnitSphere/
    |   |
    │   ├── Plots/                 # Saved error comparison plots
    |
    ├── req.txt                    # All the python lib list
    │
    └── README.md


3. WORK FLOW AND OBSERVATIONS:
RUN TASK 1 - It loads the mesh and verifies that all .obj files load correctly
    OBSERVATION-
        The code is successfully able to show the mesh to us

RUN TASK 2 - The code contains 2 methods of normalisation:
            MinMax: We bring the coordinates of all the vertices here in range of (0,1) using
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

    OBSERVATION-
        When visualize then we notice that  just from my naked eyes, when we visualize the code, the Unit Sphere method does a better job in preventing the mesh structure uniform whereas MinMax is making it distorted and blur as if lossing a lot of details

RUN TASK 3 - First we reconstruct the mesh from the rocessed messes we got from Task 2 and for that maths formulas used are:
            Dequantization: x''/(n_bits-1)

            MinMax Reverse: v_norm*(v_max - v_min) + v_min

            UnitSphere Reverse: ((v_norm*2-1)*radius) + center

    using these we restore the original Mesh. we the calculate the error using MSE
        Fromual: MSE =(1/N) * Σ (v_og - v_rec)^2
    which gives us the 3 axis to plot,

    Using this we plot the graph to see  th exact errors.

    OBSERVATION-
        When wenoticethe Plot we see that UnitSphere shows more alterations in the magnitude effect the shape and size of orignal model more compare to the MinMax model.
        So, as conclusion one cn say that when it comes to preserving the shape (x,y,z), MinMx is doing a way better job and will be prefered.
