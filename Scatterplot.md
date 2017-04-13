> [Home](https://github.com/mozilla/metrics-graphics#resources) ▸ [List of Options](List-of-Options#scatterplot) ▸ **Scatterplot Options**

## Scatterplot Options

<a name="color_accessor" href="Scatterplot#wiki-color_accessor">#</a> **color_accessor**

The data element to map points' colors to. See [main.js](https://github.com/mozilla/metrics-graphics/blob/master/examples/js/main.js) for an example.

Possible values: {**null**, _string_}

<a name="color_range" href="Scatterplot#wiki-color_range">#</a> **color_range**

The range of colors, used to color different groups of points.

Possible values: {**['blue', 'red']**, _array_}

<a name="color_type" href="Scatterplot#wiki-color_type">#</a> **color_type**

Specifies whether the color scale is quantitative or qualitative. By setting this option to category, you can color the points according to some other discrete value. Take a look at the examples to see how to use this option.

Possible values: {**number**, category}

<a name="point_size" href="Scatterplot#wiki-point_size">#</a> **point_size**

The radius of the dots in the scatterplot. 

Possible values: {**2.5**, _number_}

<a name="size_accessor" href="Scatterplot#wiki-size_accessor">#</a> **size_accessor**

The data element to map points' sizes to.

Possible values: {**null**, _string_}

<a name="size_range" href="Scatterplot#wiki-size_range">#</a> **size_range**

Specifies the range of point sizes, when point sizes are mapped to data.

Possible values: {**[1,5]**, _array_}

<a name="lowess" href="Scatterplot#wiki-lowess">#</a> **lowess**

Specifies whether to show a lowess line of best fit ([to be added in v2.1](https://github.com/mozilla/metrics-graphics/issues/160)).

Possible values: {**false**, true}

<a name="least-squares" href="Scatterplot#wiki-ls">#</a> **least_squares**

Specifies whether to show a least-squares line of best fit.

Possible values: {**false**, true}