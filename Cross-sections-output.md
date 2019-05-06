The output of ["Cross-sections" webpage](https://www.earth.ox.ac.uk/~smachine/cgi/index.php?page=cross_section) is in Cartesian coordinate system (note that the output of ["Depth slices" webpage](https://www.earth.ox.ac.uk/~smachine/cgi/index.php?page=tomo_depth) is in Lon-Lat). 

In "Cross-sections", XYZ values define a 2-D cross-section (polygonal surface) in a 3-D cartesian system. Maybe this can be seen better in the following two figures which are plotted in gnuplot (for simplicity) and based on a SubMachine "Cross-sections" output file:

```bash
set key off
set palette defined (-1 "red", 0 "white", 1 "blue")
set cbrange [-1:1]
splot 'SubMachine_Cross_Section.txt' using 1:2:3:4 with points palette pointsize 1 pointtype 7
```

<img src=https://user-images.githubusercontent.com/1899856/57233137-fb0bf600-7015-11e9-9846-e16e8c8d51a2.png width=60% align="middle">

<img src=https://user-images.githubusercontent.com/1899856/57233145-ffd0aa00-7015-11e9-8070-c1ae4835cb14.png width=60% align="middle">

Internally, SubMachine rotates this plane (in the 3-D space) and creates the 2-D figure(s) as outputs. 

---

**Note:** SubMachine uses VTK libraries to read and slice the 3-D models, and the resulting cross-section is **360-wide**. Internally, SubMachine does two rotations and masks out the region outside the bounds defined by the user in the ["Cross-sections" webpage](https://www.earth.ox.ac.uk/~smachine/cgi/index.php?page=cross_section).

---

The conversion from lat-lon to xyz is done by the following python function:

```python
# -----------convertLatLon2xyz--------------------
def convertLatLon2xyz(lat, lon, eradius=6371.009):
    """
    convert latitude/longitude to xyz
    :param lat:
    :param lon:
    :param eradius:
    :return:
    """
    r = eradius
    # Convert data from lat/lon to x/y/z.
    colat = 90.0 - lat
    x = r * np.sin(np.deg2rad(colat)) * np.cos(np.deg2rad(lon))
    y = r * np.sin(np.deg2rad(colat)) * np.sin(np.deg2rad(lon))
    z = r * np.cos(np.deg2rad(colat))
    return np.array([x, y, z]).T
```

in which np is numpy. So one way to convert xyz to lat-lon-depth is:

```python
rxy = np.sqrt(x**2 + y**2)
lon = np.arctan2(y, x)*180./np.pi
lat = np.arctan2(z, rxy)*180./np.pi

rxyz = np.sqrt(x**2 + y**2 + z**2)
depth = 6371.0 - rxyz
```

In short, if you want to plot the Cross-sections output:
1. read the ASCII-file
2. use columns 1-3 which are x, y, z
3. 
```python
rxy = np.sqrt(x**2 + y**2)
lon = np.arctan2(y, x)*180./np.pi
lat = np.arctan2(z, rxy)*180./np.pi

rxyz = np.sqrt(x**2 + y**2 + z**2)
depth = 6371.0 - rxyz
```
4. Define an (ir)regular grid
5. Project the values from ‘SubMachine_Cross_Section.txt’ file into the grid in step 4.
6. Plot the grid in GMT/Python/….  

I hope that makes sense. Please let me know (preferably in Issues) if I should clarify anything.