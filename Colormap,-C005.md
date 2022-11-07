In the Python code, we call the colormap `C-005` as `cmap` which can then be used, for example, in `.pcolor` method. 

It is defined as:

```python
        cmap = _get_colormap({
        0.0:   [ 0.508812 ,      0          ,      0              ],
     0.1875:   [ 0.672862 ,      0.139086   ,      0.00270085     ],
     0.25:     [ 0.777096 ,      0.330175   ,      0.000885023    ],
     0.3125:   [ 0.854063 ,      0.510857   ,      0              ],
     0.375:    [ 0.904479 ,      0.690486   ,      0              ],
     0.4375:   [ 0.9514   ,      0.835615   ,      0.449271       ],
     0.5:      [ 0.881376 ,      0.912184   ,      0.818097       ],
     0.5625:   [ 0.60824  ,      0.892164   ,      0.935546       ],
     0.625:    [ 0.327672 ,      0.784939   ,      0.873426       ],
     0.6875:   [ 0.188952 ,      0.641306   ,      0.792096       ],
     0.75:     [ 0.128054 ,      0.492592   ,      0.720287       ],
     0.8125:   [ 0.0552529,      0.345022   ,      0.659495       ],
     1.0:      [ 0        ,      0.216587   ,      0.524575       ],
     },
          "colormap_custom", sel_cmap_numb, divide_by=1.)
```

In the above code:

- `sel_cmap_numb`: Number of discrete colours (see SubMachine options)
- `_get_colormap` function is defined as:

```python
# -----------_get_colormap--------------------
def _get_colormap(colors, colormap_name, num_colors, divide_by=255.):
    """
    A simple helper function facilitating linear colormap creation.
    """
    # Sort and normalize from 0 to 1.
    indices = np.array(sorted(colors.iterkeys()))
    normalized_indices = (indices - indices.min()) / indices.ptp()

    # Create the colormap dictionary and return the colormap.
    cmap_dict = {"red": [], "green": [], "blue": []}
    for _i, index in enumerate(indices):
        color = colors[index]
        cmap_dict["red"].append((normalized_indices[_i],
                                 color[0]/divide_by,
                                 color[0]/divide_by))
        cmap_dict["green"].append((normalized_indices[_i],
                                   color[1]/divide_by,
                                   color[1]/divide_by))
        cmap_dict["blue"].append((normalized_indices[_i],
                                  color[2]/divide_by,
                                  color[2]/divide_by))
    return LinearSegmentedColormap(colormap_name, cmap_dict, num_colors)
```

That is it!